# k3d: guia detalhado de instalação e utilização

Este guia explica o **k3d**, sua relação com Docker, k3s e Kubernetes, a
instalação e os principais comandos. Os exemplos usam a topologia do
Guess Game: um servidor k3s, um agente e acesso ao frontend por
`kubectl port-forward`.

- Para instalar e testar o jogo, consulte o
  [guia Kubernetes passo a passo](kubernetes.md).
- Para conhecer os comandos que consultam os recursos da aplicação,
  consulte o [guia do kubectl](kubectl.md).
- Para entender os objetos do chart, consulte
  [Manifestos Kubernetes](manifestos.md).

!!! note "Saídas apresentadas"
    As saídas são **ilustrativas**, salvo quando identificadas como
    efetivamente observadas. Versões, nomes, mensagens, tempos, IPs e portas
    dependem da máquina e da configuração. Não interprete exemplos como
    prova de execução na sua máquina.

!!! warning "Segurança e ambiente compartilhado"
    Criar, parar, alterar ou remover clusters e nós pode afetar containers,
    portas, volumes e outras pessoas que usem o Docker. Execute operações de
    alteração apenas em recursos seus e autorizados. Não apague clusters ou
    volumes para experimentar se precisar preservar seus dados.

## 1. O que é k3d?

O **k3d** é uma ferramenta de linha de comando que cria e gerencia clusters
**k3s** usando containers Docker como nós. Ele facilita a criação de um
ambiente Kubernetes local com um ou vários nós, útil para estudo,
desenvolvimento e testes.

O **k3s** é uma distribuição Kubernetes leve. O k3d não é o Kubernetes em
si: ele organiza os containers e outros recursos Docker necessários para
executar o k3s. Depois que o cluster existe, recursos Kubernetes são
consultados e administrados pela API, por exemplo com `kubectl` e Helm.

### 1.1. Relação entre as ferramentas

| Componente | Responsabilidade no Guess Game |
|---|---|
| Docker | Executa os containers que representam os nós do cluster k3d |
| k3d | Cria e administra clusters k3s, nós e recursos auxiliares no Docker |
| k3s | Fornece o Kubernetes executado dentro dos nós |
| containerd | Runtime de containers normalmente utilizado pelo k3s dentro dos nós |
| kubectl | Envia consultas e operações à API Kubernetes |
| Helm | Renderiza e instala o chart do Guess Game |
| Docker Hub | Disponibiliza imagens públicas do frontend e backend |

O Docker do computador executa os **nós k3d como containers**. Dentro dos
nós, o k3s normalmente utiliza containerd para executar os containers dos
Pods. Portanto, `docker ps` mostra os containers dos nós e auxiliares, mas
não precisa listar cada container de aplicação que o containerd executa dentro
dos nós.

### 1.2. Arquitetura simplificada

```mermaid
flowchart TB
    HOST["Computador ou OVA do curso"]
    DOCKER["Docker Engine"]
    K3D["k3d: criação e gerenciamento"]
    subgraph CLUSTER["Cluster k3d / k3s"]
        LB["serverlb: acesso à API"]
        SERVER["Nó server: plano de controle k3s"]
        AGENT["Nó agent: execução de Pods"]
        PODS["Pods do Guess Game"]
        LB --> SERVER
        SERVER --> PODS
        AGENT --> PODS
    end
    HOST --> DOCKER
    K3D --> DOCKER
    DOCKER --> CLUSTER
```

O diagrama representa uma topologia possível, não uma separação rígida:
um nó server também pode receber Pods se não existir restrição que o impeça.
O `serverlb` é um container auxiliar criado pelo k3d normalmente à frente
dos servidores; ele não é automaticamente o Service frontend do jogo.

### 1.3. k3d não é alta disponibilidade de produção

Os nós de um cluster k3d local podem estar em containers separados, mas
normalmente compartilham a mesma máquina e o mesmo Docker. Uma falha do host
pode interromper todos eles. O cluster deste guia tem **um servidor e um
agente**; ele não oferece alta disponibilidade do plano de controle.

O PostgreSQL do Guess Game também possui apenas uma réplica e um volume
local. Nem o k3d nem um PVC local substituem backup ou uma arquitetura de
produção.

## 2. Componentes de um cluster k3d

### 2.1. Server

Um nó **server** executa funções do plano de controle k3s, como API
Kubernetes e controladores. Pode também executar Pods, dependendo das
restrições configuradas. No comando deste projeto, `--servers 1` solicita
um servidor.

Um único servidor normalmente usa SQLite como armazenamento padrão do k3s;
outras topologias podem usar etcd incorporado ou armazenamento externo,
conforme a configuração. Esse armazenamento é diferente do PostgreSQL que
guarda partidas do jogo.

