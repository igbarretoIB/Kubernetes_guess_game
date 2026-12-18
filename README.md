# Guess Game — Kubernetes e Docker Compose

## Kubernetes: construção, uso e testes sequenciais

Este roteiro da Unidade II usa **k3d** na própria máquina ou, opcionalmente,
na OVA do curso. Linux/WSL não é obrigatório: também há comandos para Windows
PowerShell. O roteiro cria um cluster de laboratório e não requer Ingress
nem reconstrução das imagens. A seção Docker Compose abaixo é da Unidade I.

### Arquitetura Kubernetes do Guess Game

```mermaid
flowchart TB
    USER["Usuário no navegador"]
    OP["Operador: Helm e kubectl"]
    PF["kubectl port-forward<br/>localhost:8080"]
    DOCS["Documentação MkDocs<br/>Docker Compose: localhost:8081"]

    subgraph CLUSTER["Cluster k3d / k3s: server e agent"]
        API["API e controladores Kubernetes"]
        DNS["CoreDNS"]
        METRICS["Metrics Server"]
        STORAGE["Provisionador local-path"]

        subgraph NS["Namespace guessgame"]
            FS["Service frontend<br/>ClusterIP :80"]
            FD["Deployment frontend"]
            FP["Pod frontend<br/>React + NGINX"]
            CM["ConfigMap NGINX"]
            BS["Service backend<br/>ClusterIP :5000"]
            BD["Deployment backend"]
            BP["Pods backend<br/>Flask: 1 a 3 réplicas"]
            HPA["HPA backend<br/>CPU alvo 50%"]
            DS["Service database<br/>ClusterIP :5432"]
            DD["Deployment database"]
            DP["Pod PostgreSQL"]
            SECRET["Secret do banco"]
            PVC["PVC: 1 Gi"]
        end
        PV["Volume persistente local"]
    end

    USER --> PF --> FS
    USER --> DOCS
    OP -->|"instala e consulta"| API
    API -.-> FD
    API -.-> BD
    API -.-> DD
    FD -->|"gerencia"| FP
    FS -->|"seleciona"| FP
    CM -.->|"configura"| FP
    FP -->|"/create, /guess/, /health"| BS
    BS -->|"seleciona"| BP
    BD -->|"gerencia"| BP
    METRICS -->|"métricas de CPU"| HPA
    HPA -->|"ajusta réplicas"| BD
    BP -->|"SQL"| DS
    DS -->|"seleciona"| DP
    DD -->|"gerencia"| DP
    SECRET -.->|"credenciais"| BP
    SECRET -.->|"credenciais"| DP
    DP -->|"monta"| PVC
    PVC -->|"vincula"| PV
    STORAGE -.->|"provisiona"| PV
    FP -.->|"resolve Services"| DNS
    BP -.->|"resolve Services"| DNS
```

O fluxo do jogo passa pelo port-forward e pelos Services internos. O HPA usa
as métricas para ajustar o Deployment, e o PostgreSQL persiste dados no PVC.
O agendamento dos Pods entre server e agent varia; o server também pode
receber workloads. O chart não cria Ingress nem o container de documentação,
que é iniciado separadamente pelo Docker Compose.

### Requisitos da Unidade II

| Requisito | Solução neste projeto |
|---|---|
| Kubernetes com k3d | Cluster k3d/k3s, local ou na máquina do curso |
| Acesso ao frontend | Port-forward para o Service `frontend`, sem Ingress |
| Autoscaling do backend | HPA de CPU, entre 1 e 3 réplicas |
| Imagens sem reconstrução | Frontend e backend versionados no Docker Hub `igbarretoib` |
| Objetos em `/k8s` | Chart Helm e templates em `k8s/guessgame/` |
| Documentação e bônus Helm | README, guia do usuário, guias dos componentes e chart |

O frontend e o backend utilizam imagens versionadas publicadas no Docker Hub
`igbarretoib`. O banco utiliza a imagem oficial `postgres:16-alpine`. Cada
componente é executado em seu próprio container, sem necessidade de reconstruir
as imagens durante a instalação.

> **Segurança:** execute apenas em ambiente autorizado. Confira o contexto
> antes de cada operação. Os testes de carga e reinício podem interromper
> o jogo. O banco contém dados: não exclua PVC, volume ou cluster se quiser
> preservá-los. A senha do chart é demonstrativa, não para produção.

### 1. Preparar e obter o projeto

#### 1.1. Configurar as ferramentas

Execute esta preparação **uma vez por ambiente**, antes de criar o cluster.
Se já houver uma ferramenta instalada e compatível, use-a; não reinstale
nem substitua instalações existentes sem necessidade. Na OVA do curso,
verifique primeiro as ferramentas já disponíveis. O VS Code é opcional:
seu terminal deve ser PowerShell no Windows ou Bash no Linux/WSL.

