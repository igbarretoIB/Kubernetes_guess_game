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

**Como comparar os comandos com o terminal**

- `>` nas transcrições identifica o comando; não digite o sinal. Os blocos
  `bash` e `powershell` são os comandos para copiar.
- **Saída observada** identifica a execução e o ambiente; **saída ilustrativa**
  mostra o formato esperado, mas não afirma que aquele comando foi executado.
  Logs podem ser resumidos. Nomes de Pods, IPs, IDs, tempos e versões mudam.
- Atribuições de variáveis, mudanças de diretório, condições e comandos com
  saída capturada normalmente não imprimem nada. Ausência de texto não é
  prova suficiente de sucesso: confira as mensagens, o código de saída quando
  indicado e as verificações da etapa seguinte.
- Blocos com `if`, `try/finally`, laços, `&&` ou `trap` devem ser executados
  **inteiros**, não linha a linha isoladamente: algumas linhas só são
  executadas em caso de erro ou durante a limpeza. As tabelas logo abaixo
  dos blocos explicam cada operação e o resultado a observar.
- Erros, `Pending`, `CrashLoopBackOff`, `unhealthy` ou métricas ausentes não
  equivalem ao resultado de sucesso. Pare e investigue; não copie IDs ou
  endereços dos exemplos para testar outro ambiente.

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

**Resultado esperado, ilustrativo:** o WinGet mostra os pacotes escolhidos,
eventuais solicitações de confirmação e uma mensagem de conclusão. Os textos
e códigos dependem do instalador; uma mensagem de erro ou cancelamento exige
correção. Feche e reabra o terminal e confirme com `git --version` e
`helm version` na etapa 1.2.

3. Para k3d e kubectl **ausentes ou incompatíveis**, baixe e verifique os
   binários oficiais necessários abaixo, um bloco inteiro por vez. Cole cada
   bloco completo: o bloco interrompe a execução se uma etapa falhar; não
   continue com comandos posteriores após uma falha. Os exemplos usam
   Windows `amd64`, k3d `v5.8.3` e kubectl `v1.31.5`, adequados ao k3s
   `v1.31.5` observado no laboratório.
   Para outra arquitetura ou cluster, escolha versões compatíveis. Se a
   pasta já existir, **não repita o bloco**: `New-Item` interrompe a execução
   e nenhum comando posterior roda. Use a verificação de diretórios existentes
   abaixo, ou escolha um nome novo; não sobrescreva arquivos.
   Por exemplo, para k3d use `k3d-v5.8.3-2` em `$k3dDir` neste bloco e use
   o mesmo nome no comando que adiciona k3d ao PATH mais adiante. Para
   kubectl, faça o mesmo com `kubectl-v1.31.5-2`. Se o download falhar
   depois de criar a pasta, não execute o arquivo parcial: repita com outro
   nome de pasta.

```powershell
& {
$ErrorActionPreference = 'Stop'
$k3dDir = Join-Path $HOME 'k3d-v5.8.3'
New-Item -ItemType Directory -Path $k3dDir -ErrorAction Stop
for ($tentativa = 1; $tentativa -le 3; $tentativa++) {
    try {
        Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/k3d-io/k3d/releases/download/v5.8.3/k3d-windows-amd64.exe' -OutFile "$k3dDir\k3d.exe"
        break
    } catch {
        if ($tentativa -eq 3) { throw }
        Write-Warning "Download do k3d, tentativa $tentativa falhou. Tentando novamente."
        Start-Sleep -Seconds 2
    }
}
for ($tentativa = 1; $tentativa -le 3; $tentativa++) {
    try {
        Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/k3d-io/k3d/releases/download/v5.8.3/checksums.txt' -OutFile "$k3dDir\checksums.txt"
        break
    } catch {
        if ($tentativa -eq 3) { throw }
        Write-Warning "Download do checksum do k3d, tentativa $tentativa falhou. Tentando novamente."
        Start-Sleep -Seconds 2
    }
}
$linha = Select-String -Path "$k3dDir\checksums.txt" -Pattern 'k3d-windows-amd64\.exe$'
if (@($linha).Count -ne 1) { throw 'Checksum do k3d ausente ou ambíguo.' }
if (($linha.Line -split '\s+')[0] -ne (Get-FileHash "$k3dDir\k3d.exe" -Algorithm SHA256).Hash) { throw 'Checksum do k3d não confere.' }
Write-Output 'Checksum SHA-256 confirmado.'
$env:Path = "$k3dDir;$env:Path"
& "$k3dDir\k3d.exe" version
if ($LASTEXITCODE -ne 0) { throw 'Falha ao executar k3d.' }
k3d version
if ($LASTEXITCODE -ne 0) { throw 'k3d não foi encontrado no PATH deste terminal.' }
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
$env:Path = "$kubectlDir;$env:Path"
& "$kubectlDir\kubectl.exe" version --client
if ($LASTEXITCODE -ne 0) { throw 'Falha ao executar kubectl.' }
kubectl version --client
if ($LASTEXITCODE -ne 0) { throw 'kubectl não foi encontrado no PATH deste terminal.' }
}
```

As linhas `$env:Path = ...` dentro dos blocos tornam os comandos disponíveis
no **terminal PowerShell atual**; essa variável de ambiente persiste após
`& { ... }`, embora variáveis comuns como `$k3dDir` e `$kubectlDir` não
persistam fora do bloco. Fechar o terminal remove essa alteração temporária.

**Se as pastas já existem**, não execute novamente os blocos de download.
Valide os binários existentes contra os checksums oficiais e habilite-os no
PATH com este bloco. Se um arquivo faltar ou o hash divergir, o script para:
use uma pasta nova para reinstalar e não execute o binário inválido.

```powershell
& {
$ErrorActionPreference = 'Stop'
$k3dDir = Join-Path $HOME 'k3d-v5.8.3'
$kubectlDir = Join-Path $HOME 'kubectl-v1.31.5'
$k3dExe = Join-Path $k3dDir 'k3d.exe'
$kubectlExe = Join-Path $kubectlDir 'kubectl.exe'
if (-not (Test-Path -LiteralPath $k3dExe -PathType Leaf)) { throw "k3d não encontrado: $k3dExe" }
if (-not (Test-Path -LiteralPath $kubectlExe -PathType Leaf)) { throw "kubectl não encontrado: $kubectlExe" }

$checksums = (Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/k3d-io/k3d/releases/download/v5.8.3/checksums.txt').Content
$k3dLines = @($checksums -split '\r?\n' | Where-Object { $_ -match 'k3d-windows-amd64\.exe$' })
if ($k3dLines.Count -ne 1) { throw 'Checksum do k3d ausente ou ambíguo.' }
$k3dExpected = ($k3dLines[0] -split '\s+')[0]
if ((Get-FileHash $k3dExe -Algorithm SHA256).Hash -ne $k3dExpected) { throw 'Checksum do k3d não confere.' }

$kubectlExpected = (Invoke-WebRequest -UseBasicParsing -Uri 'https://dl.k8s.io/release/v1.31.5/bin/windows/amd64/kubectl.exe.sha256').Content.Trim()
if ((Get-FileHash $kubectlExe -Algorithm SHA256).Hash -ne $kubectlExpected) { throw 'Checksum do kubectl não confere.' }

$env:Path = "$k3dDir;$kubectlDir;$env:Path"
Write-Output 'Checksums SHA-256 confirmados.'
k3d version
if ($LASTEXITCODE -ne 0) { throw 'Falha ao executar k3d pelo PATH.' }
kubectl version --client
if ($LASTEXITCODE -ne 0) { throw 'Falha ao executar kubectl pelo PATH.' }
k3d cluster list
if ($LASTEXITCODE -ne 0) { throw 'k3d iniciou, mas não conseguiu consultar o Docker/cluster.' }
}
```

`Checksums SHA-256 confirmados.` só aparece depois que os dois arquivos
correspondem aos hashes oficiais. As linhas de versão confirmam que o PATH
resolve os executáveis esperados. `k3d cluster list` depende também do Docker
Engine estar acessível; uma falha nessa última consulta não invalida os
hashes, mas exige iniciar/conferir o Docker antes de criar ou listar clusters.

Se você **já verificou** os binários e eles estão nas pastas
`k3d-v5.8.3-verificado` e `kubectl-v1.31.5-verificado`, use este atalho no
PowerShell atual, em vez de repetir os downloads:

```powershell
$k3dDir = Join-Path $HOME 'k3d-v5.8.3-verificado'
$kubectlDir = Join-Path $HOME 'kubectl-v1.31.5-verificado'
$env:Path = "$k3dDir;$kubectlDir;$env:Path"
k3d version
kubectl version --client
k3d cluster list
```

As duas atribuições definem as pastas. A linha de `PATH` não imprime texto
e habilita os comandos somente neste terminal; `k3d version` e
`kubectl version --client` devem mostrar as versões instaladas. `k3d cluster
list` apenas lista clusters existentes — não cria nem altera nenhum. Na
máquina de validação, o resultado foi k3d `v5.8.3`, kubectl `v1.31.5` e os
cluster `guessgame-lab`. Se suas pastas tiverem outros nomes, substitua-os
pelos caminhos que você verificou.

**Leitura dos dois blocos PowerShell.** As linhas de controle `& { ... }`,
`try`, `catch`, `for` e `if` não produzem saída por si só:

| Operação | Resultado e interpretação |
|---|---|
| `$ErrorActionPreference = 'Stop'`, `Join-Path` e atribuições comuns | Sem saída; configuram interrupção e caminho. Não verificam a existência ou integridade do executável. |
| `$env:Path = ...` | Sem saída; disponibiliza os executáveis no terminal atual. A alteração persiste ao sair do bloco `& { ... }`, mas não sobrevive ao fechamento do terminal. |
| `New-Item ... -ErrorAction Stop` | Mostra a pasta criada. Se ela já existir, apresenta erro e interrompe o bloco, sem sobrescrevê-la. Escolha um nome novo em todas as referências ao caminho. |
| `Invoke-WebRequest ... -OutFile` | Normalmente não imprime o conteúdo baixado. Uma exceção indica falha; não execute arquivo incompleto. Os downloads de k3d, checksum do k3d e kubectl tentam novamente até três vezes e informam `WARNING` nas tentativas intermediárias. |
| `Select-String`, `Get-Content` e `Get-FileHash` dentro das expressões | O resultado é capturado ou comparado, sem impressão. Se a entrada estiver ausente, ambígua ou o SHA-256 divergir, `throw` mostra o erro e interrompe. |
| `Write-Output` | Mostra `Checksum SHA-256 confirmado.` somente depois da comparação bem-sucedida. |
| Executável com `version` | Mostra a versão; o `if ($LASTEXITCODE ...)` seguinte acusa execução malsucedida. |

Saída **ilustrativa**, depois da linha com a pasta criada:

```text
Checksum SHA-256 confirmado.
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
```