### 2.2. Agent

Um nó **agent** participa do cluster e pode executar Pods. No Guess Game,
`--agents 1` acrescenta um agente. A atribuição dos Pods aos nós é feita
pelo scheduler Kubernetes, levando em conta recursos e restrições.

Um agente adicional pode fornecer outra capacidade de agendamento, mas não
representa outra máquina física quando todos os containers estão no mesmo
host.

### 2.3. Server load balancer e nó auxiliar

Por padrão, o k3d pode criar um container `serverlb`, usado como ponto de
acesso aos servidores do cluster. O mapeamento de porta da API permite que
clientes externos aos nós se conectem ao API server.

O k3d também pode criar um container auxiliar **tools** para operações como
preparação do ambiente ou importação de imagens. Sua presença, nome e tempo
de vida dependem da operação e da versão.

Esses containers não substituem o frontend React/NGINX nem significam que um
Ingress esteja configurado para o Guess Game.

### 2.4. Rede e volumes Docker

Os nós k3d participam de uma rede Docker. Dentro do cluster, o k3s configura
a rede Kubernetes para Pods e Services. O Kubernetes pode provisionar
armazenamento para o PostgreSQL por meio da StorageClass `local-path`.

Os dados do PVC dependem do armazenamento do ambiente k3s/k3d. Parar o
cluster não é o mesmo que apagá-lo, mas **não há garantia de recuperação
após excluir o cluster ou seus volumes**. Faça backup antes de operações
destrutivas.

## 3. Pré-requisitos

Antes de criar um cluster, é necessário:

1. Um Docker Engine em execução, capaz de executar containers Linux.
2. O executável `k3d`.
3. `kubectl` compatível com a versão do Kubernetes do cluster.
4. Helm para instalar o chart do Guess Game.
5. Acesso à internet para baixar imagens públicas, salvo se já estiverem
   disponíveis no ambiente do cluster.
6. Memória, CPU e espaço em disco suficientes para os nós e a aplicação.

O k3d v5 requer Docker 20.10.5 ou superior segundo a documentação oficial;
consulte a versão específica do k3d escolhido e os requisitos da OVA do
curso. Em Windows ou macOS, o Docker normalmente executa os containers Linux
em uma máquina virtual ou ambiente equivalente.

```bash
docker version
k3d version
kubectl version --client
helm version
```

Saída **ilustrativa**, resumida:

```text
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
Client Version: v1.31.5
```

Se `docker version` mostrar apenas informações do cliente e informar erro
ao acessar o servidor, inicie ou configure o Docker antes de prosseguir. O
`k3d version` mostra a versão padrão do k3s para **aquela versão do k3d**;
um cluster criado com imagem explicitamente diferente pode usar outra versão.

O cliente `kubectl` deve ser compatível com o API server. As instruções e a
regra de diferença de versão estão no [guia do kubectl](kubectl.md).

## 4. Como instalar k3d

