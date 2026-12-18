# Guess Game no Kubernetes: guia passo a passo

Este guia apresenta a migração da Unidade I para Kubernetes usando **k3d** e
**Helm**. A instalação de avaliação baixa imagens prontas do Docker Hub do
aluno, sem build. O Compose continua disponível para a Unidade I.

Para uma explicação detalhada dos arquivos YAML e de cada recurso utilizado,
consulte também [Manifestos Kubernetes](manifestos.md).
Para instalar e utilizar a ferramenta de linha de comando, consulte o
[guia do kubectl](kubectl.md).
Para entender a criação e a administração do cluster local, consulte o
[guia do k3d](k3d.md).
Para entender a construção, configuração e instalação do chart, consulte o
[guia do Helm Charts](helm.md).
Os comandos e as saídas reais de construção e validação estão em
[Construção e testes do cluster](construcao-testes.md).
O [diagrama da arquitetura do Guess Game](../inicio/arquitetura.md#arquitetura-kubernetes-do-guess-game)
mostra o fluxo entre os componentes do cluster.

!!! note "Saídas de terminal"
    Quando identificadas como **exemplo**, as saídas são ilustrativas: nomes
    de Pods, tempos e números variam. Não são evidência de testes executados.
    Os resultados efetivamente observados estão na seção de validação.

## Fundamentos: o que é Kubernetes?

O **Kubernetes**, também chamado de **K8s**, é uma plataforma de código aberto
para orquestrar aplicações em containers. Orquestrar significa coordenar a
execução dos containers, escolher onde executá-los, acompanhar seu estado,
disponibilizar a rede, substituir instâncias com falha e ajustar réplicas.

Uma **imagem** contém a aplicação empacotada; um **container** é uma instância
em execução dessa imagem. O Kubernetes utiliza um runtime para executar os
containers, mas não dispensa as imagens. No Guess Game, existem imagens para
frontend, backend e PostgreSQL.

Na Unidade I, o `docker-compose.yml` declarava serviços para o Docker Compose.
Na Unidade II, o chart Helm gera objetos Kubernetes, como Deployments,
Services e HPA. O Kubernetes acompanha esses objetos e tenta manter a
aplicação no estado solicitado.

### Estado desejado e reconciliação

O Kubernetes é principalmente **declarativo**: o operador informa como o
sistema deve estar, e os controladores tentam reduzir a diferença entre o
estado desejado e o estado observado. Esse processo contínuo é chamado de
**reconciliação**.

Por exemplo, suponha que o HPA solicite três réplicas do backend e somente
duas estejam executando. Os controladores observam a diferença e solicitam
outro Pod. Porém, se nenhum nó tiver recursos suficientes, o Pod pode ficar
`Pending`: declarar três réplicas não garante que as três consigam iniciar.

No Guess Game, a sequência simplificada é:

1. Helm renderiza o chart e envia os objetos para a API Kubernetes.
2. O plano de controle armazena as definições e os controladores as observam.
3. O controlador do Deployment cria ou atualiza um ReplicaSet.
4. O ReplicaSet solicita a quantidade necessária de Pods do backend.
5. O scheduler escolhe um nó elegível para cada Pod ainda não agendado.
6. O kubelet do nó pede ao runtime que obtenha a imagem e inicie o container.
7. As sondas informam se o Pod pode receber tráfego do Service.
8. O HPA observa métricas e pode alterar o número desejado de réplicas.

O Helm **não permanece executando** para manter os Pods vivos: depois de
instalados os recursos, o trabalho contínuo pertence aos controladores do
Kubernetes.

### Vocabulário essencial

| Termo | Significado | Exemplo no Guess Game |
|---|---|---|
| Cluster | Conjunto de nós gerenciado como uma unidade Kubernetes | Cluster k3d `guessgame-lab` |
| Nó ou *node* | Máquina física, virtual ou, no k3d, container que participa do cluster | `k3d-guessgame-lab-agent-0` |
| Namespace | Escopo lógico para nomes e recursos; não substitui isolamento completo de segurança | `guessgame` |
| Objeto | Registro na API que descreve estado desejado ou observado | Deployment, Service e HPA |
| Pod | Menor unidade implantável; contém um ou mais containers que compartilham rede e podem compartilhar volumes | Pod com o container Flask |
| Deployment | Gerencia atualizações e estado desejado de Pods por meio de ReplicaSets | `guessgame-backend` |
| Service | Endereço e política de seleção para acessar endpoints | `backend:5000` |
| Label | Par chave/valor usado para identificar e selecionar objetos | `app: guessgame-backend` |
| Runtime | Software que inicia e gerencia containers no nó | containerd, normalmente usado pelo k3s |
| Manifesto | Documento YAML ou JSON com definições de objetos | Templates em `k8s/guessgame/templates/` |

Um Pod não é simplesmente sinônimo de container: pode conter vários
containers. No chart atual, cada Pod da aplicação possui um container
principal. Quando um Pod é substituído, seu nome e IP podem mudar; por isso,
os componentes usam o nome estável do Service em vez do IP do Pod.

## Arquitetura: plano de controle e nós de trabalho

Um cluster possui um **plano de controle** (*control plane*) e nós capazes
de executar cargas de trabalho. O plano de controle toma decisões sobre o
cluster; os nós executam Pods e informam seu estado. Um nó que hospeda o
plano de controle também pode executar cargas se sua configuração permitir:
a separação não precisa ser física.

```mermaid
flowchart TB
    Operator["Operador: kubectl ou Helm"]
    subgraph CP["Plano de controle"]
        API["API server"]
        STORE["Armazenamento de estado"]
        SCHED["Scheduler"]
        CM["Controller manager"]
        API <--> STORE
        SCHED --> API
        CM --> API
    end
    subgraph NODE["Nó de trabalho"]
        KUBELET["kubelet"]
        RUNTIME["Runtime: containerd"]
        NETWORK["Rede dos Pods e Services"]
        PODS["Pods do Guess Game"]
        KUBELET --> RUNTIME
        RUNTIME --> PODS
        NETWORK --> PODS
    end
    Operator --> API
    KUBELET <--> API
```

O diagrama representa **funções**, não necessariamente processos separados.
No k3s, vários componentes são integrados à distribuição e podem aparecer de
modo diferente de instalações convencionais. Não presuma que cada componente
do plano de controle aparecerá como Deployment em `kube-system`.

### Plano de controle: API server

O **kube-apiserver** é a porta de entrada da API Kubernetes. Ele recebe
solicitações de `kubectl`, Helm e outros componentes; autentica e autoriza a
operação conforme a configuração; valida e processa objetos; e disponibiliza
o estado para consulta e observação. O acesso normalmente usa HTTPS.

No projeto, `helm upgrade --install` envia à API as definições renderizadas
do frontend, backend, banco, Services, PVC e HPA. `kubectl get` consulta essa
mesma API; o cliente não precisa acessar cada Pod diretamente.

O cliente usa um arquivo **kubeconfig** para descobrir o servidor, o contexto
e as credenciais ou mecanismos de autenticação. Esse arquivo pode conceder
acesso administrativo: não o publique no Git nem compartilhe seu conteúdo.
No k3d, a criação normalmente adiciona um contexto `k3d-<nome>`, dependendo
das opções utilizadas.

```bash
kubectl config current-context
kubectl cluster-info
kubectl api-resources
kubectl -n guessgame get deployment guessgame-backend
```

Execute os comandos da aplicação **depois** da instalação da seção 5 e
confirme sempre o contexto para não consultar ou alterar outro cluster. O
contexto seleciona cluster e identidade; o namespace pode ser informado
explicitamente com `-n guessgame`.

Por exemplo, para consultar explicitamente o contexto criado conforme a seção
4, sem mudar o contexto padrão:

```bash
kubectl --context k3d-guessgame-lab -n guessgame get deployments
```

Uma saída **ilustrativa**, após a instalação, é:

```text
NAME                 READY   UP-TO-DATE   AVAILABLE
guessgame-backend    1/1     1            1
guessgame-database   1/1     1            1
guessgame-frontend   1/1     1            1
```

Em termos de configuração, o endereço e a identidade usados pelo `kubectl`
são definidos no kubeconfig; autenticação, autorização, certificados e
políticas de admissão da API são configurados pelo administrador do cluster.
O chart do Guess Game não configura nem desabilita essas proteções.

### Plano de controle: armazenamento do estado

O armazenamento do plano de controle guarda os dados usados pela API para
manter o estado do cluster, como definições de Deployments, Services e
Secrets. Em muitas instalações Kubernetes é usado o **etcd**, um banco de
chave-valor distribuído. Ele é parte crítica do plano de controle, não o banco
de dados da aplicação.

O **k3s** oferece diferentes alternativas de armazenamento. Em um servidor
k3s único com a configuração padrão, utiliza normalmente **SQLite**; outras
topologias podem usar etcd incorporado ou armazenamento externo. Não conclua
que o cluster deste guia utiliza etcd apenas por se tratar de Kubernetes.

No Guess Game existem duas responsabilidades distintas:

- **Armazenamento do plano de controle:** mantém os objetos Kubernetes, por
  exemplo a definição do Deployment e do PVC.
- **PostgreSQL da aplicação:** armazena as partidas em seu próprio volume
  persistente.

Backup das partidas não equivale a backup do estado do cluster, e vice-versa.
A configuração e o backup do armazenamento do controle dependem da topologia
do k3s; não modifique seus arquivos enquanto o cluster estiver em uso apenas
para reproduzir estes exemplos.

### Plano de controle: scheduler

O **kube-scheduler** identifica Pods ainda não atribuídos a um nó. Ele filtra
nós que não atendem aos requisitos e classifica os candidatos elegíveis
antes de registrar a escolha pela API. A execução efetiva do container é
responsabilidade do kubelet e do runtime.

Entre os fatores de decisão estão recursos solicitados, seletores, afinidade,
*taints* e tolerations. Também podem existir restrições relacionadas a
volumes e topologia.

Cada Pod do backend solicita `100m` de CPU e `128Mi` de memória. O scheduler
usa os **requests** na análise de recursos disponíveis; não reserva
necessariamente o limite máximo do container. Um Pod pode ficar `Pending`
se nenhum nó tiver capacidade ou cumprir suas restrições.

```bash
kubectl get nodes
kubectl -n guessgame get pods -o wide
kubectl -n guessgame describe pod NOME_DO_POD
```

Substitua `NOME_DO_POD` pelo nome obtido anteriormente. Em `describe`,
consulte `Node` e `Events`: um evento `FailedScheduling`, por exemplo, pode
indicar falta de CPU, memória ou outra restrição. O chart não fixa o nó.

Um exemplo **didático, não incluído no chart**, seria acrescentar ao
`spec.template.spec` do Deployment:

```yaml
nodeSelector:
  kubernetes.io/hostname: k3d-guessgame-lab-agent-0
```

O scheduler só poderia escolher um nó com essa label e esse valor. Confirme
as labels com `kubectl get nodes --show-labels`: o nome real pode ser outro.
Se não houver nó elegível, o Pod ficará `Pending`. Não copie essa restrição
para o projeto de avaliação sem necessidade: ela reduziria a portabilidade.

### Plano de controle: controller manager

O **kube-controller-manager** executa controladores que observam objetos e
tentam reconciliar o estado real com o desejado. Entre suas funções estão
controladores para nós, Deployments, ReplicaSets, endpoints e autoscaling.
Eles usam a API; não substituem o scheduler nem o runtime.

No Guess Game:

- O **Deployment controller** gerencia ReplicaSets e a atualização dos Pods.
- O **ReplicaSet controller** tenta manter a quantidade de Pods desejada.
- Controladores de endpoints acompanham os Pods elegíveis dos Services.
- O **HPA controller** consulta métricas e ajusta o número desejado de
  réplicas do Deployment do backend dentro dos limites configurados.
- O **node controller** acompanha as condições dos nós e participa do
  tratamento de nós indisponíveis.

```bash
kubectl -n guessgame get deployment,replicaset,pods
kubectl -n guessgame describe deployment guessgame-backend
kubectl -n guessgame describe hpa guessgame-backend
```

O Deployment do backend no chart **não fixa** `spec.replicas`: após sua
criação, o HPA ajusta a escala entre o mínimo e o máximo configurados. Veja a
seção de teste de HPA para acompanhar o comportamento real sob carga.

Os controladores recebem a configuração a partir dos objetos da API. Por
exemplo, `frontend.replicas: 1` em `values.yaml` é renderizado como
`spec.replicas: 1` no Deployment frontend. O controlador usa esse valor para
reconciliar o Deployment; o ReplicaSet, por sua vez, cuida do número de Pods.
Essa configuração é diferente dos limites `minReplicas` e `maxReplicas`
utilizados pelo HPA do backend.

### Plano de controle: cloud controller manager

Em ambientes integrados a provedores de nuvem, o **cloud-controller-manager**
pode conectar recursos Kubernetes a serviços externos, como balanceadores e
informações de nós. É uma função específica de ambientes integrados e não
deve ser confundida com o `kube-controller-manager`.

O Guess Game não precisa criar balanceador de nuvem, Ingress ou Gateway para
ser acessado: usa `port-forward` para o Service frontend. O k3s pode incluir
componentes próprios de serviços, mas sua presença depende da instalação;
não os confunda com uma exigência desta aplicação.

### Nós de trabalho: kubelet

O **kubelet** é o agente Kubernetes presente nos nós. Ele observa as
especificações dos Pods atribuídos ao seu nó, conversa com o runtime,
acompanha o estado dos containers e informa condições à API.

No backend, o kubelet executa as sondas definidas no Pod:

| Sonda | Configuração do backend | Consequência |
|---|---|---|
| `startupProbe` | `GET /health` na porta 5000; até 30 falhas, a cada 5 segundos | Enquanto não obtém sucesso, protege a inicialização das outras sondas; falhas consecutivas além do limite levam ao reinício |
| `readinessProbe` | `GET /health` na porta 5000, a cada 5 segundos | Se falhar, o Pod deixa de ser considerado pronto para receber tráfego normal do Service |
| `livenessProbe` | `GET /health` na porta 5000, a cada 10 segundos | Falhas consecutivas conforme os limites configurados levam ao reinício |

As sondas têm objetivos diferentes. No projeto, `/health` responde pela
disponibilidade HTTP da aplicação, mas **não valida uma consulta ao banco**.
Um resultado saudável nessa rota não prova, sozinho, que o PostgreSQL está
funcionando.

Este trecho corresponde à configuração de readiness do backend:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 5000
  periodSeconds: 5
```

O kubelet tenta a rota a cada cinco segundos. Os demais parâmetros não
informados no manifesto usam os padrões Kubernetes da versão em execução.
Essa sonda está no modelo do Pod, dentro do container `backend`; não é um
objeto Kubernetes independente.

```bash
kubectl -n guessgame describe pod NOME_DO_POD
kubectl -n guessgame logs NOME_DO_POD --tail=100
```

Em `describe`, verifique condições, eventos, sondas e reinicializações. Se o
container reiniciou e houver logs da instância anterior, use
`kubectl -n guessgame logs NOME_DO_POD --previous`. Não publique logs que
contenham dados sensíveis.

### Nós de trabalho: runtime de containers

O **container runtime** obtém imagens e executa containers. O kubelet se
comunica com ele por meio da interface CRI. O k3s normalmente utiliza
**containerd** incorporado; outras configurações podem usar um runtime
externo compatível.

No k3d existe uma distinção importante:

1. O Docker do computador executa os containers que representam os nós k3d.
2. Dentro desses nós, o k3s normalmente utiliza containerd para executar os
   containers dos Pods Kubernetes.

Assim, os containers dos Pods não precisam aparecer como containers comuns no
`docker ps` do host. O primeiro comando mostra os nós k3d no Docker; o
segundo mostra os Pods pela API Kubernetes:

```bash
docker ps
kubectl -n guessgame get pods -o wide
```

Se uma imagem não puder ser baixada, o Pod pode apresentar `ErrImagePull` ou
`ImagePullBackOff`. Consulte os eventos com
`kubectl -n guessgame describe pod NOME_DO_POD` e verifique rede,
disponibilidade pública e nome da imagem.

### Nós de trabalho: rede, CNI e kube-proxy

A rede Kubernetes precisa permitir que Pods se comuniquem e que Services
encaminhem tráfego a seus endpoints. Um **plugin CNI** configura a
conectividade dos Pods; o mecanismo de Service pode ser implementado pelo
**kube-proxy** ou por uma alternativa compatível. O k3s normalmente usa
Flannel para a rede dos Pods e inclui kube-proxy, mas essas escolhas podem
ser alteradas ou desabilitadas na instalação.

No Guess Game, o navegador acessa a porta local criada pelo `port-forward`.
O frontend usa o DNS interno `backend` e a porta 5000. O Service `backend`
seleciona Pods com a label `app: guessgame-backend`, e o tráfego é encaminhado
para endpoints disponíveis. Não é necessário conhecer manualmente os IPs dos
Pods.

```bash
kubectl -n guessgame get service backend
kubectl -n guessgame get pods -l app=guessgame-backend -o wide
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=backend
```

O `port-forward` é estabelecido pelo cliente `kubectl` por meio da API até um
Pod selecionado pelo Service. É adequado para desenvolvimento ou avaliação,
mas não equivale a uma publicação permanente ou a um balanceador de entrada
para usuários externos.

### DNS e complementos do cluster

**CoreDNS** é o serviço DNS usado normalmente em clusters Kubernetes e
incluído por padrão no k3s. Ele resolve nomes de Services. Dentro do
namespace `guessgame`, o nome curto `backend` identifica o Service de mesmo
nome; o nome completo normalmente segue o padrão
`backend.guessgame.svc.cluster.local`, sujeito ao domínio configurado.

O **Metrics Server** coleta métricas de recursos dos nós e as disponibiliza
pela API de métricas, consumida pelo HPA e por `kubectl top`. Ele não é uma
solução completa de observabilidade nem guarda, por si só, histórico
permanente.

O provisionador **local-path**, normalmente incluído no k3s, pode criar
armazenamento local para PVCs. O local dos dados está associado ao nó e ao
ambiente do cluster; um volume local não é replicação nem backup.

```bash
kubectl -n kube-system get deployments
kubectl -n kube-system get pods -o wide
kubectl get storageclass
kubectl top nodes
kubectl -n guessgame top pods
```

Os nomes e a forma de implantação dos complementos dependem da versão e da
configuração. Se as métricas ainda não estiverem disponíveis, aguarde a coleta
e consulte eventos e logs do Metrics Server.

## Como o k3d executa o Kubernetes do projeto

O **k3s** é uma distribuição Kubernetes leve. O **k3d** cria e gerencia
clusters k3s usando containers Docker como nós. Portanto: Docker fornece os
containers dos nós; k3d os organiza; k3s executa o Kubernetes dentro deles;
e os objetos do chart descrevem a aplicação.

```mermaid
flowchart TB
    HOST["Computador ou OVA"]
    DOCKER["Docker Engine"]
    SERVER["Container k3d server: funções de controle k3s"]
    AGENT["Container k3d agent: nó de trabalho k3s"]
    WORKLOAD["Pods: frontend, backend e PostgreSQL"]
    HOST --> DOCKER
    DOCKER --> SERVER
    DOCKER --> AGENT
    SERVER --> WORKLOAD
    AGENT --> WORKLOAD
```

O servidor também pode receber Pods se não houver uma restrição que o impeça.
No comando de instalação usado neste guia:

```bash
k3d cluster create guessgame-lab --servers 1 --agents 1
```

- `guessgame-lab` é o nome padrão do cluster neste projeto.
- `--servers 1` solicita um nó servidor k3s, com as funções de controle.
- `--agents 1` acrescenta um nó agente que pode receber Pods.

O comando **cria recursos Docker e altera o ambiente**; use-o apenas ao
preparar um cluster novo, conforme a seção 4. Ele não cria alta
disponibilidade do plano de controle: há apenas um servidor. Para inspecionar
sem criar outro cluster:

```bash
k3d cluster list
kubectl config current-context
kubectl get nodes -o wide
```

!!! warning "Cluster compartilhado"
    Não exclua nós, volumes ou clusters existentes para experimentar. Na OVA
    do curso, verifique primeiro quais recursos já existem e siga as
    orientações do ambiente. A topologia e os complementos podem diferir do
    teste local documentado na seção de resultados.

## Como os objetos do Guess Game são configurados

### Manifestos, Helm e campos comuns

Um manifesto Kubernetes usa, em geral:

- `apiVersion`: versão da API do recurso, por exemplo `apps/v1`.
- `kind`: tipo do objeto, como `Deployment` ou `Service`.
- `metadata`: identificação e metadados, como `name` e `labels`.
- `spec`: estado desejado específico daquele tipo de recurso.
- `status`: estado observado, normalmente preenchido pelos controladores; não
  precisa ser declarado nos templates da aplicação.

No projeto, os manifestos são **templates Helm**. Expressões como
`{{ .Values.images.backend }}` são substituídas por valores de
`k8s/guessgame/values.yaml` durante a renderização. Não aplique os templates
diretamente com `kubectl apply`: eles contêm sintaxe Helm não renderizada.

```bash
helm lint ./k8s/guessgame
helm template guessgame ./k8s/guessgame --namespace guessgame
helm -n guessgame get values guessgame
helm -n guessgame get manifest guessgame
```

Os dois últimos comandos consultam um release **já instalado**. Atenção:
`helm template`, `helm get values` e `helm get manifest` podem exibir Secrets
ou credenciais e, neste projeto, podem expor credenciais demonstrativas. Não
publique sua saída se tiver substituído os valores por credenciais reais.

Para experimentar uma alteração **sem instalá-la**, renderize um valor
alternativo, sem modificar o release:

```bash
helm template guessgame ./k8s/guessgame \
  --namespace guessgame --set backend.maxReplicas=4
```

O resultado exibirá um HPA com máximo 4, mas o cluster não será alterado.
Para mudar a instalação de fato é necessário alterar valores de maneira
controlada e executar `helm upgrade`; isso pode afetar recursos e não deve
ser feito em cluster compartilhado sem autorização. No PowerShell, escreva o
comando `helm template` em uma única linha.

### Deployment, ReplicaSet, Pods e recursos

Um Deployment descreve um **modelo de Pod** em `spec.template`. O
Deployment controller cria um ReplicaSet, e o ReplicaSet cria ou remove Pods
para corresponder ao número desejado. Em uma atualização do modelo, um novo
ReplicaSet pode ser criado e o Deployment coordena a substituição.

Trecho **simplificado e renderizado**, baseado no backend do chart:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guessgame-backend
spec:
  selector:
    matchLabels:
      app: guessgame-backend
  template:
    metadata:
      labels:
        app: guessgame-backend
    spec:
      containers:
        - name: backend
          image: igbarretoib/guessgame-backend:k8s-1.0.1
          ports:
            - containerPort: 5000
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

O trecho omite variáveis e sondas para facilitar a leitura; o manifesto
completo é produzido pelo Helm. O seletor precisa corresponder às labels do
modelo do Pod. `100m` significa 100 milicores, ou 0,1 CPU; `500m` significa
0,5 CPU. `Mi` usa unidades binárias de memória.

O **request** informa ao scheduler uma necessidade de recursos. O **limit**
estabelece um limite aplicado pelo mecanismo do nó: CPU pode sofrer
limitação (*throttling*); excesso de memória pode resultar em encerramento do
container por falta de memória. Esses valores não garantem desempenho fixo.
O Deployment do frontend usa uma réplica por padrão; o do banco usa uma
réplica e estratégia `Recreate`, para não manter duas instâncias do
PostgreSQL durante a troca do Pod.

```bash
kubectl -n guessgame get deployment,replicaset,pods
kubectl -n guessgame rollout status deployment/guessgame-backend
kubectl -n guessgame describe deployment guessgame-backend
```

### Service, labels e acesso ao frontend

O Service oferece um endereço estável para um conjunto de Pods selecionados.
O Service do backend do chart corresponde ao exemplo:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: guessgame-backend
  ports:
    - port: 5000
      targetPort: 5000
```

O tipo não especificado é `ClusterIP`: o Service é interno ao cluster.
`port` é a porta do Service e `targetPort` é a porta de destino no Pod.
O seletor tem de coincidir com as labels dos Pods do backend. No frontend,
um ConfigMap fornece ao NGINX a configuração `proxy_pass` apontando para
`http://backend:5000`; assim, as rotas da API são acessadas pela mesma origem
da página.

O Service `frontend` também é `ClusterIP`, na porta 80. Para acessá-lo sem
Ingress, o operador abre um túnel temporário:

```bash
kubectl -n guessgame port-forward service/frontend 8080:80
```

Nesse comando, `8080` é a porta local e `80` é a porta do Service. Mantenha
o processo ativo enquanto usa a aplicação. O comportamento e as limitações
para acesso pela OVA estão descritos na seção 6.

### ConfigMap e Secret

Um **ConfigMap** armazena configuração que não precisa ser tratada como
credencial. No projeto, o ConfigMap `guessgame-frontend-nginx` contém
`default.conf` e é montado no frontend. Sua configuração encaminha
`/create`, `/guess/` e `/health` para o backend.

Um **Secret** é um recurso destinado a dados sensíveis, mas não torna os dados
seguros automaticamente. Base64 não é criptografia; controle de acesso à
API, criptografia em repouso e gestão apropriada de credenciais dependem da
configuração do cluster. O Secret do projeto fornece usuário e senha
demonstrativos ao PostgreSQL e ao backend.

Trecho do template que injeta a senha no backend:

```yaml
- name: FLASK_DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: guessgame-database
      key: password
```

`secretKeyRef` indica o objeto e a chave, não escreve a senha nesse trecho.
As credenciais padrão em `values.yaml` são públicas e **exclusivamente
didáticas**. Não use dados reais nem publique saídas de
`kubectl get secret -o yaml`, `helm get manifest` ou comandos que revelem
valores confidenciais.

```bash
kubectl -n guessgame get configmap
kubectl -n guessgame get secret
kubectl -n guessgame describe configmap guessgame-frontend-nginx
```

O ConfigMap é montado com `subPath`; atualizações do ConfigMap não são
propagadas automaticamente para esse arquivo. Após uma mudança planejada da
configuração NGINX, atualize o release e faça uma reinicialização controlada
do Deployment frontend para que os novos Pods recebam o arquivo. Não
reinicie aplicações de outras pessoas em um cluster compartilhado.

### Persistência: PVC, PV e StorageClass

O PostgreSQL precisa manter as partidas mesmo quando seu Pod é substituído.
Um **PersistentVolumeClaim** (PVC) é uma solicitação de armazenamento; o
**PersistentVolume** (PV) representa o volume disponibilizado no cluster. A
**StorageClass** orienta o provisionamento dinâmico quando existir um
provisionador compatível.

Trecho renderizado do PVC do projeto:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: guessgame-database
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

`ReadWriteOnce` permite montagem de leitura/escrita por um único nó; não
significa necessariamente um único Pod. O chart usa um Deployment de banco
com uma réplica e `Recreate`. O volume é montado em
`/var/lib/postgresql/data`, com `PGDATA` em seu subdiretório `pgdata`.

```bash
kubectl -n guessgame get pvc
kubectl -n guessgame describe pvc guessgame-database
kubectl get pv
kubectl get storageclass
```

`Bound` indica que o PVC foi associado a um PV. Ele **não comprova** que
existe backup. Na StorageClass `local-path`, o dado normalmente depende do
armazenamento local de um nó; a exclusão do PVC ou cluster pode apagar os
dados, conforme a política do volume. Faça backup antes de operações
destrutivas.

### Autoscaling: HPA e Metrics Server

Para instalação, manifesto, configuração e testes de scale up e scale down,
consulte também o [guia completo do HPA](hpa.md).

O **HorizontalPodAutoscaler** aumenta ou reduz o número desejado de réplicas
do recurso alvo. O HPA do Guess Game aponta para o Deployment
`guessgame-backend`, consulta CPU via API de métricas e usa:

```yaml
minReplicas: 1
maxReplicas: 3
metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

O trecho é parte de um HPA `autoscaling/v2`; o objeto completo também contém
`scaleTargetRef`. Como o request de CPU do backend é `100m`, o alvo de 50%
corresponde, simplificadamente, a **50m por Pod em média**. O controlador
considera métricas disponíveis, arredondamento, limites e políticas de
estabilização; não é uma regra instantânea que cria um Pod para cada 50m.

Por exemplo, com uma réplica e média observada de `100m`, uma estimativa
simples seria `ceil(1 × 100 / 50) = 2` réplicas. A decisão real pode ser
afetada por métricas ausentes, Pods ainda iniciando, tolerância e políticas
do controlador. A redução normalmente espera uma janela de estabilização.

```bash
kubectl -n guessgame get hpa
kubectl -n guessgame describe hpa guessgame-backend
kubectl -n guessgame top pods
```

Sem Metrics Server funcional, métrica disponível ou request de CPU adequado,
o HPA pode mostrar `<unknown>` e não conseguir calcular a escala. O
procedimento de carga e as saídas observadas estão nas seções 8 e 12.

### Fluxo de uma partida pelo cluster

1. O usuário abre `http://localhost:8080`, enquanto o `kubectl port-forward`
   está ativo.
2. O tráfego chega ao frontend: o NGINX devolve os arquivos React.
3. Ao criar uma partida, o navegador envia `POST /create` à mesma origem.
4. O NGINX encaminha a solicitação para `backend:5000`.
5. O Service encaminha a conexão a um Pod backend elegível.
6. O backend usa o Service `database:5432` e grava a partida no PostgreSQL.
7. O PostgreSQL grava seus arquivos no volume associado ao PVC.
8. Na tentativa seguinte, outro Pod backend pode receber a requisição e
   consultar a mesma partida no banco compartilhado.
9. Em carga suficiente e com métricas disponíveis, o HPA pode solicitar
   mais réplicas; após a redução de carga, pode diminuí-las respeitando as
   regras de estabilização.

### Referências oficiais

- [Componentes do Kubernetes](https://kubernetes.io/docs/concepts/overview/components/)
- [Pods, Deployments e cargas de trabalho](https://kubernetes.io/docs/concepts/workloads/)
- [Services e rede](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Volumes persistentes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Arquitetura do k3s](https://docs.k3s.io/architecture)
- [k3d: documentação](https://k3d.io/stable/)

## 1. Requisitos atendidos e arquitetura

| Requisito | Implementação |
|---|---|
| Kubernetes do curso | k3d executando k3s em containers Docker |
| Acesso à porta do frontend | `kubectl port-forward` para o Service frontend na porta 8080 |
| Autoscaling do backend | HPA `autoscaling/v2` com CPU, de 1 a 3 réplicas |
| Sem reconstrução pelo avaliador | imagens versionadas em `igbarretoib` no Docker Hub |
| Bônus Helm | chart em `k8s/guessgame` |
| Manifestos | objetos da aplicação estão no chart sob `k8s/`; o k3s fornece componentes do cluster |

```mermaid
flowchart LR
    U["Navegador :8080"] --> P["kubectl port-forward"]
    P --> S["Service frontend :80"]
    S --> F["Pod frontend: React + NGINX"]
    F -->|"HTTP /create, /guess/, /health"| B["Service backend :5000"]
    B --> D["Pods backend: Flask"]
    D --> DB["Service database :5432"]
    DB --> PG["Pod PostgreSQL"]
    PG --> PVC["PVC 1 Gi"]
    MS["Metrics Server do k3s"] --> H["HPA: CPU"]
    H --> D
```

O navegador usa a mesma origem para a interface e a API. O NGINX do frontend
encaminha as chamadas ao Service interno `backend`. Kubernetes distribui as
conexões entre Pods disponíveis. Todos compartilham o mesmo PostgreSQL; o
volume mantém os dados após recriações de Pods, enquanto o PVC e seu volume
existirem. Isso **não** é backup nem garante sobrevivência à exclusão do
cluster k3d. O banco tem uma única réplica e não oferece alta disponibilidade.

## 2. Componentes instalados

| Objeto | Nome | Responsabilidade |
|---|---|---|
| Namespace | `guessgame` | Isola logicamente os recursos da aplicação |
| Deployment | `guessgame-frontend` | Executa o NGINX e a interface React |
| ConfigMap | `guessgame-frontend-nginx` | Configura o proxy para o Service `backend` |
| Service ClusterIP | `frontend` | Expõe a porta 80 internamente para o port-forward |
| Deployment | `guessgame-backend` | Executa a API Flask; suas réplicas são controladas pelo HPA |
| Service ClusterIP | `backend` | Expõe a API na porta 5000 para o frontend |
| HPA | `guessgame-backend` | Ajusta réplicas conforme uso de CPU |
| Deployment | `guessgame-database` | Executa uma instância PostgreSQL, com estratégia Recreate |
| Service ClusterIP | `database` | Endereço interno do PostgreSQL na porta 5432 |
| PVC | `guessgame-database` | Solicita 1 Gi de armazenamento persistente |
| Secret | `guessgame-database` | Disponibiliza usuário e senha ao backend e ao PostgreSQL |
| Metrics Server | `metrics-server`, em `kube-system` | Componente padrão do k3s que fornece métricas ao HPA |
| StorageClass | `local-path`, padrão do k3s | Provisiona o armazenamento local do PVC |

As sondas readiness e liveness verificam as aplicações. A sonda HTTP do backend
verifica `/health`, mas não testa a conexão com o banco. Se o PostgreSQL ainda
não estiver pronto, o backend pode reiniciar até conseguir conectar.

!!! warning "Uso didático"
    O Secret contém credenciais padrão públicas (`guessuser` e
    `guesspassword`); Secret não é criptografia por si só. O backend usa o
    servidor de desenvolvimento Flask. Esta configuração é para laboratório,
    não produção. Não exponha a instalação publicamente nem use dados reais.
    Trocar a senha no chart após a primeira inicialização **não altera** a
    senha já armazenada pelo PostgreSQL no volume.

## 3. Preparação

No Windows local ou na OVA Linux, instale e inicie Docker, k3d, kubectl, Helm
3+ e Git. O Docker precisa executar containers Linux e baixar imagens da
internet. Na OVA disponibilizada pelo curso, utilize as ferramentas já
instaladas e confira suas versões. Fontes oficiais:

- [k3d: instalação](https://k3d.io/stable/#installation)
- [kubectl: instalação](https://kubernetes.io/docs/tasks/tools/)
- [Helm: instalação](https://helm.sh/docs/intro/install/)
- [OVA do curso](https://storage.googleapis.com/iec-containers-orquestration/iec-containers.zip)

No terminal Linux ou PowerShell:

```text
docker version
k3d version
kubectl version --client
helm version
git --version
```

Se `docker version` apresentar erro no servidor, inicie o Docker antes de
prosseguir. Confirme espaço em disco e a porta 8080 livre. O computador que
executa k3d também precisa acessar o Docker Hub.

## 4. Obter o projeto e criar o cluster

No terminal Linux da OVA:

```bash
git clone https://github.com/igbarretoIB/Kubernetes_guess_game.git
cd Kubernetes_guess_game
k3d cluster list
k3d cluster create guessgame-lab --servers 1 --agents 1
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
```

No PowerShell, os comandos são idênticos. Se o clone criar outro nome de
diretório, entre nele. `cluster create` muda o contexto Kubernetes padrão;
verifique que o contexto é `k3d-guessgame-lab` antes de instalar. Se o nome já
existir, **não apague nem recrie** o cluster automaticamente: confirme que
ele é seu e selecione o contexto correto ou escolha outro nome.

Saída **ilustrativa**, após os nós ficarem prontos:

```text
NAME                    STATUS   ROLES                  AGE   VERSION
k3d-guessgame-lab-server-0   Ready    control-plane,master   1m    v1.31.5+k3s1
k3d-guessgame-lab-agent-0    Ready    <none>                 1m    v1.31.5+k3s1
```

O k3s inclui Metrics Server e provisionador local-path normalmente habilitados.
Verifique-os:

```bash
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl -n kube-system get pods
kubectl get storageclass
```

Caso não haja StorageClass padrão ou Metrics Server, corrija a configuração
do cluster antes de prosseguir. Sem métricas, o HPA não escala por CPU.

## 5. Instalar o chart

Na raiz do repositório, em Linux:

```bash
helm lint ./k8s/guessgame
helm upgrade --install guessgame ./k8s/guessgame \
  --namespace guessgame --create-namespace --wait --timeout 10m
kubectl -n guessgame get deployments,pods,services,pvc,hpa
```

No PowerShell, execute a instalação em uma linha:

```powershell
helm lint .\k8s\guessgame
helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
kubectl -n guessgame get deployments,pods,services,pvc,hpa
```

O Kubernetes baixa as imagens `igbarretoib/guessgame-backend:k8s-1.0.1`,
`igbarretoib/guessgame-frontend:k8s-1.0.0` e `postgres:16-alpine`. O avaliador
não precisa de `docker build`, `docker push` ou Docker Hub login. O valor
`--wait` aguarda os recursos ficarem prontos, mas não garante por si só que o
HPA já tenha métricas.

O chart está organizado em `Chart.yaml` (metadados), `values.yaml`
(imagens, recursos, réplicas e credenciais demonstrativas) e `templates/`
(objetos renderizados). Para inspecionar os manifestos sem instalá-los:

```bash
helm template guessgame ./k8s/guessgame --namespace guessgame
```

O trecho de `values.yaml` que determina a escala é:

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

O HPA utiliza `autoscaling/v2`, referencia o Deployment do backend e mede
`Resource`/`cpu` como `Utilization`. O pedido de CPU é necessário para esse
cálculo. O NGINX do Compose usa DNS específico do Docker; no Kubernetes, o
ConfigMap substitui a configuração por um proxy para `backend:5000`, o nome
estável do Service.

Exemplo **ilustrativo** de estado:

```text
NAME                                READY   UP-TO-DATE   AVAILABLE
deployment.apps/guessgame-backend   1/1     1            1
deployment.apps/guessgame-database  1/1     1            1
deployment.apps/guessgame-frontend  1/1     1            1

NAME                                  STATUS   VOLUME   CAPACITY
persistentvolumeclaim/guessgame-database Bound   ...      1Gi
```

## 6. Acessar e jogar

Mantenha este comando em execução em um terminal:

```bash
kubectl -n guessgame port-forward service/frontend 8080:80
```

Exemplo de saída:

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

Abra `http://localhost:8080`. Em outro terminal na mesma máquina:

```bash
curl http://localhost:8080/health
```

Resposta esperada: `{"status":"ok"}`. No PowerShell, use
`Invoke-RestMethod http://localhost:8080/health`.

Se o k3d estiver na OVA e o navegador em outra máquina, o port-forward acima
escuta no localhost **da OVA**. Acesse pelo navegador da OVA ou, no host,
crie um túnel `ssh -L 8080:127.0.0.1:8080 USUARIO@IP_DA_OVA`, mantenha o
port-forward ativo na OVA e abra `http://localhost:8080` no host. Ajuste o
usuário e IP conforme a rede da máquina virtual.

Na página inicial, escolha a opção de criar partida, informe uma senha e
guarde o identificador gerado. Na opção de descobrir a senha, informe o
identificador e envie palpites; a interface apresenta o resultado de cada
tentativa. Consulte também o [guia de jogo](../guia_do_usuario.md).

## 7. Validar API e persistência

Com o port-forward ativo, no Linux:

```bash
curl -sS -X POST http://localhost:8080/create \
  -H 'Content-Type: application/json' -d '{"password":"1234"}'
```

O resultado contém `game_id`. Copie-o para o comando seguinte:

```bash
curl -sS -X POST http://localhost:8080/guess/ID_DA_PARTIDA \
  -H 'Content-Type: application/json' -d '{"guess":"1234"}'
```

Resposta esperada: `{"result":"Correct"}`. Para verificar persistência,
reinicie o Deployment do banco e espere o retorno:

```bash
kubectl -n guessgame rollout restart deployment/guessgame-database
kubectl -n guessgame rollout status deployment/guessgame-database --timeout=5m
kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=5m
```

Repita a tentativa com o mesmo identificador. Se o backend mantiver uma
conexão interrompida ao PostgreSQL, reinicie também o Deployment do backend e
espere-o ficar pronto antes de repetir. Não exclua o PVC nesse teste.

## 8. Verificar e testar o HPA

O HPA compara a CPU média das réplicas com 50% do pedido de CPU de cada Pod
(`100m`); ele permite de 1 a 3 réplicas. A coleta e as decisões levam tempo:

```bash
kubectl -n guessgame get hpa
kubectl -n guessgame describe hpa guessgame-backend
kubectl -n guessgame top pods
kubectl -n guessgame get pods -l app=guessgame-backend
```

`<unknown>` em CPU durante a primeira coleta pode ser transitório. Se
persistir, examine o Metrics Server e `describe hpa`. Para gerar carga de
teste **no cluster de laboratório**, execute no terminal Linux:

```bash
kubectl -n guessgame run gerador-carga --image=busybox:1.36 --restart=Never -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8; do while true; do wget -q -O /dev/null http://backend:5000/health; done & done; wait'
kubectl -n guessgame get hpa -w
```

Aguarde alguns minutos e observe `REPLICAS` ultrapassar 1. Interrompa a
observação com Ctrl+C, remova somente o Pod de teste e acompanhe a redução:

```bash
kubectl -n guessgame delete pod gerador-carga
kubectl -n guessgame get hpa -w
```

O HPA pode esperar vários minutos antes de reduzir réplicas devido à janela
de estabilização. Em máquinas mais lentas ou rápidas, a carga e o tempo para
escalar variam; confirme as métricas e eventos em vez de presumir sucesso.

## 9. Diagnóstico

```bash
kubectl -n guessgame get pods -o wide
kubectl -n guessgame describe pod NOME_DO_POD
kubectl -n guessgame logs deployment/guessgame-backend --tail=100
kubectl -n guessgame logs deployment/guessgame-database --tail=100
kubectl -n guessgame get events --sort-by=.lastTimestamp
```

| Sintoma | Investigação |
|---|---|
| `ImagePullBackOff` | Verifique rede, nomes das tags e se os repositórios Docker Hub são públicos |
| PVC `Pending` | Verifique StorageClass padrão e eventos do PVC |
| Backend reiniciando | Examine logs e disponibilidade do Service e Pod do banco |
| Página 502 | Verifique backend pronto e endpoints com `kubectl -n guessgame get endpoints backend` |
| Porta ocupada | Use `kubectl -n guessgame port-forward service/frontend 8082:80` e acesse a porta 8082 |
| HPA sem métricas | Examine `kubectl -n kube-system logs deployment/metrics-server` e `kubectl top nodes` |

No Windows, caso o kubeconfig gerado pelo k3d use `host.docker.internal` e o
acesso ao servidor falhe, confira o endereço e a porta:

```powershell
kubectl config view --minify
docker port k3d-guessgame-lab-serverlb
```

Se a porta publicada responder em `127.0.0.1`, use-a no contexto específico
do cluster, substituindo `PORTA` pelo número observado:

```powershell
kubectl config set-cluster k3d-guessgame-lab --server=https://127.0.0.1:PORTA
kubectl get nodes
```

Esse ajuste altera o kubeconfig atual; confirme o nome do cluster antes.

### Executar esta documentação com MkDocs

Opcionalmente, em um ambiente Python 3 com `pip`, a partir da raiz:

```bash
python -m venv .venv-docs
source .venv-docs/bin/activate
python -m pip install -r docs/docs-requirements.txt
cp docs/mkdocs.yml mkdocs-local.yml
mkdocs serve -f mkdocs-local.yml
```

No PowerShell, ative com `.\.venv-docs\Scripts\Activate.ps1`, respeitando as
políticas locais de execução, e copie a configuração com
`Copy-Item docs\mkdocs.yml mkdocs-local.yml`. A cópia na raiz é necessária
porque `docs_dir: docs` é relativo ao arquivo de configuração. Não sobrescreva
um arquivo existente. Abra o endereço informado pelo MkDocs; após terminar,
apague apenas a cópia `mkdocs-local.yml` que você criou. Para gerar o site
estático, use `mkdocs build -f mkdocs-local.yml`. O site de documentação não
é necessário para executar o jogo no Kubernetes.

## 10. Atualização e remoção

As imagens e parâmetros estão em `k8s/guessgame/values.yaml`. Após alterar
valores compatíveis, reaplique `helm upgrade --install` com os mesmos
argumentos da instalação. `helm uninstall guessgame -n guessgame` remove os
recursos do release, inclusive o PVC definido no chart: conforme a política
do volume, **os dados podem ser apagados**. Faça backup antes. Apagar o
cluster k3d também pode apagar os dados; não execute essas operações se
precisar preservá-los. Encerre o port-forward com Ctrl+C.

## 11. Construção e publicação: somente para o mantenedor

Esta seção não faz parte da instalação do avaliador. Após modificar o código,
crie novas tags, faça login interativo e publique no Docker Hub do aluno.
Nunca coloque senha ou token no repositório ou nos comandos registrados.

```bash
docker login
docker build -f backend/Dockerfile -t igbarretoib/guessgame-backend:NOVA_TAG .
docker build -f frontend/Dockerfile -t igbarretoib/guessgame-frontend:NOVA_TAG frontend
docker push igbarretoib/guessgame-backend:NOVA_TAG
docker push igbarretoib/guessgame-frontend:NOVA_TAG
```

Atualize as duas imagens em `values.yaml`, torne os repositórios públicos no
Docker Hub e valide a instalação a partir de um cluster limpo, sem imagens
locais. As imagens indicadas foram construídas para `linux/amd64`; verifique
a arquitetura do ambiente antes de distribuí-las para outras plataformas.

## 12. Resultados observados

Os resultados abaixo foram obtidos em 16/12/2026, no Windows com Docker Desktop,
k3d v5.8.3, k3s v1.31.5+k3s1 e Helm v4.0.5. O cluster de teste chamava-se
`guessgame-lab`, com um servidor e um agente. Foi usado um kubeconfig isolado;
para contornar o endereço inacessível `host.docker.internal`, o servidor
nesse arquivo foi ajustado para `127.0.0.1`. Os trechos abaixo foram
selecionados das saídas reais dessa execução local; a OVA não foi utilizada.

### Publicação e disponibilidade das imagens

Os builds utilizaram os Dockerfiles existentes. Os pushes retornaram:

```text
k8s-1.0.1: digest: sha256:8a85ae2bb3620e613772f48765944e2b9c26d704b65fee308ee95d6f28a5db29
k8s-1.0.0: digest: sha256:209b678b1b0fd4ed90dde3a3216a05ad70bf9f2594b70752ac15175641773bca
```

O primeiro digest é do backend e o segundo, do frontend. A consulta anônima
à API pública do Docker Hub retornou as duas tags. Não foi necessário importar
imagens para o k3d: os Pods baixaram-nas do registry.

### Instalação e estado inicial

```text
> helm lint .\k8s\guessgame
1 chart(s) linted, 0 chart(s) failed
```

Após `helm upgrade --install ... --wait`:

```text
STATUS: deployed

NAME                                 READY   UP-TO-DATE   AVAILABLE
deployment.apps/guessgame-backend    1/1     1            1
deployment.apps/guessgame-database   1/1     1            1
deployment.apps/guessgame-frontend   1/1     1            1

NAME                                       STATUS   CAPACITY
persistentvolumeclaim/guessgame-database   Bound    1Gi
```

Na primeira inicialização, o backend reiniciou duas vezes enquanto o banco
era baixado e preparado. Após aguardar, os três Deployments ficaram prontos.
O Metrics Server estava `1/1`; o `local-path` era a StorageClass padrão. A
CPU do HPA apareceu inicialmente como `<unknown>`, antes da primeira coleta.

### Acesso, API e persistência

Foi utilizado `kubectl -n guessgame port-forward service/frontend 18080:80`,
com a porta 18080 livre no computador de teste. Foram observados:

```text
frontend HTTP 200
GET /health: ok
POST /create: game_id=qrUGQQTq
POST /guess: Correct
```

Após `rollout restart` do banco e do backend e espera pelo fim dos dois
rollouts, a mesma partida ainda respondeu:

```text
Partida após reiniciar banco e backend: Correct
```

O teste verifica a recuperação da partida no PVC existente, não a restauração
de backup ou a sobrevivência à remoção do cluster.

### Escala horizontal

O gerador de carga descrito na seção 8 produziu as seguintes leituras
observadas pelo monitor de teste:

```text
replicas=1 cpu=2%
replicas=1 cpu=2%
replicas=1 cpu=132%
replicas=3 cpu=501%
```

O `kubectl get hpa` exibiu `cpu: 501%/50%`, mínimo 1, máximo 3 e 3 réplicas.
O Pod `gerador-carga` foi removido após o teste. A redução posterior depende
da janela de estabilização do Kubernetes e não foi medida nessa evidência.

Os testes Python também foram executados:

```text
> python -m pytest tests/test_app.py -q
3 passed
```

O backend deixa de imprimir toda a configuração Flask ao iniciar, evitando
que a senha do banco apareça nos logs padrão.