O bloco do kubectl apresenta `Checksum SHA-256 confirmado.`, seguido de
`Client Version: v1.31.5` e da versão do Kustomize. Se ocorrer erro antes
disso, a existência de uma pasta ou arquivo não significa instalação válida.

   Em caso de erro de download, como `SEC_E_DECRYPT_FAILURE`, ou checksum
   divergente, o arquivo pode estar incompleto: **não o execute nem o adicione
   ao PATH**. O download do kubectl tenta até três vezes; se ainda falhar,
   investigue a conexão e tente novamente em uma pasta nova;
   valide o checksum antes de usar. O comando `throw` não impede a execução
   de linhas posteriores digitadas separadamente no terminal.
   Detalhes e alternativas estão nos guias
   [k3d para Windows](kubernetes/k3d.md#41-windows-binario-oficial-no-powershell)
   e [kubectl para Windows](kubernetes/kubectl.md#32-windows-download-e-verificacao-em-powershell).
4. Os blocos de instalação da etapa 1.1 já habilitam os executáveis no
   terminal atual quando concluem com sucesso. Se abriu outro PowerShell,
   instalou as ferramentas manualmente ou escolheu diretórios diferentes,
   adicione as pastas reais **em cada novo terminal**:

```powershell
$env:Path = "$(Join-Path $HOME 'k3d-v5.8.3');$(Join-Path $HOME 'kubectl-v1.31.5');$env:Path"
```

Use os caminhos reais se escolheu outras pastas. Se as ferramentas já estão
no `PATH`, não precisa executar esse comando. Ele não modifica o PATH
permanentemente nem instala os binários; fechar o terminal desfaz a mudança.
A atribuição `$env:Path = ...` não imprime saída. Não a execute com pastas
que contenham downloads incompletos; confira `k3d version` e
`kubectl version --client` na etapa 1.2.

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

**Saída ilustrativa:** `apt update` mostra repositórios consultados;
`apt install` lista pacotes instalados ou já atualizados e termina sem erro.
O `sudo` pode solicitar a senha da conta local. Não digite sua senha na
documentação nem a compartilhe.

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

**Leitura dos blocos Linux:** `mktemp -d` cria um diretório e a atribuição
captura o caminho, sem imprimi-lo. Cada `curl` pode mostrar progresso;
falhas interrompem a sequência encadeada por `&&`. `grep`, `sed`, `cat` e
`echo` produzem dados para o próximo comando pelo pipe, não uma saída final
isolada. `sha256sum --check` deve mostrar `caminho: OK`; `chmod +x` não
costuma imprimir nada. A última linha mostra as versões do k3d ou kubectl.
Se não aparecer `OK` ou se qualquer comando falhar, não execute o binário.

Saída **ilustrativa** ao fim do bloco kubectl:

```text
/tmp/tmp.EXEMPLO/kubectl: OK
Client Version: v1.31.5
Kustomize Version: v5.4.2
```

O nome `/tmp/tmp.EXEMPLO` é apenas ilustrativo e muda em cada execução.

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
   `export` não imprime nada; `printf` mostra os dois diretórios escolhidos.
   Eles precisam ser os mesmos dos downloads concluídos com checksum válido.
4. Se Helm estiver ausente, o exemplo abaixo baixa o binário oficial
   `v3.17.3` para Linux `amd64`. Execute o bloco e pare se houver erro:

```bash
HELM_DIR="$(mktemp -d)"
curl -fL -o "$HELM_DIR/helm-v3.17.3-linux-amd64.tar.gz" https://get.helm.sh/helm-v3.17.3-linux-amd64.tar.gz &&
curl -fL -o "$HELM_DIR/helm-v3.17.3-linux-amd64.tar.gz.sha256sum" https://get.helm.sh/helm-v3.17.3-linux-amd64.tar.gz.sha256sum &&
(cd "$HELM_DIR" && sha256sum --check helm-v3.17.3-linux-amd64.tar.gz.sha256sum && tar -xzf helm-v3.17.3-linux-amd64.tar.gz && ./linux-amd64/helm version)
```

**Saída ilustrativa:** `helm-v3.17.3-linux-amd64.tar.gz: OK`, seguida das
informações de versão do Helm. `cd` e `tar` não costumam produzir saída
nesse bloco; uma falha no download ou checksum impede a etapa seguinte.

   Se o bloco terminou sem erro, adicione o binário ao terminal atual:

```bash
export PATH="$HELM_DIR/linux-amd64:$PATH"
printf 'Helm: %s\n' "$HELM_DIR/linux-amd64"
```

   Como nos outros binários temporários, anote o caminho para outros
   terminais. Para outras arquiteturas ou instalação persistente, consulte
   a [instalação oficial do Helm](https://helm.sh/docs/intro/install/).
   O projeto aceita Helm 3 ou superior.
   A atribuição `export` não imprime nada; `printf` mostra a pasta do binário.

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

**Leitura dos resultados — Windows, laboratório em 18/12/2026.** Cada
linha abaixo é um comando independente. As versões dependem do ambiente:

```text
> docker version --format 'Client: {{.Client.Version}} Server: {{.Server.Version}}'
Client: 29.1.4-rd Server: 29.9.3
> docker compose version
Docker Compose version v5.0.1
> git --version
git version 2.56.1.windows.2
> k3d version
k3d version v5.8.3
k3s version v1.31.5-k3s1 (default)
> kubectl version --client
Client Version: v1.31.5
Kustomize Version: v5.4.2
> helm version --short
v4.0.5+g1b6053d
> docker context show
desktop-linux
```

`Client` é a ferramenta Docker no terminal; `Server` é o daemon que executa
os containers. A presença de ambos indica que o servidor respondeu. Compose
administra os serviços definidos no arquivo Compose. Git obtém o repositório;
k3d cria nós k3s em containers; kubectl envia requisições à API Kubernetes;
Helm instala o chart. `Kustomize Version` é a versão do Kustomize integrado
ao cliente, não a versão do servidor Kubernetes. `desktop-linux` identifica
o contexto Docker ativo; seu nome varia conforme a instalação.
O `docker version` sem `--format` apresenta informações adicionais para
cliente e servidor; `helm version` sem `--short` também pode apresentar
metadados adicionais. Esses comandos sem filtro são os da lista acima.

**Se `k3d version` informar que o comando não foi encontrado**, o executável
pode estar fora do PATH ou ainda não ter sido instalado. No PowerShell,
verifique o diretório padrão dos comandos da etapa 1.1:

```powershell
Get-Command k3d -All -ErrorAction SilentlyContinue
Test-Path (Join-Path $HOME 'k3d-v5.8.3\k3d.exe')
```

`Get-Command` lista cada comando encontrado e sua origem; não imprime nada
se não encontrar, devido a `SilentlyContinue`. `Test-Path` imprime `True` ou
`False`: `True` comprova somente existência, não integridade. Um arquivo de
download falho também pode existir; valide origem e checksum antes de usá-lo.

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

As duas atribuições não imprimem saída. `Get-Command -All` lista os caminhos
encontrados na ordem de resolução, e `kubectl version --client` mostra
`Client Version` e `Kustomize Version`; compare a versão efetivamente usada
com o servidor antes de instalar. As listagens dependem do computador.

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
Em um clone novo, `git clone` informa `Cloning into 'Kubernetes_guess_game'`
e o progresso; `cd` geralmente não imprime nada. Se a pasta de destino já
existir, o Git pode interromper: não apague a pasta existente para prosseguir.

#### 2. Criar e verificar o cluster

Use `guessgame-lab` como o nome padrão e único do cluster deste projeto.
Primeiro liste os clusters e siga **somente** o caso correspondente:

```text
k3d cluster list
```

- Se `guessgame-lab` não aparecer, crie-o:

  ```text
  k3d cluster create guessgame-lab --servers 1 --agents 1 --api-port 127.0.0.1:6443 --wait
  ```

- Se aparecer e estiver parado, inicie-o. Se estiver ativo, pule este
  comando:

  ```text
  k3d cluster start guessgame-lab
  ```

O nome padrão e único neste projeto é `guessgame-lab`. Não execute
`k3d cluster create guessgame --servers 1 --agents 1`: esse nome não segue
o padrão do roteiro e pode criar um cluster que não será usado pelos
comandos seguintes.

Depois de criar ou iniciar o cluster, selecione o contexto e valide a API:

```text
kubectl config use-context k3d-guessgame-lab
kubectl config current-context
kubectl get nodes -o wide
kubectl get --raw=/readyz
```

Confirme o contexto `k3d-guessgame-lab`, dois nós `Ready` e resposta `ok`
da API antes de instalar a aplicação. Os hostnames são
`k3d-guessgame-lab-server-0` e `k3d-guessgame-lab-agent-0`.
O servidor fornece o plano de controle e pode também receber Pods; o agente
executa workloads. Ambos são containers no mesmo host, não alta disponibilidade.

!!! danger "Excluir e criar novamente é destrutivo"
    Faça isso somente se realmente quiser descartar o laboratório atual.
    Confirme o nome na saída de `k3d cluster list`: a exclusão remove o
    cluster e pode apagar volumes e dados locais da aplicação, inclusive
    os dados do PostgreSQL. Não execute a exclusão se precisar preservar
    as partidas ou outros dados.

Para recriar **o mesmo cluster de laboratório**, e não criar um cluster
chamado `guessgame`, liste e confirme o recurso, exclua-o e então crie
`guessgame-lab` novamente:

```text
k3d cluster list
k3d cluster delete guessgame-lab
k3d cluster create guessgame-lab --servers 1 --agents 1 --api-port 127.0.0.1:6443 --wait
kubectl config use-context k3d-guessgame-lab
```

Execute `k3d cluster delete guessgame-lab` somente se a listagem confirmar
que esse é o cluster que deseja remover. Se ele não existir, pule a exclusão
e crie-o diretamente. A criação normal seleciona o contexto; o comando
`use-context` deixa explícita a seleção para os comandos seguintes.

**Saídas observadas — cluster de laboratório `guessgame-lab`, 18/12/2026.**
O endpoint dinâmico inicial (`host.docker.internal:64588`) não respondeu.
No Windows, a porta `64588` estava dentro de uma faixa TCP excluída. O
cluster foi recriado com `--api-port 127.0.0.1:6443`; a API então ficou
acessível, os dois nós ficaram `Ready` e `/readyz` retornou `ok`.

!!! warning "Estado atual do deploy da aplicação"
    O pull público de PostgreSQL, backend e frontend foi confirmado com
    Pods temporários usando `imagePullPolicy: Always`, sem reconstruir ou
    importar imagens. O Helm está `deployed` (revisão 3), os três
    Deployments estão disponíveis, o HPA retornou a 1 réplica após a carga
    e o PVC está `Bound`. Os testes de interface, API, reconciliação e
    persistência também passaram nesta execução.

```text
> k3d cluster list
NAME            SERVERS   AGENTS   LOADBALANCER
guessgame-lab   1/1       1/1      true

> kubectl config current-context
k3d-guessgame-lab

> kubectl get nodes -o wide --request-timeout=20s
NAME                          STATUS   ROLES
k3d-guessgame-lab-server-0    Ready    control-plane,master
k3d-guessgame-lab-agent-0     Ready    <none>

> kubectl get --raw=/readyz --request-timeout=10s
ok

> docker port k3d-guessgame-lab-serverlb
6443/tcp -> 127.0.0.1:6443
```

O `k3d cluster list` consulta clusters Docker existentes e não cria nenhum.
Depois do reset, ele mostrou somente `guessgame-lab`. Clusters k3d pertencem
ao ambiente Docker, não à pasta do repositório: clonar o Git em outra pasta
não cria outro cluster nem altera o contexto kubeconfig.

Quando `guessgame-lab` ainda não existir, o comando
`k3d cluster create guessgame-lab --servers 1 --agents 1 --api-port 127.0.0.1:6443 --wait` solicita
um nó server, um agent e aguarda a criação. Saída observada na recriação:

```text
Creating node 'k3d-guessgame-lab-server-0'
Creating node 'k3d-guessgame-lab-agent-0'
Creating LoadBalancer 'k3d-guessgame-lab-serverlb'
Cluster 'guessgame-lab' created successfully!
```

As imagens, mensagens de progresso e tempos podem variar. `created
successfully` indica que o k3d terminou a criação, não que os workloads do
jogo foram instalados nem que a API está acessível pelo cliente. Se o nome
já estiver listado, pule a criação. Se a API falhar, confira o endpoint
publicado e as portas TCP excluídas no Windows; siga
[diagnóstico do endpoint no Windows](kubernetes/k3d.md#83-problema-de-endereco-no-windows)
e não prossiga até obter `Ready` e `ok`.

`kubectl config current-context` imprime um contexto, por exemplo
`k3d-guessgame-lab`; com kubeconfig ausente ou sem contexto, pode falhar.
`kubectl get nodes -o wide` consulta os objetos Node e mostra estado,
roles, versões, IPs e runtime; `Ready` é necessário antes de continuar.
`kubectl get --raw=/readyz` solicita a verificação de prontidão da API:
`ok` é o resultado esperado; falha de conexão indica que contexto/API não
está acessível, e não deve ser resolvida criando outro cluster às cegas.

Na tabela de nós foram omitidas colunas de idade, IP, sistema e kernel.
`SERVERS` e `AGENTS` indicam nós ativos sobre o total; `LOADBALANCER` indica
o balanceador da API criado pelo k3d. `Ready` indica que o nó reportou estar
pronto; `ROLES` identifica o plano de controle no server. `containerd` é o
runtime dos containers dos Pods **dentro** dos nós k3s. `/readyz` é uma
verificação de prontidão da API, não um teste completo do jogo.

Para relacionar os nós a containers Docker, execute:

```text
k3d node list
docker ps --filter name=k3d-guessgame-lab
```

O primeiro comando lista os objetos de nó conhecidos pelo k3d. No teste,
ele retornou:

```text
NAME                         ROLE           CLUSTER         STATUS
k3d-guessgame-lab-agent-0    agent          guessgame-lab   running
k3d-guessgame-lab-server-0   server         guessgame-lab   running
k3d-guessgame-lab-serverlb   loadbalancer   guessgame-lab   running
k3d-guessgame-lab-tools                     guessgame-lab   running
```

O cluster `guessgame-lab` foi o único na listagem após o reset. `tools` é um
container auxiliar do k3d, não um nó Kubernetes que executa os Pods. Os
demais estados mudam com a execução. O segundo comando filtra containers
Docker pelo nome; sem correspondências, imprime somente o cabeçalho.

Trecho observado no Docker, selecionado para o cluster de laboratório:

```text
NAMES                        IMAGE                            STATUS
k3d-guessgame-lab-serverlb   ghcr.io/k3d-io/k3d-proxy:5.8.3   Up About a minute
k3d-guessgame-lab-agent-0    rancher/k3s:v1.31.5-k3s1         Up About a minute
k3d-guessgame-lab-server-0   rancher/k3s:v1.31.5-k3s1         Up About a minute
```

O `serverlb` encaminha acesso aos servidores Kubernetes; não é o frontend
do jogo nem um Ingress. Cada nó visível em `kubectl get nodes` é um
container Docker com k3s. Os Pods são executados pelo containerd dentro
desses nós; por isso, não precisam aparecer como containers em `docker ps`
do host. O k3d também pode criar um container auxiliar `tools`, inclusive
encerrado quando não estiver sendo usado.

**Plano de controle e nós: o que está instalado pelo k3s**

O comando `k3d cluster create` configura um server e um agent; o chart do
jogo **não instala nem configura** a API, o scheduler ou o kubelet. Por isso,
não existe um manifesto desses componentes em `k8s/guessgame`. A tabela mostra
suas funções e como observar seus efeitos, sem supor que cada função seja um
Pod separado no k3s:

| Componente | Papel no Guess Game | Como consultar nesta etapa |
|---|---|---|
| API server | Recebe consultas do kubectl e recursos enviados pelo Helm | `kubectl get --raw=/readyz` |
| Armazenamento do controle | Guarda o estado dos objetos da API; não guarda as partidas do jogo | Consulte a [explicação de armazenamento](kubernetes/kubernetes.md#plano-de-controle-armazenamento-do-estado); não altere os arquivos internos |
| Scheduler | Escolhe um nó elegível para cada Pod novo | `kubectl get nodes -o wide`; após instalar, veja a coluna `NODE` dos Pods |
| Controller manager | Reconcilia Deployments, ReplicaSets, endpoints e HPA | Após instalar, consulte os objetos e execute o teste da etapa 6 |
| Kubelet | Em cada nó, acompanha Pods e executa as sondas | Confira nós `Ready`; após instalar, use `describe deployment` e `describe pod` |
| Runtime containerd | Executa os containers dos Pods nos nós | Confira `CONTAINER-RUNTIME` em `kubectl get nodes -o wide` |
| Rede de Pods e Services | Transporta tráfego entre Pods e encaminha conexões aos Services | Após instalar, consulte Services e EndpointSlices na etapa 4 |

Para confirmar também as versões do cliente e do servidor:

```text
> kubectl version
Client Version: v1.31.5
Kustomize Version: v5.4.2
Server Version: v1.31.5+k3s1
```

O servidor informado é o da API acessada pelo contexto atual. No k3s,
SQLite é geralmente o armazenamento padrão de um servidor único, mas não
foi inspecionado nesta consulta: não trate essa possibilidade como prova de
qual armazenamento está ativo. Ele é distinto do PostgreSQL e do PVC das
partidas.

Como evidência adicional, os comandos a seguir foram executados nos
**containers Docker dos nós do laboratório**; ajuste os nomes ao seu cluster:

```text
> docker exec k3d-guessgame-lab-server-0 ps -A -o pid,comm
PID   COMMAND
39    k3s
116   containerd
> docker exec k3d-guessgame-lab-agent-0 ps -A -o pid,comm
PID   COMMAND
38    k3s
107   containerd
```

São trechos de listagens maiores; PIDs variam. Eles demonstram processos
`k3s` e `containerd` em ambos os nós, não provam processos separados para
cada função interna. A implementação de rede do k3s pode usar Flannel e
kube-proxy; a configuração efetiva depende do cluster, e este comando não
identifica ou comprova cada implementação. Veja
[arquitetura Kubernetes](kubernetes/kubernetes.md#arquitetura-plano-de-controle-e-nos-de-trabalho)
e [componentes do k3d](kubernetes/k3d.md#2-componentes-de-um-cluster-k3d).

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

No laboratório, a consulta à API de métricas e aos nós retornou:

```text
> kubectl get apiservice v1beta1.metrics.k8s.io
NAME                     SERVICE                      AVAILABLE   AGE
v1beta1.metrics.k8s.io   kube-system/metrics-server   True        27h
> kubectl top nodes
NAME                         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
k3d-guessgame-lab-agent-0    74m          0%     335Mi           4%
k3d-guessgame-lab-server-0   55m          0%     633Mi           8%
```

`AVAILABLE=True` indica que a API agregada de métricas estava disponível.
`74m` significa 74 milésimos de CPU; `Mi` indica mebibytes. As métricas
são amostras e mudam com a carga; valores arredondados podem aparecer como
`0%`. O Metrics Server recolhe métricas dos nós para a API de métricas;
o HPA usa essas medições para calcular réplicas, quando configurado para CPU.
O Metrics Server pertence ao k3s neste laboratório: não há template dele no
chart do jogo. Configurações e diagnóstico estão no
[guia de HPA](kubernetes/hpa.md#2-componentes-e-instalacao).

**Leitura dos comandos de Metrics Server.** A consulta
`rollout status deployment/metrics-server --timeout=5m` imprime
`deployment "metrics-server" successfully rolled out` quando a réplica
está disponível antes do prazo. `kubectl get apiservice
v1beta1.metrics.k8s.io` deve mostrar `AVAILABLE True`; `kubectl top nodes`
deve retornar CPU e memória recentes. `ServiceUnavailable`, `<unknown>` ou
`Metrics API not available` significa que não há métricas utilizáveis:
aguarde a coleta e siga o diagnóstico do HPA; não prossiga como se autoscaling
estivesse validado.

#### 3. Instalar e conferir os componentes

!!! warning "Não instalar enquanto a API estiver inacessível"
    O cluster recriado ainda não foi validado pela API. Os comandos abaixo
    descrevem a sequência a executar após confirmar os nós `Ready` e
    `/readyz` igual a `ok`. Saídas de instalações anteriores são históricas
    e não comprovam que exista uma release no cluster atual.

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

**Instalação e inspeção, linha a linha.** Na instalação anterior do laboratório
de 16/12, os trechos abaixo foram registrados. O comando de instalação não
foi repetido na consulta de 18/12, para não alterar a release existente:

```text
> helm lint .\k8s\guessgame
1 chart(s) linted, 0 chart(s) failed
> helm upgrade --install guessgame .\k8s\guessgame --namespace guessgame --create-namespace --wait --timeout 10m
Release "guessgame" does not exist. Installing it now.
STATUS: deployed
```

`lint` valida o chart e encontrou zero falhas; não instala recursos.
`upgrade --install` instala quando não existe release e atualiza quando já
existe; `--namespace` seleciona o namespace, `--create-namespace` o cria se
necessário, e `--wait --timeout 10m` aguarda prontidão até o limite indicado.
`deployed` indica que o Helm concluiu a operação; não substitui os testes
funcionais. Não reutilize uma release existente sem verificar sua origem.
O aviso `[INFO] Chart.yaml: icon is recommended` é informativo; com
`0 chart(s) failed`, o lint passou. O comando de instalação pode imprimir
mensagens de criação, aguardar os recursos e terminar com `STATUS: deployed`;
falha ou timeout exige inspeção antes de repetir. No ambiente com release
existente, `upgrade --install` pode atualizá-la: confirme a release antes de
executar.

Na consulta de 18/12, a saída da release foi, em trecho:

```text
> helm -n guessgame list
NAME      NAMESPACE   REVISION   STATUS     CHART             APP VERSION
guessgame guessgame   1          deployed   guessgame-1.0.0   1.0.0
```

`REVISION` é a revisão Helm; `CHART` e `APP VERSION` são versões declaradas
no chart. Elas não são, por si só, a tag de cada imagem.

`helm -n guessgame list` lista apenas releases Helm naquele namespace;
sem releases, a saída é uma tabela sem linhas. Os comandos `rollout status`
seguintes consultam cada Deployment do k3s e imprimem uma linha
`successfully rolled out` quando disponível. Eles não alteram a configuração.
Uma falha de rollout aponta para o nome do Deployment e o timeout usado.

```text
> kubectl -n kube-system get deployments,pods -o wide
deployment.apps/coredns                  1/1
deployment.apps/local-path-provisioner   1/1
deployment.apps/metrics-server           1/1
deployment.apps/traefik                  1/1
pod/coredns-ccb96694c-cvx9f                 1/1 Running   k3d-guessgame-lab-server-0
pod/local-path-provisioner-5cf85fd84d-57mcl 1/1 Running   k3d-guessgame-lab-agent-0
pod/metrics-server-5985cbc9d7-pbc5j         1/1 Running   k3d-guessgame-lab-server-0
```

O trecho foi reduzido a nome, prontidão, estado e nó quando aplicável.
CoreDNS resolve nomes de Services; Metrics Server disponibiliza métricas;
local-path-provisioner provisiona volumes locais. Traefik estava instalado
nesse k3s, mas o Guess Game não exige Ingress. O namespace `kube-system`
separa esses componentes do namespace `guessgame`, que contém o jogo.

Os três comandos de acompanhamento do roteiro também retornaram:

```text
> kubectl -n kube-system rollout status deployment/coredns --timeout=5m
deployment "coredns" successfully rolled out
> kubectl -n kube-system rollout status deployment/metrics-server --timeout=5m
deployment "metrics-server" successfully rolled out
> kubectl -n kube-system rollout status deployment/local-path-provisioner --timeout=5m
deployment "local-path-provisioner" successfully rolled out
```

`rollout status` consulta a disponibilidade do Deployment e aguarda até o
limite informado; cada linha de sucesso diz respeito apenas ao Deployment
nomeado. Para inspecionar ConfigMap e Secret sem exibir seus valores:

```text
> kubectl -n guessgame get configmap guessgame-frontend-nginx
NAME                       DATA   AGE
guessgame-frontend-nginx   1      27h
> kubectl -n guessgame get secret guessgame-database
NAME                 TYPE     DATA   AGE
guessgame-database   Opaque   2      27h
```

`DATA` conta as entradas; `Opaque` é o tipo genérico do Secret. O comando
não imprime os valores. Um Secret Kubernetes não substitui, por si só, uma
política de controle de acesso e proteção de credenciais.
`kubectl get configmap ...` imprime somente metadados e número de chaves
sem `-o yaml`; `kubectl get secret ...` também não revela os dados sem uma
opção que os serialize. Preserve esse cuidado ao coletar saídas.

O namespace também pode ser consultado diretamente:

```text
> kubectl get namespace guessgame
NAME        STATUS   AGE
guessgame   Active   28h
```

`Active` identifica o namespace disponível. O chart usa esse namespace
escolhido na instalação Helm; `kube-system` é outro namespace. O comando
`--create-namespace` do Helm, não um template do chart, cria o namespace
caso ele ainda não exista.

```text
> kubectl -n guessgame get deployments,replicasets,pods,services,pvc,hpa -o wide
deployment.apps/guessgame-backend    1/1   1   1
deployment.apps/guessgame-database   1/1   1   1
deployment.apps/guessgame-frontend   1/1   1   1
replicaset.apps/guessgame-backend-d4cbd57d7   1   1   1
pod/guessgame-backend-d4cbd57d7-7wx72     1/1 Running   k3d-guessgame-lab-agent-0
pod/guessgame-database-6cf99b94cb-vs9rn   1/1 Running   k3d-guessgame-lab-agent-0
pod/guessgame-frontend-8b55bbbdd-9pz5l    1/1 Running   k3d-guessgame-lab-agent-0
service/backend    ClusterIP   10.43.94.4      5000/TCP
service/database   ClusterIP   10.43.105.13    5432/TCP
service/frontend   ClusterIP   10.43.142.214   80/TCP
persistentvolumeclaim/guessgame-database   Bound   1Gi   RWO   local-path
horizontalpodautoscaler.autoscaling/guessgame-backend   cpu: 1%/50%   1   3   1
```

Trecho reduzido: foram omitidos campos, ReplicaSets antigos e os demais
ReplicaSets. Nos Deployments, `1/1` indica uma réplica disponível entre uma
desejada; o ReplicaSet mantém os Pods previstos pelo Deployment. `Running`
e `1/1` indicam Pod em execução com seu container pronto. `ClusterIP` é um
endereço interno estável do Service; ele seleciona Pods por labels. O PVC
`Bound` está associado a um volume de `1Gi`; `RWO` é ReadWriteOnce, não uma
garantia de backup. O último registro indica CPU, mínimo, máximo e réplicas
do HPA, nessa ordem.

```text
> kubectl -n guessgame get endpointslice
NAME             ADDRESSTYPE   PORTS   ENDPOINTS    AGE
backend-jxkfv    IPv4          5000    10.42.0.37   27h
database-nggwz   IPv4          5432    10.42.0.36   27h
frontend-pm57q   IPv4          80      10.42.0.38   27h
> kubectl -n guessgame top pods
NAME                                  CPU(cores)   MEMORY(bytes)
guessgame-backend-d4cbd57d7-7wx72     1m           38Mi
guessgame-database-6cf99b94cb-vs9rn   4m           32Mi
guessgame-frontend-8b55bbbdd-9pz5l    1m           14Mi
```

Os EndpointSlices registram destinos dos Services; os IPs dos Pods podem
mudar. `top pods` mostra uma amostra de consumo por Pod. A existência de
ConfigMap e Secret é verificada pelos comandos anteriores sem imprimir seus
dados: o ConfigMap configura o NGINX; o Secret contém configuração sensível
do banco e, neste projeto, usa credenciais demonstrativas.

**Como o chart define cada componente**

Os recortes abaixo vêm de `k8s/guessgame/templates/` e de
`k8s/guessgame/values.yaml`. `{{ ... }}` é sintaxe **Helm**, não YAML pronto:
os blocos são trechos para leitura, não manifestos completos para `kubectl
apply`. O Helm substitui os valores ao renderizar o chart. Os nomes de Pods,
IPs, idades e métricas das saídas variam.

**Backend — Deployment, Pod, imagem, recursos e sondas.**
Trechos de `templates/backend.yaml`:

```yaml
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
          image: {{ .Values.images.backend | quote }}
```

```yaml
          startupProbe:
            httpGet:
              path: /health
              port: 5000
            failureThreshold: 30
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            periodSeconds: 10
          resources:
            {{- toYaml .Values.backend.resources | nindent 12 }}
```

O Deployment descreve o modelo do Pod; o ReplicaSet controla suas réplicas.
Labels e seletor devem coincidir. A imagem vem dos valores do chart.
`startupProbe` protege a inicialização; `readinessProbe` determina se o Pod
pode receber tráfego do Service; `livenessProbe` detecta falhas para reinício.
O kubelet executa as sondas. As falhas e tempos omitidos usam os padrões do
Kubernetes. A rota `/health` não comprova, por si só, acesso ao banco.

Trecho do ambiente do backend em `templates/backend.yaml`:

```yaml
            - name: FLASK_DB_TYPE
              value: postgres
            - name: FLASK_DB_HOST
              value: database
            - name: FLASK_DB_NAME
              value: {{ .Values.database.name | quote }}
            - name: FLASK_DB_USER
              valueFrom:
                secretKeyRef:
                  name: guessgame-database
                  key: username
            - name: FLASK_DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: guessgame-database
                  key: password
```

`database` é o nome do Service resolvido pelo DNS interno. As credenciais
são carregadas das chaves do Secret, sem expor seus valores no Deployment.
O PostgreSQL consome as mesmas chaves na inicialização; variáveis de
ambiente são configuração do container, não objetos Kubernetes separados.

Trecho dos valores efetivos padrão:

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

O scheduler considera requests ao escolher o nó; o HPA usa o request de CPU
como referência. Os limites restringem recursos do container, não definem
o número de Pods. O Deployment backend não fixa `spec.replicas`; o HPA ajusta
essa escala. Consulte sem imprimir credenciais:

```text
> kubectl -n guessgame describe deployment guessgame-backend
Selector:  app=guessgame-backend
Replicas:  1 desired | 1 updated | 1 total | 1 available | 0 unavailable
Image:     igbarretoib/guessgame-backend:k8s-1.0.1
Limits:    cpu: 500m  memory: 512Mi
Requests:  cpu: 100m  memory: 128Mi
Liveness:  http-get http://:5000/health delay=0s timeout=1s period=10s #success=1 #failure=3
Readiness: http-get http://:5000/health delay=0s timeout=1s period=5s #success=1 #failure=3
Startup:   http-get http://:5000/health delay=0s timeout=1s period=5s #success=1 #failure=30
```

Trecho reduzido do resultado observado em 18/12. Para consultar um Pod
específico, escolha o nome real em `kubectl -n guessgame get pods -o wide`
e execute `kubectl -n guessgame describe pod NOME_DO_POD`; não copie um
sufixo de execução anterior.

O comando `describe deployment` imprime seletor, réplica desejada e
disponível, imagem, recursos, sondas, variáveis e eventos. A saída completa
do backend mostrava `Available=True`, imagem publicada e referências ao
Secret marcadas como `<set to the key ...>`; esse formato confirma a
referência sem revelar o valor. Se `Available=False`, consulte as condições,
os eventos e os Pods associados antes de continuar.

**Banco — Secret, PVC e Deployment.** Trechos de
`templates/database.yaml`:

```yaml
kind: Secret
metadata:
  name: guessgame-database
type: Opaque
stringData:
  username: {{ .Values.database.user | quote }}
  password: {{ .Values.database.password | quote }}
```

```yaml
kind: PersistentVolumeClaim
metadata:
  name: guessgame-database
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: {{ .Values.database.storage }}
```

O Secret fornece as chaves `username` e `password`; o PVC solicita
armazenamento. Os valores demonstrativos estão no chart, portanto não são
adequados para produção. Evite `helm get manifest`, `kubectl get secret -o
yaml` e saídas equivalentes em registros públicos: elas podem revelar
credenciais. `ReadWriteOnce` permite montagem de leitura/escrita por um
único nó, não significa obrigatoriamente um único Pod.

```yaml
kind: Deployment
metadata:
  name: guessgame-database
spec:
  replicas: 1
  strategy:
    type: Recreate
```

```yaml
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: guessgame-database
```

`Recreate` substitui os Pods antigos antes de iniciar os novos durante uma
atualização, podendo causar interrupção. O container monta o PVC em
`/var/lib/postgresql/data`; `PGDATA` aponta para seu subdiretório `pgdata`.
O banco usa `postgres:16-alpine`; seu Service escuta na porta 5432. As
sondas executam `pg_isready` dentro do container.

```text
> kubectl -n guessgame describe deployment guessgame-database
Replicas:      1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:  Recreate
Image:         postgres:16-alpine
Port:          5432/TCP
Mounts:        /var/lib/postgresql/data from data (rw)
ClaimName:     guessgame-database
```

Trecho reduzido observado no laboratório; o `describe` mostra referências
ao Secret, não seus valores. O vínculo `Bound` e o teste de persistência
aparecem nas etapas 4 e 8.
O `describe` do banco também mostrou `Readiness` e `Liveness` com
`pg_isready`; o `describe` do frontend mostrou ambas as sondas HTTP na
porta 80. Esses resultados podem ser acessados pelos comandos
`kubectl -n guessgame describe deployment guessgame-database` e
`kubectl -n guessgame describe deployment guessgame-frontend`, já executados
acima. `kubectl get pvc` deve mostrar `Bound`; `Pending` pede investigação
da StorageClass, provisionador e eventos do PVC.

Os probes do banco definidos no template usam um comando executado dentro
do container:

```yaml
          readinessProbe:
            exec:
              command: [sh, -c, 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"']
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            exec:
              command: [sh, -c, 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"']
            initialDelaySeconds: 30
            periodSeconds: 10
```

O kubelet executa `pg_isready`: readiness controla se o Pod pode receber
tráfego pelo Service e liveness pode provocar reinício após falhas
consecutivas. No template, os limites de falhas não foram definidos e usam
os padrões do Kubernetes. Uma sonda aprovada não substitui backup nem teste
de leitura e escrita da aplicação.

**Frontend — ConfigMap, Deployment e Service.** Trechos de
`templates/frontend.yaml`:

```yaml
kind: ConfigMap
metadata:
  name: guessgame-frontend-nginx
data:
  default.conf: |
    server {
      listen 80;
      server_name localhost;
      root /usr/share/nginx/html;
      index index.html;

      location = /create {
        proxy_pass http://backend:5000;
        proxy_set_header Host $host;
      }
```

O trecho foi interrompido dentro de `default.conf`; o arquivo completo
também encaminha `/guess/` e `/health`, e serve a interface em `/`. O
ConfigMap fornece a configuração do NGINX ao container do frontend.

```yaml
  replicas: {{ .Values.frontend.replicas }}
```

```yaml
          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
      volumes:
        - name: nginx-config
          configMap:
            name: guessgame-frontend-nginx
```

O padrão em `values.yaml` é uma réplica. O volume monta a chave
`default.conf` do ConfigMap como arquivo. As sondas do frontend consultam
`/` na porta 80, enquanto o Service frontend fornece o endereço interno.

O Service frontend está definido assim:

```yaml
kind: Service
metadata:
  name: frontend
spec:
  type: ClusterIP
  selector:
    app: guessgame-frontend
  ports:
    - port: 80
      targetPort: 80
```

O seletor encontra os Pods frontend pela label; o Service dá um endereço
estável interno. O manifesto não define `NodePort`, Ingress nem Gateway.
O acesso externo de laboratório é feito pelo túnel `kubectl port-forward`
da etapa 5.

```text
> kubectl -n guessgame describe deployment guessgame-frontend
Replicas:  1 desired | 1 updated | 1 total | 1 available | 0 unavailable
Image:     igbarretoib/guessgame-frontend:k8s-1.0.0
Port:      80/TCP
Mounts:    /etc/nginx/conf.d/default.conf from nginx-config (rw,path="default.conf")
Name:      guessgame-frontend-nginx
```

Trecho reduzido da consulta real; a última linha é o nome do ConfigMap na
seção de volumes. O mapeamento da porta local é feito depois, na etapa 5.

**Services e seletores.** Exemplo real de `templates/backend.yaml`:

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

O seletor coincide com a label do Pod backend. O tipo omitido assume o
padrão `ClusterIP`; `port` recebe a conexão no Service e `targetPort` a
encaminha à porta do Pod. Os Services `frontend` e `database` usam seus
próprios seletores e portas 80 e 5432. Consulte:

O Service do banco em `templates/database.yaml`:

```yaml
kind: Service
metadata:
  name: database
spec:
  selector:
    app: guessgame-database
  ports:
    - port: 5432
      targetPort: 5432
```

`backend` e `database` também são `ClusterIP`, pois não declaram outro tipo.
Os três Services são internos; a ausência de `EXTERNAL-IP` é esperada e o
port-forward seleciona o Service frontend sem adicionar um recurso de
entrada externo.

```text
> kubectl -n guessgame get services
NAME       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
backend    ClusterIP   10.43.94.4      <none>        5000/TCP   28h
database   ClusterIP   10.43.105.13    <none>        5432/TCP   28h
frontend   ClusterIP   10.43.142.214   <none>        80/TCP     28h
```

`EXTERNAL-IP <none>` não impede o acesso por port-forward. Os detalhes de
cada objeto e dos campos estão em
[manifestos do Guess Game](kubernetes/manifestos.md#6-manifestos-do-backend),
[manifestos do banco](kubernetes/manifestos.md#7-manifestos-do-banco-de-dados),
[manifestos do frontend](kubernetes/manifestos.md#8-manifestos-do-frontend)
e [estrutura do Helm](kubernetes/helm.md#5-como-os-templates-do-guess-game-funcionam).

##### 3.1. Testar execução em cada nó

Confira `kubectl get nodes` antes do teste. Os exemplos usam os hostnames
fixos do cluster `guessgame-lab` criado na etapa 2. Os blocos criam dois Pods de teste, esperam que estejam
prontos, mostram logs e nós, e removem apenas os Pods que criaram.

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

Dentro do bloco, atribuições como `server`, `agent`, `name` e `$manifest`
não imprimem saída. O laço envia um manifesto por vez; `nodeSelector`
restringe o hostname elegível. `kubectl create -f -` lê o YAML da entrada
padrão e imprime `pod/... created`; `wait` consulta a condição Ready; `logs`
imprime `teste-no-ok`; `get pods -o wide` apresenta a coluna `NODE`. A
função `cleanup` do Bash (`trap EXIT`) ou `finally` do PowerShell tenta
remover somente os nomes que o bloco criou. Se um erro ocorrer, confira
`kubectl describe pod` e a consulta de limpeza antes de repetir.

No laboratório em 18/12, com os hostnames ajustados para `guessgame-lab`,
o bloco PowerShell criou, consultou e removeu os Pods. Saída reduzida:

```text
pod/teste-no-server created
pod/teste-no-agent created
pod/teste-no-server condition met
teste-no-ok
pod/teste-no-agent condition met
teste-no-ok
NAME              READY   STATUS    NODE
teste-no-agent    1/1     Running   k3d-guessgame-lab-agent-0
teste-no-server   1/1     Running   k3d-guessgame-lab-server-0
pod "teste-no-server" deleted
pod "teste-no-agent" deleted
```

O `nodeSelector` restringiu cada Pod ao hostname solicitado; o scheduler
atribuiu os Pods e o kubelet de cada nó acionou o runtime. `condition met`
indica prontidão e `teste-no-ok` veio dos logs do container `probe`. A
limpeza removeu apenas os dois Pods criados pelo teste.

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

Na consulta de 18/12 ao laboratório:

```text
> kubectl -n guessgame exec deployment/guessgame-database -- pg_isready -U guessuser -d guessgame
/run/postgresql:5432 - accepting connections
> kubectl get storageclass
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer
```

`exec` executa `pg_isready` no container do PostgreSQL; a resposta mostra
que o servidor aceita conexões, não que todas as operações do jogo passaram.
A tabela da StorageClass foi reduzida. `WaitForFirstConsumer` posterga a
associação até haver um consumidor agendado; `Delete` é a política de
recuperação do volume provisionado e reforça a necessidade de backup.
`kubectl get storageclass` lista classes do cluster, não do namespace. A
classe `local-path` é criada pelo k3s; não é declarada nos templates do
Guess Game.

Para acompanhar a associação entre a solicitação e o volume criado:

```text
> kubectl -n guessgame get pvc guessgame-database
NAME                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
guessgame-database   Bound    pvc-6bf4a557-704f-475c-a86b-bd5fe0b4ebfd   1Gi        RWO            local-path
> kubectl get pv
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                          STORAGECLASS
pvc-6bf4a557-704f-475c-a86b-bd5fe0b4ebfd   1Gi        RWO            Delete           Bound    guessgame/guessgame-database   local-path
```

As tabelas foram reduzidas. O nome na coluna `VOLUME` do PVC corresponde ao
nome do PV; `CLAIM` aponta de volta ao namespace e PVC da aplicação. O chart
define o PVC, não um PV com esse nome: o provisionador do k3s criou o volume
para essa execução. `local-path` armazena dados localmente no ambiente do nó;
não é replicação nem backup. Veja
[PVC, PV e StorageClass](kubernetes/kubernetes.md#persistencia-pvc-pv-e-storageclass)
e [manifesto do PVC](kubernetes/manifestos.md#72-persistentvolumeclaim).
`kubectl get pv` mostra volumes persistentes de todo o cluster; o PV
observado foi criado pelo provisionador, não por um template do chart.

Depois do teste de escala descrito adiante, as consultas por Service
mostraram três destinos para o backend e um para o banco:

```text
> kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=backend
NAME            ADDRESSTYPE   PORTS   ENDPOINTS
backend-jxkfv   IPv4          5000    10.42.0.37,10.42.0.40,10.42.1.46
> kubectl -n guessgame get endpointslice -l kubernetes.io/service-name=database
NAME             ADDRESSTYPE   PORTS   ENDPOINTS
database-nggwz   IPv4          5432    10.42.0.36
```

As colunas de idade foram omitidas. A label filtra o EndpointSlice do
Service indicado; o aumento dos destinos do backend acompanhou as três
réplicas observadas. O teste Python apresentado acima, executado dentro de
um Pod backend, retornou:

```text
DNS backend: 10.43.94.4
DNS database: 10.43.105.13
HTTP frontend: {"status":"ok"}
TCP database: ok
```

As duas primeiras linhas mostram resolução DNS dos nomes dos Services para
seus ClusterIPs. A terceira indica resposta da rota de saúde acessada pelo
frontend; a quarta indica que uma conexão TCP ao banco foi aberta. Não são
endereços fixos a serem copiados para outro cluster.

**DNS interno e caminho de uma conexão.** No laboratório, o CoreDNS era
acessível pelo Service do sistema:

```text
> kubectl -n kube-system get services kube-dns
NAME       TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
kube-dns   ClusterIP   10.43.0.10   <none>        53/UDP,53/TCP,9153/TCP   28h
```

O nome `backend` é resolvido no namespace `guessgame` para o ClusterIP do
Service backend. O controlador de EndpointSlice acompanha os Pods
selecionados; a implementação de Services do cluster encaminha o tráfego a
um destino elegível. O backend usa o Service `database` na porta 5432,
conforme `FLASK_DB_HOST` no template:

```yaml
            - name: FLASK_DB_HOST
              value: database
```

O DNS e a rede do cluster são instalados pelo k3s, não pelo chart do jogo.
O DNS responde em 53/UDP e 53/TCP; a porta 9153 é usada para métricas do
CoreDNS. A configuração efetiva de CNI e Service depende do cluster: a
resolução e as conexões acima não identificam sozinhas o plugin utilizado.
Consulte [rede, CNI e kube-proxy](kubernetes/kubernetes.md#nos-de-trabalho-rede-cni-e-kube-proxy)
e [DNS e complementos](kubernetes/kubernetes.md#dns-e-complementos-do-cluster).

#### 5. Acessar o frontend e jogar

Confira se a porta local `8080` está livre. O frontend do Docker Compose
também usa essa porta por padrão; não execute os dois acessos na mesma porta.
Se preferir, use `8082:80` no comando abaixo e substitua `8080` por `8082`
nos endereços e comandos dos testes seguintes.

Em um terminal, no Linux/WSL ou PowerShell, mantenha aberto:

```text
kubectl -n guessgame port-forward --address 127.0.0.1 service/frontend 8080:80
```

O processo fica em primeiro plano. Saída normal:

```text
Forwarding from 127.0.0.1:8080 -> 80
```

Isso confirma o túnel local para a porta 80 do Service frontend; não é uma
saída do NGINX nem expõe um Ingress. Erro `address already in use` indica
que outra aplicação ocupa a porta: escolha uma porta local livre. O túnel só
permanece ativo enquanto esse terminal estiver aberto.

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

Na sequência Linux, `curl -fsS` imprime a resposta e falha em erro HTTP ou
de conexão; `RESPONSE=...` guarda JSON sem mostrá-lo; Python extrai `game_id`;
`printf` o imprime. A última chamada exibe o JSON de resultado. No PowerShell,
`Invoke-RestMethod` desserializa JSON como objeto; atribuições não imprimem,
`Write-Host` mostra o identificador, e a última chamada imprime o objeto
`result`. O identificador é aleatório. Se o health não responder, verifique
que o port-forward continua rodando e consulte logs/endpoints antes de criar
partidas adicionais.

**Registro anterior, 16/12, com porta local 18081** — trechos das consultas
feitas por um túnel para o mesmo Service:

```text
GET / HTTP 200
GET /health: ok
POST /create: game_id=BqkV4s4H
POST /guess: Correct
Registros no PostgreSQL para a partida: 1
```

`200` indica resposta HTTP de sucesso; `game_id` identifica a partida e
muda a cada criação. `Correct` é a resposta ao palpite igual à senha de
teste. O registro no PostgreSQL foi confirmado por consulta separada, não
pela resposta HTTP. O `port-forward` liga uma porta local ao Service frontend;
o NGINX encaminha as rotas da API ao Service backend. O teste não expõe o
Service na rede externa e o túnel deve permanecer aberto durante o acesso.

No teste adicional de 18/12, foi usada a porta alternativa `18083`, já que
a porta local deve estar livre. Comando e primeira linha observada no
terminal do túnel:

```text
> kubectl -n guessgame port-forward --address 127.0.0.1 service/frontend 18083:80
Forwarding from 127.0.0.1:18083 -> 80
```

Em outro terminal, `GET /` retornou HTTP 200 e `GET /health` retornou
`ok`. O túnel também registrou uma conexão encerrada pela outra ponta depois
de uma das requisições; esses dois resultados HTTP não demonstram uma sessão
livre de erros de transporte. O túnel de teste foi encerrado ao final.
Para o roteiro padrão use `8080:80` se a porta estiver livre. Consulte
[port-forward no guia kubectl](kubernetes/kubectl.md#81-port-forward).
Pressionar `Ctrl+C` interrompe o processo local do `port-forward` e retorna
ao prompt; não remove recursos Kubernetes.

#### 6. Testar a reconciliação do controlador

Este teste cria um Deployment **temporário**, não apaga Pods do jogo e é
igual no Linux e PowerShell. Antes de começar, confira que o nome está livre:

```text
kubectl -n guessgame get deployment teste-reconciliacao --ignore-not-found
kubectl -n guessgame get pods -l app=teste-reconciliacao
```

Se o Deployment não existe, `--ignore-not-found` não mostra erro e a
consulta de Pods retorna uma tabela vazia ou `No resources found`. Qualquer
linha que identifique o Deployment ou Pods significa que o nome está ocupado:
escolha outro nome e label consistentes em todas as consultas e na limpeza.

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

Leitura linha a linha: `create deployment` imprime
`deployment.apps/... created`; `rollout status` aguarda e imprime
`successfully rolled out`; `get pods` mostra o nome aleatório e a coluna
`NODE`; `delete pod` imprime que o Pod foi apagado e o ReplicaSet cria
outro; o segundo `rollout status` confirma a substituição; `get replicaset`
mostra desired/current/ready; por fim, `delete deployment` imprime
`deployment.apps "..." deleted`. Sufixos e nó do Pod variam. Se `wait`
ou rollout expirar, pare e consulte `describe pod` e eventos; não suponha
que a substituição ocorreu.

**Resultado do teste temporário em 18/12**, com nomes e colunas reduzidos:

```text
deployment.apps/teste-reconciliacao created
deployment "teste-reconciliacao" successfully rolled out
teste-reconciliacao-6ffb9976cf-cpprn   1/1   Running
pod "teste-reconciliacao-6ffb9976cf-cpprn" deleted
deployment "teste-reconciliacao" successfully rolled out
teste-reconciliacao-6ffb9976cf-s9j2k   1/1   Running
teste-reconciliacao-6ffb9976cf   1   1   1
deployment.apps "teste-reconciliacao" deleted
```

O sufixo do Pod mudou de `cpprn` para `s9j2k`: o ReplicaSet criou um
substituto para manter uma réplica desejada. `successfully rolled out`
indica que o Deployment atingiu a condição de disponibilidade; os três
números do ReplicaSet são desejadas, atuais e prontas. Ao final, o
Deployment temporário foi removido.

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

Antes da carga, `get hpa` deve mostrar CPU atual/alvo, mínimo, máximo e
réplicas; `top pods` lista uso recente por Pod; a consulta do Pod com
`--ignore-not-found` fica sem linhas se o nome estiver livre. `run` imprime
`pod/teste-hpa created`; `wait` imprime `condition met` quando está pronto.
`get hpa -w` mantém o comando aberto e redesenha linhas conforme as métricas
mudam; ele não tem uma saída final enquanto estiver observando. `Ctrl+C`
encerra somente a observação. O gerador termina após 240 segundos.

Observe a CPU e o número de réplicas por até quatro minutos; interrompa a
observação com `Ctrl+C` assim que o backend escalar ou o prazo terminar. O
processo de carga termina automaticamente após 240 segundos.
**Mesmo em caso de falha**, encerre a carga removendo somente o Pod criado:

```text
kubectl -n guessgame delete pod teste-hpa --wait=true --timeout=90s
kubectl -n guessgame get pods -l app=guessgame-backend -o wide
kubectl -n guessgame describe hpa guessgame-backend
```

`delete pod --wait=true` imprime `pod "teste-hpa" deleted` após aguardar a
remoção. `get pods -o wide` mostra réplicas prontas e nós; `describe hpa`
mostra métricas, condições e eventos. Se o Pod não for encontrado, não
remova outro recurso; verifique o nome e o namespace.

O esperado é aumentar de 1 até no máximo 3 réplicas e manter Pods prontos.
Se não escalar, não declare sucesso: investigue métricas e eventos. A volta
para uma réplica pode levar vários minutos. No teste de 18/12, foram
observados tanto o aumento quanto a redução, apresentados abaixo.

**Configuração do HPA e Metrics Server.** O trecho abaixo vem de
`templates/backend.yaml` e é um template Helm, não YAML para aplicar
diretamente:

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

O Helm substitui os valores pelos padrões mostrados na etapa 3: mínimo 1,
máximo 3 e alvo de CPU 50% do request. A API de métricas, disponibilizada
pelo Metrics Server, fornece amostras; o controlador HPA calcula uma
quantidade desejada e altera a escala do Deployment. O ReplicaSet cria ou
remove Pods e os EndpointSlices acompanham os destinos. Não há escala do
banco ou frontend configurada por esse HPA.

**Nova execução no laboratório, 18/12**, usando o Pod temporário `teste-hpa`:

```text
> kubectl -n guessgame get hpa guessgame-backend
NAME                REFERENCE                      TARGETS       MINPODS   MAXPODS   REPLICAS
guessgame-backend   Deployment/guessgame-backend   cpu: 1%/50%   1         3         1
pod/teste-hpa created
pod/teste-hpa condition met
guessgame-backend   Deployment/guessgame-backend   cpu: 35%/50%    1   3   1
guessgame-backend   Deployment/guessgame-backend   cpu: 500%/50%   1   3   1
guessgame-backend   Deployment/guessgame-backend   cpu: 500%/50%   1   3   3
```

As linhas intermediárias repetidas e a coluna `AGE` foram omitidas. A carga
enviou requisições ao endpoint `/health`; a CPU média passou do alvo de
50% e o HPA alterou o Deployment até o máximo de três réplicas. `500%` é
relativo ao **request** de CPU de `100m` por container, não ao total de CPU
da máquina. O HPA pode continuar mostrando uma amostra antiga por algum
tempo. A distribuição observada após escalar foi:

```text
NAME                                READY   STATUS    NODE
guessgame-backend-d4cbd57d7-2x4bp   1/1     Running   k3d-guessgame-lab-server-0
guessgame-backend-d4cbd57d7-7wx72   1/1     Running   k3d-guessgame-lab-agent-0
guessgame-backend-d4cbd57d7-d4ttn   1/1     Running   k3d-guessgame-lab-agent-0
pod "teste-hpa" deleted
```

Após remover a carga, a redução é avaliada pelo HPA segundo métricas e
estabilização; não é imediata. Não interprete a eliminação do gerador como
prova, por si só, de que o scale down ocorreu.

Na consulta imediatamente posterior à remoção da carga, a CPU já mostrava
`1%/50%`, mas ainda havia três réplicas. Em uma consulta posterior no mesmo
laboratório, em 18/12, foi observada a redução:

```text
> kubectl -n guessgame get hpa guessgame-backend
NAME                REFERENCE                      TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
guessgame-backend   Deployment/guessgame-backend   cpu: 1%/50%   1         3         1          28h
> kubectl -n guessgame describe hpa guessgame-backend
Deployment pods:  1 current / 1 desired
AbleToScale     True   ReadyForNewScale
ScalingActive   True   ValidMetricFound
ScalingLimited  False  DesiredWithinRange
Normal  SuccessfulRescale  8m25s  horizontal-pod-autoscaler  New size: 3; reason: cpu resource utilization (percentage of request) above target
Normal  SuccessfulRescale  2m25s  horizontal-pod-autoscaler  New size: 1; reason: All metrics below target
```

O `describe` foi reduzido às condições e aos eventos relevantes. `ValidMetricFound`
indica métrica utilizável; os eventos registram scale up e scale down. As
idades são relativas ao instante da consulta; o tempo necessário pode variar.
Para acompanhar em outra execução, use `kubectl -n guessgame get hpa
guessgame-backend -w` e interrompa com `Ctrl+C`. Explicação do cálculo e
diagnóstico: [guia de HPA](kubernetes/hpa.md#3-como-o-hpa-calcula-a-escala).
Na redução, o controlador HPA atualiza o número desejado do Deployment; o
ReplicaSet remove Pods excedentes e os EndpointSlices deixam de anunciá-los.
Após estabilizar, `get hpa` e `get pods` devem indicar uma réplica.

#### 8. Testar persistência após reinícios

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

Confirme que os Pods novos estão `Ready`, o ReplicaSet antigo está com
`DESIRED 0` e o Service `backend` lista endpoints prontos. Aguarde 10
segundos para a propagação após a substituição (`Start-Sleep -Seconds 10` no
PowerShell ou `sleep 10` no Linux/WSL) e então repita o comando de palpite da
etapa 5 no mesmo terminal, usando `$GAME_ID`.
Ele deve retornar `Correct` e o PVC deve continuar `Bound`. Não copie IDs de
uma execução anterior. Isso demonstra persistência após esses reinícios no
mesmo cluster; não é backup nem prova sobrevivência à exclusão do PVC.

`rollout restart` imprime `deployment.apps/... restarted`; a alteração no
modelo do Pod solicita sua substituição. `rollout status` imprime a mensagem
de sucesso quando o Pod substituto está pronto; timeout ou falha requer
diagnóstico. `get pvc` deve continuar `Bound`. O palpite repetido imprime o
mesmo resultado de antes (`Correct` para a senha certa). O terminal do
`port-forward` precisa continuar ativo durante esse teste.

No teste anterior de 16/12, sem repetir os reinícios em 18/12, foram
registrados os seguintes trechos:

```text
deployment.apps/guessgame-database restarted
deployment "guessgame-database" successfully rolled out
deployment.apps/guessgame-backend restarted
deployment "guessgame-backend" successfully rolled out
Registros após reinícios: 1
POST /guess após reinícios: Correct
```

`rollout restart` solicita substituição dos Pods e `rollout status` aguarda
a disponibilidade. O registro e o palpite confirmaram a partida preservada
no PVC daquele cluster após os dois rollouts, não após exclusão do volume.

#### 9. Encerrar o acesso e consultar as evidências

Encerre o port-forward com `Ctrl+C`. O cluster e seus dados permanecem
ativos. Não execute `helm uninstall` ou exclusão de cluster sem backup: o
PVC e os dados podem ser removidos.

Ao pressionar `Ctrl+C`, o terminal do túnel volta ao prompt e o processo
local de encaminhamento termina. Isso não apaga Services, Pods, release ou
PVC. Para inspecionar sem alterar o cluster, use `helm -n guessgame list`,
`kubectl -n guessgame get all` e `kubectl -n guessgame get pvc`.

`kubectl get all` é um atalho para alguns tipos comuns, não uma listagem de
todos os objetos do cluster: PVCs, ConfigMaps, Secrets, HPA, Nodes e outros
tipos precisam de consultas explícitas como as deste guia. Evite imprimir
valores de Secrets.

Para saídas reais, verificação de Pods nos dois nós e testes mais detalhados,
consulte [Construção e testes do cluster](kubernetes/construcao-testes.md).
Conceitos e estrutura estão nos guias de
[Kubernetes](kubernetes/kubernetes.md),
[manifestos](kubernetes/manifestos.md), [Helm](kubernetes/helm.md)
e [HPA](kubernetes/hpa.md).
Na validação local de 18/12/2026, os pulls públicos foram forçados com
`imagePullPolicy: Always`; o deploy Helm e os testes funcionais, de
persistência, reconciliação e HPA passaram sem rebuild ou importação de
imagens. O cluster e o PVC foram mantidos durante a validação.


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

Saída observada na máquina de laboratório:

```text
Docker version 29.1.4-rd, build 3c6914c
```

O comando informa a versão do cliente Docker, não comprova sozinho que o
daemon esteja respondendo.

Em seguida, verifique o Docker Compose:

```bash
docker compose version
```

Saída observada:

```text
Docker Compose version v5.0.1
```

O valor é a versão do plugin Compose disponível no terminal; versões
anteriores ou posteriores podem apresentar outro formato.

Para confirmar se o Docker está funcionando:

```bash
docker info
```

`docker info` imprime várias seções, como `Server Version`, `Storage
Driver`, quantidade de `Containers` e `Images`, sistema operacional e
recursos do daemon. É uma saída longa e variável; procure informações de
**Server**. Se ocorrer erro de conexão, o cliente está instalado, mas o
daemon ainda não está acessível. Não publique a saída completa sem verificar
se contém detalhes internos do host.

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

O comando imprime linhas de build/pull e mensagens de criação ou
recriação dos serviços; ao terminar em sucesso, retorna ao prompt por causa
de `-d`. O texto depende do cache e da versão do Compose. A confirmação
operacional é `docker compose ps`: quatro serviços `Up` e, após os
healthchecks, `healthy`. Erro de build ou serviço `Exited`/`unhealthy` não
é aprovação; consulte os logs daquele serviço.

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
Ela não inicia o serviço `docs`. O Compose imprime as operações de build
e criação dos três serviços; valide os estados pelo comando `ps` abaixo.

### 3.6. Verificando os containers

Depois de iniciar os serviços, execute:

```bash
docker compose ps
```

O comando apresenta os containers e seus estados.

No laboratório, sem iniciar os serviços do jogo pelo Compose, a consulta
retornou somente o serviço de documentação:

```text
> docker compose ps
NAME             IMAGE                  SERVICE   STATUS                  PORTS
guessgame-docs   guessgame-docs:1.0.0   docs      Up 48 minutes (healthy) 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp
```

O trecho omite as colunas de comando e criação. `healthy` é o resultado do
healthcheck; `8081->80` mapeia a porta 8081 do host para a porta 80 do
container. A ausência dos outros serviços significa apenas que não estavam
ativos **nesse projeto Compose** na consulta, não que os Pods Kubernetes
estivessem parados. `docker compose up --build` e `down` não foram repetidos
nessa consulta, pois alterariam os containers existentes.

`docker compose ps` sem filtros mostra os serviços Compose ativos e suas
portas; `docker compose ps -a` também lista os parados e falhos, com seus
estados. Se os quatro serviços foram iniciados, procure database, backend,
frontend e docs. Na consulta do laboratório havia somente `guessgame-docs`,
`healthy`; esse resultado descreve a execução observada e não é a saída
esperada após subir os quatro serviços.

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

Quando todos estão saudáveis, `ps -a` lista os mesmos containers que `ps`;
se houve encerramento, `STATUS` mostra `Exited (...)`. Uma saída vazia ou
sem o serviço esperado exige conferir o diretório Compose e o resultado de
`up`.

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

`docker compose logs` imprime as linhas existentes dos serviços; com `-f`,
fica acompanhando novas linhas até `Ctrl+C`. `logs -f backend`, `frontend`,
`database` e `docs` restringem a fonte ao serviço indicado; horários,
prefixos e conteúdos variam. A ausência de linhas pode significar apenas
que o serviço ainda não escreveu logs. Verifique se os logs contêm dados
sensíveis antes de compartilhá-los.

### 3.8. Acessando a aplicação

Após a inicialização dos serviços, abra o navegador e acesse:

**Aplicação Guess Game:**

http://localhost:8080

O NGINX do frontend recebe a conexão pela porta `8080` da máquina e disponibiliza a interface web.

A comunicação com a API Flask é encaminhada internamente pelo NGINX para o serviço `backend`, na porta `5000` do ambiente Docker.

Não é necessário acessar diretamente o endereço interno `backend:5000` pelo navegador. Esse nome é utilizado na comunicação entre containers conectados à rede Docker.

No navegador, resultado esperado: a página Home do Guess Game aparece sem
erro de conexão. Um HTTP 200 confirma resposta do servidor web, mas o teste
de jogo em 6.3 confirma também a comunicação com a API. Se o site não abrir,
confira `docker compose ps`, o mapeamento `8080->80` e os logs frontend/backend.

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
O Compose imprime mensagens `Container ... Stopped`/`Removed` e
`Network ... Removed`; os nomes dependem do projeto e de seus recursos.
`docker compose ps -a` após a operação não deve listar containers ativos
desse projeto. O volume permanece porque não foi usada a opção `-v`.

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

Saída observada em 18/12:

```text
(sem texto no terminal; código de saída 0)
```

`--quiet` suprime a configuração renderizada. Nenhum texto e código de saída
zero significam validação concluída; mensagens de erro ou código diferente
de zero indicam problema na sintaxe, interpolação ou arquivo Compose.

Construa as imagens e inicie os serviços, solicitando três réplicas do backend:

```powershell
docker compose up --build -d --scale backend=3
```

Este comando constrói as imagens locais quando necessário, cria/inicia os
serviços e solicita três containers backend. Saída típica **ilustrativa**:

```text
[+] Building ...
[+] Running ...
Container ... Started
```

As linhas dependem de cache, versão Compose e containers existentes. O
comando iniciado em modo detached não prova que os healthchecks passaram;
use `ps` abaixo para conferir.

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

Na consulta real do laboratório, antes de iniciar os três serviços do jogo,
`docker compose ps` mostrou somente a documentação:

```text
NAME             IMAGE                  SERVICE   STATUS                  PORTS
guessgame-docs   guessgame-docs:1.0.0   docs      Up 23 minutes (healthy) 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp
```

Esse estado não é o resultado esperado após o `up` desta etapa. Depois de
executá-lo, devem aparecer um banco, três réplicas backend, frontend e docs.
`ps -a` inclui parados/falhos e os respectivos estados; não os confunda com
serviços saudáveis.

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

PowerShell formata o objeto JSON como tabela; `status` é o nome do campo e
`ok` seu valor. Uma exceção HTTP ou erro de conexão significa que o endpoint
não respondeu; confirme a porta, o container frontend e os logs backend.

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

Cada `logs --tail 80 SERVICO` imprime no máximo as últimas 80 linhas do
serviço selecionado; se não houver erro, ainda pode haver logs normais de
inicialização. O prefixo identifica container/réplica. Use a primeira
mensagem de erro e o contexto imediatamente anterior para diagnosticar; não
trate uma saída vazia como garantia de saúde.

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

As atribuições e a chamada HTTP são silenciosas até o objeto final. Saída
ilustrativa:

```text
GameId   Length
------   ------
Ab12Cd34      8
```

`GameId` varia em cada criação; `Length` deve ser 8. Se `$gameId` ficar vazio,
pare e examine a resposta de `POST /create`, em vez de enviar tentativas.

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

Saída JSON ilustrativa:

```text
result
------
Correct
```

O nome e conteúdo do campo confirmam que o palpite coincide com a senha.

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
O objeto impresso contém `result` começando com `Incorrect`; o texto pode
incluir dicas da lógica de comparação e não deve ser comparado literalmente
com um exemplo de outra versão.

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
Como `C` tem menos caracteres que `CASA`, a resposta tem `result` com
`Incorrect. Guess is too short`. Isso é uma resposta funcional da API, não
um erro HTTP.

Como verificação complementar, repita o fluxo pela interface web: abra `http://localhost:8080`, crie uma partida na página Maker, copie o `game_id`, acesse Breaker, informe o identificador e envie tentativas. Confirme que a interface apresenta os resultados recebidos da API.

### 6.4. Testar três réplicas e o balanceamento de carga

Solicite três instâncias do backend e confira os containers:

```powershell
docker compose up -d --scale backend=3
docker compose ps backend
```

Devem aparecer três containers do serviço `backend`, em estado `Up` e, após os healthchecks, `healthy`.
O primeiro comando imprime a ação de iniciar/recriar serviços; o segundo
mostra tabela com três linhas backend e a porta interna `5000/tcp` (sem
publicação direta). Nomes de container variam; três linhas `healthy` são
critério de prontidão.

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

`Start-Job` e atribuições não imprimem resultados durante a execução;
`Wait-Job` espera os 30 jobs. `Receive-Job` coleta exatamente os textos
`OK`, `RESPOSTA INESPERADA` ou `ERRO`; `Group-Object`/`Select-Object`
contam cada categoria. Saída esperada:

```text
Name Count
---- -----
OK      30
```

Não aprove se houver `ERRO` ou outra resposta; verifique os logs e repita
apenas após corrigir a causa. `Remove-Job` remove os jobs PowerShell, não
os containers.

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

`exec` imprime as linhas de acesso que correspondem a `upstream=`; `tail`
limita a 40 entradas. Cada linha deve conter o upstream escolhido pelo
NGINX. O pipeline seguinte lista IDs de containers e `docker inspect`
imprime nome e IP de cada réplica. Sem tráfego recente ou sem arquivo de
log, o `grep` pode não retornar linhas; isso não comprova balanceamento.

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

As duas atribuições capturam ID e PID, sem imprimir. `docker inspect`
imprime nome, estado, política, contador e PID. Confira que o container foi
selecionado e que o contador inicial foi anotado antes de interromper o
processo.

Confirme que o PID corresponde ao processo Flask:

```powershell
docker run --rm --pid=host --entrypoint sh guessgame-backend:1.0.0 -c "cat /proc/$hostPid/comm"
```

Uma saída esperada é `flask` ou o nome do processo principal correspondente
à imagem/tag em uso. Se o processo não for o Flask, **não execute o kill**.
Em seguida, encerre esse processo:

```powershell
docker run --rm --pid=host --entrypoint sh guessgame-backend:1.0.0 -c "kill -9 $hostPid"
```

Quando o container auxiliar executa com sucesso, `kill -9` normalmente não
imprime texto; isso não é falha. Seu código de saída deve ser zero. Se o
comando informar PID inválido, falta de permissão ou falha ao acessar o host
PID namespace, **não repita em outros processos**; pare e use logs/estado
para diagnóstico.

Aguarde e consulte novamente o container:

```powershell
Start-Sleep -Seconds 10

docker inspect $backendId --format 'Container={{.Name}} | Status={{.State.Status}} | ExitCode={{.State.ExitCode}} | Restart={{.HostConfig.RestartPolicy.Name}} | RestartCount={{.RestartCount}}'

docker compose ps backend
```

**Critério de aprovação:** o `RestartCount` da réplica testada deve aumentar e o serviço deve voltar a `running`/`healthy`. Se a imagem tiver uma tag diferente de `guessgame-backend:1.0.0`, substitua essa referência nos dois comandos `docker run` pela imagem efetivamente construída, que pode ser conferida com:

O primeiro `docker inspect` após o intervalo mostra o estado e novo contador;
o segundo imprime a tabela da réplica backend. `RestartCount` deve ser maior
que o valor anotado antes; `Up` e depois `healthy` indicam recuperação. Se o
processo permanecer encerrado ou o contador não mudar, o teste não passou.

```powershell
docker compose images backend
```

Esse comando lista a imagem realmente associada ao serviço. Confirme
`REPOSITORY` e `TAG` antes de usar os comandos que executam auxiliares.

### 6.6. Testar a persistência do PostgreSQL

O Compose monta o volume nomeado `postgres_data` em `/var/lib/postgresql/data`. Este teste verifica se os registros continuam disponíveis após reiniciar o banco e recriar os containers sem remover o volume.

Primeiro, confirme que a variável `$gameId` ainda existe no mesmo terminal PowerShell e consulte a quantidade de partidas:

```powershell
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"
```

Saída típica do `psql`:

```text
 total_partidas
----------------
              8
(1 row)
```

O número depende do banco; anote-o para comparar. Reinicie somente o PostgreSQL:

```powershell
docker compose restart database
```

Saída típica: `Container ... Restarting` seguido de `Started`. Isso solicita
reinicialização do serviço; não confirma que o banco já está aceitando
conexões.

Aguarde o estado saudável:

```powershell
docker compose ps database
```

Quando o estado estiver `Up (healthy)`, repita a consulta:

```powershell
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"
```

A contagem deve permanecer igual.
`docker compose ps database` imprime a linha do banco; o sufixo
`(healthy)` confirma que seu healthcheck passou. A segunda consulta SQL
deve retornar a mesma contagem da primeira.

Para validar também a persistência após a remoção e recriação dos containers, execute:

```powershell
# Remove containers e rede, mas preserva o volume nomeado.
docker compose down

# Recria os serviços e mantém as três réplicas do backend.
docker compose up -d --build --scale backend=3
```

`down` imprime parada/remoção de containers e rede, não do volume nomeado.
O segundo comando constrói/inicia novamente sem remover `postgres_data`.
Saídas variam; continue apenas após `docker compose ps` confirmar serviços
saudáveis e compare a contagem SQL com a anotada. Se usar `down -v`, o volume
é removido e este teste de persistência deixa de ser válido.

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

Saída esperada em PowerShell:

```text
result
------
Correct
```

O identificador e a variável `$password` precisam ser os mesmos da criação
anterior. Um 404 indica que a partida não foi encontrada; não crie outra
partida para mascarar essa falha.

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

Em cada bloco, `docker compose build SERVICO` mostra etapas de build e
termina sem erro quando a imagem é construída; `up --no-deps` recria somente
o serviço indicado sem iniciar suas dependências; `images SERVICO` lista
repositório, tag, ID e tamanho da imagem. Confirme que a coluna `TAG`
corresponde à versão que definiu no `.env`. As mensagens e IDs mudam entre
máquinas. Se o Compose falhar ao encontrar um Dockerfile ou contexto, pare
e confira a configuração antes de alterar tags de outros componentes.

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

`pip install` apresenta mensagens de dependências instaladas ou já
satisfeitas; termine sem erro. O Pytest imprime um `PASSED` por teste e
resumo `3 passed`; código de saída zero indica sucesso. Um `FAILED`,
`ERROR` ou falha durante importação exige corrigir dependências/código antes
de prosseguir.

Se o ambiente já estiver configurado, não é necessário reinstalar as dependências a cada execução.

### 6.9. Executar os testes automatizados do frontend

Entre na pasta do frontend e instale as dependências exatamente conforme o `package-lock.json`:

```powershell
Set-Location frontend
npm ci
```

`Set-Location` não imprime nada; confirme a pasta com `Get-Location` se
houver dúvida. `npm ci` imprime progresso e encerra com o total de pacotes;
erro de lockfile/dependência impede os testes. Não altere o lockfile para
forçar uma instalação sem investigar a causa.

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
`PASS` identifica cada arquivo de teste; o resumo informa suites e casos.
Uma suite/teste `FAIL` ou um processo que não termina indica que o frontend
não foi validado.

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

`Running` identifica a especificação executada; cada marca de aprovação é
um cenário Cypress; `2 passing` é o resumo esperado. A quantidade pode
mudar com os testes do projeto. Erro de servidor ou `failing` exige
investigar a aplicação antes de declarar aprovação.

Ao terminar, retorne à raiz do projeto:

```powershell
Set-Location ..
```

`Set-Location ..` não imprime saída e volta de `frontend` para a raiz do
repositório. Confirme com `Get-Location` se o próximo comando não encontrar
`docker-compose.yml`.

### 6.11. Verificar os arquivos e as políticas de reinicialização

Confira a configuração final do Compose:

```powershell
docker compose config
```

Ao contrário de `config --quiet`, esse comando imprime a configuração
Compose já expandida em YAML. Verifique a lista `services`, imagens,
portas, volume `postgres_data` e rede `guessgame-network`; não publique
variáveis ou credenciais que apareçam na saída. Com erro, não execute
`up` antes de corrigir.

Para conferir a política de reinicialização aplicada aos containers em execução:

```powershell
docker compose ps -q | ForEach-Object {
    docker inspect $_ --format '{{.Name}} | Restart={{.HostConfig.RestartPolicy.Name}} | Status={{.State.Status}}'
}
```

O pipeline imprime uma linha por container retornado por `docker compose
ps -q`, com nome, política e status. Espera-se `Restart=unless-stopped`;
container ausente não produz linha. O Compose deve continuar declarando o
volume `postgres_data` e a rede `guessgame-network`.

### 6.12. Encerrar os serviços sem apagar os dados

Depois de concluir os testes, encerre os containers:

```powershell
docker compose down
```

Esse comando remove os containers e a rede do projeto, mas preserva o volume nomeado do PostgreSQL.

Saída típica **ilustrativa**: linhas indicando `Stopped`/`Removed` para
containers e `Network ... Removed`. Depois, `docker compose ps -a` não deve
mostrar containers ativos desse projeto; o volume permanece. Se aparecer
erro, examine o nome e contexto antes de repetir. `down -v` não é equivalente
e apagaria volumes.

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

!!! warning "Estado desta execução"
    O deploy Helm está `deployed`; os três Deployments estão disponíveis,
    o backend voltou de 3 para 1 réplica após o teste de carga e o HPA tem
    métricas disponíveis (`cpu: 1%/50%`). O PVC está `Bound`. Os pulls
    públicos dos três tags foram forçados com `imagePullPolicy: Always` e
    passaram, sem rebuild nem importação de imagens.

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

As consultas não criam nem alteram objetos. O chart passou em `helm lint` e
`helm upgrade --install` concluiu com release `deployed`. Os pulls diretos
dos três tags do chart passaram com `imagePullPolicy: Always`, validando o
acesso ao Docker Hub sem depender das imagens em cache. Durante a carga, o
HPA escalou de 1 para 3 réplicas e retornou a 1 após o cooldown; o PVC
permaneceu `Bound`. A partida de teste continuou acessível após reiniciar
PostgreSQL e backend, aguardando a conclusão dos rollouts e a estabilização
dos endpoints antes do palpite.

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
laboratório `guessgame-lab` em 18/12, o HPA escalou de uma para três e depois
reduziu para uma réplica com a carga removida. Consulte as saídas e limitações em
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

O Compose imprime o progresso de build/recriação e retorna ao prompt em
modo detached se a operação terminar. Em seguida consulte:

```powershell
docker compose ps docs
```

Saída observada em 18/12:

```text
NAME             IMAGE                  SERVICE   STATUS                       PORTS
guessgame-docs   guessgame-docs:1.0.0   docs      Up 24 minutes (healthy)       0.0.0.0:8081->80/tcp, [::]:8081->80/tcp
```

`Up` indica container ativo; `(healthy)` indica healthcheck aprovado;
`8081->80` publica o servidor NGINX do container no host. Confirme
`http://localhost:8081` no navegador. Se o build falhar, a imagem antiga
pode continuar executando; valide a data/tag e os logs antes de concluir
que o site atualizado está disponível.

3. Abra o navegador e acesse:

http://localhost:8081

O serviço utiliza o Dockerfile localizado em `docs/Dockerfile`, as dependências de `docs/docs-requirements.txt` e a configuração do NGINX em `docs/docs-nginx.conf`.

O resultado esperado no navegador é o site MkDocs, não a interface do jogo.
`docker compose ps docs` deve listar o container `docs` como `Up` e
`healthy`; a porta `8081->80` liga o host ao NGINX dentro do container.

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
