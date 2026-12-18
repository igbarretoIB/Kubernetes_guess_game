# kubectl: guia detalhado de instalação e comandos

Este guia explica o **kubectl**, a ferramenta de linha de comando usada para
consultar e administrar recursos Kubernetes. Os exemplos usam o Guess Game
instalado em um cluster **k3d**, no namespace `guessgame`.

- Para criar o cluster e instalar a aplicação, veja o
  [guia Kubernetes](kubernetes.md).
- Para entender os arquivos que definem os recursos, veja
  [Manifestos Kubernetes](manifestos.md).

!!! note "Sobre as saídas"
    Salvo indicação explícita em contrário, todas as saídas deste guia são
    **ilustrativas**. Nomes de Pods, IPs, tempos, versões, métricas e eventos
    mudam entre execuções. Elas demonstram o formato esperado; não comprovam
    que o comando foi executado no seu ambiente.

!!! warning "Antes de executar"
    Trabalhe somente em um cluster autorizado. Confirme o contexto e o
    namespace antes de comandos que alteram recursos. Em um cluster
    compartilhado, não apague recursos, não reinicie aplicações de outras
    pessoas e não altere nós sem autorização.

## 1. O que é kubectl?

`kubectl` é o cliente oficial de linha de comando do Kubernetes. Ele envia
solicitações à **API Kubernetes** para consultar ou alterar objetos, como
Pods, Deployments, Services, PVCs e HPAs.

Por exemplo, `kubectl get pods` solicita à API a lista de Pods. O comando
não é o container da aplicação nem o próprio cluster: é um **cliente**. O
acesso depende de conectividade, autenticação e autorização.

```mermaid
flowchart LR
    U["Operador"] --> K["kubectl"]
    K -->|"HTTPS + credenciais"| API["API server"]
    API --> C["Controladores Kubernetes"]
    C --> P["Pods e demais recursos"]
```

No projeto, as responsabilidades são diferentes:

| Ferramenta | Função |
|---|---|
| Docker | Executa os containers que representam os nós k3d |
| k3d | Cria e gerencia clusters k3s em containers Docker |
| k3s | Distribuição Kubernetes executada nos nós |
| Helm | Renderiza e instala o chart do Guess Game |
| kubectl | Consulta e opera os recursos pela API Kubernetes |

O Helm é o responsável recomendado pela instalação e atualização do chart;
use `kubectl` para inspeção, diagnóstico, acesso por port-forward e operações
autorizadas. Não é necessário reconstruir imagens para usar `kubectl`.

## 2. Conceitos antes dos comandos

### 2.1. Sintaxe básica

```text
kubectl [opções globais] COMANDO TIPO [NOME] [opções]
```

Exemplo:

```bash
kubectl -n guessgame get deployment guessgame-backend
```

- `kubectl`: cliente Kubernetes.
- `-n guessgame`: seleciona o namespace `guessgame`.
- `get`: solicita uma consulta.
- `deployment`: tipo do objeto.
- `guessgame-backend`: nome do objeto.

Saída **ilustrativa**:

```text
NAME                READY   UP-TO-DATE   AVAILABLE   AGE
guessgame-backend   1/1     1            1           5m
```

As opções podem aparecer em posições diferentes. Os exemplos utilizam
`-n guessgame` explicitamente para evitar que um namespace padrão inesperado
seja usado.

### 2.2. Recursos e abreviações

| Nome | Abreviação comum | Exemplo no Guess Game |
|---|---|---|
| `nodes` | `no` | Nós do cluster k3d |
| `namespaces` | `ns` | `guessgame` |
| `pods` | `po` | Pods do frontend, backend e banco |
| `deployments` | `deploy` | `guessgame-backend` |
| `replicasets` | `rs` | Conjuntos de réplicas criados pelos Deployments |
| `services` | `svc` | `frontend`, `backend`, `database` |
| `configmaps` | `cm` | Configuração NGINX |
| `secrets` | `secret` | Credenciais demonstrativas do banco |
| `persistentvolumeclaims` | `pvc` | `guessgame-database` |
| `persistentvolumes` | `pv` | Volume associado ao PVC |
| `horizontalpodautoscalers` | `hpa` | Autoscaler do backend |

`kubectl api-resources` mostra os tipos e abreviações suportados pelo cluster.
Alguns recursos, como Pods e Services, pertencem a namespaces; nós e PVs têm
escopo de cluster.

### 2.3. Kubeconfig, cluster, usuário e contexto

O **kubeconfig** informa ao `kubectl` como localizar e acessar clusters. Um
**contexto** associa cluster, identidade e, opcionalmente, namespace padrão.
O arquivo padrão costuma ser `~/.kube/config` no Linux/macOS e
`%USERPROFILE%\.kube\config` no Windows.

