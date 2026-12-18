# Guia do Usuário — Guess Game

!!! note "Versão Kubernetes"
    Para instalar e acessar a versão da Unidade II no k3d, consulte o
    [guia completo de Kubernetes](kubernetes/kubernetes.md). As regras do
    jogo descritas nesta página também se aplicam a essa versão.

## 1. Apresentação

O **Guess Game** é uma aplicação web de adivinhação desenvolvida a partir do projeto-base disponibilizado pelo professor no GitHub.

O objetivo do jogo é permitir que um jogador crie uma partida definindo uma senha secreta e que outro jogador tente descobrir essa senha por meio de tentativas.

A cada tentativa, o sistema compara a sequência informada com a senha original e fornece informações sobre a quantidade de caracteres que estão nas posições corretas e a quantidade de caracteres que pertencem à senha, mas aparecem em posições diferentes.

A aplicação utiliza uma arquitetura composta por:

- **Frontend:** interface web desenvolvida com React e TypeScript.
- **Backend:** API desenvolvida com Python e Flask.
- **Banco de dados:** PostgreSQL para persistência das partidas no Compose e no Kubernetes.
- **NGINX:** servidor web responsável por disponibilizar o frontend e encaminhar as chamadas da API para o backend.
- **Docker Compose:** execução alternativa da Unidade I e do container de documentação.
- **Kubernetes/k3d e Helm:** orquestração e instalação da aplicação da Unidade II.
- **MkDocs:** ferramenta utilizada para gerar a documentação técnica do projeto.

Este guia apresenta os procedimentos necessários para preparar o ambiente, executar o sistema, acessar suas funcionalidades, criar uma partida e jogar.

---

## 2. Origem e desenvolvimento do projeto

### 2.1. Projeto-base do professor

O desenvolvimento começou a partir do repositório disponibilizado pelo professor:

**Repositório original:**

https://github.com/fams/guess_game

O projeto original apresenta uma implementação de um jogo de adivinhação utilizando Flask. Sua proposta é permitir a criação de partidas e a realização de tentativas para descobrir uma senha.

O README original descreve funcionalidades como:

- Criação de um novo jogo com uma senha definida pelo usuário.
- Geração de um identificador para a partida (`game_id`).
- Armazenamento da senha codificada em Base64.
- Comparação entre a senha e as tentativas realizadas.
- Retorno de dicas sobre os caracteres corretos e suas posições.

### 2.2. Evolução da aplicação

A partir do código-base, o projeto foi organizado e ampliado para oferecer uma aplicação web com frontend e backend independentes.

As principais tecnologias e responsabilidades da versão desenvolvida são:

| Tecnologia | Responsabilidade |
|---|---|
| Python | Linguagem utilizada no backend |
| Flask | Construção da API |
| React | Construção da interface web |
| TypeScript | Tipagem estática no frontend |
| PostgreSQL | Persistência de dados no Compose e no Kubernetes |
| NGINX | Disponibilização do frontend e proxy reverso da API |
| Docker | Empacotamento dos serviços em containers |
| Docker Compose | Execução da Unidade I e da documentação |
| Kubernetes / k3d | Orquestração da aplicação da Unidade II |
| Helm / HPA | Instalação dos recursos e autoscaling do backend |
| MkDocs | Geração do site de documentação |

A aplicação também possui estrutura de testes automatizados e documentação técnica.

### 2.3. Arquitetura de execução

Na configuração Docker Compose, os serviços principais da aplicação são:

1. **database:** disponibiliza o PostgreSQL.
2. **backend:** executa a API Flask e acessa o banco de dados.
3. **frontend:** executa o NGINX, disponibiliza os arquivos da aplicação React e encaminha as requisições da API ao backend.
4. **docs:** constrói a documentação com MkDocs e disponibiliza os arquivos gerados por meio de outro servidor NGINX.

O fluxo simplificado de comunicação da aplicação é:

```mermaid
flowchart TD
    A["Usuário"] --> B["Navegador"]
    B --> C["NGINX - Frontend"]
    C --> D["Aplicação React"]
    C --> E["API Flask - Backend"]
    E --> F["PostgreSQL"]
```

O navegador acessa o frontend por meio do NGINX. Quando a interface precisa criar uma partida ou realizar uma tentativa, a requisição é encaminhada pelo NGINX para a API Flask. O backend processa a operação e utiliza o banco de dados para persistir e recuperar as informações.

A documentação possui um fluxo de execução separado:

```mermaid
flowchart TD
    A["Arquivos Markdown"] --> B["MkDocs"]
    B --> C["Site HTML estático"]
    C --> D["NGINX - Documentação"]
    D --> E["Navegador"]
```

O serviço `docs` não participa da lógica do jogo. Sua função é gerar e disponibilizar a documentação técnica.

---

### 2.4. Construção do ambiente Kubernetes — Unidade II

Este roteiro da Unidade II usa **k3d** na própria máquina ou, opcionalmente,
na OVA do curso. Linux/WSL não é obrigatório: também há comandos para Windows
PowerShell. O roteiro cria um cluster de laboratório e não requer Ingress
nem reconstrução das imagens. A seção Docker Compose abaixo é da Unidade I.

| Requisito da Unidade II | Solução |
|---|---|
| Kubernetes com k3d | Cluster k3d/k3s local ou na máquina do curso |
| Acesso ao frontend | Port-forward para o Service `frontend`, sem Ingress |
| Autoscaling do backend | HPA de CPU, entre 1 e 3 réplicas |
| Imagens sem reconstrução | Frontend e backend publicados no Docker Hub `igbarretoib` |
| Objetos em `/k8s` e bônus Helm | Chart e templates em `k8s/guessgame/` |
| Documentação dos componentes | Este guia, README e páginas Kubernetes do MkDocs |

O frontend e o backend utilizam imagens versionadas publicadas no Docker Hub
`igbarretoib`. O banco utiliza a imagem oficial `postgres:16-alpine`. Cada
componente é executado em seu próprio container, sem necessidade de reconstruir
as imagens durante a instalação.

> **Segurança:** execute apenas em ambiente autorizado. Confira o contexto
> antes de cada operação. Os testes de carga e reinício podem interromper
> o jogo. O banco contém dados: não exclua PVC, volume ou cluster se quiser
> preservá-los. A senha do chart é demonstrativa, não para produção.

#### 1. Preparar e obter o projeto

