# Construção e testes do cluster Kubernetes do Guess Game

Este documento registra a construção do ambiente e as verificações
executadas em **16/12/2026**. Ele reúne comandos, trechos de código e saídas
observadas para os componentes do k3d, do k3s e do Guess Game.

!!! note "Ambiente das evidências"
    O cluster `guessgame-lab` foi criado no Windows, por volta de 20h42;
    as verificações foram repetidas a partir de aproximadamente 21h19,
    no horário local. A seção 10.6 registra testes adicionais a partir do
    Ubuntu WSL, conectado ao mesmo cluster. A OVA do curso não foi utilizada.
    Tempos, IPs, nomes de Pods e métricas variam entre execuções; saídas
    reduzidas são identificadas como trechos.

!!! warning "Antes de reproduzir"
    Os testes de carga e de reinicialização alteram o ambiente e podem causar
    lentidão ou interrupção temporária. Execute-os apenas no **seu cluster de
    laboratório**, com autorização e backup adequado. Não remova PVCs,
    volumes ou clusters com dados que deseje preservar.

## 1. Ambiente e mapa dos componentes

| Componente | Configuração ou função observada |
|---|---|
| Docker Engine | Servidor `29.9.3`, contexto Docker `desktop-linux` |
| k3d | `v5.8.3` |
| k3s | `v1.31.5+k3s1` |
| kubectl | Cliente `v1.31.5` para o cluster testado |
| Helm | `v4.0.5` |
| Cluster | `guessgame-lab`: um server, um agent e `serverlb` |
| Namespace da aplicação | `guessgame` |
| Aplicação | Frontend React/NGINX, API Flask e PostgreSQL |
| Escala | HPA da API entre 1 e 3 Pods; alvo de CPU 50% |
| Persistência | PVC de 1 Gi com StorageClass `local-path` |
| Acesso | `kubectl port-forward` para o Service frontend |

O cluster de teste foi criado com kubeconfig isolado. Os exemplos abaixo
usam `$k3d` para representar o caminho do executável verificado e
`$env:KUBECONFIG` para o arquivo privado. Substitua esses caminhos pelos do
seu ambiente; não publique o kubeconfig, pois ele contém dados de acesso.

```powershell
$k3d = 'CAMINHO_PRIVADO\k3d-windows-amd64.exe'
$env:KUBECONFIG = 'CAMINHO_PRIVADO\guessgame-kubeconfig.yaml'
kubectl config current-context
```

Saída observada:

```text
k3d-guessgame-lab
```

Os comandos desta página não devem ser executados em outro cluster apenas
por copiar o texto. Confirme o contexto e os nomes antes de cada operação.
No cluster criado pelo procedimento do README, o nome é `guessgame-lab` e o
contexto padrão deste projeto é `k3d-guessgame-lab`. O namespace da aplicação
continua sendo `guessgame`; nome de cluster e namespace são conceitos distintos.

## 2. Construção do ambiente

### 2.1. Ferramentas e binário do k3d

O k3d de teste foi obtido da release oficial `v5.8.3`, sem instalá-lo
globalmente. O download foi realizado em um diretório privado de sessão:

```powershell
gh release download v5.8.3 --repo k3d-io/k3d --pattern 'k3d-windows-amd64.exe' --pattern 'checksums.txt' --dir 'CAMINHO_PRIVADO'
```

O SHA-256 do binário foi comparado com a entrada correspondente de
`checksums.txt` antes da execução:

```powershell
$linha = Select-String -Path 'CAMINHO_PRIVADO\checksums.txt' -Pattern 'k3d-windows-amd64\.exe$'
$esperado = ($linha.Line -split '\s+')[0]
$obtido = (Get-FileHash $k3d -Algorithm SHA256).Hash
if ($esperado -ne $obtido) { throw 'Checksum não confere' }
& $k3d version
```

Saída observada após a verificação:

```text
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
```

O caminho foi substituído por `CAMINHO_PRIVADO` para permitir adaptação; a
verificação e as versões acima foram efetivamente observadas. Para um
procedimento completo de instalação, consulte o [guia do k3d](k3d.md).

### 2.2. Criação do cluster k3d

O cluster de teste foi criado com um servidor e um agente, sem alterar o
kubeconfig padrão:

```powershell
& $k3d cluster create guessgame-lab --servers 1 --agents 1 --kubeconfig-update-default=false --kubeconfig-switch-context=false --wait
& $k3d kubeconfig write guessgame-lab --output 'CAMINHO_PRIVADO\guessgame-kubeconfig.yaml'
```

Trecho da saída observada na criação:

```text
Creating node 'k3d-guessgame-lab-server-0'
Creating node 'k3d-guessgame-lab-agent-0'
Creating LoadBalancer 'k3d-guessgame-lab-serverlb'
Cluster 'guessgame-lab' created successfully!
```

Os prefixos e tempos dos logs foram omitidos. Nessa máquina, o kubeconfig
gerado apontou para `host.docker.internal`, que não respondeu ao cliente.
Após confirmar a porta publicada pelo container `serverlb`, foi usado
`127.0.0.1` **somente no kubeconfig isolado de teste**. A porta da API é
dinâmica e não deve ser copiada de uma execução para outra. A resolução de
problemas está detalhada no [guia k3d](k3d.md).