| Ferramenta | Finalidade | Download ou instruções oficiais |
|---|---|---|
| Docker e Compose | Docker executa os nós k3d; Compose serve a documentação | [Windows](https://docs.docker.com/desktop/setup/install/windows-install/), [Ubuntu](https://docs.docker.com/engine/install/ubuntu/), [Compose no Linux](https://docs.docker.com/compose/install/linux/) |
| Git | Clonar o projeto | [Git](https://git-scm.com/downloads) |
| k3d | Criar o cluster k3s | [k3d](https://k3d.io/stable/#installation) |
| kubectl | Administrar recursos do cluster | [Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/), [Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) |
| Helm | Instalar o chart | [Helm](https://helm.sh/docs/intro/install/) |
| curl e Python 3 | Downloads e testes de API no Linux | Pacotes da distribuição; [Python para Windows](https://www.python.org/downloads/windows/) se necessário |

Também são necessários acesso à internet e ao Docker Hub, espaço em disco e
porta `8080` livre. As imagens do jogo são baixadas prontas: não é preciso
instalar Node.js, PostgreSQL, Flask ou MkDocs no host para executar o roteiro.
Docker Compose é necessário para executar a documentação, não para o chart.

**Windows — PowerShell**

1. Instale e inicie o Docker Desktop pelo link acima, com o mecanismo WSL 2
   e containers Linux. Siga os pré-requisitos do instalador e aguarde o
   Docker iniciar. Caso use WSL, habilite a integração da distribuição em
   *Settings → Resources → WSL Integration* no Docker Desktop.
2. Se faltarem Git ou Helm, instale-os pelo instalador oficial ou pelo
   WinGet abaixo; confirme as alterações solicitadas e reabra o terminal:

```powershell
winget install --id Git.Git --exact
winget install --id Helm.Helm --exact
```

3. Para k3d e kubectl **ausentes ou incompatíveis**, baixe e verifique os
   binários oficiais necessários abaixo, um bloco inteiro por vez. Cole cada
   bloco completo: o bloco interrompe a execução se uma etapa falhar; não
   continue com comandos posteriores após uma falha. Os exemplos usam
   Windows `amd64`, k3d `v5.8.3` e kubectl `v1.31.5`, adequados ao k3s
   `v1.31.5` observado no laboratório.
   Para outra arquitetura ou cluster, escolha versões compatíveis. Se a
   pasta já existir, pare e escolha outra; não sobrescreva arquivos.

```powershell
& {
$ErrorActionPreference = 'Stop'
$k3dDir = Join-Path $HOME 'k3d-v5.8.3'
New-Item -ItemType Directory -Path $k3dDir -ErrorAction Stop
Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/k3d-io/k3d/releases/download/v5.8.3/k3d-windows-amd64.exe' -OutFile "$k3dDir\k3d.exe"
Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/k3d-io/k3d/releases/download/v5.8.3/checksums.txt' -OutFile "$k3dDir\checksums.txt"
$linha = Select-String -Path "$k3dDir\checksums.txt" -Pattern 'k3d-windows-amd64\.exe$'
if (@($linha).Count -ne 1) { throw 'Checksum do k3d ausente ou ambíguo.' }
if (($linha.Line -split '\s+')[0] -ne (Get-FileHash "$k3dDir\k3d.exe" -Algorithm SHA256).Hash) { throw 'Checksum do k3d não confere.' }
Write-Output 'Checksum SHA-256 confirmado.'
& "$k3dDir\k3d.exe" version
if ($LASTEXITCODE -ne 0) { throw 'Falha ao executar k3d.' }
}
```

```powershell
& {
$ErrorActionPreference = 'Stop'
$kubectlDir = Join-Path $HOME 'kubectl-v1.31.5'
New-Item -ItemType Directory -Path $kubectlDir -ErrorAction Stop
for ($tentativa = 1; $tentativa -le 3; $tentativa++) {
    try {
        Invoke-WebRequest -UseBasicParsing -Uri 'https://dl.k8s.io/release/v1.31.5/bin/windows/amd64/kubectl.exe' -OutFile "$kubectlDir\kubectl.exe"
        break
    } catch {
        if ($tentativa -eq 3) { throw }
        Write-Warning "Tentativa $tentativa falhou: $($_.Exception.Message). Tentando novamente."
        Start-Sleep -Seconds 2
    }
}
Invoke-WebRequest -UseBasicParsing -Uri 'https://dl.k8s.io/release/v1.31.5/bin/windows/amd64/kubectl.exe.sha256' -OutFile "$kubectlDir\kubectl.exe.sha256"
if ((Get-Content "$kubectlDir\kubectl.exe.sha256" -Raw).Trim() -ne (Get-FileHash "$kubectlDir\kubectl.exe" -Algorithm SHA256).Hash) { throw 'Checksum do kubectl não confere.' }
Write-Output 'Checksum SHA-256 confirmado.'
& "$kubectlDir\kubectl.exe" version --client
if ($LASTEXITCODE -ne 0) { throw 'Falha ao executar kubectl.' }
}
```

   Em caso de erro de download, como `SEC_E_DECRYPT_FAILURE`, ou checksum
   divergente, o arquivo pode estar incompleto: **não o execute nem o adicione
   ao PATH**. O download do kubectl tenta até três vezes; se ainda falhar,
   investigue a conexão e tente novamente em uma pasta nova;
   valide o checksum antes de usar. O comando `throw` não impede a execução
   de linhas posteriores digitadas separadamente no terminal.
   Detalhes e alternativas estão nos guias
   [k3d para Windows](docs/kubernetes/k3d.md#41-windows-binario-oficial-no-powershell)
   e [kubectl para Windows](docs/kubernetes/kubectl.md#32-windows-download-e-verificacao-em-powershell).
4. Se seguiu esses guias nos diretórios padrão, habilite os executáveis
   **em cada terminal PowerShell** usado no roteiro:

```powershell
$env:Path = "$(Join-Path $HOME 'k3d-v5.8.3');$(Join-Path $HOME 'kubectl-v1.31.5');$env:Path"
```

Use os caminhos reais se escolheu outras pastas. Se as ferramentas já estão
no `PATH`, não precisa executar esse comando. Ele não modifica o PATH
permanentemente nem instala os binários; fechar o terminal desfaz a mudança.

**Linux / Ubuntu / WSL — Bash**

1. No Ubuntu nativo ou na OVA, instale e inicie Docker Engine e o plugin
   Compose seguindo os links oficiais da tabela. No WSL com Docker Desktop,
   configure a integração da distribuição no Windows em vez de instalar
   outro daemon por padrão. O usuário precisa ter permissão de acesso ao
   Docker; consulte as [etapas oficiais após a instalação](https://docs.docker.com/engine/install/linux-postinstall/)
   e os riscos do grupo `docker`. Não execute comandos de remoção de pacotes
   ou mudanças de permissões sem verificar o ambiente.
2. No Ubuntu, instale as ferramentas auxiliares ausentes:

```bash
sudo apt update
sudo apt install -y git curl ca-certificates python3 tar coreutils
```

3. Se k3d e kubectl não estiverem disponíveis, os comandos abaixo baixam
   Linux `amd64`, k3d `v5.8.3` e kubectl `v1.31.5`. Adapte a arquitetura e
   as versões ao cluster. Cada bloco cria uma pasta nova; execute-os no
   mesmo Bash e **pare se qualquer comando ou checksum falhar**:

```bash
K3D_DIR="$(mktemp -d)"
curl -fL -o "$K3D_DIR/k3d" https://github.com/k3d-io/k3d/releases/download/v5.8.3/k3d-linux-amd64 &&
curl -fL -o "$K3D_DIR/checksums.txt" https://github.com/k3d-io/k3d/releases/download/v5.8.3/checksums.txt &&
grep '  _dist/k3d-linux-amd64$' "$K3D_DIR/checksums.txt" | sed "s|  _dist/k3d-linux-amd64$|  $K3D_DIR/k3d|" | sha256sum --check &&
chmod +x "$K3D_DIR/k3d" &&
"$K3D_DIR/k3d" version
```

```bash
KUBECTL_DIR="$(mktemp -d)"
curl -fL -o "$KUBECTL_DIR/kubectl" https://dl.k8s.io/release/v1.31.5/bin/linux/amd64/kubectl &&
curl -fL -o "$KUBECTL_DIR/kubectl.sha256" https://dl.k8s.io/release/v1.31.5/bin/linux/amd64/kubectl.sha256 &&
echo "$(cat "$KUBECTL_DIR/kubectl.sha256")  $KUBECTL_DIR/kubectl" | sha256sum --check &&
chmod +x "$KUBECTL_DIR/kubectl" &&
"$KUBECTL_DIR/kubectl" version --client
```

   Após ambos os blocos terminarem sem erro, habilite as ferramentas para
   o terminal atual:

```bash
export PATH="$K3D_DIR:$KUBECTL_DIR:$PATH"
printf 'k3d: %s\nkubectl: %s\n' "$K3D_DIR" "$KUBECTL_DIR"
```

   Anote os diretórios impressos: em um novo terminal será necessário
   adicioná-los novamente ao PATH, ou instalar as ferramentas permanentemente.
   Os diretórios temporários podem ser apagados pelo sistema; se isso
   ocorrer, repita a instalação. Veja [k3d para Linux](docs/kubernetes/k3d.md#42-linux-binario-oficial)
   e [kubectl para Linux](docs/kubernetes/kubectl.md#33-linux-download-e-verificacao).
4. Se Helm estiver ausente, o exemplo abaixo baixa o binário oficial
   `v3.17.3` para Linux `amd64`. Execute o bloco e pare se houver erro:

```bash
HELM_DIR="$(mktemp -d)"
curl -fL -o "$HELM_DIR/helm-v3.17.3-linux-amd64.tar.gz" https://get.helm.sh/helm-v3.17.3-linux-amd64.tar.gz &&
curl -fL -o "$HELM_DIR/helm-v3.17.3-linux-amd64.tar.gz.sha256sum" https://get.helm.sh/helm-v3.17.3-linux-amd64.tar.gz.sha256sum &&
(cd "$HELM_DIR" && sha256sum --check helm-v3.17.3-linux-amd64.tar.gz.sha256sum && tar -xzf helm-v3.17.3-linux-amd64.tar.gz && ./linux-amd64/helm version)
```

   Se o bloco terminou sem erro, adicione o binário ao terminal atual:

```bash
export PATH="$HELM_DIR/linux-amd64:$PATH"
printf 'Helm: %s\n' "$HELM_DIR/linux-amd64"
```

   Como nos outros binários temporários, anote o caminho para outros
   terminais. Para outras arquiteturas ou instalação persistente, consulte
   a [instalação oficial do Helm](https://helm.sh/docs/intro/install/).
   O projeto aceita Helm 3 ou superior.

No WSL, instale ou disponibilize k3d, kubectl, Helm, Git e Python **na
distribuição Linux**; executáveis do PowerShell não substituem os Linux.
O acesso ao Docker no Windows não garante que o WSL consiga acessá-lo.

**HPA e Metrics Server:** não há um programa HPA para instalar no computador.
O controlador integra o Kubernetes e o chart instala o HPA do backend. O
Metrics Server é um componente separado do cluster, normalmente incluído no
k3s; verifique-o após criar o cluster, na etapa 2. Se estiver ausente ou sem
métricas, corrija o ambiente antes de testar autoscaling. Veja o
[guia de HPA](docs/kubernetes/hpa.md).

#### 1.2. Conferir as ferramentas e obter o projeto

No **Linux, WSL ou PowerShell**, confirme que o servidor Docker responde:

```text
docker version
git --version
k3d version
kubectl version --client
helm version
docker compose version
```

`docker version` deve mostrar **Client e Server**. `docker compose version`
é necessário para o container de documentação. No Linux, confira também
`curl --version` e `python3 --version`. Não prossiga se uma ferramenta
necessária ou o servidor Docker falhar. Após criar o cluster, `kubectl version`
permite conferir o servidor: o cliente deve estar até uma versão minor acima
ou abaixo da API Kubernetes. Corrija incompatibilidades antes de instalar.

**Se `k3d version` informar que o comando não foi encontrado**, o executável
pode estar fora do PATH ou ainda não ter sido instalado. No PowerShell,
verifique o diretório padrão dos comandos da etapa 1.1:

```powershell
Get-Command k3d -All -ErrorAction SilentlyContinue
Test-Path (Join-Path $HOME 'k3d-v5.8.3\k3d.exe')
```

Se `Test-Path` retornar `True` e esse for o binário oficial já verificado,
adicione sua pasta ao PATH **deste terminal** e confira a versão:

```powershell
$k3dDir = Join-Path $HOME 'k3d-v5.8.3'
$env:Path = "$k3dDir;$env:Path"
k3d version
```

Se retornar `False`, execute o bloco de download e checksum do k3d na etapa
1.1. Se a pasta existir sem o binário, investigue ou escolha outra pasta:
não sobrescreva arquivos. Em Linux/WSL, use `command -v k3d` e siga o
respectivo bloco da etapa 1.1 quando necessário. Se o binário estiver em
outra pasta, use o caminho real e verifique sua origem antes de executá-lo.

**Compatibilidade do kubectl:** `k3d v5.8.3` informa o k3s padrão
`v1.31.5` em `k3d version`; para um cluster criado com essa versão padrão,
o cliente `kubectl v1.31.5` é compatível. Por exemplo, `kubectl v1.36.1`
fica fora da faixa suportada de uma versão minor; selecione um cliente
compatível **para este terminal** antes de prosseguir.
Instale o binário apropriado pelo bloco do kubectl na etapa 1.1 e, no
PowerShell, priorize a pasta escolhida:

```powershell
$kubectlDir = Join-Path $HOME 'kubectl-v1.31.5'
$env:Path = "$kubectlDir;$env:Path"
Get-Command kubectl -All
kubectl version --client
```

Isso não remove outras instalações e vale somente para o terminal atual.
Confira que a versão exibida é compatível; no Linux use o bloco e PATH do
Linux da etapa 1.1. Um cluster existente ou criado com outra imagem k3s
pode ter versão diferente da padrão: após conectar, confira `kubectl version`
e compare o cliente com o servidor efetivo.

Em qualquer dos dois ambientes, clone o repositório do projeto:

```text
git clone https://github.com/igbarretoIB/Kubernetes_guess_game.git
cd Kubernetes_guess_game
```

Se já estiver usando uma cópia local, entre na sua raiz em vez de clonar.
Todos os comandos a seguir partem dessa raiz. Antes de continuar, confira
que o diretório `k8s/guessgame` existe na cópia utilizada.

### 2. Criar e verificar o cluster

Estes comandos são iguais no Linux e no PowerShell:

```text
k3d cluster list
```

Use `guessgame-lab` como o único nome de cluster deste projeto. Se ele não
aparecer na listagem, crie-o:

```text
k3d cluster create guessgame-lab --servers 1 --agents 1 --api-port 127.0.0.1:6443 --wait
```

O endpoint da API fica vinculado ao loopback do computador e usa a porta
`6443`. Nesta execução no Windows, a porta dinâmica selecionada anteriormente
(`64588`) estava em uma faixa TCP reservada pelo sistema e não foi publicada
pelo Docker. Se `6443` já estiver ocupada, escolha uma porta local livre fora
das faixas excluídas do Windows e use-a de forma consistente.

Se já existir e estiver parado, inicie-o. Pule este comando se o cluster
estiver ativo:

```text
k3d cluster start guessgame-lab
```

Em seguida, selecione o contexto do laboratório e valide:

```text
kubectl config use-context k3d-guessgame-lab
kubectl config current-context
kubectl get nodes -o wide
kubectl get --raw=/readyz
```

Confirme `k3d-guessgame-lab`, dois nós `Ready` e resposta `ok` da API antes
de continuar. Os nós são `k3d-guessgame-lab-server-0` e
`k3d-guessgame-lab-agent-0`.
O servidor fornece o plano de controle e pode também receber Pods; o agente
executa workloads. Ambos são containers no mesmo host, não alta disponibilidade.

Antes de instalar a aplicação, verifique o Metrics Server no cluster:

```text
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
```

O Deployment deve estar disponível, a APIService indicar `Available=True`
e o `top` mostrar métricas. A primeira coleta pode demorar alguns minutos.
Se continuar indisponível, consulte os diagnósticos e as opções de instalação
no [guia de HPA](docs/kubernetes/hpa.md#2-componentes-e-instalacao); não
instale uma segunda cópia sem verificar a configuração do cluster.

### 3. Instalar e conferir os componentes

**Linux/WSL:**

```bash
helm lint ./k8s/guessgame
helm upgrade --install guessgame ./k8s/guessgame --namespace guessgame --create-namespace --wait --timeout 10m
```

**PowerShell:**

```powershell
helm lint .\k8s\guessgame
helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
```

O Helm renderiza o chart e instala os objetos; ele não constrói imagens.
O backend usa `igbarretoib/guessgame-backend:k8s-1.0.1`, o frontend
`igbarretoib/guessgame-frontend:k8s-1.0.0` e o banco `postgres:16-alpine`.
O arquivo `k8s/guessgame/values.yaml` define imagens, recursos e HPA; os
templates em `k8s/guessgame/templates/` descrevem os objetos. O chart usa
nomes fixos: não instale outra release dele no mesmo namespace.

#### Windows: reaproveitar imagens locais se o pull falhar

Se o Docker Hub não responder e as três imagens já estiverem no cache do
Docker Engine usado pelo k3d, transfira-as sem rebuild. Este procedimento foi
validado com k3d 5.8.3, Docker Linux/amd64 e PowerShell. O modo padrão de
importação apresentou `content digest ... not found` neste ambiente; salvar
as imagens em arquivos e importar com `--mode direct` funcionou:

```powershell
$k3d = Join-Path $HOME 'k3d-v5.8.3-verificado\k3d.exe'
$postgresArchive = Join-Path $env:TEMP 'guessgame-postgres-16-alpine-amd64.tar'
$gameArchive = Join-Path $env:TEMP 'guessgame-k8s-images-amd64.tar'

docker image save --platform linux/amd64 -o $postgresArchive postgres:16-alpine
& $k3d image import --cluster guessgame-lab --mode direct $postgresArchive

docker image save --platform linux/amd64 -o $gameArchive `
  igbarretoib/guessgame-backend:k8s-1.0.1 `
  igbarretoib/guessgame-frontend:k8s-1.0.0
& $k3d image import --cluster guessgame-lab --mode direct $gameArchive

helm upgrade --install guessgame .\k8s\guessgame `
  --namespace guessgame --create-namespace --wait --timeout 10m

Remove-Item $postgresArchive, $gameArchive
```

Use isso apenas como recuperação do laboratório quando a cópia local já
existe; a avaliação normal deve baixar as imagens públicas do Docker Hub.
Se uma imagem não estiver no cache, corrija o acesso ao registry; não
reconstrua nem altere as tags publicadas para contornar o erro.

O chart cria três Deployments e Services, um ConfigMap do NGINX, um Secret
didático, um PVC para PostgreSQL e o HPA do backend. O k3s normalmente
inclui CoreDNS, Metrics Server e provisionador `local-path`. Confira:

```text
helm -n guessgame list
kubectl -n kube-system rollout status deployment/coredns --timeout=5m
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl -n kube-system rollout status deployment/local-path-provisioner --timeout=5m
kubectl -n guessgame get deployments,replicasets,pods,services,pvc,hpa -o wide
kubectl -n guessgame get configmap guessgame-frontend-nginx
kubectl -n guessgame get secret guessgame-database
kubectl -n guessgame get endpointslice
kubectl -n guessgame top pods
```

Critérios: release `deployed`; três Deployments disponíveis; Pods `Running`
e prontos; PVC `Bound`; Services com endpoints; HPA com métricas de CPU.
As métricas podem demorar alguns minutos. Não imprima conteúdo do Secret.
No teste local, `helm lint` retornou `0 chart(s) failed`, os três Deployments
ficaram `1/1` e o PVC `Bound` com `1Gi`.

#### 3.1. Testar execução em cada nó

Confira `kubectl get nodes` antes do teste. Os exemplos usam os hostnames
do cluster padrão `guessgame-lab` criado na etapa 2. Os blocos criam dois
Pods de teste, esperam que estejam prontos, mostram logs e nós, e removem
apenas os Pods que criaram.

**Linux/WSL:**

```bash
(
set -euo pipefail
server=k3d-guessgame-lab-server-0
agent=k3d-guessgame-lab-agent-0
for name in teste-no-server teste-no-agent; do
  existing=$(kubectl -n guessgame get pod "$name" --ignore-not-found -o name)
  if [ -n "$existing" ]; then echo "Pod $name já existe." >&2; exit 1; fi
done
created=''
cleanup() {
  for name in $created; do
    kubectl -n guessgame delete pod "$name" --wait=true --timeout=90s
  done
}
trap cleanup EXIT
for role in server agent; do
  if [ "$role" = server ]; then node=$server; else node=$agent; fi
  name=teste-no-$role
  cat <<EOF | kubectl -n guessgame create -f -
apiVersion: v1
kind: Pod
metadata:
  name: $name
  labels:
    app: teste-nos-k3d
spec:
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: $node
  containers:
    - name: probe
      image: busybox:1.36
      command: ["sh", "-c", "echo teste-no-ok; sleep 180"]
EOF
  created="$created $name"
done
for name in $created; do
  kubectl -n guessgame wait --for=condition=Ready "pod/$name" --timeout=120s
  kubectl -n guessgame logs "$name"
done
kubectl -n guessgame get pods -l app=teste-nos-k3d -o wide
)
```

**PowerShell:**

```powershell
$names = @('teste-no-server', 'teste-no-agent')
$nodes = @('k3d-guessgame-lab-server-0', 'k3d-guessgame-lab-agent-0')
foreach ($name in $names) {
    $existing = kubectl -n guessgame get pod $name --ignore-not-found -o name
    if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar o Pod' }
    if ($existing) { throw "Pod $name já existe." }
}
$created = @()
try {
    for ($i = 0; $i -lt 2; $i++) {
        $name = $names[$i]
        $node = $nodes[$i]
        $manifest = @"
apiVersion: v1
kind: Pod
metadata:
  name: $name
  labels:
    app: teste-nos-k3d
spec:
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: $node
  containers:
    - name: probe
      image: busybox:1.36
      command: ["sh", "-c", "echo teste-no-ok; sleep 180"]
"@
        $manifest | kubectl -n guessgame create -f -
        if ($LASTEXITCODE -ne 0) { throw "Falha ao criar $name" }
        $created += $name
    }
    foreach ($name in $created) {
        kubectl -n guessgame wait --for=condition=Ready "pod/$name" --timeout=120s
        if ($LASTEXITCODE -ne 0) { throw "Pod $name não ficou pronto" }
        kubectl -n guessgame logs $name
        if ($LASTEXITCODE -ne 0) { throw "Falha ao consultar logs de $name" }
    }
    kubectl -n guessgame get pods -l app=teste-nos-k3d -o wide
    if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar Pods' }
}
finally {
    foreach ($name in $created) {
        kubectl -n guessgame delete pod $name --wait=true --timeout=90s
    }
}
```

O resultado esperado é `teste-no-ok` em cada Pod, `1/1 Running` e a coluna
`NODE` com o nó escolhido. Após a limpeza, confira
`kubectl -n guessgame get pods -l app=teste-nos-k3d`. Em interrupção abrupta,
verifique se algum Pod criado pelo teste permaneceu.

### 4. Testar rede e banco

Comandos comuns aos dois sistemas:

```text
kubectl -n guessgame exec deployment/guessgame-database -- pg_isready -U guessuser -d guessgame
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=backend
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=database
```

O banco deve responder `accepting connections` e os EndpointSlices devem ter
endereços. Em **Linux/WSL**, teste também DNS e comunicação de dentro do
backend (o comando utiliza Python dentro da imagem, não no host):

```bash
kubectl -n guessgame exec deployment/guessgame-backend -- python -c 'import socket,urllib.request; print("DNS backend:",socket.gethostbyname("backend")); print("DNS database:",socket.gethostbyname("database")); print("HTTP frontend:",urllib.request.urlopen("http://frontend/health",timeout=5).read().decode()); socket.create_connection(("database",5432),timeout=5).close(); print("TCP database: ok")'
```

**PowerShell:** a codificação evita problemas de aspas ao passar o comando
Python para `kubectl` no Windows.

```powershell
$code = 'import socket,urllib.request; print("DNS backend:",socket.gethostbyname("backend")); print("DNS database:",socket.gethostbyname("database")); print("HTTP frontend:",urllib.request.urlopen("http://frontend/health",timeout=5).read().decode()); socket.create_connection(("database",5432),timeout=5).close(); print("TCP database: ok")'
$encoded = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($code))
kubectl -n guessgame exec deployment/guessgame-backend -- python -c "exec(__import__('base64').b64decode('$encoded'))"
```

No WSL e no PowerShell, foram observados DNS para ambos os Services,
`{"status":"ok"}` no HTTP e `TCP database: ok`. O teste de rede não
substitui uma partida completa.

### 5. Acessar o frontend e jogar

Confira se a porta local `8080` está livre. O frontend do Docker Compose
também usa essa porta por padrão; não execute os dois acessos na mesma porta.
Se preferir, use `8082:80` no comando abaixo e substitua `8080` por `8082`
nos endereços e comandos dos testes seguintes.

Em um terminal, no Linux/WSL ou PowerShell, mantenha aberto:

```text
kubectl -n guessgame port-forward --address 127.0.0.1 service/frontend 8080:80
```

Abra `http://localhost:8080` no navegador da máquina onde o port-forward
executa. Se a OVA estiver em outra máquina, abra o navegador nela ou use um
túnel SSH. Na interface, crie uma partida, anote o identificador e envie um
palpite. Verifique se a resposta corresponde à senha criada.

Em **outro terminal**, confira a API pela porta do frontend. Mantenha esse
terminal aberto para guardar o identificador usado no teste de persistência.

**Linux/WSL:**

```bash
curl -fsS http://127.0.0.1:8080/health
RESPONSE=$(curl -fsS -X POST http://127.0.0.1:8080/create -H 'Content-Type: application/json' -d '{"password":"1234"}')
GAME_ID=$(printf '%s' "$RESPONSE" | python3 -c 'import json,sys; print(json.load(sys.stdin)["game_id"])')
printf 'Partida: %s\n' "$GAME_ID"
curl -fsS -X POST "http://127.0.0.1:8080/guess/$GAME_ID" -H 'Content-Type: application/json' -d '{"guess":"1234"}'
```

**PowerShell:**

```powershell
Invoke-RestMethod http://127.0.0.1:8080/health
$response = Invoke-RestMethod http://127.0.0.1:8080/create -Method Post -ContentType 'application/json' -Body '{"password":"1234"}'
$GAME_ID = $response.game_id
Write-Host "Partida: $GAME_ID"
Invoke-RestMethod "http://127.0.0.1:8080/guess/$GAME_ID" -Method Post -ContentType 'application/json' -Body '{"guess":"1234"}'
```

O health deve retornar `status: ok`, o identificador não deve estar vazio e o
palpite deve retornar `result: Correct`. A senha é apenas dado de teste.
No Windows, uma execução anterior retornou HTTP 200, uma partida criada e
`Correct`; o teste de API também foi repetido no WSL.

### 6. Testar a reconciliação do controlador

Este teste cria um Deployment **temporário**, não apaga Pods do jogo e é
igual no Linux e PowerShell. Antes de começar, confira que o nome está livre:

```text
kubectl -n guessgame get deployment teste-reconciliacao --ignore-not-found
kubectl -n guessgame get pods -l app=teste-reconciliacao
```

Se algum recurso aparecer, **pare** e escolha outro nome consistente em
todos os comandos; nunca apague recursos alheios. Se não existir, execute:

```text
kubectl -n guessgame create deployment teste-reconciliacao --image=busybox:1.36 --replicas=1 -- sh -c "sleep 300"
kubectl -n guessgame rollout status deployment/teste-reconciliacao --timeout=120s
kubectl -n guessgame get pods -l app=teste-reconciliacao -o wide
kubectl -n guessgame delete pod -l app=teste-reconciliacao --wait=true --timeout=90s
kubectl -n guessgame rollout status deployment/teste-reconciliacao --timeout=120s
kubectl -n guessgame get pods -l app=teste-reconciliacao -o wide
kubectl -n guessgame get replicaset -l app=teste-reconciliacao
kubectl -n guessgame delete deployment teste-reconciliacao --wait=true --timeout=90s
```

Anote os nomes antes e depois: o novo Pod deve ser diferente e ficar pronto.
Se uma etapa falhar, investigue os eventos e remova apenas o Deployment de
teste que você criou. O ReplicaSet deve substituir o Pod; não é necessário
reiniciar a aplicação. O teste não comprova todos os controladores internos.

### 7. Testar autoscaling do backend

Este teste consome CPU. Confirme que é um laboratório autorizado. Primeiro:

```text
kubectl -n guessgame get hpa guessgame-backend
kubectl -n guessgame top pods
kubectl -n guessgame get pod teste-hpa --ignore-not-found
```

Aguarde o HPA indicar uma réplica e métricas disponíveis. Se `teste-hpa` já
existir, pare; não o apague se não for seu. Crie um gerador temporário:

```text
kubectl -n guessgame run teste-hpa --image=busybox:1.36 --restart=Never -- sh -c "for i in 1 2 3 4 5 6 7 8; do while true; do wget -q -O /dev/null http://backend:5000/health; done & done; sleep 240"
kubectl -n guessgame wait --for=condition=Ready pod/teste-hpa --timeout=120s
kubectl -n guessgame get hpa guessgame-backend -w
```

Observe a CPU e o número de réplicas por até quatro minutos; interrompa a
observação com `Ctrl+C` assim que o backend escalar ou o prazo terminar. O
processo de carga termina automaticamente após 240 segundos.
**Mesmo em caso de falha**, encerre a carga removendo somente o Pod criado:

```text
kubectl -n guessgame delete pod teste-hpa --wait=true --timeout=90s
kubectl -n guessgame get pods -l app=guessgame-backend -o wide
kubectl -n guessgame describe hpa guessgame-backend
```

O esperado é aumentar de 1 até no máximo 3 réplicas e manter Pods prontos.
Se não escalar, não declare sucesso: investigue métricas e eventos. A volta
para uma réplica pode levar vários minutos por causa da janela de estabilização
do HPA. Na execução registrada, o backend passou de 2 para 3 sob carga e
retornou a 1 depois que a carga foi removida e a janela terminou.

### 8. Testar persistência após reinícios

**Este teste interrompe temporariamente o banco e o backend.** Execute
somente em laboratório autorizado, mantendo o port-forward e o terminal da
etapa 5. Não remova o PVC. Os comandos são iguais em Linux e PowerShell:

```text
kubectl -n guessgame rollout restart deployment/guessgame-database
kubectl -n guessgame rollout status deployment/guessgame-database --timeout=180s
kubectl -n guessgame rollout restart deployment/guessgame-backend
kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=180s
kubectl -n guessgame get replicasets,pods -l app=guessgame-backend -o wide
kubectl -n guessgame get endpoints backend -o wide
kubectl -n guessgame get pvc guessgame-database
```

Antes de enviar tráfego, confirme que os Pods novos estão `Ready`, o
ReplicaSet antigo está com `DESIRED 0` e o Service `backend` lista os
endpoints prontos. Aguarde 10 segundos para a propagação após a substituição.
Em PowerShell use `Start-Sleep -Seconds 10`; em Linux/WSL use `sleep 10`.
Repita então o comando de palpite da etapa 5 no mesmo terminal, usando `$GAME_ID`.
Ele deve retornar `Correct` e o PVC deve continuar `Bound`. Não copie IDs de
uma execução anterior. Isso demonstra persistência após esses reinícios no
mesmo cluster; não é backup nem prova sobrevivência à exclusão do PVC.

### 9. Encerrar o acesso e consultar as evidências

Encerre o port-forward com `Ctrl+C`. O cluster e seus dados permanecem
ativos. Não execute `helm uninstall` ou exclusão de cluster sem backup: o
PVC e os dados podem ser removidos.

Para saídas reais, verificação de Pods nos dois nós e testes mais detalhados,
consulte [Construção e testes do cluster](docs/kubernetes/construcao-testes.md).
Conceitos e estrutura estão nos guias de
[Kubernetes](docs/kubernetes/kubernetes.md),
[manifestos](docs/kubernetes/manifestos.md), [Helm](docs/kubernetes/helm.md)
e [HPA](docs/kubernetes/hpa.md).
Para validar a instalação de ponta a ponta, reproduza o roteiro em um clone
limpo com acesso ao Docker Hub. Na validação local de 18/12/2026, todos os
passos funcionais deste roteiro passaram; os três pulls públicos também
foram forçados com `imagePullPolicy: Always`. O cluster e o PVC existentes
foram mantidos, portanto uma recriação destrutiva do cluster não foi feita.

---

# Unidade I — infraestrutura com Docker Compose

Esta seção preserva a alternativa Docker Compose da Unidade I para o jogo
original [fams/guess_game](https://github.com/fams/guess_game). Para a entrega
Kubernetes da Unidade II, siga o roteiro anterior.

## 1. Arquitetura

| Servico | Funcao | Imagem / build |
|---|---|---|
| `database` | PostgreSQL e persistencia das partidas | `POSTGRES_IMAGE` (padrao `postgres:16-alpine`) |
| `backend` | API Flask; pode ter varias replicas | `guessgame-backend:BACKEND_TAG` |
| `frontend` | Arquivos React e NGINX como proxy reverso | `guessgame-frontend:FRONTEND_TAG` |
| `docs` | Site MkDocs servido por NGINX | `guessgame-docs:DOCS_TAG` |

Os servicos `database`, `backend` e `frontend` compartilham a rede bridge `guessgame-network`. O servico `docs` usa a rede default criada pelo Compose, pois nao precisa acessar a API nem o banco.

O navegador acessa a aplicacao em **http://localhost:8080** e a documentacao em **http://localhost:8081**. O NGINX do frontend encaminha `/create`, `/guess/` e `/health` para o servico `backend` pela rede Docker. O NGINX usa DNS interno do Docker e `least_conn` para distribuir requisicoes entre os enderecos associados ao servico.

## 2. Requisitos

- Docker Desktop com Docker Compose v2 (ou Docker Engine e plugin Compose).
- Git para clonar o repositorio.
- Portas 8080 e 8081 livres no host.

Nao e necessario instalar Python, Node.js, Flask, React ou PostgreSQL localmente para executar a versao conteinerizada.

## 3. Instalacao e primeira execucao

Se ainda não tiver uma cópia local, clone o repositório e entre na pasta:

```text
git clone https://github.com/igbarretoIB/Kubernetes_guess_game.git
cd Kubernetes_guess_game
```

Crie o arquivo de ambiente somente se ele ainda não existir. No Linux/WSL:

```bash
test -e .env || cp .env.example .env
```

No Windows PowerShell:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Em ambos os ambientes:

```text
docker compose config
docker compose up --build -d --scale backend=3
```

O comando `--scale backend=3` cria tres containers para o mesmo servico backend. Nao execute com `container_name` no servico backend: nomes fixos impedem a criacao de varias replicas.

Acompanhe a inicializacao:

```bash
docker compose ps
docker compose logs -f backend frontend database
```

Aguarde os servicos ficarem saudaveis. Acesse:

- Aplicacao: http://localhost:8080
- Documentacao: http://localhost:8081

## 4. Balanceamento de carga

O servico `backend` nao define `container_name`, permitindo que o Compose crie replicas. Todas as replicas recebem o mesmo conjunto de variaveis de ambiente e conectam-se ao mesmo PostgreSQL. Isso e necessario porque uma requisicao de criacao pode ser atendida por uma replica e a tentativa seguinte por outra.

O NGINX configura o upstream `flask_backend` com `server backend:5000 resolve`, uma zona compartilhada e o resolvedor DNS `127.0.0.11`. A diretiva `resolve` requer NGINX 1.27.3 ou superior; a imagem usada pelo frontend e `nginx:1.28-alpine`. `least_conn` seleciona o destino com menos conexoes ativas entre os servidores conhecidos pelo upstream.

Para alterar a quantidade de replicas sem recriar a infraestrutura inteira:

```bash
docker compose up -d --scale backend=5
docker compose ps backend
```

Para voltar a duas replicas:

```bash
docker compose up -d --scale backend=2
```

A escala e horizontal no mesmo host Docker; nao equivale a alta disponibilidade entre maquinas diferentes.

## 5. Persistencia

O volume nomeado `postgres_data` e montado em `/var/lib/postgresql/data`, diretorio de dados do PostgreSQL. Recriar os containers nao remove o volume.

```bash
docker volume ls
docker volume inspect <NOME_DO_VOLUME>
```

**Atencao:** `docker compose down -v` remove os volumes do projeto e apaga os dados persistidos. Para desligar preservando o banco, use `docker compose down` sem `-v`.

## 6. Reinicializacao e healthchecks

Os servicos usam `restart: unless-stopped`. Se o processo principal do container terminar, o Docker tenta reinicia-lo, exceto quando o operador o interrompeu explicitamente. O Compose tambem verifica a disponibilidade do PostgreSQL, da API e dos servidores NGINX. As dependencias `service_healthy` controlam a ordem inicial de subida.

Um healthcheck apenas altera o estado para `healthy` ou `unhealthy`; a politica `restart` nao reinicia um processo que continua ativo, mas cujo healthcheck falha. Para recuperar esse caso automaticamente seria necessario um supervisor/auto-healer externo ou uma estrategia de orquestracao com suporte a substituicao por healthcheck. Nesta entrega, a recuperacao de processos encerrados e automatica; containers persistentemente `unhealthy` devem ser investigados nos logs e reiniciados pelo operador.

```bash
docker compose ps
docker compose logs --tail=100 backend
docker compose restart backend
```

## 7. Atualizacao de componentes e versoes

As imagens construidas localmente recebem tags configuradas no `.env`. Altere somente a tag do componente que sera reconstruido e execute o build daquele servico. Exemplo para atualizar o backend para `1.1.0`:

```dotenv
BACKEND_TAG=1.1.0
```

```bash
docker compose build backend
docker compose up -d --no-deps --scale backend=3 backend
```

Frontend:

```dotenv
FRONTEND_TAG=1.1.0
```

```bash
docker compose build frontend
docker compose up -d --no-deps frontend
```

Documentacao:

```dotenv
DOCS_TAG=1.1.0
```

```bash
docker compose build docs
docker compose up -d --no-deps docs
```

PostgreSQL usa imagem oficial controlada por `POSTGRES_IMAGE`, por exemplo `postgres:16-alpine`. Para atualizar a versao, altere essa variavel no `.env`, consulte as notas oficiais de migracao do PostgreSQL e faca backup antes da mudanca. Atualizacoes de versao principal do PostgreSQL podem exigir migracao de dados; nao basta trocar a tag e presumir compatibilidade.

Para distribuicao em outra maquina ou em um registry, publique as imagens com tags versionadas e substitua `build` por `image` (ou mantenha ambos durante o desenvolvimento). Configure `BACKEND_IMAGE`, `FRONTEND_IMAGE` e `DOCS_IMAGE` com o endereco completo do registry e execute `docker compose pull` seguido de `docker compose up -d`. Nao use `latest` como unica identificacao de release.

## 8. Validacao funcional

Verifique a configuracao antes de subir:

```bash
docker compose config
```

Verifique os containers e suas replicas:

```bash
docker compose ps
docker compose ps backend
```

Verifique a API pelo NGINX (a resposta esperada e `status: ok`):

```bash
curl http://localhost:8080/health
```

Verifique a documentacao:

```bash
curl -I http://localhost:8081
```

Para validar a persistencia e o balanceamento de forma funcional, crie uma partida pela interface e envie palpites. As requisicoes podem chegar a replicas diferentes; como todas usam o mesmo PostgreSQL, o identificador criado deve continuar valido. A configuracao de balanceamento tambem pode ser inspecionada com `docker compose exec frontend nginx -T`.

Depois de reiniciar ou recriar replicas do backend, aguarde-as ficarem
`healthy` e confirme `GET /health`. O NGINX consulta novamente o DNS do
Docker periodicamente (`valid=10s`); uma requisicao imediatamente após a
troca pode retornar `502` enquanto o endereço upstream antigo é atualizado.
Se isso acontecer, verifique a saúde das replicas e repita a chamada após a
atualização, antes de concluir que houve perda de dados.

O teste de reinicializacao deve ser feito em ambiente de desenvolvimento, encerrando o processo principal de apenas uma replica. No ambiente utilizado para validar este projeto, a replica foi identificada pelo PID do host e o processo foi encerrado por um container auxiliar com o namespace de processos do host:

```powershell
$backendId = (docker compose ps -q backend | Select-Object -First 1).Trim()
$hostPid = docker inspect $backendId --format '{{.State.Pid}}'
$backendImage = docker inspect $backendId --format '{{.Config.Image}}'

# Confirme que o PID corresponde ao processo do backend antes de encerrá-lo.
docker run --rm --pid=host --entrypoint sh $backendImage -c "cat /proc/$hostPid/comm"

# Simula a falha do processo principal da replica selecionada.
docker run --rm --pid=host --entrypoint sh $backendImage -c "kill -9 $hostPid"
Start-Sleep -Seconds 10

# O container deve voltar a running e o RestartCount deve aumentar.
docker inspect $backendId --format 'Status={{.State.Status}} | Restart={{.HostConfig.RestartPolicy.Name}} | RestartCount={{.RestartCount}}'
```

No teste realizado, a replica voltou a executar, ficou saudável e apresentou `RestartCount=1`. A parada manual por `docker stop` nao e um teste confiavel dessa politica, pois o Docker trata a acao como uma interrupcao solicitada pelo operador. Um healthcheck em estado `unhealthy`, por si so, tambem nao dispara a politica `restart` enquanto o processo principal continuar ativo.

### Resultados observados nesta entrega

| Verificacao | Evidencia | Resultado |
|---|---|---|
| Inicializacao dos servicos | PostgreSQL, backend, frontend e documentacao em estado saudavel | Aprovado |
| Escala do backend | Tres replicas executadas com `docker compose up -d --scale backend=3` | Aprovado |
| API pelo NGINX | 30 requisicoes `GET /health` respondidas sem falhas | Aprovado |
| Balanceamento | Logs do NGINX registraram requisicoes encaminhadas aos tres enderecos IP das replicas | Aprovado |
| Reinicializacao automatica | Replica voltou a `running` e saudavel; contador observado em `RestartCount=1` | Aprovado |
| Persistencia PostgreSQL | Consulta `COUNT(*)` retornou 8 partidas antes e depois de reiniciar o banco | Aprovado |

Os resultados acima correspondem aos testes executados no ambiente de desenvolvimento desta entrega. O teste de persistencia reiniciou somente o servico `database`; o volume `postgres_data` nao foi removido.

### Kubernetes: execução validada em 18/12/2026

Após a troca do adaptador USB Wi-Fi, o pull de `postgres:16-alpine` pelo
Docker Hub voltou a funcionar. A validação forçou `imagePullPolicy: Always`
em Pods temporários para PostgreSQL, backend e frontend; os três foram
baixados e iniciaram sem rebuild. O `helm upgrade --install` concluiu com
release `deployed` (revisão 3), os dois nós ficaram `Ready` e o PVC
permaneceu `Bound`.

O roteiro Kubernetes deste README foi repetido: Pods de teste executaram em
server e agent; DNS, EndpointSlices, PostgreSQL, API e frontend passaram;
pela interface no navegador foi criada uma partida e o palpite retornou
`Correct`; o teste de reconciliação substituiu o Pod; o HPA escalou de 1
para 3 réplicas sob carga e voltou a 1 depois do cooldown; e a mesma partida
continuou válida após reiniciar banco e backend. Na persistência, o teste
esperou os Pods e endpoints estabilizarem antes de repetir o palpite.

O cluster existente e o PVC foram preservados; não foi necessário apagar
dados para validar os pulls diretos, pois os Pods temporários usaram
`imagePullPolicy: Always`.

## 9. Encerramento

```bash
docker compose down
```

Esse comando remove containers e redes do projeto, preservando o volume do banco.

## 10. Arquivos principais

- `docker-compose.yml`: servicos, redes, volume, healthchecks, tags e dependencias.
- `backend/Dockerfile`: imagem da API Flask.
- `frontend/Dockerfile`: build React em Node e servidor NGINX.
- `frontend/default.conf`: arquivos estaticos, proxy reverso e upstream balanceado.
- `docs/Dockerfile`: build do MkDocs e servidor da documentacao.
- `.env.example`: exemplo de configuracao de portas, credenciais e tags.
- `.dockerignore`: reduz o contexto de build da raiz e exclui arquivos locais, credenciais e ambientes virtuais; mantem `.git` no contexto porque o build da documentacao utiliza o historico para as datas de revisao.
- `frontend/.dockerignore`: reduz o contexto de build do frontend, excluindo dependencias e artefatos locais.

## 11. Decisoes e limitacoes

- O PostgreSQL e compartilhado pelas replicas Flask para que o estado das partidas nao dependa de uma instancia especifica.
- O volume nomeado separa os dados persistentes do ciclo de vida dos containers.
- O NGINX serve o React e encaminha a API, expondo uma unica URL para o navegador.
- O Compose escala o backend no mesmo host; nao fornece por si so distribuicao multi-host.
- `restart: unless-stopped` recupera encerramentos de processo, mas nao reinicia containers apenas por estarem `unhealthy`.
- A troca da tag de imagem do PostgreSQL exige cuidado especial com compatibilidade e backup.
- As senhas padrao do `.env.example` sao apenas para ambiente local/academico; substitua-as em ambientes compartilhados.

# Documentação MkDocs

O site de documentação reúne o guia do usuário e as regras do jogo, a
arquitetura, frontend e backend, testes, Docker e Docker Compose. Também
apresenta guias de Kubernetes, manifestos, kubectl, k3d, Helm e HPA, além dos
comandos e evidências da construção e dos testes do Guess Game.

Para construir e iniciar **somente a documentação**, execute na raiz de um
clone Git, com o Docker em execução:

```bash
docker compose up -d --no-deps --build docs
docker compose ps docs
```

O build gera o site estático com MkDocs e o publica em um container NGINX.
O comando não inicia os serviços do jogo nem altera o cluster Kubernetes.
O build precisa de acesso às imagens e dependências e usa o histórico `.git`
para as datas de revisão. O arquivo `.env` é opcional para esse serviço:
sem sobrescrita de `DOCS_PORT`, a porta é **8081** no computador e **80**
no container. Se `DOCS_PORT` estiver definido, use a porta configurada.

Abra **http://localhost:8081** ou, se a porta foi alterada,
`http://localhost:<DOCS_PORT>`. Para verificar a resposta no Linux:

```bash
curl -I http://localhost:8081
```

No PowerShell:

```powershell
(Invoke-WebRequest http://localhost:8081 -UseBasicParsing).StatusCode
```

O esperado é HTTP `200`. Depois de alterar os arquivos de documentação,
execute novamente o comando de build acima para atualizar o site estático.
Para interromper somente esse container, sem remover dados do jogo:

```bash
docker compose stop docs
```