##### 1.1. Configurar as ferramentas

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
   [k3d para Windows](kubernetes/k3d.md#41-windows-binario-oficial-no-powershell)
   e [kubectl para Windows](kubernetes/kubectl.md#32-windows-download-e-verificacao-em-powershell).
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
   ocorrer, repita a instalação. Veja [k3d para Linux](kubernetes/k3d.md#42-linux-binario-oficial)
   e [kubectl para Linux](kubernetes/kubectl.md#33-linux-download-e-verificacao).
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
[guia de HPA](kubernetes/hpa.md).

##### 1.2. Conferir as ferramentas e obter o projeto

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

#### 2. Criar e verificar o cluster

Estes comandos são iguais no Linux e no PowerShell:

```text
k3d cluster list
k3d cluster create guessgame --servers 1 --agents 1
kubectl config current-context
kubectl get nodes -o wide
kubectl get --raw=/readyz
```

Crie o cluster **somente se `guessgame` não existir**. Se já existir, não o
apague nem o reutilize sem confirmar propriedade e configuração. A criação
altera normalmente o contexto padrão do kubeconfig. Confirme
`k3d-guessgame`, dois nós `Ready` e resposta `ok` da API antes de continuar.
No cluster de teste `guessgame-lab`, os nós observados foram
`k3d-guessgame-lab-server-0` e `k3d-guessgame-lab-agent-0`.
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
no [guia de HPA](kubernetes/hpa.md#2-componentes-e-instalacao); não instale
uma segunda cópia sem verificar a configuração do cluster.

#### 3. Instalar e conferir os componentes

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

##### 3.1. Testar execução em cada nó

Confira `kubectl get nodes` antes do teste. Os exemplos usam os nomes do
cluster `guessgame` criado na etapa 2; se o cluster tiver outro nome, ajuste
os hostnames. Os blocos criam dois Pods de teste, esperam que estejam
prontos, mostram logs e nós, e removem apenas os Pods que criaram.

**Linux/WSL:**

```bash
(
set -euo pipefail
server=k3d-guessgame-server-0
agent=k3d-guessgame-agent-0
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
$nodes = @('k3d-guessgame-server-0', 'k3d-guessgame-agent-0')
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

#### 4. Testar rede e banco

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

#### 5. Acessar o frontend e jogar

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

#### 6. Testar a reconciliação do controlador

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

#### 7. Testar autoscaling do backend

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
para uma réplica pode levar vários minutos. Na execução registrada, o backend
escalou de 1 para 3; a redução não foi comprovada na última consulta documentada.

#### 8. Testar persistência após reinícios

**Este teste interrompe temporariamente o banco e o backend.** Execute
somente em laboratório autorizado, mantendo o port-forward e o terminal da
etapa 5. Não remova o PVC. Os comandos são iguais em Linux e PowerShell:

```text
kubectl -n guessgame rollout restart deployment/guessgame-database
kubectl -n guessgame rollout status deployment/guessgame-database --timeout=180s
kubectl -n guessgame rollout restart deployment/guessgame-backend
kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=180s
kubectl -n guessgame get pvc guessgame-database
```

Repita o comando de palpite da etapa 5 no mesmo terminal, usando `$GAME_ID`.
Ele deve retornar `Correct` e o PVC deve continuar `Bound`. Não copie IDs de
uma execução anterior. Isso demonstra persistência após esses reinícios no
mesmo cluster; não é backup nem prova sobrevivência à exclusão do PVC.

#### 9. Encerrar o acesso e consultar as evidências

Encerre o port-forward com `Ctrl+C`. O cluster e seus dados permanecem
ativos. Não execute `helm uninstall` ou exclusão de cluster sem backup: o
PVC e os dados podem ser removidos.

Para saídas reais, verificação de Pods nos dois nós e testes mais detalhados,
consulte [Construção e testes do cluster](kubernetes/construcao-testes.md).
Conceitos e estrutura estão nos guias de
[Kubernetes](kubernetes/kubernetes.md),
[manifestos](kubernetes/manifestos.md), [Helm](kubernetes/helm.md)
e [HPA](kubernetes/hpa.md).
Para validar a instalação de ponta a ponta, reproduza o roteiro em um clone
limpo e registre os resultados; essa validação ainda está pendente.


---

## 3. Executando a aplicação com Docker

Esta seção apresenta a execução alternativa da Unidade I com Docker Compose.
Para a entrega Kubernetes da Unidade II, siga a seção 2.4 acima.

Com essa abordagem, não é necessário instalar manualmente Python, Flask, Node.js, React ou PostgreSQL na máquina do usuário. As dependências necessárias para executar os serviços ficam organizadas nos respectivos containers.

### 3.1. Requisitos

Antes de iniciar, verifique se os seguintes programas estão instalados:

- Docker Desktop, no Windows ou macOS; ou Docker Engine em distribuições Linux.
- Docker Compose, disponibilizado pelo Docker Desktop ou pelo plugin Docker Compose.
- Navegador web atualizado.
- Git, caso seja necessário clonar o repositório.

No Windows, recomenda-se utilizar o Docker Desktop com suporte ao WSL 2.

### 3.2. Verificando a instalação

Abra um terminal e execute:

```bash
docker --version
```

Esse comando apresenta a versão instalada do Docker.

Em seguida, verifique o Docker Compose:

```bash
docker compose version
```

Para confirmar se o Docker está funcionando:

```bash
docker info
```

Se os comandos forem executados corretamente e o serviço Docker estiver ativo, o ambiente estará preparado para iniciar a aplicação.

### 3.3. Obtendo o projeto

Caso ainda não tenha o código-fonte, clone o repositório que contém a versão desenvolvida do Guess Game.

```bash
git clone https://github.com/igbarretoIB/Kubernetes_guess_game.git
```

Entre no diretório do projeto:

```bash
cd Kubernetes_guess_game
```

Se o projeto já estiver disponível na máquina, basta abrir um terminal na pasta que contém o arquivo `docker-compose.yml`.

### 3.4. Conferindo a estrutura dos arquivos

Na raiz do projeto, devem estar disponíveis os arquivos necessários para a construção e execução dos serviços.

A estrutura simplificada dos arquivos relevantes é:

```text
Kubernetes_guess_game/
│
├── backend/
│   └── Dockerfile
│
├── frontend/
│   ├── Dockerfile
│   └── ...
│
├── guess/
├── repository/
├── tests/
│
├── k8s/
│   └── guessgame/       # Chart Helm da Unidade II
│
├── docs/
│   ├── Dockerfile
│   ├── docs-nginx.conf
│   ├── docs-requirements.txt
│   ├── mkdocs.yml
│   ├── guia_do_usuario.md
│   ├── assets/
│   │   ├── home.png
│   │   ├── maker.png
│   │   └── breaker.png
│   └── ...
│
├── docker-compose.yml
└── requirements.txt
```

Observe alguns detalhes importantes:

- `docker-compose.yml` está na raiz do projeto.
- O Dockerfile do backend está em `backend/Dockerfile`.
- O Dockerfile do frontend está dentro de `frontend/`.
- O Dockerfile da documentação está em `docs/Dockerfile`.
- O chart Kubernetes da Unidade II está em `k8s/guessgame/`.
- A configuração do MkDocs está em `docs/mkdocs.yml`.
- Os arquivos de configuração e dependências específicos da documentação também ficam em `docs/`.

Os caminhos acima são relativos à raiz do projeto.

### 3.5. Construindo e iniciando os containers

No terminal, dentro da pasta raiz do projeto, execute:

```bash
docker compose up --build -d
```

Esse comando realiza três operações:

- `up`: cria e inicia os serviços definidos no Docker Compose.
- `--build`: constrói ou atualiza as imagens antes de iniciar os containers.
- `-d`: executa os containers em segundo plano, liberando o terminal.

Na primeira execução, o Docker poderá precisar baixar imagens-base e instalar dependências. O tempo necessário depende da conexão com a internet e do desempenho do computador.

O comando solicita a inicialização dos serviços definidos no arquivo `docker-compose.yml`, incluindo:

- `database`;
- `backend`;
- `frontend`;
- `docs`.

Caso queira executar somente os serviços necessários para jogar, sem construir ou iniciar a documentação, utilize:

```bash
docker compose up --build -d database backend frontend
```

Essa alternativa inicia o banco de dados, o backend e o frontend, respeitando as dependências configuradas no Compose.

### 3.6. Verificando os containers

Depois de iniciar os serviços, execute:

```bash
docker compose ps
```

O comando apresenta os containers e seus estados.

Os serviços esperados são:

| Serviço | Função |
|---|---|
| `database` | Banco de dados PostgreSQL |
| `backend` | API Flask |
| `frontend` | Interface React servida pelo NGINX |
| `docs` | Documentação MkDocs servida pelo NGINX |

Aguarde até que os serviços estejam inicializados. Os quatro serviços (`database`, `backend`, `frontend` e `docs`) possuem verificações de saúde (`healthcheck`) configuradas no Compose.

Para visualizar também os containers que foram encerrados ou que apresentaram falhas, utilize:

```bash
docker compose ps -a
```

### 3.7. Consultando os logs

Se algum serviço apresentar problemas, consulte os logs:

```bash
docker compose logs
```

Para acompanhar os logs continuamente:

```bash
docker compose logs -f
```

Para consultar somente o backend:

```bash
docker compose logs -f backend
```

Para consultar o frontend:

```bash
docker compose logs -f frontend
```

Para consultar o banco de dados:

```bash
docker compose logs -f database
```

Para consultar a documentação:

```bash
docker compose logs -f docs
```

Pressione `Ctrl + C` para interromper a visualização dos logs. Isso não encerra os containers.

### 3.8. Acessando a aplicação

Após a inicialização dos serviços, abra o navegador e acesse:

**Aplicação Guess Game:**

http://localhost:8080

O NGINX do frontend recebe a conexão pela porta `8080` da máquina e disponibiliza a interface web.

A comunicação com a API Flask é encaminhada internamente pelo NGINX para o serviço `backend`, na porta `5000` do ambiente Docker.

Não é necessário acessar diretamente o endereço interno `backend:5000` pelo navegador. Esse nome é utilizado na comunicação entre containers conectados à rede Docker.

### 3.9. Acessando a documentação

A documentação técnica também é disponibilizada por um serviço próprio.

Depois de iniciar o serviço `docs`, abra:

**Documentação Guess Game:**

http://localhost:8081

Nesse serviço, o MkDocs gera os arquivos estáticos do site e o NGINX os disponibiliza ao navegador.

Se o endereço não abrir, verifique se o container está em execução:

```bash
docker compose ps docs
```

Consulte os logs do serviço:

```bash
docker compose logs -f docs
```

Lembre-se de que a documentação é um serviço independente do frontend do jogo. Assim, a aplicação pode estar disponível em `localhost:8080` mesmo que o serviço de documentação apresente algum problema.

### 3.10. Encerrando a aplicação

Para interromper os serviços, execute na pasta do projeto:

```bash
docker compose down
```

Esse comando encerra e remove os containers e a rede criada pelo Compose.

Os dados persistidos em volumes nomeados, como o volume do PostgreSQL, são preservados.

**Atenção:** não utilize `docker compose down -v` se desejar manter os dados armazenados no volume do banco de dados. A opção `-v` também remove os volumes associados.

---

## 4. Conhecendo a interface do Guess Game

Ao acessar a aplicação pelo navegador, o usuário encontra a interface web do Guess Game.

A navegação é organizada em três páginas principais:

- **Home:** página inicial da aplicação.
- **Maker:** página responsável pela criação de uma partida.
- **Breaker:** página utilizada para realizar tentativas e descobrir a senha de uma partida existente.

### 4.1. Página Home

A página Home é a entrada da aplicação.

Nela, o usuário encontra a interface inicial e pode navegar para as funcionalidades de criação e adivinhação de partidas.

![Página inicial Home do Guess Game](assets/home.png)

<em>Figura 1 — Página Home do Guess Game.</em>

A partir da página inicial, o usuário pode escolher a funcionalidade desejada:

1. Acessar a página Maker para criar uma nova partida.
2. Acessar a página Breaker para participar de uma partida existente.
3. Utilizar a navegação disponibilizada pela aplicação para alternar entre as páginas.

### 4.2. Página Maker — Criação de partidas

A página Maker é utilizada para criar uma nova partida.

O usuário informa a senha secreta que deverá ser descoberta durante o jogo. Após o envio, a aplicação solicita ao backend a criação da partida.

O backend processa a solicitação e retorna um identificador para a partida, que será utilizado posteriormente para acessá-la.

![Página Maker para criação de partidas](assets/maker.png)

<em>Figura 2 — Página Maker do Guess Game.</em>

O procedimento é:

1. Acessar a página Maker.
2. Informar a senha que será utilizada na partida.
3. Enviar os dados para criar o jogo.
4. Receber o identificador `game_id` gerado pelo backend.

**Importante:** guarde o identificador da partida. Ele será necessário para que outro jogador consiga acessar o jogo na página Breaker.

### 4.3. Página Breaker — Adivinhação da senha

A página Breaker é utilizada para participar de uma partida que já foi criada.

Para jogar, o usuário precisa informar:

- **Game ID:** identificador da partida criada anteriormente.
- **Your Guess:** palavra ou sequência de caracteres que deseja testar.

Depois de informar esses dados, o jogador pode enviar tentativas para descobrir a senha secreta.

![Página Breaker para adivinhar a senha](assets/breaker.png)

<em>Figura 3 — Página Breaker do Guess Game.</em>

A página Breaker permite:

1. Informar o identificador da partida que deseja jogar.
2. Enviar uma tentativa de adivinhação.
3. Visualizar o feedback retornado pelo sistema para avaliar cada tentativa.

---

## 5. Como jogar

O Guess Game utiliza duas etapas principais: primeiro, uma partida é criada por meio da página Maker; depois, um jogador utiliza a página Breaker para tentar descobrir a senha.

### 5.1. Etapa 1 — Criando uma partida

Abra o navegador e acesse:

http://localhost:8080

Na interface da aplicação, navegue até a página Maker.

Siga os passos:

1. Localize o campo destinado à senha secreta.
2. Digite a senha que deverá ser descoberta pelo outro jogador.
3. Envie a solicitação para criar a partida.
4. Aguarde a resposta da aplicação.
5. Guarde o `game_id` retornado pelo sistema.

O `game_id` identifica a partida criada e será utilizado para que o jogador possa realizar suas tentativas.

**Exemplo ilustrativo:**

```text
Senha secreta: CASA

Identificador retornado:
game_id: A1B2C3D4
```

O identificador acima é apenas um exemplo. O valor real é gerado pela aplicação.

### 5.2. Etapa 2 — Acessando uma partida

Com o `game_id` em mãos, acesse a página Breaker.

Informe o identificador da partida criada anteriormente.

A aplicação utilizará esse identificador para encaminhar as tentativas ao jogo correspondente.

### 5.3. Etapa 3 — Realizando uma tentativa

Digite uma palavra ou sequência de caracteres no campo de tentativa e envie a resposta.

O backend compara a tentativa com a senha armazenada para aquela partida.

O sistema retorna informações que ajudam o jogador a entender o resultado da tentativa.

**Exemplo didático:**

Considere a senha secreta:

```text
CASA
```

O jogador realiza a seguinte tentativa:

```text
CAMA
```

O sistema compara os caracteres e suas posições e retorna o feedback previsto pela lógica do jogo.

O feedback considera:

- A quantidade de caracteres que estão nas posições corretas.
- A quantidade de caracteres que existem na senha, mas aparecem em posições diferentes.

O objetivo é utilizar as informações para ajustar as próximas tentativas até descobrir a senha.

### 5.4. Etapa 4 — Descobrindo a senha

Continue enviando tentativas e analisando as dicas apresentadas pela aplicação.

Quando a senha correta for informada, o backend retorna a mensagem:

```text
Correct
```

Essa resposta indica que o palpite corresponde à senha secreta.

**Importante:** a resposta `Correct` indica que a senha foi descoberta. Ela não deve ser interpretada, por si só, como confirmação de que o identificador da partida foi automaticamente invalidado ou removido.

**Dica:** observe não apenas quais caracteres estão corretos, mas também se eles aparecem nas posições esperadas. Isso ajuda a reduzir as possibilidades nas próximas tentativas.

### 5.5. Resumo do fluxo de uma partida

```mermaid
flowchart TD
    A["Acessar o Guess Game"] --> B["Abrir Maker"]
    B --> C["Informar senha secreta"]
    C --> D["Criar partida"]
    D --> E["Receber game_id"]
    E --> F["Compartilhar game_id"]
    F --> G["Abrir Breaker"]
    G --> H["Informar game_id"]
    H --> I["Enviar tentativa"]
    I --> J["Receber feedback"]
    J --> K{"Senha correta?"}
    K -->|Não| I
    K -->|Sim| L["Exibir resultado: Correct"]
```

---


---

## 6. Testes da versão Docker Compose — Unidade I

Esta seção reúne testes da versão Docker Compose. Para construir a
entrega Kubernetes da Unidade II, siga a seção 2.4; para os testes Kubernetes,
consulte a seção 7. Execute os
comandos abaixo na ordem apresentada, a partir da raiz do projeto, salvo
quando a instrução indicar outro diretório.

Os testes de infraestrutura devem ser realizados com Docker Desktop/Docker Engine em execução. Os testes automatizados de backend e frontend são executados no ambiente de desenvolvimento local.

> **Importante:** os resultados mostrados são exemplos esperados. IDs de partidas, IPs, nomes de containers, contagens de reinicialização e tempos variam conforme o ambiente. Registre as saídas reais dos comandos e, se necessário, capture telas para comprovar a execução. Não execute `docker compose down -v` durante os testes de persistência.

### 6.1. Validar a configuração e iniciar os serviços

Na raiz do projeto, valide a sintaxe e a resolução das variáveis do Compose:

```powershell
docker compose config --quiet
```

Se o comando terminar sem erro, a configuração foi interpretada corretamente.

Construa as imagens e inicie os serviços, solicitando três réplicas do backend:

```powershell
docker compose up --build -d --scale backend=3
```

Confira os containers:

```powershell
docker compose ps
```

Devem existir:

- Um serviço `database`;
- Três containers do serviço `backend`;
- Um container `frontend`;
- Um container `docs`.

Aguarde os healthchecks. O estado esperado dos quatro serviços é `healthy`. Para consultar também containers encerrados:

```powershell
docker compose ps -a
```

### 6.2. Verificar os endereços e a saúde da aplicação

Abra os endereços no navegador:

| Serviço | Endereço |
|---|---|
| Aplicação Guess Game | `http://localhost:8080` |
| Documentação | `http://localhost:8081` |
| Healthcheck da API via NGINX | `http://localhost:8080/health` |

No PowerShell, consulte a API pelo endereço público do NGINX:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/health"
```

A resposta esperada contém:

```text
status
------
ok
```

Confira também o estado dos serviços:

```powershell
docker compose ps
```

Se algum serviço não ficar saudável, consulte os logs correspondentes:

```powershell
docker compose logs --tail 80 database
docker compose logs --tail 80 backend
docker compose logs --tail 80 frontend
docker compose logs --tail 80 docs
```

### 6.3. Testar o fluxo funcional do jogo

Este teste cria uma partida, guarda o identificador retornado e envia palpites pela porta pública do NGINX. Mantenha o mesmo terminal PowerShell aberto durante esta seção, pois as variáveis serão reutilizadas nos testes seguintes.

```powershell
$baseUrl = "http://localhost:8080"
$password = "CASA"

$createBody = @{
    password = $password
} | ConvertTo-Json

$createdGame = Invoke-RestMethod `
    -Uri "$baseUrl/create" `
    -Method Post `
    -ContentType "application/json" `
    -Body $createBody

$gameId = $createdGame.game_id

[PSCustomObject]@{
    GameId = $gameId
    Length = $gameId.Length
}
```

A resposta deve conter um `game_id` com oito caracteres. O identificador será aleatório.

Envie o palpite correto:

```powershell
$correctGuessBody = @{
    guess = $password
} | ConvertTo-Json

$correctResult = Invoke-RestMethod `
    -Uri "$baseUrl/guess/$gameId" `
    -Method Post `
    -ContentType "application/json" `
    -Body $correctGuessBody

$correctResult
```

A resposta esperada contém `Correct`.

Envie também um palpite incorreto:

```powershell
$wrongGuessBody = @{
    guess = "XXXX"
} | ConvertTo-Json

$wrongResult = Invoke-RestMethod `
    -Uri "$baseUrl/guess/$gameId" `
    -Method Post `
    -ContentType "application/json" `
    -Body $wrongGuessBody

$wrongResult
```

A resposta deve indicar que o palpite está incorreto. O texto exato do feedback é produzido pela lógica do jogo.

Por fim, teste um palpite menor que a senha:

```powershell
$shortGuessBody = @{
    guess = "C"
} | ConvertTo-Json

$shortResult = Invoke-RestMethod `
    -Uri "$baseUrl/guess/$gameId" `
    -Method Post `
    -ContentType "application/json" `
    -Body $shortGuessBody

$shortResult
```

A aplicação deve informar que a tentativa é muito curta.

Como verificação complementar, repita o fluxo pela interface web: abra `http://localhost:8080`, crie uma partida na página Maker, copie o `game_id`, acesse Breaker, informe o identificador e envie tentativas. Confirme que a interface apresenta os resultados recebidos da API.

### 6.4. Testar três réplicas e o balanceamento de carga

Solicite três instâncias do backend e confira os containers:

```powershell
docker compose up -d --scale backend=3
docker compose ps backend
```

Devem aparecer três containers do serviço `backend`, em estado `Up` e, após os healthchecks, `healthy`.

Gere 30 requisições ao endpoint de saúde por meio do NGINX:

```powershell
$jobs = 1..30 | ForEach-Object {
    Start-Job -ScriptBlock {
        try {
            $response = Invoke-RestMethod `
                -Uri "http://localhost:8080/health" `
                -TimeoutSec 15

            if ($response.status -eq "ok") {
                "OK"
            }
            else {
                "RESPOSTA INESPERADA"
            }
        }
        catch {
            "ERRO"
        }
    }
}

$jobs | Wait-Job | Out-Null
$results = $jobs | Receive-Job
$results | Group-Object | Select-Object Name, Count
$jobs | Remove-Job
```

O resultado esperado é que as 30 requisições retornem `OK`.

Para verificar quais réplicas receberam as requisições, consulte o log de acesso configurado no NGINX:

```powershell
docker compose exec frontend sh -c "grep 'upstream=' /var/log/nginx/backend_access.log | tail -n 40"
```

Observe o campo `upstream`. Ele registra o IP e a porta do backend selecionado. Para relacionar os IPs aos containers:

```powershell
docker compose ps -q backend | ForEach-Object {
    docker inspect $_ --format '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
}
```

**Critério de aprovação:** devem existir três réplicas saudáveis; as requisições devem responder com sucesso; e os logs do NGINX devem mostrar encaminhamento para as três instâncias. A distribuição numérica não precisa ser exatamente igual, pois depende das conexões e dos tempos de resposta.

### 6.5. Testar a política de reinicialização automática

Os serviços possuem `restart: unless-stopped`. Essa política reinicia um container quando seu processo principal termina inesperadamente. Um healthcheck que apenas muda para `unhealthy` não provoca, sozinho, a reinicialização.

O teste abaixo encerra o processo Flask de uma única réplica, sem solicitar uma parada manual do container. Isso permite observar a política de reinício do Docker. Execute-o somente se estiver confortável em interromper brevemente uma réplica do backend.

Primeiro, selecione uma réplica e registre seu PID no host Docker e o contador atual:

```powershell
$backendId = (docker compose ps -q backend | Select-Object -First 1).Trim()
$hostPid = docker inspect $backendId --format '{{.State.Pid}}'

docker inspect $backendId --format 'Container={{.Name}} | Status={{.State.Status}} | Restart={{.HostConfig.RestartPolicy.Name}} | RestartCount={{.RestartCount}} | HostPID={{.State.Pid}}'
```

Confirme que o PID corresponde ao processo Flask:

```powershell
docker run --rm --pid=host --entrypoint sh guessgame-backend:1.0.0 -c "cat /proc/$hostPid/comm"
```

A saída esperada identifica o processo Flask. Em seguida, encerre esse processo:

```powershell
docker run --rm --pid=host --entrypoint sh guessgame-backend:1.0.0 -c "kill -9 $hostPid"
```

Aguarde e consulte novamente o container:

```powershell
Start-Sleep -Seconds 10

docker inspect $backendId --format 'Container={{.Name}} | Status={{.State.Status}} | ExitCode={{.State.ExitCode}} | Restart={{.HostConfig.RestartPolicy.Name}} | RestartCount={{.RestartCount}}'

docker compose ps backend
```

**Critério de aprovação:** o `RestartCount` da réplica testada deve aumentar e o serviço deve voltar a `running`/`healthy`. Se a imagem tiver uma tag diferente de `guessgame-backend:1.0.0`, substitua essa referência nos dois comandos `docker run` pela imagem efetivamente construída, que pode ser conferida com:

```powershell
docker compose images backend
```

### 6.6. Testar a persistência do PostgreSQL

O Compose monta o volume nomeado `postgres_data` em `/var/lib/postgresql/data`. Este teste verifica se os registros continuam disponíveis após reiniciar o banco e recriar os containers sem remover o volume.

Primeiro, confirme que a variável `$gameId` ainda existe no mesmo terminal PowerShell e consulte a quantidade de partidas:

```powershell
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"
```

Anote o número retornado. Reinicie somente o PostgreSQL:

```powershell
docker compose restart database
```

Aguarde o estado saudável:

```powershell
docker compose ps database
```

Quando o estado estiver `Up (healthy)`, repita a consulta:

```powershell
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"
```

A contagem deve permanecer igual.

Para validar também a persistência após a remoção e recriação dos containers, execute:

```powershell
# Remove containers e rede, mas preserva o volume nomeado.
docker compose down

# Recria os serviços e mantém as três réplicas do backend.
docker compose up -d --build --scale backend=3
```

Aguarde os serviços ficarem saudáveis:

```powershell
docker compose ps
```

Repita a consulta SQL e compare a contagem:

```powershell
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"
```

Como verificação adicional, tente acessar a partida criada anteriormente usando as variáveis `$gameId` e `$password`:

```powershell
$persistedGuessBody = @{
    guess = $password
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:8080/guess/$gameId" `
    -Method Post `
    -ContentType "application/json" `
    -Body $persistedGuessBody
```

A resposta esperada para a senha correta é `Correct`.

**Critério de aprovação:** a contagem de partidas deve permanecer igual e a partida criada antes da recriação dos containers deve continuar acessível. Nunca use `docker compose down -v` neste teste, pois `-v` remove o volume e os dados persistidos.

> **Resultado observado durante a validação deste projeto:** havia 8 partidas antes do reinício do container PostgreSQL. Após `docker compose restart database`, o container voltou a `healthy` e a consulta continuou retornando 8 partidas. Esse resultado comprova a persistência após reiniciar o banco; execute também o teste de `down`/`up` acima para validar a preservação do volume durante a recriação dos containers.

### 6.7. Testar a atualização independente das imagens

As imagens dos serviços são parametrizadas por nome e tag no `docker-compose.yml`. Os valores padrão são:

- Backend: `guessgame-backend:1.0.0`;
- Frontend: `guessgame-frontend:1.0.0`;
- Documentação: `guessgame-docs:1.0.0`;
- PostgreSQL: `postgres:16-alpine`.

Para testar a atualização do backend, altere `BACKEND_TAG` no arquivo `.env` para uma nova versão, por exemplo `1.0.1`. Se ainda não existir um `.env`, crie-o a partir do `.env.example` antes de editar.

```powershell
docker compose build backend
docker compose up -d --no-deps --scale backend=3 backend
docker compose images backend
```

Para o frontend, altere `FRONTEND_TAG` no `.env` e execute:

```powershell
docker compose build frontend
docker compose up -d --no-deps frontend
docker compose images frontend
```

Para a documentação, altere `DOCS_TAG` e execute:

```powershell
docker compose build docs
docker compose up -d --no-deps docs
docker compose images docs
```

**Critério de aprovação:** a imagem do serviço deve ser construída com a tag escolhida e o serviço deve ser recriado sem exigir alteração no código dos outros componentes. Após cada atualização, confira `docker compose ps` e acesse a aplicação ou documentação correspondente.

O PostgreSQL é diferente dos serviços da aplicação: uma atualização de versão principal pode exigir migração de dados. Faça backup e siga a documentação oficial do PostgreSQL antes de alterar `POSTGRES_IMAGE`. Não trate a simples troca da tag como um procedimento de migração.

### 6.8. Executar os testes automatizados do backend

Os testes do Flask usam `TESTING=True` e o `HashRepository`, mantendo os dados em memória. Eles verificam o comportamento dos endpoints, mas não substituem o teste de persistência PostgreSQL.

Na raiz do projeto, instale as dependências de desenvolvimento e execute o Pytest:

```powershell
python -m pip install -r requirements-dev.txt
python -m pytest tests/test_app.py -v
```

Na versão atual do projeto, `tests/test_app.py` contém três testes:

- `test_app_does_not_print_database_password`: verifica que a senha não aparece na saída.
- `test_create_game`: verifica a criação de uma partida e o identificador de oito caracteres.
- `test_guess`: verifica palpites corretos e incorretos e o tratamento de uma partida inexistente.

A saída deve indicar que os três testes passaram:

```text
tests/test_app.py::test_app_does_not_print_database_password PASSED
tests/test_app.py::test_create_game PASSED
tests/test_app.py::test_guess PASSED

========================= 3 passed =========================
```

Se o ambiente já estiver configurado, não é necessário reinstalar as dependências a cada execução.

### 6.9. Executar os testes automatizados do frontend

Entre na pasta do frontend e instale as dependências exatamente conforme o `package-lock.json`:

```powershell
Set-Location frontend
npm ci
```

Execute os testes Jest e React Testing Library:

```powershell
npm test -- --watchAll=false
```

Os testes existentes verificam a navegação e os componentes do frontend. A saída resumida esperada é:

```text
PASS src/App.test.tsx
PASS src/components/Breaker.test.tsx

Test Suites: 2 passed, 2 total
Tests:       6 passed, 6 total
```

A quantidade e o nome dos testes podem mudar caso o projeto receba novos testes.

### 6.10. Executar o teste End-to-End com Cypress

Mantenha os containers em execução e confirme que `http://localhost:8080` está acessível. Ainda dentro da pasta `frontend`, execute:

```powershell
npx cypress run `
    --config baseUrl=http://localhost:8080 `
    --spec cypress/e2e/fulltest.cy.ts
```

O teste percorre o fluxo principal pelo navegador, incluindo a criação de partida e o envio de tentativas.

A saída esperada indica dois cenários aprovados:

```text
Running:  fulltest.cy.ts

  TestApp
    ✓ Full Program
    ✓ Same URL Post

  2 passing
```

Ao terminar, retorne à raiz do projeto:

```powershell
Set-Location ..
```

### 6.11. Verificar os arquivos e as políticas de reinicialização

Confira a configuração final do Compose:

```powershell
docker compose config
```

Para conferir a política de reinicialização aplicada aos containers em execução:

```powershell
docker compose ps -q | ForEach-Object {
    docker inspect $_ --format '{{.Name}} | Restart={{.HostConfig.RestartPolicy.Name}} | Status={{.State.Status}}'
}
```

Os serviços devem apresentar a política `unless-stopped`. O Compose deve continuar declarando o volume `postgres_data` e a rede `guessgame-network`.

### 6.12. Encerrar os serviços sem apagar os dados

Depois de concluir os testes, encerre os containers:

```powershell
docker compose down
```

Esse comando remove os containers e a rede do projeto, mas preserva o volume nomeado do PostgreSQL.

Não execute `docker compose down -v` se quiser manter os dados armazenados.

### 6.13. Checklist de validação do usuário

Use esta lista para acompanhar a execução e registrar os resultados:

- [ ] `docker compose config --quiet` terminou sem erro.
- [ ] Os quatro serviços iniciaram e ficaram saudáveis.
- [ ] A aplicação abriu em `http://localhost:8080`.
- [ ] A documentação abriu em `http://localhost:8081`.
- [ ] O endpoint `/health` retornou `ok`.
- [ ] Foi possível criar uma partida e obter `game_id`.
- [ ] Um palpite correto retornou `Correct`.
- [ ] Um palpite incorreto retornou feedback de erro.
- [ ] A interface Maker/Breaker foi testada no navegador.
- [ ] Três réplicas do backend ficaram saudáveis.
- [ ] As requisições foram atendidas e o log NGINX mostrou as três réplicas.
- [ ] O teste de falha do processo aumentou o `RestartCount` e o backend voltou a ficar saudável.
- [ ] A contagem de partidas no PostgreSQL permaneceu igual após reiniciar o banco.
- [ ] Os dados permaneceram após `docker compose down` e `docker compose up`.
- [ ] A atualização versionada de pelo menos um serviço foi testada.
- [ ] Os testes automatizados do backend passaram.
- [ ] Os testes automatizados do frontend passaram.
- [ ] O teste E2E do Cypress passou.
- [ ] A política `unless-stopped` e o volume `postgres_data` foram conferidos.

### 6.14. Resumo dos requisitos e evidências

| Requisito | Teste | Evidência |
|---|---|---|
| Aplicação funcional | 6.2 e 6.3 | Interface e API respondendo |
| Comunicação entre frontend, backend e banco | 6.3 | Criação e consulta de partida |
| Balanceamento entre múltiplos backends | 6.4 | Três réplicas e IPs distintos no log `upstream` |
| Reinicialização automática | 6.5 | `RestartCount` aumenta e réplica retorna a `healthy` |
| Persistência em volume separado | 6.6 | Contagem e partida preservadas após reinício e recriação |
| Atualização independente por imagem/tag | 6.7 | Serviço atualizado com imagem versionada |
| Testes automatizados do backend | 6.8 | Pytest aprovado |
| Testes automatizados do frontend | 6.9 | Jest aprovado |
| Teste integrado no navegador | 6.10 | Cypress aprovado |

A execução desses procedimentos fornece evidências práticas para a avaliação. Guarde as saídas do terminal e capturas de tela relevantes para anexar à entrega, se solicitado.

## 7. Testes da versão Kubernetes — Unidade II

Esta seção organiza os testes da aplicação instalada no **k3d com Helm**.
Os procedimentos completos, com comandos para Linux/WSL e PowerShell,
estão na seção 2.4 deste guia. Diferentemente da seção 6, estes testes usam
`kubectl` e não dependem de subir a aplicação com Docker Compose.

> **Antes de começar:** construa o ambiente pela seção 2.4, confirme que está
> no contexto correto e execute testes de carga e reinício somente em um
> laboratório autorizado. Eles podem interromper o jogo. Não exclua o PVC
> nem o cluster se precisar preservar os dados.

### 7.1. Conferir o cluster e a instalação

No Linux/WSL ou PowerShell:

```text
kubectl config current-context
kubectl get nodes -o wide
kubectl get --raw=/readyz
helm -n guessgame list
kubectl -n kube-system rollout status deployment/coredns --timeout=5m
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl -n kube-system rollout status deployment/local-path-provisioner --timeout=5m
kubectl -n guessgame get deployments,replicasets,pods,services,pvc,hpa -o wide
kubectl -n guessgame get endpointslice
kubectl -n guessgame top pods
```

Confirme o contexto do laboratório, os dois nós `Ready`, a resposta `ok`
da API, a release `deployed`, os Deployments disponíveis, os Pods prontos,
o PVC `Bound`, os endpoints dos Services e as métricas do HPA. As métricas
podem levar alguns minutos para aparecer. Para validar a execução de Pods
em cada nó, siga [Testar execução em cada nó](#31-testar-execucao-em-cada-no).

### 7.2. Executar os testes funcionais e de infraestrutura

Execute os testes na ordem abaixo. Os links levam aos comandos completos,
critérios de sucesso e instruções de limpeza na seção 2.4.

| Teste | Procedimento | Resultado a verificar |
|---|---|---|
| Rede e banco | [Testar rede e banco](#4-testar-rede-e-banco) | DNS e endpoints dos Services, HTTP do frontend e conexão com PostgreSQL |
| Interface e API | [Acessar o frontend e jogar](#5-acessar-o-frontend-e-jogar) | Jogo acessível pelo port-forward; criação de partida e palpite `Correct` |
| Reconciliação | [Testar a reconciliação do controlador](#6-testar-a-reconciliacao-do-controlador) | ReplicaSet substitui o Pod temporário removido |
| Autoscaling | [Testar autoscaling do backend](#7-testar-autoscaling-do-backend) | Sob carga, HPA aumenta as réplicas do backend até o limite configurado |
| Persistência | [Testar persistência após reinícios](#8-testar-persistencia-apos-reinicios) | Mesma partida disponível após reiniciar banco e backend; PVC `Bound` |

Para o teste funcional, mantenha o comando abaixo em um terminal separado
e acesse `http://localhost:8080` no navegador da máquina que o executa:

```text
kubectl -n guessgame port-forward --address 127.0.0.1 service/frontend 8080:80
```

Mantenha o port-forward e o terminal com o identificador da partida ativos
até concluir o teste de persistência. Depois, encerre o port-forward com
`Ctrl+C`. Os testes de reconciliação e HPA criam recursos temporários:
confira se os nomes estão livres antes de criá-los e remova somente os
recursos criados para o teste, conforme os respectivos procedimentos.

### 7.3. Checklist e evidências

- [ ] O servidor e o agente estão `Ready`; a API responde `ok`.
- [ ] CoreDNS, Metrics Server e provisionador de armazenamento estão disponíveis.
- [ ] A release Helm, Deployments, Pods, Services e PVC estão saudáveis.
- [ ] Os testes de DNS, rede e PostgreSQL passaram.
- [ ] A interface abriu pela porta do frontend e uma partida foi criada e testada.
- [ ] O controlador substituiu o Pod temporário.
- [ ] O HPA recebeu métricas e escalou o backend sob carga.
- [ ] A partida continuou acessível após os reinícios e o PVC permaneceu `Bound`.
- [ ] Os recursos temporários dos testes foram removidos.

Registre as saídas reais e capturas da sua execução. Como referência, no
laboratório anterior o HPA escalou de uma para três réplicas; a redução não
foi comprovada na última consulta documentada. Consulte as saídas e limitações em
[Construção e testes do cluster](kubernetes/construcao-testes.md); esses
resultados não substituem a validação do seu próprio ambiente.

## 8. Documentação técnica do projeto

Além da aplicação web, o projeto possui uma documentação técnica desenvolvida com MkDocs e o tema Material.

A documentação apresenta informações sobre a arquitetura, tecnologias utilizadas, implementação, configurações, testes e execução do sistema.

### 8.1. Acessando a documentação pelo navegador

A documentação está organizada no diretório `docs/` do projeto.

Sua configuração principal está no arquivo:

```text
docs/mkdocs.yml
```

O projeto declara um serviço `docs` no Docker Compose, responsável por construir o site estático com MkDocs e disponibilizá-lo por meio do NGINX.

Para acessar a documentação:

1. Abra um terminal na raiz do projeto.
2. Execute o comando de inicialização dos serviços:

```bash
docker compose up -d --no-deps --build docs
```

3. Aguarde a construção e inicialização do serviço `docs`.
4. Abra o navegador.
5. Acesse:

http://localhost:8081

O serviço utiliza o Dockerfile localizado em `docs/Dockerfile`, as dependências de `docs/docs-requirements.txt` e a configuração do NGINX em `docs/docs-nginx.conf`.

### 8.2. Organização das páginas

Os arquivos Markdown da documentação estão organizados em seções temáticas para facilitar a consulta.

As principais categorias são:

| Categoria | Conteúdo |
|---|---|
| Início | Apresentação, problema e arquitetura |
| Guia do usuário | Instruções para executar e utilizar o jogo |
| Backend | Implementação Flask e persistência |
| Frontend | React, TypeScript, componentes, HTML, CSS e JavaScript |
| Testes | Pytest, Jest e Cypress |
| Docker | Dockerfiles, Docker Compose e comandos |
| Kubernetes | k3d, Helm, HPA, manifestos, kubectl e testes do cluster |
| API | Visão geral, endpoints e Flask |
| NGINX | Configuração do servidor web e proxy reverso |
| Documentação | MkDocs, configurações, JavaScript e CSS da documentação |
| GitHub | GitHub CLI, repositórios e GitHub Actions |
| Referência técnica | Código Python e módulos |

**Observação:** a presença de um arquivo Markdown no diretório não garante que ele esteja disponível no menu do site. A navegação depende dos caminhos configurados no arquivo `docs/mkdocs.yml`.

### 8.3. Consultando os arquivos diretamente

Os arquivos Markdown também podem ser consultados diretamente no código-fonte do projeto, dentro do diretório `docs/`.

Essa alternativa é útil quando o serviço de documentação não estiver disponível ou quando for necessário editar os conteúdos.

---

## 9. Solução de problemas

Esta seção apresenta algumas verificações básicas para situações em que a aplicação não inicia ou não pode ser acessada.

Para a **Unidade II com Kubernetes**, verifique o contexto, os Pods e os
logs com os comandos abaixo. O port-forward precisa permanecer ativo para
acesso ao frontend:

```bash
kubectl config current-context
kubectl -n guessgame get deployments,pods,services,pvc,hpa
kubectl -n guessgame logs deployment/guessgame-frontend
kubectl -n guessgame logs deployment/guessgame-backend
kubectl -n guessgame logs deployment/guessgame-database
```

Consulte eventos com `kubectl -n guessgame get events` e o
[guia Kubernetes](kubernetes/kubernetes.md) para diagnóstico detalhado.
Os comandos `docker compose` das seções seguintes atuam apenas nos serviços
Compose, inclusive o container independente da documentação; não administram
os Pods Kubernetes.

### 9.1. A aplicação não abre no navegador

Verifique se os containers estão em execução:

```bash
docker compose ps
```

Se o frontend não estiver ativo, consulte os logs:

```bash
docker compose logs frontend
```

Confirme também se a porta `8080` está disponível na máquina e se o Docker está em execução.

### 9.2. O jogo não consegue criar uma partida

Verifique o estado do backend:

```bash
docker compose logs backend
```

Confira também se o banco de dados está funcionando:

```bash
docker compose logs database
```

O backend depende da disponibilidade do banco de dados para executar corretamente a configuração Docker do projeto.

### 9.3. O frontend abre, mas as operações não funcionam

Se a interface abrir normalmente, mas a criação de partidas ou o envio de tentativas apresentar falhas, verifique os logs do backend e do frontend:

```bash
docker compose logs -f backend frontend
```

O NGINX do frontend também é responsável por encaminhar as requisições da API. Problemas de configuração do proxy podem impedir a comunicação entre a interface e o backend.

### 9.4. A documentação não abre

Verifique se o serviço `docs` está em execução:

```bash
docker compose ps docs
```

Consulte os logs:

```bash
docker compose logs -f docs
```

Se o container não tiver sido criado ou estiver encerrado, tente reconstruir o serviço:

```bash
docker compose up --build -d docs
```

Se a construção falhar, examine a mensagem de erro apresentada no terminal. Ela pode indicar problemas com dependências, arquivos de configuração ou referências utilizadas durante o build.

Confirme também se a porta `8081` não está sendo utilizada por outro programa.

### 9.5. Reiniciando os serviços

Para reiniciar os serviços:

```bash
docker compose restart
```

Para reconstruir as imagens e iniciar novamente os serviços principais do jogo:

```bash
docker compose up --build -d database backend frontend
```

Para reconstruir e iniciar todos os serviços, incluindo a documentação:

```bash
docker compose up --build -d
```

---

## 10. Considerações finais

O Guess Game foi desenvolvido a partir de um projeto-base em Flask e evoluiu para uma aplicação web organizada em serviços independentes.

A utilização do Docker Compose simplifica a execução do ambiente, pois permite construir e iniciar o frontend, backend, banco de dados e documentação por meio de comandos centralizados.
Na Unidade II, a aplicação é instalada no k3d pelo chart Helm, e a
documentação continua podendo ser servida separadamente pelo Compose.

Para utilizar o sistema, basta acessar a página Home, criar uma partida na página Maker, compartilhar o identificador `game_id` e realizar as tentativas na página Breaker.

A documentação técnica complementa este guia e apresenta os detalhes de implementação, arquitetura, tecnologias e procedimentos utilizados no desenvolvimento do projeto.

**Endereços locais principais:**

| Serviço | Endereço |
|---|---|
| Aplicação Guess Game | http://localhost:8080 |
| Documentação técnica | http://localhost:8081 |