### 2.3. Imagens e chart Helm

O frontend e o backend foram construídos pelo mantenedor e publicados em
repositórios públicos do aluno. Os comandos de build e push foram:

```powershell
docker build -f backend\Dockerfile -t igbarretoib/guessgame-backend:k8s-1.0.1 .
docker push igbarretoib/guessgame-backend:k8s-1.0.1
docker build -f frontend\Dockerfile -t igbarretoib/guessgame-frontend:k8s-1.0.0 frontend
docker push igbarretoib/guessgame-frontend:k8s-1.0.0
```

Os builds e pushes foram executados; os comandos acima estão agrupados por
imagem para facilitar a leitura. A saída observada dos pushes incluiu:

```text
k8s-1.0.1: digest: sha256:8a85ae2bb3620e613772f48765944e2b9c26d704b65fee308ee95d6f28a5db29
k8s-1.0.0: digest: sha256:209b678b1b0fd4ed90dde3a3216a05ad70bf9f2594b70752ac15175641773bca
```

O primeiro digest é do backend; o segundo, do frontend. A consulta anônima
às tags no Docker Hub confirmou seu acesso público. A imagem do banco é
`postgres:16-alpine`. **O avaliador não precisa executar build ou push**:
essas etapas são responsabilidade do mantenedor.

O chart foi verificado e instalado:

```powershell
helm lint .\k8s\guessgame
helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
helm -n guessgame list
```

Saídas observadas, em trechos:

```text
1 chart(s) linted, 0 chart(s) failed
Release "guessgame" does not exist. Installing it now.
STATUS: deployed

NAME      NAMESPACE   REVISION   STATUS     CHART
guessgame guessgame    1          deployed   guessgame-1.0.0
```

As colunas de horário e versão da aplicação foram omitidas na tabela. O Helm
instalou os objetos do chart; ele não precisa ficar executando para que os
controladores Kubernetes mantenham os Pods.

## 3. Teste do cluster, control plane e nós

### 3.1. Containers k3d no Docker

```powershell
& $k3d cluster list
& $k3d node list
docker context show
docker ps --filter 'name=k3d-guessgame-lab' --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Trechos das saídas observadas:

```text
NAME            SERVERS   AGENTS   LOADBALANCER
guessgame-lab   1/1       1/1      true

NAME                         ROLE           CLUSTER         STATUS
k3d-guessgame-lab-agent-0    agent          guessgame-lab   running
k3d-guessgame-lab-server-0   server         guessgame-lab   running
k3d-guessgame-lab-serverlb   loadbalancer   guessgame-lab   running
k3d-guessgame-lab-tools                     guessgame-lab   running

desktop-linux
```

O `docker ps` também mostrou os quatro containers `Up`. A presença de
`serverlb` e `tools` corresponde aos auxiliares k3d; eles não são os Pods da
aplicação. O `serverlb` publicado para acesso à API **não é um Ingress do
Guess Game**.

### 3.2. Nós Kubernetes e API server

```powershell
kubectl version
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose'
```

Trechos observados:

```text
Client Version: v1.31.5
Server Version: v1.31.5+k3s1

NAME                         STATUS   ROLES                  VERSION
k3d-guessgame-lab-agent-0    Ready    <none>                 v1.31.5+k3s1
k3d-guessgame-lab-server-0   Ready    control-plane,master   v1.31.5+k3s1

[+]ping ok
[+]informer-sync ok
[+]poststarthook/start-apiextensions-controllers ok
[+]shutdown ok
readyz check passed
```

As colunas adicionais e outras verificações da API foram omitidas. A saída
completa de `get nodes -o wide` identificou `containerd://1.7.23-k3s2` nos
dois nós. `Ready` e `/readyz` demonstram que os nós e a API responderam
àquelas verificações; não comprovam, isoladamente, o funcionamento de todos
os controladores ou de uma partida.

O `/readyz` também apresentou verificações com nomes contendo `etcd`; esses
nomes não foram usados para concluir qual mecanismo de armazenamento o k3s
está usando. Em servidor k3s único, SQLite é normalmente o padrão, mas a
topologia efetiva depende da configuração.

Para inspecionar os processos dos containers dos nós sem imprimir argumentos:

```powershell
docker exec k3d-guessgame-lab-server-0 ps -A -o pid,comm
docker exec k3d-guessgame-lab-agent-0 ps -A -o pid,comm
```

Trechos observados em **ambos** os nós:

```text
PID   COMMAND
...
87    k3s
...   containerd
```

Os números de processo diferem entre nós e execuções. O k3s integra funções
Kubernetes em sua distribuição: essa listagem não demonstra processos
separados chamados scheduler ou controller-manager.

### 3.3. Scheduler, kubelet e runtime nos dois nós

Para testar os dois nós sem alterar os Deployments do jogo, foram criados
dois Pods temporários BusyBox. Seus `nodeSelector` exigiam a label de
hostname de cada nó; o scheduler ainda precisava encontrar o nó elegível.
O script abaixo apresenta a mesma definição e os mesmos comandos utilizados,
com saída de verificação e limpeza explícita:

```powershell
$names = @('evidencia-no-server-20261216', 'evidencia-no-agent-20261216')
$nodes = @('k3d-guessgame-lab-server-0', 'k3d-guessgame-lab-agent-0')
foreach ($name in $names) {
    if (kubectl -n guessgame get pod $name --ignore-not-found -o name) {
        throw "O Pod $name já existe; não sobrescreva."
    }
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
    app: evidencia-nos-k3d
spec:
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: $node
  containers:
    - name: probe
      image: busybox:1.36
      command: ["sh", "-c", "echo teste-no-ok; sleep 240"]
"@
        $manifest | kubectl -n guessgame create -f -
        if ($LASTEXITCODE -ne 0) { throw "Falha ao criar $name" }
        $created += $name
    }
    foreach ($name in $names) {
        kubectl -n guessgame wait --for=condition=Ready "pod/$name" --timeout=120s
        if ($LASTEXITCODE -ne 0) { throw "Pod $name não ficou pronto" }
        kubectl -n guessgame logs $name
    }
    kubectl -n guessgame get pods -l app=evidencia-nos-k3d -o wide
}
finally {
    foreach ($name in $created) {
        kubectl -n guessgame delete pod $name --wait=true --timeout=90s
    }
}
```

Antes de reproduzir, confirme os hostnames com `kubectl get nodes
--show-labels`: os nomes acima são específicos deste cluster. Esses Pods são
temporários; não apague outros Pods que por acaso tenham nomes semelhantes.

Saída observada, com colunas finais omitidas:

```text
pod/evidencia-no-server-20261216 created
pod/evidencia-no-agent-20261216 created
pod/evidencia-no-server-20261216 condition met
teste-no-ok
pod/evidencia-no-agent-20261216 condition met
teste-no-ok

NAME                           READY   STATUS    NODE
evidencia-no-agent-20261216    1/1     Running   k3d-guessgame-lab-agent-0
evidencia-no-server-20261216   1/1     Running   k3d-guessgame-lab-server-0

pod "evidencia-no-server-20261216" deleted
pod "evidencia-no-agent-20261216" deleted
```

Isso demonstra que o scheduler atribuiu esses Pods aos nós solicitados e que
kubelet/runtime conseguiram iniciar containers e disponibilizar logs nos dois
nós. Não representa um teste exaustivo de falhas de infraestrutura.

## 4. Teste do controlador de Deployment e ReplicaSet

Foi utilizado um **Deployment temporário separado do jogo**. O Pod original
foi removido para verificar se o ReplicaSet o substituiria. Não foi removido
nenhum Pod do frontend, backend ou banco nesse teste.

```powershell
kubectl -n guessgame create deployment evidencia-reconciliacao-20261216 --image=busybox:1.36 --replicas=1 -- sh -c 'sleep 240'
kubectl -n guessgame rollout status deployment/evidencia-reconciliacao-20261216 --timeout=120s
kubectl -n guessgame get pods -l app=evidencia-reconciliacao-20261216
```

Após identificar o Pod original, os comandos executados para simular a
falha e aguardar o substituto foram equivalentes a:

```powershell
kubectl -n guessgame delete pod evidencia-reconciliacao-20261216-5999d55bd8-w66bb --wait=false
kubectl -n guessgame wait --for=condition=Ready pod/evidencia-reconciliacao-20261216-5999d55bd8-mrp95 --timeout=120s
kubectl -n guessgame get deployment,replicaset,pods -l app=evidencia-reconciliacao-20261216
kubectl -n guessgame delete deployment evidencia-reconciliacao-20261216 --wait=true --timeout=90s
```

Na execução real, um laço consultou o novo nome antes do `wait`; os sufixos
acima são **resultados**, não nomes fixos para copiar. Saída observada:

```text
deployment.apps/evidencia-reconciliacao-20261216 created
deployment "evidencia-reconciliacao-20261216" successfully rolled out
Pod original: evidencia-reconciliacao-20261216-5999d55bd8-w66bb
pod "evidencia-reconciliacao-20261216-5999d55bd8-w66bb" deleted
pod/evidencia-reconciliacao-20261216-5999d55bd8-mrp95 condition met
Pod substituto: evidencia-reconciliacao-20261216-5999d55bd8-mrp95
deployment.apps/evidencia-reconciliacao-20261216   1/1   1   1
replicaset.apps/evidencia-reconciliacao-20261216-5999d55bd8   1   1   1
deployment.apps "evidencia-reconciliacao-20261216" deleted
```

O novo Pod confirma a reconciliação do Deployment/ReplicaSet nesse cenário.
Ele não valida individualmente todos os controladores internos do k3s.

## 5. Componentes do k3s: DNS, métricas e armazenamento

```powershell
kubectl -n kube-system get deployments,pods
kubectl get storageclass
kubectl -n kube-system rollout status deployment/coredns --timeout=60s
kubectl -n kube-system rollout status deployment/metrics-server --timeout=60s
kubectl -n kube-system rollout status deployment/local-path-provisioner --timeout=60s
```

Trechos observados:

```text
deployment.apps/coredns                  1/1   1   1
deployment.apps/local-path-provisioner   1/1   1   1
deployment.apps/metrics-server           1/1   1   1
deployment.apps/traefik                  1/1   1   1

NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer

deployment "coredns" successfully rolled out
deployment "metrics-server" successfully rolled out
deployment "local-path-provisioner" successfully rolled out
```

Traefik estava presente como componente padrão do k3s naquele cluster, mas o
chart Guess Game **não cria nem exige Ingress**. Os Jobs de instalação do
Traefik apareciam como `Completed`, não como Pods de aplicação continuamente
ativos. O provisionador `local-path` e o PVC foram testados adiante.

## 6. Teste dos recursos do Guess Game

### 6.1. Deployments, ReplicaSets, Pods, Services e PVC

```powershell
kubectl -n guessgame get deployments,replicasets,pods,services,pvc,hpa -o wide
kubectl -n guessgame get configmap guessgame-frontend-nginx -o name
kubectl -n guessgame get secret guessgame-database -o name
```

Trechos observados **antes do novo teste de carga**:

```text
deployment.apps/guessgame-backend    1/1   1   1
deployment.apps/guessgame-database   1/1   1   1
deployment.apps/guessgame-frontend   1/1   1   1

service/backend    ClusterIP   10.43.94.4     5000/TCP
service/database   ClusterIP   10.43.105.13   5432/TCP
service/frontend   ClusterIP   10.43.142.214   80/TCP

persistentvolumeclaim/guessgame-database   Bound   ...   1Gi   RWO   local-path
configmap/guessgame-frontend-nginx
secret/guessgame-database
```

Os ReplicaSets ativos tinham uma réplica pronta de cada componente. Os Pods
da aplicação estavam `Running` e, naquele momento, executavam no agent.
ReplicaSets antigos com zero réplicas também apareceram como histórico de
rollouts. As colunas omitidas foram substituídas por `...`; não foram
impressos valores do Secret.

Para verificar que os Deployments haviam concluído seus rollouts:

```powershell
kubectl -n guessgame rollout status deployment/guessgame-database --timeout=60s
kubectl -n guessgame rollout status deployment/guessgame-frontend --timeout=60s
kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=60s
```

Saída observada:

```text
deployment "guessgame-database" successfully rolled out
deployment "guessgame-frontend" successfully rolled out
deployment "guessgame-backend" successfully rolled out
```

### 6.2. ConfigMap, Secret e endpoints

```powershell
kubectl -n guessgame get configmap guessgame-frontend-nginx -o jsonpath='{.data.default\.conf}' | Select-String -Pattern 'proxy_pass|listen'
kubectl -n guessgame get secret guessgame-database -o name
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=frontend
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=backend
kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=database
```

Trechos observados:

```text
listen 80;
proxy_pass http://backend:5000;
proxy_pass http://backend:5000;
proxy_pass http://backend:5000;
secret/guessgame-database

frontend-pm57q   IPv4   80     10.42.0.6
backend-jxkfv    IPv4   5000   10.42.0.12
database-nggwz   IPv4   5432   10.42.0.11
```

As tabelas de EndpointSlice foram reduzidas às colunas de nome, família,
porta e endpoint. O teste verifica a existência do Secret, **sem revelar
usuário ou senha**. Os endereços podem mudar quando os Pods são substituídos.

### 6.3. DNS e conectividade entre Services

Um Pod temporário `evidencia-rede-20261216` executou os seguintes comandos
dentro do cluster:

```sh
set -e
echo DNS-BACKEND
nslookup backend.guessgame.svc.cluster.local.
echo DNS-DATABASE
nslookup database.guessgame.svc.cluster.local.
echo HTTP-FRONTEND-HEALTH
wget -q -O - http://frontend/health
echo HTTP-BACKEND-HEALTH
wget -q -O - http://backend:5000/health
nc -z -w 5 database 5432
echo TCP-DATABASE-OK
```

O Pod foi criado a partir deste manifesto enviado ao `kubectl create -f -`.
No PowerShell, a atribuição abaixo coloca o manifesto em `$manifest`:

```powershell
$manifest = @'
apiVersion: v1
kind: Pod
metadata:
  name: evidencia-rede-20261216
spec:
  restartPolicy: Never
  containers:
    - name: probe
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          set -e
          echo DNS-BACKEND
          nslookup backend.guessgame.svc.cluster.local.
          echo DNS-DATABASE
          nslookup database.guessgame.svc.cluster.local.
          echo HTTP-FRONTEND-HEALTH
          wget -q -O - http://frontend/health
          echo HTTP-BACKEND-HEALTH
          wget -q -O - http://backend:5000/health
          nc -z -w 5 database 5432
          echo TCP-DATABASE-OK
'@
```

Na execução, um script PowerShell enviou esse conteúdo pela entrada padrão,
consultou a fase até `Succeeded` ou `Failed`, leu os logs e removeu o Pod.
O exemplo reproduzível equivalente abaixo também verifica o nome e faz a
limpeza em caso de falha:

```powershell
$name = 'evidencia-rede-20261216'
$existing = kubectl -n guessgame get pod $name --ignore-not-found -o name
if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar Pod de teste' }
if ($existing) { throw 'Pod de teste já existe; abortando.' }
$created = $false
try {
    $manifest | kubectl -n guessgame create -f -
    if ($LASTEXITCODE -ne 0) { throw 'Falha ao criar Pod de rede' }
    $created = $true
    $phase = ''
    for ($i = 0; $i -lt 60; $i++) {
        $phase = kubectl -n guessgame get pod $name -o jsonpath='{.status.phase}'
        if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar Pod de rede' }
        if ($phase -eq 'Succeeded' -or $phase -eq 'Failed') { break }
        Start-Sleep -Seconds 2
    }
    "Fase do teste: $phase"
    kubectl -n guessgame logs $name
    if ($LASTEXITCODE -ne 0 -or $phase -ne 'Succeeded') {
        throw 'Teste de rede não concluiu com sucesso'
    }
}
finally {
    if ($created) { kubectl -n guessgame delete pod $name --wait=true --timeout=90s }
}
```

Saída observada, com linhas em branco reduzidas:

```text
pod/evidencia-rede-20261216 created
Fase do teste: Succeeded
DNS-BACKEND
Name: backend.guessgame.svc.cluster.local
Address: 10.43.94.4
DNS-DATABASE
Name: database.guessgame.svc.cluster.local
Address: 10.43.105.13
HTTP-FRONTEND-HEALTH
{"status":"ok"}
HTTP-BACKEND-HEALTH
{"status":"ok"}
TCP-DATABASE-OK
pod "evidencia-rede-20261216" deleted
```

**Tentativa inicial:** o teste usou `nslookup backend` com `set -e`. O
BusyBox encontrou `backend.guessgame.svc.cluster.local`, mas também fez
buscas adicionais que retornaram `NXDOMAIN`; o comando saiu com erro e o Pod
ficou `Failed`. Após remover aquele Pod, o teste foi repetido com nomes
absolutos terminados em ponto, resultando em `Succeeded` acima. O acesso HTTP
posterior a `http://frontend/health` e `http://backend:5000/health` também
exercitou os nomes curtos usados no namespace.

### 6.4. PostgreSQL e API pela porta do frontend

Primeiro, a disponibilidade do PostgreSQL foi consultada:

```powershell
kubectl -n guessgame exec deployment/guessgame-database -- pg_isready -U guessuser -d guessgame
```

Saída observada:

```text
/run/postgresql:5432 - accepting connections
```

O port-forward de teste foi aberto em outro processo:

```powershell
kubectl -n guessgame port-forward --address 127.0.0.1 service/frontend 18081:80
```

Enquanto o túnel estava ativo, foram executados:

```powershell
$base = 'http://127.0.0.1:18081'
$site = Invoke-WebRequest $base -UseBasicParsing -TimeoutSec 10
$health = Invoke-RestMethod "$base/health" -TimeoutSec 10
$created = Invoke-RestMethod "$base/create" -Method Post -ContentType 'application/json' -Body '{"password":"1234"}' -TimeoutSec 10
$guess = Invoke-RestMethod "$base/guess/$($created.game_id)" -Method Post -ContentType 'application/json' -Body '{"guess":"1234"}' -TimeoutSec 10
```

O script verificou o identificador gerado e consultou a quantidade de
registros correspondentes no PostgreSQL:

```powershell
$query = "SELECT COUNT(*) FROM game WHERE game_id = '$($created.game_id)';"
kubectl -n guessgame exec deployment/guessgame-database -- psql -U guessuser -d guessgame -tAc $query
```

Saída observada pelo script:

```text
GET / HTTP 200
GET /health: ok
POST /create: game_id=BqkV4s4H
POST /guess: Correct
Registros no PostgreSQL para a partida: 1
```

A senha `1234` é exclusivamente uma entrada de teste, não uma credencial
real. A criação e a tentativa foram feitas pela porta do frontend, incluindo
o proxy NGINX; a consulta confirmou a existência de um registro na tabela.

## 7. Teste do HPA e Metrics Server

O teste gerou carga temporária contra `/health` no Service interno do
backend. Ele foi executado no cluster de laboratório e pode consumir CPU;
não o execute em ambiente compartilhado sem autorização.

Na execução, o JSON do HPA foi consultado a cada 10 segundos e o Pod de
carga foi removido ao final. O exemplo reproduzível equivalente abaixo
acrescenta verificações para garantir que a medição comece com uma réplica e
que a limpeza seja feita mesmo em caso de falha. Se ainda houver mais de uma
réplica da execução anterior, aguarde o HPA reduzir antes de executá-lo:

```powershell
$name = 'evidencia-hpa-20261216'
$existing = kubectl -n guessgame get pod $name --ignore-not-found -o name
if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar Pod de carga' }
if ($existing) { throw 'Pod de teste já existe; abortando.' }
$initial = kubectl -n guessgame get hpa guessgame-backend -o json | ConvertFrom-Json
if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar HPA' }
if ($initial.status.currentReplicas -ne 1 -or $initial.status.desiredReplicas -ne 1) {
    throw 'Aguarde o HPA retornar a uma réplica antes de iniciar.'
}
$created = $false
try {
    kubectl -n guessgame run $name --image=busybox:1.36 --restart=Never -- sh -c 'for i in 1 2 3 4 5 6 7 8; do while true; do wget -q -O /dev/null http://backend:5000/health; done & done; wait'
    if ($LASTEXITCODE -ne 0) { throw 'Falha ao criar gerador de carga' }
    $created = $true
    kubectl -n guessgame wait --for=condition=Ready "pod/$name" --timeout=120s
    if ($LASTEXITCODE -ne 0) { throw 'Gerador não ficou pronto' }
    $scaled = $false
    for ($i = 0; $i -lt 24; $i++) {
        $status = kubectl -n guessgame get hpa guessgame-backend -o json | ConvertFrom-Json
        if ($LASTEXITCODE -ne 0) { throw 'Falha ao consultar HPA' }
        $n = $status.status.currentReplicas
        $cpu = $status.status.currentMetrics[0].resource.current.averageUtilization
        "replicas=$n cpu=$cpu%"
        if ($n -gt 1) { $scaled = $true; break }
        Start-Sleep -Seconds 10
    }
    if (-not $scaled) { throw 'HPA não escalou na janela observada' }
    kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=120s
    if ($LASTEXITCODE -ne 0) { throw 'Backend não ficou pronto após escalar' }
    kubectl -n guessgame get hpa guessgame-backend
    kubectl -n guessgame get pods -l app=guessgame-backend -o wide
}
finally {
    if ($created) { kubectl -n guessgame delete pod $name --wait=true --timeout=90s }
}
```

Saída observada:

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

`ScalingLimited=True` indicou que a recomendação calculada excedia o máximo
de 3 configurado. O HPA efetivamente aumentou de 1 para 3 réplicas; a
redução posterior depende da janela de estabilização e não deve ser
presumida instantânea. Avisos de métricas ausentes registrados no início
do cluster permaneceram nos eventos históricos; o estado atual
`ValidMetricFound` comprovou a coleta durante o teste.

## 8. Persistência após reinícios controlados

O teste usa a partida `BqkV4s4H` criada na seção 6.4. O banco e depois o
backend foram reiniciados no cluster de laboratório, **sem remover o PVC**.
Isso pode interromper temporariamente o jogo:

```powershell
kubectl -n guessgame rollout restart deployment/guessgame-database
kubectl -n guessgame rollout status deployment/guessgame-database --timeout=180s
kubectl -n guessgame rollout restart deployment/guessgame-backend
kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=180s
```

Após os rollouts, o teste consulta novamente a partida no PostgreSQL e envia
o mesmo palpite pelo frontend:

```powershell
$id = 'BqkV4s4H'
$query = "SELECT COUNT(*) FROM game WHERE game_id = '$id';"
kubectl -n guessgame exec deployment/guessgame-database -- psql -U guessuser -d guessgame -tAc $query
Invoke-RestMethod "http://127.0.0.1:18081/guess/$id" -Method Post -ContentType 'application/json' -Body '{"guess":"1234"}'
kubectl -n guessgame get pvc guessgame-database
```

Saídas observadas, com mensagens repetidas de espera omitidas:

```text
deployment.apps/guessgame-database restarted
deployment "guessgame-database" successfully rolled out
deployment.apps/guessgame-backend restarted
deployment "guessgame-backend" successfully rolled out
Registros após reinícios: 1
POST /guess após reinícios: Correct
```

O PVC permaneceu `Bound` com `1Gi` e StorageClass `local-path`. O resultado
comprova a recuperação da partida após esses rollouts no mesmo cluster e PVC.
**Não** testa exclusão do PVC, perda do nó, remoção do cluster ou restauração
de backup. O backend foi reiniciado depois do banco porque a conexão existente
pode ser interrompida durante a substituição do PostgreSQL.

## 9. Estado final após os testes

Após remover os Pods e o Deployment temporários e encerrar o port-forward
de teste, foi feita uma nova consulta:

```powershell
kubectl get nodes
kubectl -n guessgame get deployments,pods,pvc,hpa
kubectl -n guessgame get pods -l app=evidencia-nos-k3d
kubectl -n kube-system get deployments coredns metrics-server local-path-provisioner
```

Trechos da saída observada:

```text
k3d-guessgame-lab-agent-0    Ready
k3d-guessgame-lab-server-0   Ready

deployment.apps/guessgame-backend    3/3   3   3
deployment.apps/guessgame-database   1/1   1   1
deployment.apps/guessgame-frontend   1/1   1   1
persistentvolumeclaim/guessgame-database   Bound   ...   1Gi
horizontalpodautoscaler.autoscaling/guessgame-backend   cpu: 1%/50%   1   3   3

No resources found in guessgame namespace.

coredns                  1/1   1   1
metrics-server           1/1   1   1
local-path-provisioner   1/1   1   1
```

O `No resources found` corresponde à consulta dos Pods temporários pela
label `app=evidencia-nos-k3d`, não à ausência da aplicação. Também foram
consultados pelo nome o Deployment de reconciliação e os Pods de carga e rede
com `--ignore-not-found`; nenhum foi retornado. O HPA ainda mantinha três
réplicas apesar da CPU baixa no momento da última consulta; não foi aguardada
nem comprovada sua redução. O cluster `guessgame-lab` foi mantido ativo.

