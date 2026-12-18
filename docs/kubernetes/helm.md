# Helm Charts: conceitos, construção e uso no Guess Game

Este guia explica o Helm a partir dos fundamentos e mostra como o chart do
Guess Game transforma parâmetros em recursos Kubernetes. Os comandos são
apresentados para Linux e, quando necessário, para Windows PowerShell.
Trechos identificados como **evidência observada** foram coletados no
laboratório; os demais resultados são explicações ou exemplos, não provas de
execução.

!!! note "Ambiente das evidências"
    As evidências são do cluster local `guessgame-lab`, no Windows, com
    k3d, k3s e Helm v4.0.5, em 16/12/2026. A OVA do curso não foi utilizada.
    Nomes, tempos, IPs e resultados de métricas podem mudar.
    A instalação de avaliação documentada no README usa o cluster padrão
    `guessgame-lab`, com contexto usual `k3d-guessgame-lab`.

## 1. O que é Helm?

**Helm** é uma ferramenta para empacotar, configurar e gerenciar instalações
de recursos Kubernetes. Ele funciona como um gerenciador de pacotes para
aplicações Kubernetes, mas não é um runtime de containers e não substitui o
Kubernetes, o Docker ou o k3d.

Um **chart** é um pacote de arquivos que descreve uma aplicação. Normalmente
ele contém metadados, valores configuráveis e templates. O Helm combina os
templates com os valores, produz manifestos Kubernetes e os envia à API do
cluster ao instalar ou atualizar uma **release**, isto é, uma instalação
identificada por nome e namespace.

```text
Chart + valores + informações da release
                    |
                    v
             Helm renderiza
                    |
                    v
        Manifestos Kubernetes em YAML
                    |
                    v
            API do Kubernetes
                    |
                    v
    Controladores reconciliam o estado desejado
```

Após a instalação, o Helm não precisa ficar executando para manter Pods no
ar. Essa responsabilidade é dos controladores Kubernetes. O Helm também não
constrói automaticamente as imagens de container: no Guess Game, os nós
baixam imagens prontas do Docker Hub.

### 1.1. Termos importantes

| Termo | Significado | Exemplo |
|---|---|---|
| Chart | Pacote com metadados, valores e templates | `k8s/guessgame` |
| Template | Arquivo com YAML e expressões processadas pelo Helm | `templates/backend.yaml` |
| Values | Parâmetros fornecidos aos templates | `backend.maxReplicas: 3` |
| Renderização | Geração do YAML a partir de templates e valores | `helm template` |
| Release | Instalação versionada de um chart | `guessgame`, no namespace `guessgame` |
| Revisão | Registro de uma operação sobre uma release | revisão `1` da instalação observada |
| Repositório de charts | Local que distribui charts | não é necessário para instalar este chart local |
| Registry de imagens | Local que distribui imagens de containers | Docker Hub `igbarretoib` |

O nome da release e o nome do chart podem ser diferentes, embora ambos sejam
`guessgame` nesta instalação. **Atenção:** este chart usa nomes fixos nos
objetos, como `backend` e `guessgame-backend`; duas releases do mesmo chart
no **mesmo namespace** entrarão em conflito, mesmo com nomes de release
diferentes.

### 1.2. Por que usar Helm?

- Agrupa objetos relacionados em uma instalação.
- Evita copiar diversos YAMLs para cada ambiente ao usar valores configuráveis.
- Permite inspecionar os manifestos renderizados antes de instalá-los.
- Oferece comandos para instalar, consultar, atualizar e registrar revisões.
- Facilita a distribuição do chart, inclusive como pacote versionado.

Helm não garante que uma aplicação esteja funcional só porque o chart passou
no lint ou porque o comando de instalação terminou. É necessário verificar
Pods, rede, métricas e uma operação real do jogo. Também não substitui backup,
controle de acesso ou um mecanismo seguro de gerenciamento de credenciais.

## 2. Helm, kubectl e k3d: responsabilidades