A variável `KUBECONFIG` pode apontar para outro arquivo; por isso, o arquivo
padrão nem sempre é o efetivamente utilizado. A criação do cluster k3d
normalmente adiciona o contexto padrão `k3d-guessgame-lab`, salvo opções
diferentes.

!!! danger "Proteja o kubeconfig"
    O arquivo pode conter certificados, tokens, referências a credenciais e
    configurações de autenticação. **Não o publique no Git**, nem compartilhe
    sua saída completa. Use apenas arquivos de origem confiável: um
    kubeconfig pode configurar plugins externos de autenticação.

## 3. Instalação do kubectl

O [guia do usuário](../guia_do_usuario.md#11-configurar-as-ferramentas)
reúne a preparação completa de Docker, Git, k3d, kubectl e Helm para
Windows e Linux/WSL. O kubectl precisa ser instalado apenas se estiver
ausente ou se a versão existente for incompatível com o cluster.

Antes de instalar, verifique se a ferramenta já está disponível:

```bash
kubectl version --client
```

Saída **ilustrativa**:

```text
Client Version: v1.31.5
Kustomize Version: v5.4.2
```

O binário e a versão mostrados dependem do `PATH`. No Windows, confira as
instalações detectadas com:

```powershell
Get-Command kubectl -All
```

Na OVA do curso, verifique primeiro as ferramentas já instaladas. Não é
necessário instalar novamente se houver um cliente compatível.

### 3.1. Compatibilidade de versões

O cliente `kubectl` deve estar, no máximo, **uma versão minor acima ou abaixo**
do API server, conforme a política oficial. Por exemplo, um cliente `v1.31`
é compatível, em termos dessa diferença, com servidores `v1.30`, `v1.31` e
`v1.32`. Em configurações com múltiplos API servers em versões diferentes,
o intervalo suportado pode ser mais restrito.

O cluster k3d validado neste projeto usou k3s `v1.31.5+k3s1`; por isso,
`kubectl v1.31.5` é um exemplo adequado para **aquele** cluster. A OVA ou
outro k3d podem usar versão diferente: verifique a versão do servidor e
escolha um cliente compatível. Não instale automaticamente a versão mais
recente presumindo compatibilidade.

```bash
kubectl version --client
kubectl version
```

O segundo comando precisa de acesso ao cluster. Exemplo **ilustrativo**:

```text
Client Version: v1.31.5
Kustomize Version: v5.4.2
Server Version: v1.31.5+k3s1
```

### 3.2. Windows: download e verificação em PowerShell

O procedimento abaixo é um **exemplo para Windows amd64** e para o servidor
`v1.31.5+k3s1` citado acima. Se o servidor ou a arquitetura forem diferentes,
escolha um binário compatível na
[documentação oficial](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/).
Não sobrescreva um `kubectl.exe` existente. O diretório abaixo é criado
especificamente para essa versão; se ele já existir, o comando interrompe.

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

Cole o bloco completo. O binário é baixado diretamente da fonte oficial,
com até três tentativas em caso de falha. O checksum da mesma versão é
comparado antes da execução. Se o download ou a verificação falhar, não
execute o arquivo parcial: investigue a conexão e tente em outro diretório.

Saída **ilustrativa**:

```text
Checksum SHA-256 confirmado.
Client Version: v1.31.5
```

No teste em Windows, uma tentativa de download apresentou falha de
descriptografia; em outra execução, o download, a comparação do SHA-256 e
`kubectl version --client` foram concluídos. Falhas de conexão podem exigir
nova tentativa mesmo com este método.

O checksum ajuda a detectar corrupção ou alteração no download; obtenha
binário e checksum de fontes oficiais confiáveis. Para usar esse executável
sem `.\` **somente na sessão atual**, acrescente sua pasta ao início do PATH:

```powershell
$env:Path = "$(Join-Path $HOME 'kubectl-v1.31.5');$env:Path"
Get-Command kubectl
kubectl version --client
```

Se escolheu outro diretório, substitua o caminho no comando pelo utilizado.
Abra um novo terminal para voltar ao PATH anterior. Para uma instalação
persistente, siga a documentação oficial e as políticas do computador;
considere possíveis instalações do Docker Desktop ou Rancher Desktop que
também adicionam `kubectl` ao PATH.

Alternativamente, a documentação oficial apresenta:

```powershell
winget install -e --id Kubernetes.kubectl
```

Esse comando altera a instalação do computador e pode fornecer uma versão
diferente da necessária: confira a compatibilidade antes de usá-lo.

### 3.3. Linux: download e verificação

Exemplo para **Linux amd64**, versão `v1.31.5`, adequado apenas quando
compatível com o servidor. Para ARM64, altere a arquitetura conforme a
[documentação oficial](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/).
O exemplo cria um diretório temporário novo, sem sobrescrever outro binário:

```bash
VERSAO=v1.31.5
PASTA="$(mktemp -d)"
cd "$PASTA"
curl -fLO "https://dl.k8s.io/release/$VERSAO/bin/linux/amd64/kubectl"
curl -fLO "https://dl.k8s.io/release/$VERSAO/bin/linux/amd64/kubectl.sha256"
```

Confirme que os downloads concluíram sem erros e verifique o checksum:

```bash
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Saída **ilustrativa**:

```text
kubectl: OK
```

Se a verificação falhar, **não execute** o binário. Se estiver correta:

```bash
chmod +x ./kubectl
./kubectl version --client
export PATH="$PASTA:$PATH"
kubectl version --client
```

Essa alteração do PATH vale apenas para o shell atual. Para instalação
persistente, siga as instruções oficiais e evite sobrescrever instalações
existentes sem autorização. Ao terminar, o diretório criado por `mktemp`
pode ser removido pelo proprietário depois de confirmar seu caminho; sua
remoção também remove esse binário.

### 3.4. macOS

No macOS, a documentação oficial oferece binários para Intel (`amd64`) e
Apple Silicon (`arm64`), verificação de SHA-256 e instalação via Homebrew.
Consulte [Instalar kubectl no macOS](https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/).
Após instalar uma versão compatível:

```bash
kubectl version --client
```

Exemplo **ilustrativo**: `Client Version: v1.31.5`.

## 4. Ajuda e descoberta da API

### 4.1. `kubectl help`

```bash
kubectl help
kubectl get --help
kubectl logs --help
```

Saída **ilustrativa**, resumida:

```text
Basic Commands:
  create        Create a resource from a file or from stdin
  get           Display one or many resources
  describe      Show details of a specific resource or group of resources
```

Use a ajuda da versão instalada: opções e recursos podem variar.

### 4.2. `api-resources` e `api-versions`

```bash
kubectl api-resources
kubectl api-versions
```

Trecho **ilustrativo**:

```text
NAME          SHORTNAMES   APIVERSION        NAMESPACED   KIND
pods          po           v1                true         Pod
deployments   deploy       apps/v1           true         Deployment
nodes         no           v1                false        Node
```

`NAMESPACED` informa se o objeto pertence a um namespace. `api-versions`
lista versões de APIs disponíveis no cluster.

Trecho **ilustrativo** de `kubectl api-versions`:

```text
apps/v1
autoscaling/v2
v1
```

### 4.3. `explain`

```bash
kubectl explain deployment.spec.template
```

Saída **ilustrativa**, resumida:

```text
KIND:       Deployment
VERSION:    apps/v1
FIELD:      template <PodTemplateSpec>
```

`explain` consulta a descrição dos campos de um recurso. Ele ajuda a entender
manifests, mas não garante que uma combinação de valores funcione.

## 5. Contexto, acesso e namespaces

### 5.1. `config current-context` e `config get-contexts`

```bash
kubectl config current-context
kubectl config get-contexts
```

Saída **ilustrativa**:

```text
k3d-guessgame-lab

CURRENT   NAME                CLUSTER             AUTHINFO                 NAMESPACE
*         k3d-guessgame-lab   k3d-guessgame-lab   admin@k3d-guessgame-lab
```

Os nomes e o namespace dependem do kubeconfig. Um asterisco identifica o
contexto atual. Você pode consultar outro contexto sem mudar o padrão:

```bash
kubectl --context k3d-guessgame-lab -n guessgame get pods
```

Altere o contexto padrão **somente se tiver certeza** do destino:

```bash
kubectl config use-context k3d-guessgame-lab
```

Saída **ilustrativa**: `Switched to context "k3d-guessgame-lab".`
Essa alteração modifica o kubeconfig; não cria um cluster.

### 5.2. `cluster-info` e `get nodes`

```bash
kubectl cluster-info
kubectl get nodes -o wide
```

Saída **ilustrativa**, com endereço omitido:

```text
Kubernetes control plane is running at https://ENDERECO_DO_CLUSTER

NAME                         STATUS   ROLES                  VERSION
k3d-guessgame-lab-server-0   Ready    control-plane,master   v1.31.5+k3s1
k3d-guessgame-lab-agent-0    Ready    <none>                 v1.31.5+k3s1
```

`Ready` indica a condição informada pelo nó; não garante que todas as
aplicações estejam saudáveis. Não publique endereços internos nem detalhes
do cluster sem avaliar a exposição.

### 5.3. `get namespaces`

```bash
kubectl get namespaces
```

Saída **ilustrativa**:

```text
NAME          STATUS   AGE
default       Active   10m
guessgame     Active   5m
kube-system   Active   10m
```

O namespace do projeto é criado durante a instalação Helm com
`--create-namespace`. `-n guessgame` escolhe esse namespace para o comando,
sem alterar o padrão do contexto.

### 5.4. `auth can-i`

```bash
kubectl -n guessgame auth can-i get pods
```

Saída **ilustrativa**:

```text
yes
```

`yes` ou `no` indica se a identidade atual está autorizada para a ação
consultada, conforme a avaliação de autorização do cluster. Isso não prova
que o objeto existe nem que a aplicação funciona.

## 6. Listar e consultar recursos com `get`

### 6.1. Listar Pods

```bash
kubectl -n guessgame get pods
```

Saída **ilustrativa**:

```text
NAME                                  READY   STATUS    RESTARTS   AGE
guessgame-backend-7b6df5c9b9-abcde    1/1     Running   0          5m
guessgame-database-6df9bcf9c-fghij    1/1     Running   0          5m
guessgame-frontend-8c76f766d-klmno    1/1     Running   0          5m
```

O sufixo do nome de cada Pod é variável. `READY 1/1` indica um container
pronto de um total de um. `Running` não substitui testes funcionais.

### 6.2. Listar Deployments, Services, PVC e HPA

```bash
kubectl -n guessgame get deployments,services,pvc,hpa
```

Trecho **ilustrativo**:

```text
NAME                                 READY   UP-TO-DATE   AVAILABLE
deployment.apps/guessgame-backend    1/1     1            1
deployment.apps/guessgame-database   1/1     1            1
deployment.apps/guessgame-frontend   1/1     1            1

NAME               TYPE        CLUSTER-IP      PORT(S)
service/backend    ClusterIP   10.43.94.4      5000/TCP
service/database   ClusterIP   10.43.105.13    5432/TCP
service/frontend   ClusterIP   10.43.142.214   80/TCP

NAME                                       STATUS   CAPACITY
persistentvolumeclaim/guessgame-database   Bound    1Gi

NAME                                                    TARGETS       MINPODS   MAXPODS   REPLICAS
horizontalpodautoscaler.autoscaling/guessgame-backend   cpu: 1%/50%   1         3         1
```

O formato e as colunas podem variar por versão. `Bound` indica vínculo do
PVC a um volume; não comprova existência de backup.

### 6.3. Saída ampla, YAML, JSON e watch

```bash
kubectl -n guessgame get pods -o wide
kubectl -n guessgame get service frontend -o yaml
kubectl -n guessgame get service frontend -o json
kubectl -n guessgame get pods -w
```

Trecho **ilustrativo** de `-o wide`:

```text
NAME                                 READY   STATUS    IP          NODE
guessgame-backend-7b6df5c9b9-abcde   1/1     Running   10.42.1.8   k3d-guessgame-lab-agent-0
```

`-o yaml` e `-o json` mostram a representação retornada pela API; `-w`
acompanha alterações até Ctrl+C. Não use essas saídas para compartilhar
Secrets ou dados sensíveis.

Trechos **ilustrativos** dos formatos para `service frontend`, omitindo
campos gerados pelo servidor:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: guessgame
spec:
  type: ClusterIP
```

```json
{
  "apiVersion": "v1",
  "kind": "Service",
  "metadata": {"name": "frontend", "namespace": "guessgame"}
}
```

### 6.4. Labels e seletores

```bash
kubectl -n guessgame get pods --show-labels
kubectl -n guessgame get pods -l app=guessgame-backend
```

Saída **ilustrativa**:

```text
NAME                                 READY   STATUS    RESTARTS   AGE
guessgame-backend-7b6df5c9b9-abcde   1/1     Running   0          5m
```

O seletor `-l` filtra pela label usada pelo Service do backend. Sem Pods
correspondentes, verifique labels, Deployment e namespace.

### 6.5. JSONPath para extrair um campo

```bash
kubectl -n guessgame get deployment guessgame-frontend -o jsonpath='{.spec.replicas}'
```

Saída **ilustrativa**:

```text
1
```

JSONPath extrai campos da resposta. O resultado pode ser impresso sem quebra
de linha. No PowerShell, a interpretação de aspas depende do terminal; se
necessário, consulte `kubectl get --help`.

## 7. Diagnóstico: `describe`, `events` e `logs`

### 7.1. `describe`

Primeiro, liste os Pods; depois substitua `NOME_DO_POD` pelo nome real:

```bash
kubectl -n guessgame get pods
kubectl -n guessgame describe pod NOME_DO_POD
```

Trecho **ilustrativo**:

```text
Name:         guessgame-backend-7b6df5c9b9-abcde
Namespace:    guessgame
Status:       Running
Events:       <none>
```

`describe` reúne informações como nó, imagem, sondas, condições e eventos.
Para um Pod `Pending`, procure mensagens `FailedScheduling`; para falha de
imagem, procure eventos `Failed` ou `BackOff`.

Também é possível investigar outros tipos:

```bash
kubectl -n guessgame describe service backend
kubectl -n guessgame describe pvc guessgame-database
kubectl -n guessgame describe hpa guessgame-backend
```

Trecho **ilustrativo** de um HPA:

```text
Reference:    Deployment/guessgame-backend
Min replicas: 1
Max replicas: 3
```

### 7.2. Eventos

```bash
kubectl -n guessgame get events --sort-by=.lastTimestamp
```

Trecho **ilustrativo**:

```text
LAST SEEN   TYPE     REASON    OBJECT                       MESSAGE
2m          Normal   Started   pod/guessgame-frontend-...   Started container frontend
```

Eventos ajudam a entender o que ocorreu, mas não são histórico permanente e
podem expirar. Verifique também `describe` e logs.

### 7.3. Logs atuais e anteriores

```bash
kubectl -n guessgame logs deployment/guessgame-backend --tail=20
```

Saída **ilustrativa**:

```text
 * Serving Flask app 'run.py'
 * Running on http://0.0.0.0:5000
```

Para acompanhar novas linhas em tempo real:

```bash
kubectl -n guessgame logs -f deployment/guessgame-backend --tail=20
```

Interrompa com Ctrl+C. Quando existe mais de um Pod, o comando acima seleciona
um deles; para investigar uma réplica específica, utilize seu nome:

```bash
kubectl -n guessgame logs NOME_DO_POD --tail=100
kubectl -n guessgame logs NOME_DO_POD --previous
```

`--previous` exige que exista uma instância anterior do container no mesmo
Pod; caso contrário, retornará erro. Se houver mais de um container no Pod,
informe `-c NOME_DO_CONTAINER`. Não compartilhe logs sem verificar se contêm
informações sensíveis.

Exemplo **ilustrativo** quando não há container anterior:

```text
Error from server (BadRequest): previous terminated container not found
```

### 7.4. `wait` e `rollout status`

```bash
kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=5m
kubectl -n guessgame wait --for=condition=available deployment/guessgame-frontend --timeout=5m
```

Saída **ilustrativa**:

```text
deployment "guessgame-backend" successfully rolled out
deployment.apps/guessgame-frontend condition met
```

`rollout status` acompanha a implantação; `wait` aguarda uma condição. Ambos
podem expirar ou retornar erro. Um rollout concluído não substitui um teste
de criação e recuperação de partida.

## 8. Rede e acesso à aplicação

### 8.1. `port-forward`

```bash
kubectl -n guessgame port-forward service/frontend 8080:80
```

Saída **ilustrativa**:

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

Abra `http://localhost:8080` **na máquina em que o kubectl foi executado**.
Mantenha o comando ativo; Ctrl+C encerra o túnel. A primeira porta é local e
a segunda é a porta do Service. Se 8080 estiver ocupada:

```bash
kubectl -n guessgame port-forward service/frontend 8082:80
```

Acesse então `http://localhost:8082`. O `kubectl` seleciona um Pod para
estabelecer o túnel; se esse Pod desaparecer, pode ser necessário iniciar
novamente o port-forward. O comando não cria um Ingress ou publicação
permanente.

Se o kubectl estiver na OVA e o navegador em outra máquina, `localhost`
refere-se à OVA. Consulte o [guia Kubernetes](kubernetes.md) para o exemplo
de túnel SSH. Não altere o endereço de escuta para expor a porta na rede sem
avaliar autorização e segurança.

### 8.2. Verificar Services e EndpointSlices

```bash
kubectl -n guessgame get services
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=backend
```

Saída **ilustrativa**, resumida:

```text
NAME       TYPE        CLUSTER-IP      PORT(S)
backend    ClusterIP   10.43.94.4      5000/TCP
database   ClusterIP   10.43.105.13    5432/TCP
frontend   ClusterIP   10.43.142.214   80/TCP

NAME            ADDRESSTYPE   PORTS   ENDPOINTS
backend-abcde   IPv4          5000    10.42.1.8
```

Os endereços são atribuídos pelo cluster. EndpointSlices mostram endpoints
associados ao Service; examine readiness e labels quando estiverem ausentes.

## 9. Métricas e autoscaling

### 9.1. `top`

```bash
kubectl top nodes
kubectl -n guessgame top pods
```

Saída **ilustrativa** de Pods:

```text
NAME                                  CPU(cores)   MEMORY(bytes)
guessgame-backend-7b6df5c9b9-abcde    15m          38Mi
guessgame-database-6df9bcf9c-fghij    6m           32Mi
guessgame-frontend-8c76f766d-klmno    1m           12Mi
```

Saída **ilustrativa** de `kubectl top nodes`:

```text
NAME                    CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
k3d-guessgame-lab-agent-0   120m         3%     450Mi           8%
```

`top` depende da API de métricas, normalmente fornecida pelo Metrics Server.
Métricas podem demorar a aparecer após iniciar Pods ou o cluster.

### 9.2. Inspecionar HPA

```bash
kubectl -n guessgame get hpa
kubectl -n guessgame describe hpa guessgame-backend
```

Saída **ilustrativa**:

```text
NAME                REFERENCE                      TARGETS       MINPODS   MAXPODS   REPLICAS
guessgame-backend   Deployment/guessgame-backend   cpu: 1%/50%   1         3         1
```

O HPA do Guess Game ajusta as réplicas do backend entre 1 e 3 com alvo de CPU
de 50% do request. `<unknown>` pode indicar coleta inicial ou problema nas
métricas. Para teste de carga autorizado, siga a seção 8 do
[guia Kubernetes](kubernetes.md).

## 10. Executar comandos e copiar arquivos

### 10.1. `exec`

`exec` inicia um comando **dentro de um container**. Mesmo sendo uma
ferramenta de diagnóstico, pode alterar dados se o comando executado alterar
arquivos ou banco; execute apenas comandos autorizados.

Exemplo que verifica a prontidão do PostgreSQL sem imprimir a senha:

```bash
kubectl -n guessgame exec deployment/guessgame-database -- pg_isready -U guessuser -d guessgame
```

Saída **ilustrativa**:

```text
/var/run/postgresql:5432 - accepting connections
```

O `--` separa as opções do kubectl do comando executado no container. Os
valores de usuário e banco acima são os padrões demonstrativos do chart; se
forem alterados, use os valores configurados. `pg_isready` não comprova, por
si só, que a criação e consulta de uma partida funcionam.

Para abrir um shell interativo em um Pod autorizado:

```bash
kubectl -n guessgame exec -it NOME_DO_POD -- sh
```

Prompt **ilustrativo**: `/ #`. Use `exit` para sair. A imagem precisa conter
`sh`; não há garantia de que todo container possua um shell. Não modifique
arquivos da aplicação como forma permanente de configuração: mudanças no
container podem desaparecer ao substituir o Pod.

### 10.2. `cp`

`kubectl cp` transfere arquivos entre a máquina e um container. Exemplo
**somente para um arquivo de teste sem dados sensíveis**, existente em um
Pod que você administra:

```bash
kubectl -n guessgame cp NOME_DO_POD:/tmp/exemplo.txt ./exemplo.txt
```

Em caso de sucesso, o comando pode não imprimir saída. Ele depende de `tar`
no container e sobrescritas ou permissões devem ser verificadas antes da
cópia. Esse comando não cria `/tmp/exemplo.txt`; substitua o nome do Pod e
utilize apenas um arquivo de teste que realmente exista. No Windows, use um
caminho local adequado ao seu terminal.

## 11. Comandos que alteram recursos

!!! danger "Operações com efeito real"
    Os comandos desta seção podem alterar, reiniciar ou remover recursos.
    Execute-os apenas no **seu ambiente de laboratório**, com autorização,
    após confirmar contexto, namespace e consequências. Não execute
    `delete` sobre PVCs ou o cluster quando precisar preservar dados.

### 11.1. `apply` e `create`

`kubectl apply -f ARQUIVO.yaml` cria ou atualiza objetos descritos em um
manifesto Kubernetes já renderizado. `kubectl create -f ARQUIVO.yaml`
solicita criação e normalmente falha se o objeto já existir.

Exemplo **genérico**, para um manifesto independente e autorizado, não para
os templates Helm deste projeto:

```bash
kubectl -n laboratorio apply -f recurso.yaml
```

Saída **ilustrativa**:

```text
configmap/exemplo created
```

O arquivo e o namespace `laboratorio` são exemplos e não são fornecidos pelo
Guess Game. Para este projeto, use `helm upgrade --install` conforme o guia:
aplicar templates Helm diretamente falha por conter `{{ ... }}`, e gerenciar
os mesmos objetos simultaneamente com Helm e `kubectl apply` pode causar
divergências.

Para comparar um **manifesto Kubernetes renderizado e não sensível** com os
objetos existentes, sem aplicá-lo:

```bash
kubectl -n laboratorio diff -f recurso.yaml
```

Saída **ilustrativa**, resumida:

```diff
-  exemplo: antigo
+  exemplo: novo
```

O comando exige acesso e autorização no cluster. A saída pode incluir valores
do manifesto ou do objeto existente: não a compartilhe se houver dados
sensíveis. O código de saída pode indicar que há diferenças; consulte
`kubectl diff --help`. Essa comparação também não instala o chart.

Como exemplo de `create` **sem criar efetivamente um objeto**, gere um
ConfigMap temporário apenas na saída:

```bash
kubectl create configmap exemplo --from-literal=mensagem=teste --dry-run=client -o yaml
```

Saída **ilustrativa**, resumida:

```yaml
apiVersion: v1
data:
  mensagem: teste
kind: ConfigMap
metadata:
  name: exemplo
```

`--dry-run=client` calcula a saída no cliente sem criar o ConfigMap na API.
Em contraste, `--dry-run=server` envia a solicitação para validação no
servidor sem persistir o objeto, exigindo acesso e autorização apropriados.

### 11.2. `rollout restart`

Em um laboratório próprio, este comando solicita a substituição controlada
dos Pods do frontend:

```bash
kubectl -n guessgame rollout restart deployment/guessgame-frontend
kubectl -n guessgame rollout status deployment/guessgame-frontend --timeout=5m
```

Saída **ilustrativa**:

```text
deployment.apps/guessgame-frontend restarted
deployment "guessgame-frontend" successfully rolled out
```

Pode haver interrupção, especialmente com uma única réplica. O comando não
reconstrói a imagem. Use-o, por exemplo, após uma atualização planejada do
ConfigMap NGINX montado com `subPath`, se autorizado.

### 11.3. `scale`

Um Deployment sem autoscaler pode ter escala alterada manualmente. Exemplo
**genérico**, para um Deployment `exemplo` existente em um laboratório:

```bash
kubectl -n laboratorio scale deployment/exemplo --replicas=2
```

Saída **ilustrativa**: `deployment.apps/exemplo scaled`.

O backend do Guess Game **é controlado pelo HPA**: uma alteração manual de
réplicas pode ser posteriormente substituída pelo autoscaler. Para mudar
permanentemente seus limites, ajuste os valores do chart e aplique uma
atualização Helm autorizada; não use `scale` como configuração definitiva.

### 11.4. `edit`, `patch` e `set image`

Esses comandos alteram objetos existentes. Os exemplos seguintes usam
`laboratorio` e `exemplo`, que **não são criados pelo Guess Game**. Só os use
se tiver criado esses recursos em um laboratório próprio e entendido os
efeitos:

```bash
kubectl -n laboratorio edit configmap exemplo
kubectl -n laboratorio patch configmap exemplo --type=merge -p '{"data":{"mensagem":"teste"}}'
kubectl -n laboratorio set image deployment/exemplo app=IMAGEM:TAG
```

Saídas **ilustrativas**, respectivamente:

```text
configmap/exemplo edited
configmap/exemplo patched
deployment.apps/exemplo image updated
```

`edit` abre o editor configurado e envia as alterações salvas. `patch` altera
parte do objeto; a sintaxe de aspas apresentada é para shell Linux e pode
precisar de ajuste no PowerShell. `set image` altera a imagem do container
nomeado, que neste exemplo seria `app`; substitua `IMAGEM:TAG` por uma
imagem autorizada. Alterar a imagem de um Deployment pode iniciar rollout.

Evite usar esses comandos como mecanismo permanente para alterar objetos
administrados pelo Helm: uma atualização do release pode sobrescrever as
mudanças. Para o Guess Game, altere os valores ou templates do chart e use
uma atualização Helm planejada.

### 11.5. Histórico e reversão de rollout

Para consultar o histórico do frontend, sem alterar a aplicação:

```bash
kubectl -n guessgame rollout history deployment/guessgame-frontend
```

Saída **ilustrativa**:

```text
deployment.apps/guessgame-frontend
REVISION  CHANGE-CAUSE
1         <none>
```

`kubectl rollout undo deployment/NOME` solicita uma reversão e **altera** o
recurso; depende de haver revisão adequada no histórico. Em recursos
gerenciados pelo Helm, uma reversão direta pode divergir do estado registrado
no release. Prefira planejar a reversão com Helm e não a execute em ambiente
compartilhado sem autorização.

### 11.6. `label` e `annotate`

Labels identificam e podem selecionar recursos; annotations armazenam outros
metadados. Exemplos de alteração em um ConfigMap de laboratório próprio:

```bash
kubectl -n laboratorio label configmap exemplo ambiente=teste
kubectl -n laboratorio annotate configmap exemplo descricao=demonstracao
```

Saída **ilustrativa**:

```text
configmap/exemplo labeled
configmap/exemplo annotated
```

Alterar labels de Pods ou seletores dos recursos do Guess Game pode afetar
Services e controladores. Não modifique labels de produção nem recursos do
release sem compreender o efeito e coordenar a mudança no chart.

### 11.7. `run`

`kubectl run` pode criar um Pod. Um uso do projeto é o gerador de carga
temporário mostrado na seção 8 do [guia Kubernetes](kubernetes.md). O comando
cria carga real e consome recursos do cluster; use-o apenas no laboratório
autorizado e remova somente o Pod de teste depois.

Uma alternativa **sem criação**, que apenas gera YAML localmente:

```bash
kubectl run exemplo --image=busybox:1.36 --restart=Never --dry-run=client -o yaml
```

Saída **ilustrativa**, resumida:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: exemplo
spec:
  containers:
  - image: busybox:1.36
    name: exemplo
```

### 11.8. `cordon`, `drain` e `uncordon`

Esses comandos administram **nós**, não apenas a aplicação. `cordon` marca um
nó como não agendável para novos Pods; `drain` também tenta remover cargas do
nó, respeitando as condições e opções aplicáveis; `uncordon` volta a
permitir agendamento. Eles podem afetar várias aplicações e volumes, portanto
não são necessários para instalar ou avaliar o Guess Game.

Para consultar a sintaxe **sem alterar o cluster**:

```bash
kubectl cordon --help
kubectl drain --help
kubectl uncordon --help
```

Trecho **ilustrativo** de ajuda: `Mark node as unschedulable`.
Somente um administrador autorizado deve planejar e executar manutenção de
nós.

### 11.9. `delete`

`delete` remove objetos. Depois de criar o Pod de carga `gerador-carga`
conforme a seção 8 do guia Kubernetes, o proprietário pode remover **esse
Pod específico**:

```bash
kubectl -n guessgame delete pod gerador-carga
```

Saída **ilustrativa**: `pod "gerador-carga" deleted`.

Não execute esse comando se o Pod não for o seu teste. Um Pod pertencente a
um Deployment pode ser recriado por seu controlador. A exclusão de PVCs,
volumes, namespaces ou clusters pode apagar dados e exige planejamento e
backup: não a utilize como limpeza genérica.

## 12. Sequência de diagnóstico do Guess Game

Após instalar o chart, a sequência abaixo usa comandos de consulta. Verifique
cada etapa antes de prosseguir:

```bash
kubectl config current-context
kubectl get nodes
kubectl -n guessgame get deployments,pods,services,pvc,hpa
kubectl -n guessgame get events --sort-by=.lastTimestamp
kubectl -n guessgame logs deployment/guessgame-backend --tail=50
```

Resultados a observar:

1. O contexto aponta para o cluster pretendido.
2. Os nós estão `Ready`.
3. Os Deployments apresentam réplicas disponíveis e os Pods ficam prontos.
4. O PVC está `Bound` e os Services internos existem.
5. Os eventos e logs não mostram falhas persistentes.
6. O HPA recebe métricas após o tempo de coleta.
7. Abra o port-forward e teste a interface e uma partida, como descrito no
   [guia Kubernetes](kubernetes.md).

Esses comandos auxiliam o diagnóstico, mas não garantem que uma partida
persista ou que o HPA escale: essas propriedades exigem os testes funcionais
e de carga documentados separadamente.

### Problemas comuns

| Sintoma | Possível causa e verificação |
|---|---|
| `kubectl` não encontrado | Verifique instalação, PATH e `Get-Command kubectl -All` no Windows |
| Conexão recusada ou timeout | Confira Docker, cluster k3d, endereço do kubeconfig e rede |
| `Unauthorized` ou `Forbidden` | Verifique identidade, kubeconfig e autorização com o administrador |
| `No resources found` | Confira contexto, namespace, tipo e se o chart foi instalado |
| `ImagePullBackOff` | Examine eventos com `describe pod`; confira imagem, tag e acesso ao registry |
| Pod `Pending` | Consulte eventos de agendamento e estado do PVC |
| `CrashLoopBackOff` | Consulte `describe` e `logs --previous`, sem publicar dados sensíveis |
| `kubectl top` sem métricas | Verifique Metrics Server, API de métricas e tempo de coleta |
| Porta local já em uso | Escolha outra porta local, como `8082:80` |

## 13. Exemplo de saída efetivamente observada

Em 16/12/2026, foi consultado no Windows um cluster k3d de teste chamado
`guessgame-lab`, com kubeconfig isolado. O comando de consulta aos nós
retornou:

```text
NAME                         STATUS   ROLES                  AGE   VERSION
k3d-guessgame-lab-agent-0    Ready    <none>                 21m   v1.31.5+k3s1
k3d-guessgame-lab-server-0   Ready    control-plane,master   21m   v1.31.5+k3s1
```

Na mesma consulta, o trecho de Deployments de
`kubectl -n guessgame get deployments,services,pvc,hpa` foi:

```text
NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/guessgame-backend    1/1     1            1           18m
deployment.apps/guessgame-database   1/1     1            1           18m
deployment.apps/guessgame-frontend   1/1     1            1           18m
```

São resultados daquela execução, não uma garantia do estado atual. Veja o
[guia Kubernetes](kubernetes.md) para a evidência de acesso à aplicação,
persistência e teste de escala.

## 14. Referências oficiais

- [Visão geral do kubectl](https://kubernetes.io/docs/reference/kubectl/)
- [Referência dos comandos kubectl](https://kubernetes.io/docs/reference/kubectl/generated/)
- [Folha de referência kubectl](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Instalação no Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)
- [Instalação no Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Instalação no macOS](https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/)
- [Organização de acesso com kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Política de compatibilidade de versões](https://kubernetes.io/releases/version-skew-policy/)
