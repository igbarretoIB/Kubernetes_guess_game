# HPA: autoscaling horizontal no Kubernetes

Este guia explica o **HorizontalPodAutoscaler (HPA)**, sua configuração,
os componentes necessários e o teste de aumento e redução de réplicas no
Guess Game. Para construir o ambiente antes de testar, siga o
[guia do usuário](../guia_do_usuario.md#24-construcao-do-ambiente-kubernetes-unidade-ii).
As saídas identificadas como ilustrativas podem variar.

## 1. O que é e para que serve

O HPA é um **recurso da API Kubernetes** associado a um controlador do plano
de controle. Ele acompanha métricas e ajusta a quantidade desejada de
réplicas de um recurso que suporte escala, como um Deployment.

- **Scale up:** solicita mais réplicas quando a métrica indica necessidade.
- **Scale down:** solicita menos réplicas quando a demanda diminui, respeitando
  limites e regras de estabilização.
- **Escala horizontal:** muda o número de Pods. Diferentemente dela, a escala
  vertical altera recursos destinados a cada Pod; não é realizada pelo HPA.

O HPA não cria nós nem garante que novos Pods caibam no cluster. O Deployment
e o ReplicaSet criam ou removem Pods, e o scheduler escolhe os nós. Se faltar
CPU, memória ou outro recurso necessário, novos Pods podem ficar `Pending`.

No Guess Game, ele controla somente o Deployment `guessgame-backend`: a
configuração padrão permite de **1 a 3 réplicas**, com alvo de CPU de **50%**.
O frontend e o PostgreSQL não são escalados por esse HPA.

```mermaid
flowchart LR
    P["Pods backend: uso de CPU"] --> MS["Metrics Server"]
    MS --> API["API metrics.k8s.io"]
    API --> H["Controlador HPA"]
    H -->|"ajusta réplicas desejadas"| D["Deployment backend"]
    D --> R["ReplicaSet"]
    R --> P
    S["Service backend"] -->|"encaminha conexões"| P
```

O Service encaminha conexões aos Pods prontos; ele não decide o número de
réplicas. O banco PostgreSQL compartilhado armazena as partidas para que as
réplicas do backend possam consultá-las.

## 2. Componentes e instalação

| Componente | Onde está | Função |
|---|---|---|
| Controlador HPA e API `autoscaling/v2` | Plano de controle Kubernetes | Calculam e aplicam a escala desejada |
| Metrics Server | Geralmente em `kube-system` | Disponibiliza métricas de CPU e memória à API `metrics.k8s.io` |
| Recurso HPA `guessgame-backend` | Namespace `guessgame` | Define alvo, métrica e limites do backend |
| Deployment e Pods do backend | Namespace `guessgame` | Executam a aplicação e definem `requests.cpu` |

O **HPA não é um programa instalado no computador**. Seu controlador faz
parte do Kubernetes, e o recurso HPA do jogo é instalado pelo **chart Helm**.
O Metrics Server é um componente separado do HPA e não está no chart do jogo.
O k3s usado pelo k3d normalmente já o fornece como componente integrado;
em clusters onde foi desabilitado ou não está saudável, é preciso corrigir
a configuração antes de testar o HPA.

Após criar o cluster, confirme o contexto e verifique os componentes:

```text
kubectl config current-context
kubectl api-versions
kubectl -n kube-system get deployment metrics-server
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
```

Procure `autoscaling/v2` na lista de APIs, Deployment disponível, APIService
`Available=True` e valores numéricos em `kubectl top nodes`. Em cluster recém
criado, a primeira coleta pode demorar alguns minutos. Se não houver métricas,
consulte `kubectl -n kube-system logs deployment/metrics-server` e os eventos.
Se o componente estiver ausente ou desabilitado, consulte o administrador do
cluster e a [documentação de componentes do k3s](https://docs.k3s.io/installation/packaged-components)
ou a [instalação oficial do Metrics Server](https://github.com/kubernetes-sigs/metrics-server#installation);
não instale uma segunda cópia nem modifique componentes de cluster compartilhado
sem autorização. A instalação e as opções dependem do ambiente.

O Metrics Server fornece métricas recentes para decisões de escala; ele não é
um banco de monitoramento histórico. Não é necessário instalar Prometheus
para o HPA por CPU deste projeto.

## 3. Como o HPA calcula a escala

O controlador consulta as métricas periodicamente e compara a utilização
média com o alvo. A fórmula simplificada é:

```text
réplicas desejadas = teto(réplicas atuais × utilização atual / utilização alvo)
```

O resultado é ajustado pelos limites `minReplicas` e `maxReplicas`. Ele é
uma **recomendação**, não uma promessa de Pods imediatamente prontos.
Tolerância, métricas ausentes, Pods em inicialização, políticas de velocidade
e janelas de estabilização também influenciam o cálculo.

### 3.1. CPU solicitada, utilizada e limite

O backend do chart solicita `100m` de CPU por Pod, ou 0,1 CPU. O alvo de
50% representa **50% desse request**, isto é, uma média de aproximadamente
`50m` por Pod, não 50% do limite nem 50% da máquina. O limite do container
é `500m`; o HPA pode mostrar valores acima de 100% do request.

| Conceito | No projeto | Significado |
|---|---:|---|
| `requests.cpu` | `100m` | Referência para a utilização e para o agendamento |
| `limits.cpu` | `500m` | Limite de CPU configurado por container |
| `averageUtilization` | `50` | Meta média de 50% do request |
| `minReplicas` / `maxReplicas` | `1` / `3` | Faixa da escala desejada |

O request de CPU deve existir nos containers relevantes dos Pods para que a
utilização percentual possa ser calculada. Adicionar um sidecar sem request
de CPU pode impedir o cálculo para essa métrica.

### 3.2. Exemplo de aumento

Exemplo **ilustrativo**, com métricas disponíveis e condições estáveis:

```text
réplicas atuais = 1
utilização média atual = 150% do request
alvo = 50%
recomendação simplificada = teto(1 × 150 / 50) = 3 réplicas
```

O Deployment passa a desejar 3 réplicas. Os Pods adicionais ainda precisam
ser criados, agendados e ficar prontos. Se o cálculo exceder 3, o HPA fica
limitado ao máximo configurado.

### 3.3. Exemplo de redução

Exemplo **ilustrativo** após a carga diminuir e permanecer baixa:

```text
réplicas atuais = 3
utilização média atual = 10% do request
alvo = 50%
recomendação simplificada = teto(3 × 10 / 50) = 1 réplica
```

A redução não é instantânea: o controlador considera recomendações
anteriores e as políticas configuradas. No Kubernetes, a janela padrão de
estabilização de scale down normalmente é de cinco minutos, mas pode ser
configurada no controlador ou no HPA; não trate esse tempo como garantia.
O mínimo impede redução automática abaixo de 1. Durante rollout de
Deployment pode haver Pods adicionais temporários por causa de `maxSurge`;
os limites do HPA controlam a escala desejada, não necessariamente a
quantidade total de Pods em todos os instantes.

## 4. Estrutura do manifesto do Guess Game

O chart está em `k8s/guessgame/`. O arquivo `templates/backend.yaml` contém
Service, Deployment e HPA. O trecho **real do template Helm** é:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: guessgame-backend
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: guessgame-backend
  minReplicas: {{ .Values.backend.minReplicas }}
  maxReplicas: {{ .Values.backend.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.backend.targetCPUUtilizationPercentage }}
```

| Campo | Função |
|---|---|
| `apiVersion` e `kind` | Selecionam a API e o tipo `HorizontalPodAutoscaler` |
| `metadata.name` | Identifica o HPA dentro do namespace |
| `scaleTargetRef` | Aponta para o Deployment que receberá a escala |
| `minReplicas` e `maxReplicas` | Limitam a escala desejada |
| `metrics.type: Resource` | Seleciona uma métrica de recursos dos Pods |
| `resource.name: cpu` | Seleciona CPU |
| `target.type: Utilization` | Compara uso em percentual do request |
| `averageUtilization` | Define a meta média percentual |

O nome do HPA e o do Deployment são iguais, mas são objetos diferentes.
O namespace é escolhido na instalação do Helm. O HPA e seu alvo devem estar
no mesmo namespace. Os marcadores `{{ ... }}` são **templates Helm**, não
YAML pronto para `kubectl apply`.

Em `values.yaml`, os valores usados pelo template e pelo Deployment são:

```yaml
backend:
  minReplicas: 1
  maxReplicas: 3
  targetCPUUtilizationPercentage: 50
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi
```

O template do Deployment não fixa `spec.replicas`; o HPA ajusta sua escala.
Não crie outro HPA para o mesmo Deployment nem use escala manual permanente:
os controladores poderiam disputar o valor desejado.

### 4.1. Ver o YAML renderizado e instalar

Na raiz do repositório, com as ferramentas e o cluster preparados:

**Linux/WSL:**

```bash
helm lint ./k8s/guessgame
helm template guessgame ./k8s/guessgame --namespace guessgame
helm upgrade --install guessgame ./k8s/guessgame --namespace guessgame --create-namespace --wait --timeout 10m
```

**PowerShell:**

```powershell
helm lint .\k8s\guessgame
helm template guessgame .\k8s\guessgame --namespace guessgame
helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
```

`helm template` apenas imprime os objetos renderizados; o comando
`upgrade --install` os aplica. A renderização inclui o **Secret didático**:
não compartilhe sua saída se tiver substituído as credenciais por valores
privados. Em seguida consulte o HPA, sem exibir o Secret:

```text
kubectl -n guessgame get hpa guessgame-backend -o yaml
kubectl -n guessgame describe hpa guessgame-backend
```

No YAML renderizado, os valores aparecem como `minReplicas: 1`,
`maxReplicas: 3` e `averageUtilization: 50`. A seção `status`, preenchida
pelo Kubernetes, mostra métricas, réplicas e condições observadas.

### 4.2. Alterar a configuração

Para mudar os limites de forma persistente, ajuste `backend.minReplicas`,
`backend.maxReplicas` ou `backend.targetCPUUtilizationPercentage` em
`k8s/guessgame/values.yaml` e execute novamente o comando Helm da seção 4.1.
Antes, confira o contexto e valide os valores com `helm lint` e
`helm template`. Por exemplo, `maxReplicas: 3` é o padrão do trabalho; mudar
para 5 **permite**, mas não força, até 5 réplicas. O HPA continua dependendo
de carga, métricas e recursos disponíveis.

`kubectl edit hpa` altera o objeto em execução, mas a mudança pode ser
sobrescrita em um próximo `helm upgrade`; prefira atualizar o chart ou seus
valores. Alterações no ambiente compartilhado exigem autorização.

## 5. Como testar scale up e scale down

Os comandos completos e reproduzíveis para Windows e Linux/WSL estão na
etapa [Testar autoscaling do backend](../guia_do_usuario.md#7-testar-autoscaling-do-backend).
O teste cria um Pod temporário `teste-hpa`, gera requisições ao endpoint
`/health` e depois remove esse Pod. Execute apenas em laboratório autorizado:
gera carga e pode afetar o jogo. Não remova um Pod com esse nome que não
tenha sido criado por você.

### 5.1. Antes da carga

Confira o contexto e aguarde o HPA ter métricas e uma réplica inicial:

```text
kubectl config current-context
kubectl -n guessgame get hpa guessgame-backend
kubectl -n guessgame top pods -l app=guessgame-backend
kubectl -n guessgame get pods -l app=guessgame-backend -o wide
kubectl -n guessgame get pod teste-hpa --ignore-not-found
```

Se o Pod de teste já existir, pare e escolha outro nome. Se a métrica estiver
`<unknown>`, aguarde a coleta e investigue Metrics Server e requests se o
problema persistir. Se o HPA já tiver mais de uma réplica, espere a redução
antes de testar a subida a partir de uma.

### 5.2. Gerar carga e observar o aumento

Após as verificações, execute no Linux/WSL ou PowerShell:

```text
kubectl -n guessgame run teste-hpa --image=busybox:1.36 --restart=Never -- sh -c "for i in 1 2 3 4 5 6 7 8; do while true; do wget -q -O /dev/null http://backend:5000/health; done & done; sleep 240"
kubectl -n guessgame wait --for=condition=Ready pod/teste-hpa --timeout=120s
kubectl -n guessgame get hpa guessgame-backend -w
```

Acompanhe CPU e réplicas por até quatro minutos; `Ctrl+C` interrompe apenas
a observação. O gerador termina após 240 segundos. Em outro terminal, veja:

```text
kubectl -n guessgame get pods -l app=guessgame-backend -o wide
kubectl -n guessgame describe hpa guessgame-backend
```

O sucesso do scale up exige observar o número desejado aumentar e os novos
Pods ficarem prontos. A carga pode não ser suficiente em outra máquina:
se não aumentar, investigue, não registre o teste como aprovado.

### 5.3. Remover a carga e acompanhar a redução

Mesmo se o teste falhar, remova **somente o Pod de carga que você criou**:

```text
kubectl -n guessgame delete pod teste-hpa --wait=true --timeout=90s
kubectl -n guessgame get hpa guessgame-backend -w
```

Observe a CPU diminuir e, após a estabilização, a escala desejada cair até o
mínimo de 1 se a carga permanecer baixa. Isso pode levar vários minutos e
depende do cluster; `Ctrl+C` encerra a observação. Confirme também:

```text
kubectl -n guessgame get deployment guessgame-backend
kubectl -n guessgame get pods -l app=guessgame-backend
kubectl -n guessgame describe hpa guessgame-backend
```

Anote os horários, as métricas e as quantidades observadas antes de declarar
scale down aprovado. Não apague o Deployment ou o PVC para induzir redução.

### 5.4. Registros reais — PowerShell no Windows

Em **16/12/2026**, os testes usaram o cluster local `guessgame-lab`, com
um server e um agent, e kubeconfig isolado. Estes são registros da execução
anterior, não uma nova execução nem saídas garantidas em outra máquina.

**Verificação do Metrics Server.** Entre os comandos executados:

```powershell
kubectl -n kube-system get deployments,pods
kubectl -n kube-system rollout status deployment/metrics-server --timeout=60s
```

Trechos da saída observada:

```text
deployment.apps/metrics-server           1/1   1   1
deployment "metrics-server" successfully rolled out
```

**Scale up.** Foi gerada carga contra `/health` pelo Service interno
`backend`. Na execução, o estado JSON do HPA foi consultado a cada 10
segundos. O [script reproduzível equivalente](construcao-testes.md#7-teste-do-hpa-e-metrics-server)
acrescenta verificações e limpeza em caso de falha; não é uma transcrição
literal do script original. A saída registrada foi:

```text
pod/evidencia-hpa-20261216 created
pod/evidencia-hpa-20261216 condition met
replicas=1 cpu=1%
replicas=1 cpu=1%
replicas=1 cpu=1%
replicas=1 cpu=36%
replicas=1 cpu=500%
replicas=1 cpu=500%
replicas=3 cpu=500%

NAME                REFERENCE                      TARGETS         MINPODS   MAXPODS   REPLICAS
guessgame-backend   Deployment/guessgame-backend   cpu: 500%/50%   1         3         3

pod "evidencia-hpa-20261216" deleted
```

Os três Pods backend foram observados `1/1 Running`, distribuídos entre o
server e o agent. Durante a carga, `describe hpa` mostrou:

```text
AbleToScale     True   ReadyForNewScale
ScalingActive   True   ValidMetricFound
ScalingLimited  True   TooManyReplicas
```

`ValidMetricFound` indicou métrica disponível; `TooManyReplicas` indicou
que a recomendação calculada excedia o máximo configurado de 3. O valor
`500%` é relativo ao request de CPU, não ao total de CPU do computador.

**Consulta após remover a carga.** Entre os comandos executados:

```powershell
kubectl -n guessgame get deployments,pods,pvc,hpa
```

Trecho da saída observada:

```text
deployment.apps/guessgame-backend    3/3   3   3
horizontalpodautoscaler.autoscaling/guessgame-backend   cpu: 1%/50%   1   3   3
```

Mesmo com CPU baixa na última consulta, ainda havia três réplicas. Assim,
o registro comprova **scale up de 1 para 3**, mas **não comprova scale down**:
a redução não foi aguardada nessa medição. O procedimento da seção 5.3
permite realizar e registrar esse teste separadamente.

**Novo teste em 18/12/2026.** No mesmo cluster de laboratório, foi criado
um Pod temporário `teste-hpa` para gerar carga; após observar três réplicas,
o Pod de carga foi removido. Em consulta posterior, `kubectl -n guessgame
describe hpa guessgame-backend` mostrou, em trecho:

```text
Deployment pods:  1 current / 1 desired
AbleToScale     True   ReadyForNewScale
ScalingActive   True   ValidMetricFound
ScalingLimited  False  DesiredWithinRange
Normal  SuccessfulRescale  8m25s  horizontal-pod-autoscaler  New size: 3; reason: cpu resource utilization (percentage of request) above target
Normal  SuccessfulRescale  2m25s  horizontal-pod-autoscaler  New size: 1; reason: All metrics below target
```

Outra consulta a `kubectl -n guessgame get hpa guessgame-backend` mostrou
`cpu: 1%/50%` e uma réplica. Os eventos registram aumento de 1 para 3 e
posterior redução para 1 nesse teste; as idades são relativas à consulta.
O histórico de 16/12 acima permanece limitado ao que foi observado naquela
data. Comandos, saídas intermediárias e distribuição dos Pods estão no
[Guia do Usuário](../guia_do_usuario.md#7-testar-autoscaling-do-backend).

### 5.5. Registros reais — Ubuntu no WSL

No mesmo dia, o Ubuntu WSL acessou o cluster **já existente** pelo kubeconfig
isolado. O teste de carga registrou:

```text
cpu: 1%/50%     MINPODS 1   MAXPODS 3   REPLICAS 1
cpu: 93%/50%    MINPODS 1   MAXPODS 3   REPLICAS 1
cpu: 501%/50%   MINPODS 1   MAXPODS 3   REPLICAS 2
deployment "guessgame-backend" successfully rolled out
pod "evidencia-wsl-hpa" deleted
```

Esse trecho registra aumento de 1 para 2 réplicas e a remoção do Pod de
carga; não demonstra a redução posterior. O
[teste Linux reproduzível](construcao-testes.md#104-carga-e-autoscaling-com-limpeza-automatica)
inclui verificação de nome e limpeza automática. A configuração do ambiente
e os demais resultados estão nas
[evidências do WSL](construcao-testes.md#106-evidencias-do-ubuntu-no-wsl).

## 6. Problemas comuns

| Sintoma | Verificação |
|---|---|
| `<unknown>` ou métricas ausentes | `kubectl top nodes`, APIService, logs do Metrics Server e tempo de coleta |
| HPA não escala | `kubectl describe hpa`, carga suficiente, alvo correto e `requests.cpu` |
| HPA deseja mais réplicas, Pods `Pending` | `kubectl describe pod NOME` e recursos disponíveis nos nós |
| Réplicas não diminuem | Carga ainda presente, métricas recentes, estabilização e `minReplicas` |
| `ScalingLimited=True` | Confira os limites e a razão indicada em `describe hpa` |
| Falha no gerador de carga | Confira imagem, DNS, Service `backend` e eventos do Pod |

## 7. Referências

- [Horizontal Pod Autoscaling — Kubernetes](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Walkthrough do HPA — Kubernetes](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Metrics Server — instalação e requisitos](https://github.com/kubernetes-sigs/metrics-server)
- [Componentes incluídos no k3s](https://docs.k3s.io/installation/packaged-components)
- [Manifestos do Guess Game](manifestos.md) e [Helm Charts](helm.md)