| Ferramenta | Responsabilidade neste projeto |
|---|---|
| Docker | Executa os containers que formam os nós k3d. |
| k3d | Cria e administra o cluster k3s dentro do Docker. |
| Kubernetes/k3s | Executa e reconcilia os objetos, gerenciando Pods e Services. |
| kubectl | Consulta e administra objetos por meio da API Kubernetes. |
| Helm | Renderiza o chart e instala ou atualiza a release pela API. |

O Helm e o kubectl normalmente consultam o contexto do kubeconfig. Antes de
qualquer instalação ou alteração, verifique o cluster de destino:

```bash
kubectl config current-context
kubectl get nodes
helm version --short
```

Uma versão do Helm compatível com o cluster é necessária. O projeto aceita
Helm 3 ou superior; as saídas desta página foram observadas com Helm 4.
O Helm 3 e o 4 não exigem o antigo componente servidor Tiller do Helm 2.
O mesmo kubeconfig pode dar acesso a diferentes clusters: confira o contexto
inclusive quando usar `--namespace`.

### 2.1. Instalação da ferramenta

Consulte as instruções oficiais e atualizadas para
[instalar o Helm](https://helm.sh/docs/intro/install/). Escolha o método
adequado para Linux na OVA ou para Windows e valide a origem do instalador.
No Windows, se o Helm ainda não estiver instalado, é possível usar WinGet:

```powershell
winget install --id Helm.Helm --exact
```

No Linux/WSL, o [guia do usuário](../guia_do_usuario.md#11-configurar-as-ferramentas)
apresenta o download do binário oficial, verificação do checksum e
configuração temporária do PATH. Ele também reúne os pré-requisitos para
Windows. Em ambos os sistemas, não reinstale o Helm se já houver uma versão
compatível. Depois, abra um novo terminal se necessário e execute:

```bash
helm version --short
```

Após criar o cluster, confira também `kubectl config current-context`.

No laboratório, a versão observada foi:

```text
v4.0.5+g1b6053d
```

Estes comandos verificam a ferramenta e o contexto configurado; `helm version`
sozinho não comprova conectividade com o cluster.

## 3. Estrutura de um chart

Uma estrutura comum é:

```text
meu-chart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   └── service.yaml
├── charts/              # opcional: dependências
└── values.schema.json   # opcional: esquema dos valores
```

`Chart.yaml` identifica o chart. `values.yaml` contém valores padrão.
`templates/` guarda os arquivos renderizados. Os demais itens mostrados
são opcionais e **não existem no chart atual do Guess Game**. Também podem
existir arquivos auxiliares e testes Helm, conforme a necessidade.

Para criar um esqueleto separado, pode-se usar o comando abaixo em uma pasta
de trabalho escolhida; ele gera arquivos de exemplo que precisam ser
revisados e adaptados:

```bash
helm create meu-chart
```

Esse comando é uma demonstração de construção e não foi usado para gerar a
evidência da release do Guess Game. Não o execute sobre a pasta do projeto.
O chart entregue foi construído com os arquivos descritos a seguir.

### 3.1. Estrutura efetiva do Guess Game

```text
k8s/
└── guessgame/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── backend.yaml
        ├── database.yaml
        └── frontend.yaml
```

Cada arquivo em `templates/` pode conter mais de um objeto YAML, separado
por `---`. O chart cria:

| Arquivo | Objetos gerados |
|---|---|
| `backend.yaml` | Service `backend`, Deployment `guessgame-backend` e HPA `guessgame-backend` |
| `database.yaml` | Secret e PVC `guessgame-database`, Service `database` e Deployment `guessgame-database` |
| `frontend.yaml` | ConfigMap `guessgame-frontend-nginx`, Service `frontend` e Deployment `guessgame-frontend` |

Os nomes repetidos em tipos diferentes são válidos: por exemplo, um Secret
e um PVC podem se chamar `guessgame-database`. O chart não cria Ingress;
o acesso externo documentado utiliza port-forward.

## 4. Como construir um chart: passo a passo

### 4.1. Planejar os recursos

Identifique imagens, portas, comunicação, persistência, configuração e
escala. No Guess Game:

1. O frontend NGINX serve o React e encaminha chamadas da API ao backend.
2. O backend Flask acessa o PostgreSQL pelo Service `database`.
3. O banco utiliza um PVC para conservar dados ao recriar o Pod.
4. O HPA ajusta as réplicas do backend usando métricas de CPU.
5. Services internos fornecem nomes estáveis para a comunicação entre Pods.

Os Deployments solicitam Pods; os Services selecionam os Pods por labels.
Esse relacionamento, bem como os nomes referenciados, precisa continuar
consistente quando um template for modificado.

### 4.2. Definir os metadados: `Chart.yaml`

Conteúdo efetivo de `k8s/guessgame/Chart.yaml`:

```yaml
apiVersion: v2
name: guessgame
description: Guess Game com PostgreSQL, frontend, backend e HPA no k3d
type: application
version: 1.0.0
appVersion: "1.0.0"
```

- `apiVersion: v2` identifica o formato de chart usado pelo Helm moderno;
  **não** é a versão da API de um Deployment Kubernetes.
- `name` é o nome do chart; `description` documenta seu objetivo.
- `type: application` indica que o chart pode ser instalado como aplicação.
- `version` versiona o **chart**.
- `appVersion` informa a versão da aplicação; é metadado, não altera
  automaticamente as tags das imagens em `values.yaml`.

### 4.3. Definir parâmetros: `values.yaml`

Conteúdo efetivo, incluindo a credencial **meramente demonstrativa**:

```yaml
images:
  backend: igbarretoib/guessgame-backend:k8s-1.0.1
  frontend: igbarretoib/guessgame-frontend:k8s-1.0.0
  database: postgres:16-alpine

database:
  name: guessgame
  user: guessuser
  # Credencial demonstrativa: substitua em ambientes reais.
  password: guesspassword
  storage: 1Gi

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

frontend:
  replicas: 1
```

As imagens frontend e backend são públicas na conta do aluno; o PostgreSQL
usa imagem oficial. O avaliador não precisa reconstruí-las. O HPA depende do
Metrics Server e da CPU solicitada pelo container; `100m` significa 0,1 CPU
solicitada e `500m` significa limite de 0,5 CPU. O alvo de 50% é uma meta de
utilização relativa à CPU solicitada, não uma garantia de valor constante.

!!! warning "Segredos e dados reais"
    O `values.yaml` e o Secret servem apenas ao laboratório. Secret Kubernetes
    não é criptografia por si só, e o histórico de releases do Helm pode
    conter valores e manifestos sensíveis. Não publique senhas reais no Git,
    não exponha `helm get values`, `helm get manifest`, `helm template` ou
    saídas de depuração sem revisar seu conteúdo. Substituir credenciais no
    chart não atualiza automaticamente um usuário já inicializado no
    PostgreSQL persistente; planeje rotação e backup separadamente.

### 4.4. Escrever templates

Helm usa templates baseados em Go. Um trecho real do backend é:

```yaml
containers:
  - name: backend
    image: {{ .Values.images.backend | quote }}
```

`.Values.images.backend` busca o valor em `values.yaml`. O operador `|`
encadeia esse valor à função `quote`, gerando uma string YAML entre aspas:

```yaml
containers:
  - name: backend
    image: "igbarretoib/guessgame-backend:k8s-1.0.1"
```

O segundo bloco é uma demonstração do resultado renderizado, não um trecho
separado que precise ser adicionado ao chart. Edita-se o template ou os
valores; não é necessário manter manualmente uma cópia do YAML renderizado.

Outro trecho real usa `toYaml` e `nindent`:

```yaml
resources:
  {{- toYaml .Values.backend.resources | nindent 12 }}
```

`toYaml` transforma o mapa de recursos em YAML e `nindent 12` adiciona uma
quebra de linha e 12 espaços de indentação. `{{-` remove espaço em branco
antes da expressão. Indentação correta é essencial para gerar YAML válido.
Os objetos `.Values`, `.Release` e `.Chart` fornecem, respectivamente,
valores, informações da release e metadados do chart; os templates atuais
do Guess Game utilizam `.Values` para seus parâmetros.

## 5. Como os templates do Guess Game funcionam

### 5.1. Backend: Service, Deployment e HPA

Em `templates/backend.yaml`, o Service `backend` seleciona Pods com
`app: guessgame-backend` e oferece a porta 5000. O Deployment define a
imagem, as variáveis de banco, sondas HTTP e os recursos do container.
Usuário e senha são lidos de chaves do Secret, não escritos como valores
literais na definição do Deployment.

O trecho real do HPA é:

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

Com os valores padrão, o controlador pode solicitar de uma a três réplicas
do Deployment. O Metrics Server precisa fornecer métricas e o cluster precisa
ter capacidade para iniciar os Pods. O endpoint `/health` usado pelas sondas
não prova sozinho a conectividade com o PostgreSQL.

### 5.2. Banco: Secret, PVC, Service e Deployment

`templates/database.yaml` define:

- Um Secret `Opaque` com usuário e senha a partir de `values.yaml`.
- Um PVC `guessgame-database` com `ReadWriteOnce` e solicitação de 1 Gi.
- O Service `database`, porta 5432, usado pelo backend via DNS interno.
- Um Deployment de PostgreSQL, com estratégia `Recreate`, sondas
  `pg_isready` e montagem do PVC em `/var/lib/postgresql/data`.

O campo `PGDATA` aponta para o subdiretório
`/var/lib/postgresql/data/pgdata`. No laboratório k3d, o provisionamento
usou a StorageClass padrão `local-path`. O PVC reduz a dependência do ciclo
de vida do Pod, mas não é backup e não garante sobrevivência à exclusão do
PVC, do cluster ou a falhas do host.

### 5.3. Frontend: ConfigMap, Service e Deployment

`templates/frontend.yaml` fornece:

- ConfigMap com a configuração NGINX: `/create`, `/guess/` e `/health`
  são encaminhados ao backend; os demais caminhos atendem o frontend React.
- Service `frontend` do tipo `ClusterIP`, porta 80, acessível dentro do cluster.
- Deployment com imagem do frontend e quantidade de réplicas configurável.

O arquivo do ConfigMap é montado com `subPath`; modificações no ConfigMap
não atualizam automaticamente esse arquivo no container já em execução.
Pode ser necessário reiniciar o Deployment após alterar a configuração.
O Service não abre por si só uma porta no host: neste projeto usa-se
`kubectl port-forward`.

## 6. Validar e renderizar antes da instalação

Execute os comandos na raiz do repositório, após verificar o contexto.
No Windows PowerShell, pode-se substituir `./k8s/guessgame` por
`.\k8s\guessgame`. A renderização abaixo **pode mostrar o Secret**:
use somente dados de laboratório e não compartilhe a saída integral se
houver valores sensíveis.

```bash
helm lint ./k8s/guessgame
helm show chart ./k8s/guessgame
helm template guessgame ./k8s/guessgame --namespace guessgame
```

- `helm lint` verifica problemas comuns do chart, mas não comprova o jogo.
- `helm show chart` lê os metadados do pacote local.
- `helm template` renderiza localmente sem instalar recursos no cluster.
  Ele não comprova que a API aceitará todos os objetos nem que os Pods subirão.

**Evidência observada:** o lint executado no laboratório retornou:

```text
==> Linting .\k8s\guessgame
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

O aviso sobre ícone é informativo. Também foi feita a renderização, com
filtro para mostrar apenas tipos, nomes, imagens e limites de réplicas,
sem imprimir valores do Secret:

```powershell
helm template guessgame .\k8s\guessgame --namespace guessgame |
  Select-String -Pattern '^kind:|^  name:|^  minReplicas:|^  maxReplicas:|^      averageUtilization:|^          image:'
```

**Trecho observado**; campos e linhas sem correspondência no filtro foram
omitidos. O filtro não deve ser considerado uma ferramenta geral de
sanitização de segredos:

```text
kind: Secret
  name: guessgame-database
kind: ConfigMap
  name: guessgame-frontend-nginx
kind: PersistentVolumeClaim
  name: guessgame-database
kind: Service
  name: backend
kind: Service
  name: database
kind: Service
  name: frontend
kind: Deployment
  name: guessgame-backend
          image: "igbarretoib/guessgame-backend:k8s-1.0.1"
kind: Deployment
  name: guessgame-database
          image: "postgres:16-alpine"
kind: Deployment
  name: guessgame-frontend
          image: "igbarretoib/guessgame-frontend:k8s-1.0.0"
kind: HorizontalPodAutoscaler
  name: guessgame-backend
  minReplicas: 1
  maxReplicas: 3
```

## 7. Instalar e acessar a aplicação

No cluster de avaliação, siga o procedimento completo do README. A partir
da raiz do repositório, depois de criar o cluster e verificar o contexto:

```bash
helm upgrade --install guessgame ./k8s/guessgame \
  --namespace guessgame --create-namespace --wait --timeout 10m
kubectl -n guessgame get deployments,pods,services,pvc,hpa
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl -n guessgame port-forward service/frontend 8080:80
```

No PowerShell, execute a primeira instrução em uma linha, pois `\` não é
continuação de linha nesse shell:

```powershell
helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
```

- `upgrade --install` instala quando não há release e atualiza quando já há.
- `guessgame` é o nome da release; `./k8s/guessgame` é o chart local.
- `--namespace` seleciona o namespace; `--create-namespace` o cria se faltar.
- `--wait --timeout 10m` aguarda as condições de prontidão verificadas pelo
  Helm até o limite informado. Isso não substitui testes completos do jogo.

Deixe o port-forward em execução e abra `http://localhost:8080`. Em outro
terminal, `curl http://localhost:8080/health` consulta a API via frontend.
Se o k3d estiver em uma OVA separada, `localhost` é o da OVA: abra o
navegador nela ou configure um túnel SSH. O processo de port-forward termina
ao encerrar o comando; ele não é instalado pelo Helm.

### 7.1. Evidência observada de instalação

Na instalação efetiva no cluster local `guessgame-lab`, foi observado:

```text
Release "guessgame" does not exist. Installing it now.
STATUS: deployed

NAME      NAMESPACE   REVISION   STATUS     CHART
guessgame guessgame   1          deployed   guessgame-1.0.0
```

Este é um trecho das saídas originais; algumas colunas foram omitidas.
Mais tarde, as seguintes consultas somente de leitura foram executadas:

```powershell
kubectl config current-context
helm -n guessgame list
helm -n guessgame status guessgame
kubectl -n guessgame get deployments,service,pvc,hpa
```

**Trechos observados**, após a carga usada anteriormente no teste de HPA:

```text
k3d-guessgame-lab

NAME       NAMESPACE  REVISION  STATUS    CHART            APP VERSION
guessgame  guessgame  1         deployed  guessgame-1.0.0  1.0.0

NAME: guessgame
NAMESPACE: guessgame
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete

deployment.apps/guessgame-backend    1/1   1   1
deployment.apps/guessgame-database   1/1   1   1
deployment.apps/guessgame-frontend   1/1   1   1
service/backend    ClusterIP   ...   5000/TCP
service/database   ClusterIP   ...   5432/TCP
service/frontend   ClusterIP   ...   80/TCP
persistentvolumeclaim/guessgame-database   Bound   ...   1Gi
horizontalpodautoscaler.autoscaling/guessgame-backend   cpu: 1%/50%   1   3   1
```

Os endereços e outras colunas foram omitidos. Após ter escalado de 1 para 3
sob carga, o backend havia retornado a **1 réplica** nessa consulta posterior.
As evidências do teste de carga, do jogo e da persistência estão em
[Construção e testes do cluster](construcao-testes.md).
`helm status` informou `TEST SUITE: None`: o chart não contém teste Helm
próprio; os testes de funcionamento foram feitos separadamente.

## 8. Personalizar valores

Os valores padrão vêm de `values.yaml`. É possível fornecer um arquivo de
sobrescrita ou argumentos `--set`. A precedência usual é: padrões do chart,
arquivos `-f` na ordem fornecida e, por fim, `--set`; em entradas repetidas,
a última sobrescrita aplicável prevalece.

Exemplo **somente de renderização local**, sem alterar a release:

```bash
helm template guessgame ./k8s/guessgame \
  --namespace guessgame --set backend.maxReplicas=5
```

O HPA renderizado terá `maxReplicas: 5`; os outros valores não informados
continuam vindos dos padrões. Esse comando imprime também o Secret: não
compartilhe sua saída se contiver credenciais. Alterar o máximo não cria
automaticamente cinco réplicas: o HPA continua dependendo de métricas e
capacidade disponível.

Para usar um arquivo, crie fora do repositório um arquivo local, por exemplo
`valores-lab.yaml`, **sem segredos reais**:

```yaml
backend:
  maxReplicas: 5
frontend:
  replicas: 2
```

Inspecione primeiro com:

```bash
helm lint ./k8s/guessgame -f valores-lab.yaml
helm template guessgame ./k8s/guessgame --namespace guessgame -f valores-lab.yaml
```

Para aplicar valores à release de um laboratório autorizado, após revisar
o impacto e conferir o contexto, utilize `helm upgrade --install` com
`-f valores-lab.yaml` e os mesmos namespace e opções da instalação. Isso
altera recursos reais: é uma instrução para futura execução, não uma
alteração feita como evidência nesta página. Repita os arquivos de valores
necessários em futuras atualizações; não presuma que uma sobrescrita
anterior será preservada em toda forma de `helm upgrade`.

## 9. Consultar e administrar releases

Os comandos abaixo são exemplos de consulta:

```bash
helm list -n guessgame
helm status guessgame -n guessgame
helm history guessgame -n guessgame
helm get values guessgame -n guessgame
helm get manifest guessgame -n guessgame
```

`list` encontra releases, `status` mostra seu estado e `history` lista
revisões. `get values` consulta valores fornecidos à release; `get manifest`
mostra o manifesto armazenado. **Os dois últimos podem expor segredos.**
Uma revisão `deployed` não substitui testes funcionais nem atesta que a
aplicação continuará saudável.

`helm upgrade` cria uma nova revisão e pode alterar recursos em execução.
`helm rollback` tenta retornar a uma revisão anterior, mas não desfaz
automaticamente alterações de conteúdo do banco, migrações ou dados externos.
Antes de qualquer alteração, faça backup, confirme o contexto e considere a
compatibilidade das imagens e do banco.

!!! danger "Não execute remoção na release com dados importantes"
    `helm uninstall guessgame -n guessgame` remove os recursos gerenciados
    pela release. Neste chart, isso inclui o **PVC**; dependendo da política
    de retenção do volume, os dados do PostgreSQL podem ser apagados.
    Backup e confirmação explícita são indispensáveis. O comando é mostrado
    apenas para explicar o ciclo de vida e **não foi executado** neste teste.

## 10. Solução de problemas

| Sintoma | Investigação |
|---|---|
| `helm` não encontrado | Verifique instalação e PATH com `helm version --short`. |
| Contexto errado ou API inacessível | Verifique `kubectl config current-context` e `kubectl get nodes`; confira o kubeconfig. |
| Erro de renderização | Execute `helm lint`; confira valores, expressões e indentação. |
| Objeto já existe ou pertence a outra release | Confira namespace, nome da release e nomes fixos; não adote nem apague recursos sem avaliar. |
| Pod `Pending` | Consulte `kubectl -n guessgame describe pod NOME` e eventos; verifique recursos e PVC. |
| `ImagePullBackOff` | Verifique rede, tag e disponibilidade pública da imagem no Docker Hub. |
| HPA com métricas desconhecidas | Consulte `kubectl -n guessgame describe hpa guessgame-backend` e o Metrics Server. |
| Frontend indisponível | Veja Pods, Service e port-forward; confira a porta local e o contexto. |
| Alteração no ConfigMap não aparece | O arquivo usa `subPath`; examine a necessidade de reiniciar o Deployment. |

Para fundamentos de objetos, consulte [Manifestos Kubernetes](manifestos.md);
para comandos de operação, veja o [guia do kubectl](kubectl.md). A
documentação oficial do Helm está em [helm.sh/docs](https://helm.sh/docs/).