## 10. Reproduzir os testes avançados em Linux ou WSL

Os exemplos abaixo usam Bash e `kubectl` configurado para o cluster de
laboratório. Confirme `kubectl config current-context` e não execute testes
de carga ou reinicialização sem autorização. Eles complementam o roteiro
sequencial do README e do guia do usuário. Cada bloco deve ser executado por
inteiro no Bash; as armadilhas `trap` limpam apenas recursos que o próprio
bloco criou. Uma interrupção abrupta, como encerramento da máquina, pode
impedir a limpeza: confira o namespace após qualquer falha.

### 10.1. Um Pod em cada nó

Confira os nomes reais com `kubectl get nodes`. Os valores abaixo correspondem
ao cluster padrão `guessgame-lab` criado pelo README. O exemplo cria Pods
temporários e os remove ao final:

```bash
(
set -euo pipefail
server=k3d-guessgame-lab-server-0
agent=k3d-guessgame-lab-agent-0
for name in teste-no-server teste-no-agent; do
  if [ -n "$(kubectl -n guessgame get pod "$name" --ignore-not-found -o name)" ]; then
    echo "Pod $name já existe; interrompendo." >&2; exit 1
  fi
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

O resultado esperado é `teste-no-ok` em cada Pod, `1/1 Running` e a coluna
`NODE` mostrando o nó solicitado. Se a atribuição falhar, consulte
`kubectl describe pod` antes de repetir. Este teste e o exemplo PowerShell
da seção 3.3 exercitam o agendamento e o runtime sem modificar o jogo.

### 10.2. Reconciliação com nome de Pod dinâmico

O exemplo seleciona o nome do Pod gerado em vez de copiar o sufixo observado
em outra execução:

```bash
(
set -euo pipefail
name=teste-reconciliacao
if [ -n "$(kubectl -n guessgame get deployment "$name" --ignore-not-found -o name)" ]; then
  echo 'Deployment já existe; interrompendo.' >&2; exit 1
fi
created=0
cleanup() {
  if [ "$created" = 1 ]; then
    kubectl -n guessgame delete deployment "$name" --wait=true --timeout=90s
  fi
}
trap cleanup EXIT
kubectl -n guessgame create deployment "$name" --image=busybox:1.36 --replicas=1 -- sh -c 'sleep 300'
created=1
kubectl -n guessgame rollout status "deployment/$name" --timeout=120s
old=$(kubectl -n guessgame get pods -l "app=$name" -o jsonpath='{.items[0].metadata.name}')
echo "Pod original: $old"
kubectl -n guessgame delete pod "$old" --wait=true --timeout=90s
new=''
for i in $(seq 1 60); do
  new=$(kubectl -n guessgame get pods -l "app=$name" -o jsonpath='{.items[0].metadata.name}')
  if [ -n "$new" ] && [ "$new" != "$old" ]; then break; fi
  sleep 2
done
if [ -z "$new" ] || [ "$new" = "$old" ]; then
  echo 'Pod substituto não encontrado.' >&2; exit 1
fi
kubectl -n guessgame wait --for=condition=Ready "pod/$new" --timeout=120s
echo "Pod substituto: $new"
)
```

### 10.3. DNS e rede em Linux

Esta alternativa usa Python **dentro do container backend**, sem instalar
ferramentas adicionais nele. Ela verifica a resolução dos Services, o HTTP
do frontend e uma conexão TCP ao banco:

```bash
kubectl -n guessgame exec deployment/guessgame-backend -- python -c 'import socket,urllib.request; print("DNS backend:",socket.gethostbyname("backend")); print("DNS database:",socket.gethostbyname("database")); print("HTTP frontend:",urllib.request.urlopen("http://frontend/health",timeout=5).read().decode()); socket.create_connection(("database",5432),timeout=5).close(); print("TCP database: ok")'
```

Em caso de erro de DNS, TCP ou HTTP, o comando falha. Esse teste de rede não
substitui o teste de partida e persistência.

### 10.4. Carga e autoscaling com limpeza automática

O bloco exige o HPA inicialmente em uma réplica e interrompe a carga ao
terminar ou falhar. Como proteção adicional, o processo de carga termina
após 240 segundos. Aguarde o HPA estabilizar antes de executá-lo:

```bash
(
set -euo pipefail
name=teste-hpa
if [ -n "$(kubectl -n guessgame get pod "$name" --ignore-not-found -o name)" ]; then
  echo 'Pod de carga já existe; interrompendo.' >&2; exit 1
fi
current=$(kubectl -n guessgame get hpa guessgame-backend -o jsonpath='{.status.currentReplicas}')
desired=$(kubectl -n guessgame get hpa guessgame-backend -o jsonpath='{.status.desiredReplicas}')
if [ "$current" != 1 ] || [ "$desired" != 1 ]; then
  echo 'Aguarde o HPA voltar a uma réplica.' >&2; exit 1
fi
created=0
cleanup() {
  if [ "$created" = 1 ]; then
    kubectl -n guessgame delete pod "$name" --wait=true --timeout=90s
  fi
}
trap cleanup EXIT
kubectl -n guessgame run "$name" --image=busybox:1.36 --restart=Never -- sh -c 'for i in 1 2 3 4 5 6 7 8; do while true; do wget -q -O /dev/null http://backend:5000/health; done & done; sleep 240'
created=1
kubectl -n guessgame wait --for=condition=Ready "pod/$name" --timeout=120s
for i in $(seq 1 24); do
  kubectl -n guessgame get hpa guessgame-backend
  n=$(kubectl -n guessgame get hpa guessgame-backend -o jsonpath='{.status.currentReplicas}')
  if [ -n "$n" ] && [ "$n" -gt 1 ]; then
    kubectl -n guessgame rollout status deployment/guessgame-backend --timeout=120s
    exit 0
  fi
  sleep 10
done
echo 'O HPA não escalou dentro do prazo.' >&2
exit 1
)
```

### 10.5. Jogo e persistência em Linux

Siga as etapas 5 e 8 do README ou do guia do usuário para criar uma partida,
guardar `GAME_ID`, reiniciar banco e backend e testar o palpite novamente.
Use o identificador gerado na **mesma sessão**, não o registrado em uma
saída antiga. É necessário `curl`, Python 3 e port-forward ativo.

### 10.6. Evidências do Ubuntu no WSL

Em 16/12/2026, foi usado o Ubuntu WSL com `kubectl` Linux `v1.31.5` e Helm
`v4.0.5`, conectados ao cluster **já existente** `guessgame-lab` por uma
cópia isolada do kubeconfig. O Docker do Windows executava o cluster; o
Docker Engine não estava acessível diretamente no WSL. Foram executados os
comandos Linux de lint, verificação de nós, API, componentes, rede, partida,
reconciliação e carga. A criação de cluster e a instalação completa a partir
de clone limpo não foram testadas nesse ambiente. Trechos observados:

```text
k3d-guessgame-lab-agent-0    Ready
k3d-guessgame-lab-server-0   Ready
readyz check passed
1 chart(s) linted, 0 chart(s) failed
DNS backend: 10.43.94.4
DNS database: 10.43.105.13
HTTP frontend: {"status":"ok"}
TCP database: ok
/run/postgresql:5432 - accepting connections
```

Na prova de execução nos dois nós, os Pods temporários foram criados,
ficaram prontos e foram removidos:

```text
evidencia-wsl-agent    1/1  Running  ...  k3d-guessgame-lab-agent-0
evidencia-wsl-server   1/1  Running  ...  k3d-guessgame-lab-server-0
teste-no-ok
teste-no-ok
```

Na reconciliação, `evidencia-wsl-reconciliacao-56596c6959-9th7x` foi
substituído por `evidencia-wsl-reconciliacao-56596c6959-c49bw`; ambos os
nomes variam. O Deployment temporário foi removido.

No teste de carga:

```text
cpu: 1%/50%     MINPODS 1   MAXPODS 3   REPLICAS 1
cpu: 93%/50%    MINPODS 1   MAXPODS 3   REPLICAS 1
cpu: 501%/50%   MINPODS 1   MAXPODS 3   REPLICAS 2
deployment "guessgame-backend" successfully rolled out
pod "evidencia-wsl-hpa" deleted
```

Foi criada a partida `tZxofDqU` pela porta do frontend; o palpite retornou
`Correct` antes dos reinícios. O banco e depois o backend passaram por
`rollout restart` e chegaram a `successfully rolled out`. Em seguida, a
consulta ao PostgreSQL e o mesmo palpite retornaram:

```text
records-after-restart: 1
{"result":"Correct"}
guessgame-database   Bound   ...   1Gi
```

Uma tentativa anterior de consulta SQL falhou por aspas incorretas no
comando do teste. O comando foi corrigido e o teste foi refeito com uma
nova partida; não se considerou a tentativa com erro como sucesso.

Para reproduzir o roteiro completo em outra distribuição WSL, configure sua
integração com o Docker e verifique o acesso ao servidor com `docker version`.

## 11. Resumo e limites

| Verificação | Evidência | Interpretação |
|---|---|---|
| API e nós | `/readyz` passou; server e agent `Ready` | Plano de controle acessível e nós registrados |
| Scheduler e execução | Pods temporários ficaram prontos nos dois nós | Scheduler, kubelets e runtimes atenderam a esse cenário |
| Deployment/ReplicaSet | Pod temporário excluído e substituído | Reconciliação funcionou no teste |
| CoreDNS e rede | DNS absoluto, HTTP e TCP retornaram sucesso | Resolução e comunicação testadas entre Services |
| Aplicação e banco | HTTP 200, criação, palpite correto e registro SQL | Fluxo funcional executado pela porta do frontend |
| HPA e métricas | Escala observada de 1 para 3 | Autoscaling por CPU funcionou sob carga |
| PVC e persistência | `Bound`, 1 Gi; partida recuperada após rollouts | Persistência testada no mesmo cluster; não é backup |

As evidências não comprovam alta disponibilidade, recuperação de desastre,
segurança de produção, ausência de falhas futuras ou execução na OVA. O
Secret e as credenciais padrão são demonstrativos, e o backend usa o servidor
de desenvolvimento Flask.