Para a sequência completa de preparação do Docker, Git, k3d, kubectl e
Helm, consulte também [Configurar as ferramentas](../guia_do_usuario.md#11-configurar-as-ferramentas).
Instale o k3d apenas se ele estiver ausente ou for incompatível com o
ambiente; não é necessário repetir o download a cada execução.

Primeiro, confirme se o k3d já está instalado:

```bash
k3d version
```

Na OVA do curso, verifique a instalação existente antes de instalar outra.
Consulte também a [página oficial de instalação](https://k3d.io/stable/#installation)
e as [releases oficiais](https://github.com/k3d-io/k3d/releases).

Os exemplos de download abaixo usam **v5.8.3**, versão utilizada no teste
local deste projeto. Não significa que a OVA precise ser substituída ou
atualizada; confira primeiro compatibilidade e instruções do curso.

### 4.1. Windows: binário oficial no PowerShell

Exemplo para **Windows amd64**. Se a arquitetura for diferente, escolha o
arquivo apropriado da release oficial. O procedimento cria um diretório
próprio para evitar sobrescrever uma instalação existente:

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

Se o diretório já existir, escolha outro; não sobrescreva arquivos existentes.
Cole o bloco completo: ele compara o SHA-256 com a lista oficial antes de
executar o binário. Se algum download ou a verificação falhar, não execute o
arquivo parcial; investigue a conexão e tente em outro diretório.

Saída **ilustrativa**:

```text
Checksum SHA-256 confirmado.
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
```

O checksum detecta divergência em relação à lista obtida; baixe ambos de
fontes oficiais confiáveis. Para usar `k3d` sem `.\` apenas no terminal
atual:

```powershell
$env:Path = "$(Join-Path $HOME 'k3d-v5.8.3');$env:Path"
Get-Command k3d
k3d version
```

Se escolheu outro diretório, substitua o caminho no comando pelo utilizado.
Em um novo terminal, essa mudança temporária deixa de valer. Para instalação
persistente, siga a documentação oficial e as políticas do computador.
Instaladores como Chocolatey ou Scoop também são documentados oficialmente,
mas podem instalar outra versão e alterar o sistema.

### 4.2. Linux: binário oficial

Exemplo para **Linux amd64**, usando um diretório novo:

```bash
VERSAO=v5.8.3
PASTA="$(mktemp -d)"
cd "$PASTA"
curl -fLO "https://github.com/k3d-io/k3d/releases/download/$VERSAO/k3d-linux-amd64"
curl -fLO "https://github.com/k3d-io/k3d/releases/download/$VERSAO/checksums.txt"
```

Confirme que os downloads concluíram sem erros. A lista da release
`v5.8.3` usa o prefixo `_dist/`; o comando seguinte o remove **somente na
linha de verificação**, para comparar com o arquivo baixado:

```bash
grep '  _dist/k3d-linux-amd64$' checksums.txt | sed 's|  _dist/|  |' | sha256sum --check
```

Saída **ilustrativa**:

```text
k3d-linux-amd64: OK
```

Se não houver exatamente a entrada esperada ou se a verificação falhar, não
execute o arquivo. Após confirmar o checksum:

```bash
chmod +x ./k3d-linux-amd64
./k3d-linux-amd64 version
```

Esse procedimento não altera o PATH. Para uma instalação persistente, siga a
documentação oficial e não sobrescreva um binário existente sem autorização.
No restante do guia, `k3d` pressupõe que o executável está no PATH; sem
isso, utilize o caminho do binário que acabou de verificar.

### 4.3. macOS

A documentação oficial apresenta instalação com Homebrew:

```bash
brew install k3d
k3d version
```

Esse comando altera a instalação do computador e pode instalar versão
diferente da testada. Consulte a
[documentação oficial](https://k3d.io/stable/#installation) e as releases
para opções adequadas à arquitetura e à versão desejada.

## 5. Ajuda e sintaxe

```bash
k3d --help
k3d cluster --help
k3d cluster create --help
k3d kubeconfig --help
```

Trecho **ilustrativo** de `k3d --help`:

```text
Available Commands:
  cluster      Manage cluster(s)
  config       Work with config file(s)
  image        Handle container images.
  kubeconfig   Manage kubeconfig(s)
  node         Manage node(s)
  registry     Manage registry/registries
  version      Show k3d and default k3s version
```

Consulte sempre a ajuda da versão instalada: flags e comportamento podem
mudar. De forma geral:

```text
k3d GRUPO SUBCOMANDO [NOME] [OPÇÕES]
```

Por exemplo, em `k3d cluster list`, `cluster` seleciona o grupo e `list`
consulta os clusters k3d visíveis ao Docker utilizado.

## 6. Principais comandos de consulta

### 6.1. Versão: `k3d version`

```bash
k3d version
```

Saída **ilustrativa**:

```text
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
```

Para a versão efetiva do Kubernetes **de um cluster acessível**, use
`kubectl version` e `kubectl get nodes`; a versão padrão exibida pelo k3d
não substitui essa verificação.

### 6.2. Listar clusters: `k3d cluster list`

```bash
k3d cluster list
```

Saída **ilustrativa**:

```text
NAME        SERVERS   AGENTS   LOADBALANCER
guessgame-lab  1/1     1/1      true
```

As colunas mostram nome, quantidade de servidores e agentes em execução em
relação ao total e presença do load balancer do k3d. Elas não informam se o
frontend e o backend estão saudáveis.

### 6.3. Listar nós: `k3d node list`

```bash
k3d node list
```

Saída **ilustrativa**:

```text
NAME                     ROLE           CLUSTER     STATUS
k3d-guessgame-lab-agent-0    agent          guessgame-lab   running
k3d-guessgame-lab-server-0   server         guessgame-lab   running
k3d-guessgame-lab-serverlb   loadbalancer   guessgame-lab   running
```

O comando lista os nós e auxiliares k3d conhecidos. Para verificar a visão
do Kubernetes, use:

```bash
kubectl config current-context
kubectl get nodes -o wide
```

O contexto deve apontar para o cluster desejado. Um container `running` no
Docker não garante, sozinho, que o nó Kubernetes esteja `Ready`.

### 6.4. Listar registries locais

```bash
k3d registry list
```

Saída **ilustrativa**, sem registries k3d:

```text
NAME   ROLE   CLUSTER   STATUS
```

Um registry local é opcional e não é utilizado para a entrega do Guess Game:
o frontend e o backend usam imagens públicas no Docker Hub do aluno, e o
PostgreSQL usa a imagem oficial `postgres:16-alpine`.

## 7. Criar e acessar um cluster para o Guess Game

### 7.1. Antes de criar

Verifique o Docker e liste os clusters existentes:

```bash
docker version
k3d cluster list
kubectl config get-contexts
```

O nome padrão e único nos exemplos é `guessgame-lab`. Se ele já existir,
selecione seu contexto e **não crie outro cluster**. Não apague clusters
existentes sem autorização.

### 7.2. `k3d cluster create`

Em um ambiente próprio e autorizado, crie o cluster indicado no README:

```bash
k3d cluster create guessgame-lab --servers 1 --agents 1
```

O comando **cria recursos Docker e altera o ambiente**:

- `guessgame-lab`: nome padrão do cluster.
- `--servers 1`: cria um nó servidor.
- `--agents 1`: cria um nó agente.
- Sem `--image`, o k3d usa sua versão padrão de imagem k3s.
- Na configuração usual do k3d, o kubeconfig padrão é atualizado e o
  contexto passa para o cluster criado. Isso pode ser modificado por flags.

Trecho de saída **ilustrativa**:

```text
INFO ... Creating node 'k3d-guessgame-lab-server-0'
INFO ... Creating node 'k3d-guessgame-lab-agent-0'
INFO ... Cluster 'guessgame-lab' created successfully!
```

Depois verifique:

```bash
k3d cluster list
kubectl config current-context
kubectl get nodes
```

Saída **ilustrativa**:

```text
k3d-guessgame-lab
NAME                    STATUS   ROLES                  VERSION
k3d-guessgame-lab-server-0  Ready    control-plane,master   v1.31.5+k3s1
k3d-guessgame-lab-agent-0   Ready    <none>                 v1.31.5+k3s1
```

O tempo para os nós ficarem prontos depende da máquina e do download das
imagens. Se usar uma versão de k3d ou uma imagem k3s diferente, a versão do
servidor também pode mudar.

### 7.3. Instalar o Guess Game no cluster

Depois de confirmar que o contexto é o esperado, na raiz do repositório:

```bash
helm upgrade --install guessgame ./k8s/guessgame \
  --namespace guessgame --create-namespace --wait --timeout 10m
kubectl -n guessgame get deployments,pods,services,pvc,hpa
```

No PowerShell:

```powershell
helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
kubectl -n guessgame get deployments,pods,services,pvc,hpa
```

O Helm cria os recursos Kubernetes; o k3d não interpreta o chart. O cluster
obtém as imagens prontas `igbarretoib/guessgame-backend:k8s-1.0.1`,
`igbarretoib/guessgame-frontend:k8s-1.0.0` e `postgres:16-alpine`. O
avaliador não precisa executar build ou importar imagens locais.

Saída **ilustrativa**, resumida:

```text
NAME                                 READY   UP-TO-DATE   AVAILABLE
deployment.apps/guessgame-backend    1/1     1            1
deployment.apps/guessgame-database   1/1     1            1
deployment.apps/guessgame-frontend   1/1     1            1
```

### 7.4. Acesso ao frontend sem Ingress

```bash
kubectl -n guessgame port-forward service/frontend 8080:80
```

Saída **ilustrativa**:

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

Com o comando ativo, acesse `http://localhost:8080` **na máquina em que
`kubectl` está executando**. A porta da esquerda é local; a da direita é a
porta do Service frontend. Esse método não exige Ingress, NodePort ou
Gateway API. Se o navegador estiver fora da OVA, consulte no
[guia Kubernetes](kubernetes.md) o exemplo de túnel SSH.

### 7.5. HPA no k3d

O k3d disponibiliza o cluster k3s; o **HPA é um objeto Kubernetes** criado
pelo chart, não um comando de escala do k3d. O HPA do backend usa CPU, alvo
de 50% do request, mínimo de 1 e máximo de 3 réplicas.

```bash
kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
kubectl -n guessgame get hpa
kubectl -n guessgame top pods
```

Saída **ilustrativa** do HPA:

```text
NAME                REFERENCE                      TARGETS       MINPODS   MAXPODS   REPLICAS
guessgame-backend   Deployment/guessgame-backend   cpu: 1%/50%   1         3         1
```

O Metrics Server, normalmente incluído no k3s, deve estar funcional e
fornecer métricas. `<unknown>` pode aparecer no início ou em caso de
problema. O teste de carga autorizado está na seção 8 do
[guia Kubernetes](kubernetes.md).

## 8. Kubeconfig e contexto do cluster

O kubeconfig contém dados para acesso ao API server e pode incluir
credenciais. Trate-o como sensível: não o comite, imprima em gravações de
tela ou compartilhe seu conteúdo.

### 8.1. Consulta sem alterar o contexto

```bash
kubectl config current-context
kubectl config get-contexts
```

Saída **ilustrativa**:

```text
k3d-guessgame-lab

CURRENT   NAME                CLUSTER
*         k3d-guessgame-lab   k3d-guessgame-lab
```

É possível especificar o contexto por comando:

```bash
kubectl --context k3d-guessgame-lab get nodes
```

O contexto `k3d-guessgame-lab` só existe se foi criado ou adicionado ao
kubeconfig utilizado.

### 8.2. Obter kubeconfig isolado

Em um ambiente de teste, o cluster padrão pode usar um kubeconfig isolado.
Crie-o apenas se `guessgame-lab` ainda não existir; caso já exista, pule o
comando de criação e gere/mescle apenas o kubeconfig:

```bash
k3d cluster create guessgame-lab --servers 1 --agents 1 \
  --kubeconfig-update-default=false --kubeconfig-switch-context=false
```

Esse comando **cria um novo cluster**; use-o apenas se o nome estiver livre
e houver autorização. Para salvar seu kubeconfig em um arquivo próprio:

```bash
k3d kubeconfig merge guessgame-lab --output "$HOME/guessgame-kubeconfig-lab.yaml"
```

Esse comando escreve um arquivo com credenciais: escolha um local privado,
fora do repositório, e confirme que ele não existe antes de executar. Em
Windows, execute a criação do cluster em uma linha e use um caminho
PowerShell privado adequado para `--output`. Não use `--overwrite` sobre
arquivos existentes sem conhecer as consequências.

Para selecionar o arquivo apenas no terminal atual:

```bash
export KUBECONFIG="$HOME/guessgame-kubeconfig-lab.yaml"
kubectl config current-context
kubectl get nodes
```

No PowerShell:

```powershell
$env:KUBECONFIG = 'C:\caminho\privado\guessgame-kubeconfig.yaml'
kubectl config current-context
kubectl get nodes
```

Substitua o caminho pelo local em que **você** salvou o arquivo. Quando
terminar, restaure a variável anterior ou abra outro terminal. `k3d
kubeconfig get` imprime o kubeconfig na saída padrão; evite usá-lo em
gravações e documentos, pois pode revelar credenciais.

### 8.3. Problema de endereço no Windows

Nesta execução, o k3d escolheu a porta `64588` para o load balancer. O
Windows tinha essa porta em uma faixa TCP excluída; o container aparecia
ativo, mas a porta não era publicada e o `kubectl` recebia conexão recusada.
O mapeamento de `host.docker.internal` no arquivo `hosts` também apontava
para um endereço antigo, mas alterar esse nome não corrigia a porta reservada.

Confirme as faixas excluídas e a publicação atual da porta:

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
docker port k3d-guessgame-lab-serverlb
```

Na execução com falha, `64588` pertencia à faixa excluída `64443–64642` e
`docker port` não listava um endereço/porta publicados. Não altere o
kubeconfig para apontar a uma porta que não está publicada.

A correção validada foi recriar somente o cluster `guessgame-lab`, usando
uma porta fixa e local que não estivesse excluída:

```powershell
k3d cluster delete guessgame-lab
k3d cluster create guessgame-lab --servers 1 --agents 1 --api-port 127.0.0.1:6443 --wait
kubectl config use-context k3d-guessgame-lab
docker port k3d-guessgame-lab-serverlb
kubectl get --raw=/readyz --request-timeout=10s
kubectl get nodes -o wide
```

`k3d cluster delete` remove o cluster e pode apagar seus dados; confirme
`k3d cluster list` e preserve qualquer PVC/volume necessário antes de
executá-lo. A saída validada após a recriação foi:

```text
6443/tcp -> 127.0.0.1:6443
ok
NAME                          STATUS
k3d-guessgame-lab-server-0    Ready
k3d-guessgame-lab-agent-0     Ready
```

O kubeconfig passou a usar `https://127.0.0.1:6443`. Se essa porta estiver
ocupada ou excluída em outro computador, escolha outra porta disponível e
use-a de forma consistente. Não desative a validação TLS nem altere
`server:` para um endpoint que não esteja publicado pelo load balancer.

## 9. Ciclo de vida do cluster

!!! danger "Operações alteram o ambiente"
    `start`, `stop` e `delete` atuam nos recursos Docker do cluster indicado.
    Confirme o nome com `k3d cluster list` e utilize somente clusters próprios
    e autorizados. Não utilize opções em massa como `--all` em ambiente
    compartilhado.

### 9.1. Parar: `k3d cluster stop`

```bash
k3d cluster stop guessgame-lab
```

Trecho de saída **ilustrativa**:

```text
INFO ... Stopping cluster 'guessgame-lab'
```

O cluster e suas aplicações ficam indisponíveis até serem iniciados
novamente. Parar não é o mesmo que remover o cluster; ainda assim, não é uma
estratégia de backup.

### 9.2. Iniciar: `k3d cluster start`

```bash
k3d cluster start guessgame-lab
k3d cluster list
kubectl config use-context k3d-guessgame-lab
kubectl config current-context
kubectl get nodes
```

Trecho de saída **ilustrativa**:

```text
INFO ... Starting cluster 'guessgame-lab'
NAME        SERVERS   AGENTS   LOADBALANCER
guessgame-lab  1/1     1/1      true
```

Os Pods podem precisar de tempo para ficar prontos. Verifique-os com
`kubectl -n guessgame get pods` antes de acessar o jogo.
`kubectl config use-context` seleciona o contexto existente para as próximas
consultas; confira que a saída de `current-context` é `k3d-guessgame-lab`.

### 9.3. Excluir: `k3d cluster delete`

```bash
k3d cluster delete guessgame-lab
```

Trecho de saída **ilustrativa**:

```text
INFO ... Deleting cluster 'guessgame-lab'
```

**Este comando remove o cluster indicado e pode apagar dados locais
associados.** É uma operação destrutiva: faça backup, confirme o nome e
obtenha autorização antes de executá-la. Dados em mounts externos podem ter
ciclo de vida diferente; não presuma que serão removidos ou preservados.
O comando não é necessário para instalar ou avaliar o projeto.

Se a intenção for substituir o cluster apagado, crie novamente **o mesmo
nome padrão** e confirme o contexto:

```bash
k3d cluster create guessgame-lab --servers 1 --agents 1 --wait
kubectl config use-context k3d-guessgame-lab
kubectl get nodes
```

O nome padrão e único em todos os exemplos do projeto é `guessgame-lab`.
Não execute `k3d cluster create guessgame --servers 1 --agents 1`: esse nome
não segue o padrão do roteiro e pode criar um cluster que não será usado
pelos comandos seguintes.

## 10. Nós: criar, parar e inspecionar

### 10.1. `k3d node list`

```bash
k3d node list
kubectl get nodes
```

Saída **ilustrativa** do primeiro comando:

```text
NAME                     ROLE     CLUSTER     STATUS
k3d-guessgame-lab-agent-0    agent    guessgame-lab   running
k3d-guessgame-lab-server-0   server   guessgame-lab   running
```

`k3d node list` mostra a perspectiva dos containers; `kubectl get nodes`
mostra o estado registrado no Kubernetes.

### 10.2. `k3d node create`

Em um cluster **próprio** chamado `guessgame-lab`, um exemplo de adição de agente
é:

```bash
k3d node create agente-extra --cluster guessgame-lab --role agent
```

Saída **ilustrativa**: mensagens informando a criação e inicialização do
nó. O comando cria um container adicional e consome recursos da máquina.
Confira antes com `k3d node list` se o nome está livre; depois consulte
`kubectl get nodes`. A sintaxe exata e as opções estão em
`k3d node create --help`.

Este comando é opcional e não faz parte da instalação do projeto. Aumentar
nós não substitui o HPA: o HPA ajusta **Pods**; `node create` adiciona um
**nó**.

### 10.3. `k3d node stop`, `start` e `delete`

Esses comandos afetam nós individuais. Por exemplo, em um nó extra que você
criou e pode interromper:

```bash
k3d node stop NOME_EXATO
k3d node start NOME_EXATO
```

Saída **ilustrativa**: mensagens de parada e inicialização do nó. Na prática,
confirme o **nome exato** retornado por `k3d node list`: ele pode receber
prefixos do k3d. Parar um nó pode interromper Pods e afetar dados locais.

`k3d node delete NOME_EXATO` remove um nó e pode afetar armazenamento e cargas
de trabalho. Não execute sobre nós do curso, servidores compartilhados ou
nós com dados necessários. Consulte `k3d node delete --help` antes de
qualquer planejamento de remoção.

## 11. Imagens e registries

### 11.1. Imagens públicas do Guess Game

O chart referencia imagens versionadas do frontend e backend no Docker Hub
do aluno e a imagem oficial `postgres:16-alpine`. Os nós k3s
baixam as imagens necessárias quando o runtime e a política de pull exigem.
Por isso, a entrega pode ser avaliada sem reconstruí-las.

Um `docker image ls` no host mostra imagens do Docker do host. Não se deve
presumir que todas estejam automaticamente disponíveis no containerd de cada
nó k3d.

### 11.2. `k3d image import`: alternativa de desenvolvimento

Para importar uma imagem que **já existe** no Docker local para um cluster
próprio:

```bash
k3d image import igbarretoib/guessgame-backend:k8s-1.0.1 --cluster guessgame-lab
```

Saída **ilustrativa**: mensagens de importação e conclusão. O comando
transfere dados para o cluster e consome recursos; consulte
`k3d image import --help` para as opções da versão instalada.

Esse passo é **opcional para desenvolvimento** e não substitui o requisito
da entrega: as imagens precisam estar públicas no Docker Hub, e o avaliador
não deve precisar executar build nem importá-las.

#### Windows: importar o cache por arquivo

Na validação com Windows, Docker Linux/amd64 e k3d 5.8.3, `k3d image import`
no modo padrão reportou `content digest ... not found` ao transferir a imagem
local do PostgreSQL. O caminho abaixo foi validado para arquivos exportados
com a plataforma do nó explicitada:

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
```

Depois da importação, confirme as tags em `ctr -n k8s.io images ls` nos nós
server e agent e reaplique o Helm chart. Remova apenas os dois arquivos `.tar`
depois de verificar a instalação. Este é um recurso para recuperar o
laboratório local com imagens já em cache; a entrega continua dependendo das
imagens públicas no Docker Hub para uma instalação limpa.

### 11.3. Registry local

`k3d registry create`, `list` e `delete` administram registries locais.
Criar um registry abre recursos e possivelmente portas; excluí-lo pode
remover dados. O Guess Game não precisa de registry local, portanto consulte
`k3d registry --help` antes de utilizá-lo em outro laboratório.

## 12. Portas, NodePort e Ingress

O projeto usa **port-forward**, portanto não precisa mapear uma porta da
aplicação no momento da criação do cluster.

`--api-port` controla a porta usada para acessar a **API Kubernetes**.
`--port` mapeia uma porta para um container/nó selecionado. Mapear uma porta
Docker não cria automaticamente um Service Kubernetes nem disponibiliza
uma aplicação que não esteja escutando no destino.

Ingress e NodePort são alternativas possíveis, mas exigem configuração
adicional adequada de Service, portas e, no caso de Ingress, controller e
rotas. Mesmo que o k3s forneça algum controller por padrão, **este chart não
cria Ingress**, e a avaliação documentada utiliza port-forward.

Não publique portas em todas as interfaces sem entender quem poderá acessá-las.
A documentação oficial explica as opções em
[Exposing Services](https://k3d.io/stable/usage/exposing_services/).

## 13. Arquivo de configuração k3d

Além das flags, o k3d aceita um arquivo YAML de configuração. O formato tem
versão própria e é diferente dos manifestos Kubernetes de Deployment e
Service.

Exemplo **didático** equivalente à quantidade de nós deste guia:

```yaml
apiVersion: k3d.io/v1alpha5
kind: Simple
metadata:
  name: guessgame
servers: 1
agents: 1
```

Se esse conteúdo for salvo como `cluster-k3d.yaml` em um local apropriado,
um operador autorizado pode criar um cluster novo com:

```bash
k3d cluster create --config cluster-k3d.yaml
```

O comando cria recursos reais; não o execute se o nome já estiver em uso. O
exemplo é ilustrativo: o fluxo de instalação do repositório usa as flags
mostradas na seção 7 e **não exige** um arquivo de configuração k3d. Se um
arquivo desse tipo for adicionado à entrega para criação do ambiente da
aplicação, mantenha-o em `/k8s` e revise suas opções antes de versioná-lo.
Não inclua tokens ou credenciais.

`k3d config init` gera um arquivo inicial e pode alterar o disco. Consulte
`k3d config init --help`, escolha um caminho inexistente e evite `--force`
para não sobrescrever arquivos. O formato `v1alpha5` pode evoluir; valide-o
contra a documentação da versão instalada.

## 14. Diagnóstico de problemas

| Sintoma | O que verificar |
|---|---|
| `k3d` não encontrado | Instalação, PATH e executável selecionado pelo terminal |
| Docker indisponível | `docker version`, contexto Docker e se o Engine está ativo |
| Cluster não aparece | Contexto Docker usado por `k3d`, nome e `k3d cluster list` |
| API não acessível | Estado dos nós, kubeconfig, porta publicada, rede e certificados |
| Nó não fica `Ready` | `kubectl describe node NOME`, recursos do host e logs pertinentes |
| `ImagePullBackOff` | Eventos do Pod, rede, tag e disponibilidade pública do registry |
| PVC `Pending` | StorageClass, provisionador e eventos do PVC |
| HPA `<unknown>` | Metrics Server, `kubectl top pods`, requests de CPU e tempo de coleta |
| Frontend não abre | Port-forward ativo, porta local livre e Pods prontos |

Comandos de consulta:

```bash
k3d cluster list
k3d node list
kubectl config current-context
kubectl get nodes
kubectl -n guessgame get pods,pvc,hpa
kubectl -n guessgame get events --sort-by=.lastTimestamp
```

Evite publicar kubeconfigs, tokens, Secrets, endereços internos ou logs com
dados sensíveis durante o diagnóstico.

## 15. Resultados efetivamente observados no Guess Game

Em **16/12/2026**, o projeto foi validado em um cluster local Windows com
k3d `v5.8.3` e k3s `v1.31.5-k3s1`. O cluster de teste chamava-se
`guessgame-lab` e foi criado com um servidor, um agente e kubeconfig isolado,
sem trocar o contexto padrão da máquina.

!!! note "Evidências anteriores ao reset"
    Esta seção registra uma instalação e testes anteriores. O cluster foi
    removido e recriado depois; portanto, estes resultados não indicam que a
    aplicação ou a release Helm estejam atualmente instaladas.

### 15.1. Versões e criação

O comando de versão retornou:

```text
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
```

O comando de criação usado, em uma linha no PowerShell, foi:

```powershell
k3d cluster create guessgame-lab --servers 1 --agents 1 --kubeconfig-update-default=false --kubeconfig-switch-context=false --wait
```

Trecho da saída observada:

```text
INFO ... Creating node 'k3d-guessgame-lab-server-0'
INFO ... Creating node 'k3d-guessgame-lab-agent-0'
INFO ... Cluster 'guessgame-lab' created successfully!
```

Para fins de leitura, o trecho acima substitui os marcadores de tempo e
espaçamentos dos logs por `...`; os nomes e a mensagem de conclusão foram
observados. O kubeconfig foi salvo separadamente e, nesse ambiente Windows, o
endereço de acesso foi ajustado no arquivo isolado para `127.0.0.1`, mantendo
a porta publicada pelo Docker.

### 15.2. Estado do cluster e dos nós

Saída observada de `k3d cluster list`:

```text
NAME            SERVERS   AGENTS   LOADBALANCER
guessgame-lab   1/1       1/1      true
```

Saída observada de `k3d node list`:

```text
NAME                         ROLE           CLUSTER         STATUS
k3d-guessgame-lab-agent-0    agent          guessgame-lab   running
k3d-guessgame-lab-server-0   server         guessgame-lab   running
k3d-guessgame-lab-serverlb   loadbalancer   guessgame-lab   running
k3d-guessgame-lab-tools                     guessgame-lab   running
```

Os nomes e o estado podem mudar; a presença do nó auxiliar não é garantida em
todas as operações.

### 15.3. Aplicação e escala

Após instalar o chart com Helm, os Deployments de frontend, backend e banco
ficaram prontos. Com port-forward na porta local **18080** durante o teste,
o frontend respondeu HTTP 200, `/health` retornou `ok` e uma partida criada
foi recuperada após reiniciar banco e backend.

Com um gerador de carga temporário, o HPA do backend chegou a três réplicas:

```text
replicas=1 cpu=2%
replicas=1 cpu=2%
replicas=1 cpu=132%
replicas=3 cpu=501%
```

O Pod de carga foi removido após o teste. Os resultados correspondem à
execução local no Windows descrita acima. O detalhamento e os comandos de
validação estão na seção 12 do
[guia Kubernetes](kubernetes.md).

## 16. Referências oficiais

- [k3d: visão geral, requisitos e instalação](https://k3d.io/stable/)
- [Releases oficiais do k3d](https://github.com/k3d-io/k3d/releases)
- [Comandos k3d](https://k3d.io/stable/usage/commands/)
- [Arquivos de configuração k3d](https://k3d.io/stable/usage/configfile/)
- [Exposição de Services no k3d](https://k3d.io/stable/usage/exposing_services/)
- [Arquitetura do k3s](https://docs.k3s.io/architecture)
- [Instalação do kubectl](https://kubernetes.io/docs/tasks/tools/)
