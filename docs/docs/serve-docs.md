# `serve_docs.py` — Automação do servidor MkDocs com Playwright

## 1. Introdução

O arquivo `serve_docs.py` é um script Python utilizado para automatizar a inicialização e a visualização local da documentação do projeto Guess Game.

Ele integra duas ferramentas:

- **MkDocs:** responsável por executar o servidor local da documentação.
- **Playwright:** responsável por controlar o navegador Chromium e abrir automaticamente a documentação.

O objetivo é simplificar o processo de desenvolvimento, permitindo iniciar o servidor e abrir a documentação por meio de um único comando.

O script executa as seguintes etapas:

1. Interpreta os argumentos informados pelo usuário.
2. Identifica o diretório em que o próprio script está localizado.
3. Localiza o arquivo de configuração `mkdocs.yml`.
4. Verifica se o executável MkDocs está disponível.
5. Inicia o servidor de desenvolvimento do MkDocs.
6. Aguarda a disponibilização do servidor HTTP.
7. Abre a documentação utilizando o Chromium por meio do Playwright.
8. Encerra os processos quando a execução termina.

É importante destacar que o script não gera nem publica a documentação em um servidor de produção. Sua finalidade é automatizar o ambiente local de desenvolvimento.

## 2. Estrutura dos arquivos

O script está localizado no diretório `docs/`, junto ao arquivo de configuração do MkDocs.

A estrutura relevante do projeto é:

```text
Kubernetes_guess_game/
│
├── docs/
│   ├── serve_docs.py
│   ├── mkdocs.yml
│   ├── docs-requirements.txt
│   │
│   ├── index.md
│   ├── guia_do_usuario.md
│   ├── inicio/
│   ├── backend/
│   ├── frontend/
│   ├── kubernetes/
│   ├── nginx/
│   ├── testes/
│   ├── assets/
│   ├── javascripts/
│   ├── stylesheets/
│   └── docs/
│       └── páginas que documentam o próprio MkDocs
│
├── backend/
├── frontend/
├── guess/
├── repository/
├── docker-compose.yml
└── requirements.txt
```

Os três arquivos mais importantes para a execução local são:

| Arquivo | Responsabilidade |
|---|---|
| `docs/serve_docs.py` | Automatizar o servidor MkDocs e a abertura do navegador |
| `docs/mkdocs.yml` | Configurar o site, o tema, os plugins, as extensões e a navegação |
| `docs/docs-requirements.txt` | Declarar as dependências utilizadas pela documentação |

Os arquivos Markdown publicados pelo site ficam diretamente no diretório `docs/` da raiz do repositório. A subpasta `docs/docs/` contém páginas que documentam o próprio MkDocs; ela não é a raiz de origem do site principal.

Essa organização é importante para compreender como o script encontra a configuração e como o MkDocs identifica os documentos.

## 3. O que é o MkDocs?

O MkDocs é uma ferramenta escrita em Python utilizada para criar sites de documentação a partir de arquivos Markdown.

Ele permite organizar documentos em uma estrutura de diretórios e gerar um site HTML navegável.

Entre suas principais funcionalidades estão:

- Conversão de Markdown em HTML.
- Organização de páginas por meio de uma configuração central.
- Navegação entre documentos.
- Pesquisa na documentação, dependendo do tema.
- Integração com temas como Material for MkDocs.
- Utilização de extensões e plugins.
- Geração de um site estático.
- Servidor local para desenvolvimento.

O MkDocs possui dois comandos importantes.

### 3.1. `mkdocs build`

Gera os arquivos estáticos da documentação.

```bash
mkdocs build
```

O resultado é normalmente disponibilizado no diretório `site/`, definido pela configuração do MkDocs.

No projeto, o arquivo `mkdocs.yml` define:

```yaml
docs_dir: docs
site_dir: site
```

Essas propriedades determinam:

| Propriedade | Diretório | Finalidade |
|---|---|---|
| `docs_dir` | `docs/` | Contém os documentos de origem, como arquivos Markdown |
| `site_dir` | `site/` | Recebe os arquivos estáticos gerados |

O arquivo original está em `docs/mkdocs.yml`. Para manter os mesmos caminhos do build Docker, o `serve_docs.py` cria uma cópia temporária dessa configuração na raiz do projeto e executa o MkDocs a partir dali.

Assim, durante a execução local:

- `docs_dir: docs` aponta para `Kubernetes_guess_game/docs/`.
- `site_dir: site` gera o site em `Kubernetes_guess_game/site/`.

No Docker, o `docs/Dockerfile` também copia `mkdocs.yml` para `/app/mkdocs.yml` e os documentos para `/app/docs/`, produzindo `/app/site/`.

### 3.2. `mkdocs serve`

Inicia um servidor HTTP local para visualizar a documentação durante o desenvolvimento.

```bash
mkdocs serve
```

Por padrão, o servidor utiliza:

```text
http://127.0.0.1:8000/
```

Uma das principais vantagens desse comando é o recarregamento automático (*live reload*).

Quando um arquivo Markdown, CSS, JavaScript ou de configuração é alterado, o MkDocs identifica a mudança e atualiza a documentação disponibilizada no navegador.

Isso facilita o desenvolvimento porque não é necessário gerar manualmente o site a cada alteração.

## 4. O que é o Playwright?

O [Playwright](https://playwright.dev/python/) é uma ferramenta de automação de navegadores.

Ele permite controlar navegadores como:

- Chromium;
- Firefox;
- WebKit.

O Playwright pode ser utilizado para:

- Abrir páginas web.
- Navegar entre URLs.
- Clicar em botões.
- Preencher formulários.
- Capturar screenshots.
- Verificar elementos HTML.
- Simular interações de usuários.
- Automatizar testes de interface.

No projeto, o Playwright é utilizado para abrir automaticamente a documentação em um navegador Chromium.

É importante diferenciar duas funcionalidades:

**Automação de visualização:** abrir a documentação automaticamente para facilitar sua inspeção durante o desenvolvimento.

**Automação de testes:** executar verificações para confirmar se os componentes e funcionalidades da interface estão funcionando corretamente.

A utilização do Playwright pelo `serve_docs.py` está relacionada principalmente à primeira finalidade. A simples abertura do navegador não significa que testes automatizados estejam sendo executados.

## 5. Integração entre Python, MkDocs e Playwright

O `serve_docs.py` atua como um ponto de integração entre as ferramentas.

Cada tecnologia possui uma responsabilidade específica:

| Tecnologia | Responsabilidade |
|---|---|
| Python | Orquestrar a execução e controlar os processos |
| MkDocs | Servir a documentação localmente |
| Playwright | Controlar o navegador Chromium |
| Chromium | Renderizar e apresentar visualmente a documentação |

O Python inicia o processo do MkDocs e utiliza o Playwright para acessar o endereço disponibilizado pelo servidor.

### 5.1. Arquitetura simplificada

```mermaid
flowchart TD
    A[Desenvolvedor] --> B[docs/serve_docs.py]
    B --> C[Leitura dos argumentos]
    C --> D[Localização de docs/mkdocs.yml]
    D --> E[Verificação do executável MkDocs]
    E --> F[Execução do MkDocs]
    F --> G[Servidor HTTP local]
    G --> H[Verificação de disponibilidade]
    H --> I[Playwright]
    I --> J[Chromium]
    J --> K[Documentação renderizada]
    K --> L[Encerramento dos processos]
```

O Playwright não gera a documentação. Ele apenas acessa o servidor criado pelo MkDocs.

## 6. Funcionamento do `serve_docs.py`

O script está dividido em funções que organizam as diferentes etapas da execução.

### 6.1. Bibliotecas utilizadas

O script utiliza recursos da biblioteca padrão do Python e a biblioteca Playwright.

| Biblioteca ou módulo | Responsabilidade |
|---|---|
| `argparse` | Interpretar argumentos da linha de comando |
| `shutil` | Localizar o executável MkDocs no PATH |
| `subprocess` | Executar e controlar processos externos |
| `sys` | Acessar recursos do interpretador e apresentar erros |
| `time` | Controlar intervalos e tempo de espera |
| `urllib.error` | Tratar erros de conexão HTTP |
| `urllib.request` | Verificar se o servidor HTTP está disponível |
| `pathlib` | Trabalhar com caminhos e diretórios |
| `tempfile` | Criar a cópia temporária de `mkdocs.yml` na raiz do projeto |
| `playwright` | Controlar o navegador Chromium |

A biblioteca Playwright é importada dentro da função `abrir_com_playwright()`, e não no início do módulo.

Isso permite que o script só tente carregar essa dependência quando realmente precisar abrir o navegador.

### 6.2. Localização do arquivo de configuração

Um dos pontos mais importantes do script é a forma como ele encontra o arquivo `mkdocs.yml`.

O código utilizado é:

```python
docs_dir = Path(__file__).resolve().parent
```

Essa expressão utiliza três recursos:

| Recurso | Finalidade |
|---|---|
| `__file__` | Representa o caminho do arquivo Python em execução |
| `resolve()` | Obtém o caminho absoluto e normalizado |
| `parent` | Retorna o diretório que contém o arquivo |

Como o script está em:

```text
Kubernetes_guess_game/docs/serve_docs.py
```

O valor de `docs_dir` corresponde ao diretório:

```text
Kubernetes_guess_game/docs/
```

O caminho do arquivo de configuração é construído posteriormente:

```python
str(docs_dir / "mkdocs.yml")
```

O resultado é o caminho absoluto para:

```text
Kubernetes_guess_game/docs/mkdocs.yml
```

Portanto, o script não procura o arquivo `mkdocs.yml` na pasta em que o terminal está aberto.

Ele utiliza a localização do próprio arquivo Python para determinar onde está a configuração.

Isso permite executar o script tanto a partir da raiz do projeto quanto de outros diretórios, desde que o arquivo e suas dependências estejam acessíveis.

### 6.3. Diretório de trabalho do processo MkDocs

O script executa o MkDocs a partir da raiz do projeto, e não da pasta `docs/`.

```python
docs_dir = Path(__file__).resolve().parent
project_root = docs_dir.parent
```

`docs_dir` identifica a pasta que contém `serve_docs.py` e `mkdocs.yml`. `project_root` identifica a raiz do repositório.

Essa diferença é importante porque a configuração contém:

```yaml
docs_dir: docs
site_dir: site
```

O caminho `docs` precisa apontar para `Kubernetes_guess_game/docs/`, e `site` precisa apontar para `Kubernetes_guess_game/site/`. Para isso, o processo MkDocs utiliza:

```python
server = subprocess.Popen(
    command,
    cwd=project_root,
)
```

O parâmetro `cwd` significa *current working directory* e define o diretório em que o processo externo é iniciado.

### 6.3.1. Por que o script cria uma configuração temporária?

O arquivo de configuração original está em `docs/mkdocs.yml`. Se o MkDocs interpretar `docs_dir: docs` a partir desse local, poderá procurar os documentos em `docs/docs/`, o que não corresponde à raiz do site principal.

Para evitar essa diferença entre a execução local e o build Docker, o script copia temporariamente o conteúdo de `docs/mkdocs.yml` para um arquivo YAML na raiz do projeto:

```python
with tempfile.NamedTemporaryFile(
    mode="wb",
    prefix=".mkdocs-serve-",
    suffix=".yml",
    dir=project_root,
    delete=False,
) as config_file:
    config_file.write(source_config.read_bytes())
    temporary_config = Path(config_file.name)
```

O MkDocs recebe o caminho dessa cópia por `--config-file` e é executado com `cwd=project_root`. Assim, os caminhos relativos da configuração são interpretados da mesma forma que no Docker.

Ao finalizar, o script encerra o servidor e remove o arquivo temporário.

### 6.4. Configuração dos argumentos

O script utiliza `argparse` para permitir que o usuário personalize a inicialização.

Os argumentos realmente implementados são:

| Argumento | Tipo | Valor padrão | Finalidade |
|---|---|---|---|
| `--host` | Texto | `127.0.0.1` | Define o endereço de rede do servidor |
| `--port` | Inteiro | `8000` | Define a porta HTTP |
| `--headless` | Booleano | `False` | Executa o Chromium sem janela visível |

O código correspondente é:

```python
parser.add_argument(
    "--host",
    default="127.0.0.1",
    help="Host do servidor."
)

parser.add_argument(
    "--port",
    type=int,
    default=8000,
    help="Porta do servidor."
)

parser.add_argument(
    "--headless",
    action="store_true",
    help="Abre o Chromium em modo headless."
)
```

O método `parse_args()` interpreta os argumentos recebidos:

```python
args = parser.parse_args()
```

Os valores ficam disponíveis por meio dos atributos:

```python
args.host
args.port
args.headless
```

Não existem argumentos implementados para escolher o caminho do arquivo `mkdocs.yml` ou alterar o diretório de trabalho. Esses caminhos são determinados automaticamente pelo script.

### 6.5. Localização do executável MkDocs

Antes de iniciar o servidor, o script procura o executável MkDocs:

```python
mkdocs = shutil.which("mkdocs")
```

A função `shutil.which()` procura um executável nos diretórios disponíveis na variável de ambiente `PATH`.

Se encontrar o comando, retorna seu caminho.

Caso contrário, retorna `None`.

O script verifica esse resultado:

```python
if mkdocs is None:
    print(
        "Erro: MkDocs não foi encontrado. Instale as dependências com: "
        "python -m pip install -r docs/docs-requirements.txt",
        file=sys.stderr,
    )

    return 1
```

Se o executável não estiver disponível, a execução é encerrada com código de erro.

**Observação sobre as dependências:** o repositório não possui `pyproject.toml`. As dependências do MkDocs e do Playwright estão registradas em `docs/docs-requirements.txt`; instale esse arquivo no ambiente Python utilizado para executar o script.

### 6.6. Montagem do comando MkDocs

Depois de localizar o executável, o script monta uma lista de argumentos:

```python
with tempfile.NamedTemporaryFile(
    mode="wb",
    prefix=".mkdocs-serve-",
    suffix=".yml",
    dir=project_root,
    delete=False,
) as config_file:
    config_file.write(source_config.read_bytes())
    temporary_config = Path(config_file.name)

command = [
    mkdocs,
    "serve",
    "--config-file",
    str(temporary_config),
    "--dev-addr",
    f"{args.host}:{args.port}",
]
```

Essa lista equivale conceitualmente ao comando:

```bash
mkdocs serve \
    --config-file CAMINHO_ABSOLUTO/mkdocs.yml \
    --dev-addr 127.0.0.1:8000
```

Os elementos possuem as seguintes responsabilidades:

| Argumento | Finalidade |
|---|---|
| Executável MkDocs | Inicia a ferramenta |
| `serve` | Executa o servidor de desenvolvimento |
| `--config-file` | Informa o caminho do arquivo de configuração |
| Caminho da configuração | Aponta para a cópia temporária criada na raiz do projeto |
| `--dev-addr` | Define o endereço e a porta do servidor |
| `HOST:PORTA` | Combina os argumentos `--host` e `--port` |

Por exemplo, com os valores padrão, o endereço configurado será:

```text
127.0.0.1:8000
```

O uso de uma lista permite que o `subprocess` receba cada argumento separadamente, sem precisar montar uma única string de comando para interpretação pelo shell.

### 6.7. Inicialização do servidor

O servidor é iniciado por meio de:

```python
server = subprocess.Popen(
    command,
    cwd=project_root,
)
```

O método `subprocess.Popen()` cria um processo externo.

Dessa forma, o Python inicia o MkDocs e continua executando as instruções seguintes.

O processo do servidor permanece ativo enquanto o script controla a abertura do navegador.

A utilização de `cwd=project_root` garante que `docs_dir: docs` e `site_dir: site` sejam resolvidos a partir da raiz do repositório, independentemente da localização inicial do terminal.

### 6.8. Função aguardar_servidor()

Depois de iniciar o MkDocs, o script precisa verificar se o servidor está disponível antes de abrir o navegador.

Essa responsabilidade é implementada pela função:

```python
def aguardar_servidor(url: str, timeout: float = 30.0) -> None:
```

A função recebe:

| Parâmetro | Finalidade | Valor padrão |
|---|---|---|
| `url` | Endereço HTTP que será verificado | Obrigatório |
| `timeout` | Tempo máximo de espera | 30 segundos |

O tempo limite é calculado utilizando:

```python
deadline = time.monotonic() + timeout
```

O método `time.monotonic()` é adequado para medir intervalos porque não depende dos ajustes do relógio do sistema.

A função tenta acessar repetidamente o endereço informado:

```python
with urllib.request.urlopen(url, timeout=2) as response:
    if response.status < 500:
        return
```

O método `urlopen()` realiza a requisição HTTP.

O parâmetro `timeout=2` define o limite de espera para cada tentativa.

Se o servidor responder com um código HTTP inferior a 500, a função considera que ele respondeu e encerra a verificação.

Quando ocorre uma falha de conexão ou timeout, o código captura:

```python
except (urllib.error.URLError, TimeoutError):
    time.sleep(0.25)
```

O script aguarda 0,25 segundo antes de tentar novamente.

Se o tempo máximo for atingido, é gerada uma exceção:

```python
raise TimeoutError(
    f"O servidor de documentação não iniciou em {timeout} segundos."
)
```

Essa exceção será tratada posteriormente pela função principal.

### 6.9. Função abrir_com_playwright()

Depois que o servidor está disponível, o script abre a documentação por meio do Playwright.

A função possui a assinatura:

```python
def abrir_com_playwright(url: str, headless: bool) -> None:
```

Ela recebe:

- `url`: endereço da documentação.
- `headless`: define se o Chromium será executado com ou sem janela visível.

A importação é realizada dentro da função:

```python
from playwright.sync_api import Error, sync_playwright
```

Caso a biblioteca não esteja instalada, o script captura `ImportError` e gera uma mensagem indicando que o Playwright precisa ser instalado.

A inicialização do navegador acontece dentro de um gerenciador de contexto:

```python
with sync_playwright() as playwright:
    browser = playwright.chromium.launch(headless=headless)
    page = browser.new_page()
    page.goto(
        url,
        wait_until="domcontentloaded",
        timeout=30_000
    )
```

As operações são:

| Instrução | Finalidade |
|---|---|
| `sync_playwright()` | Inicializa a API síncrona do Playwright |
| `playwright.chromium.launch()` | Inicia o navegador Chromium |
| `browser.new_page()` | Cria uma nova página ou aba |
| `page.goto()` | Navega até o endereço da documentação |

O argumento `wait_until="domcontentloaded"` determina que a navegação pode prosseguir quando o documento HTML principal tiver sido carregado e processado.

O valor `timeout=30_000` representa 30 segundos, pois o Playwright utiliza milissegundos nesse parâmetro.

#### Comportamento com interface gráfica

Quando `headless=False`, o script executa:

```python
if not headless:
    print(
        "Pressione Ctrl+C nesta janela para encerrar o servidor."
    )

    page.wait_for_timeout(86_400_000)
```

O valor `86_400_000` representa 24 horas em milissegundos.

Essa espera mantém o navegador aberto durante a execução normal, permitindo que o desenvolvedor consulte e interaja com a documentação.

#### Comportamento sem interface gráfica

Quando `headless=True`, o bloco de espera não é executado.

Assim, o Playwright abre a página e, em seguida, fecha o navegador.

Como a função principal também encerra o processo MkDocs ao terminar, o modo headless atual não mantém o servidor ativo para uma inspeção prolongada.

Portanto, embora o argumento permita iniciar o Chromium sem janela visível, ele não implementa um modo de servidor persistente em segundo plano.

### 6.10. Função main()

A função `main()` coordena todo o processo.

Sua responsabilidade é:

1. Criar o interpretador de argumentos.
2. Interpretar os valores informados.
3. Identificar o diretório do script.
4. Montar a URL da documentação.
5. Localizar o executável MkDocs.
6. Montar o comando.
7. Iniciar o servidor.
8. Aguardar a disponibilidade HTTP.
9. Abrir o navegador.
10. Tratar erros e encerrar o servidor.

A URL é construída por:

```python
url = f"http://{args.host}:{args.port}/"
```

Por exemplo, com os valores padrão:

```text
http://127.0.0.1:8000/
```

Depois de iniciar o processo, a função executa:

```python
try:
    aguardar_servidor(url)
    abrir_com_playwright(url, args.headless)
```

A abertura do navegador só acontece depois que a verificação HTTP é concluída com sucesso.

### 6.11. Tratamento de erros e encerramento

A função principal trata os seguintes eventos:

```python
except (TimeoutError, RuntimeError) as exc:
    print(f"Erro: {exc}", file=sys.stderr)
    return 1
```

Essa condição captura erros relacionados à espera pelo servidor e à inicialização do Playwright ou Chromium.

O script também captura interrupções manuais:

```python
except KeyboardInterrupt:
    print("\nEncerrando servidor de documentação.")
```

A interrupção normalmente ocorre quando o usuário pressiona `Ctrl+C` no terminal.

Por fim, o bloco `finally` garante que o processo MkDocs seja encerrado:

```python
finally:
    server.terminate()

    try:
        server.wait(timeout=10)

    except subprocess.TimeoutExpired:
        server.kill()
        server.wait(timeout=10)
```

O funcionamento é:

1. `terminate()` solicita o encerramento do processo.
2. `wait(timeout=10)` aguarda até 10 segundos.
3. Se o processo não encerrar nesse período, `kill()` força sua finalização.
4. Outro `wait()` aguarda a confirmação do encerramento.

Essa estrutura evita deixar o processo do servidor em execução depois que o script termina.

### 6.12. Ponto de entrada

No final do arquivo existe:

```python
if __name__ == "__main__":
    raise SystemExit(main())
```

Essa condição verifica se o arquivo está sendo executado diretamente.

Quando isso acontece, a função `main()` é chamada.

O resultado retornado é utilizado como código de saída do processo:

| Código | Significado |
|---|---|
| `0` | Execução concluída normalmente |
| `1` | Execução encerrada com erro |

---

## 7. Instalação das dependências

O script depende de dois grupos de recursos:

- MkDocs e seus plugins.
- Playwright e o navegador Chromium.

No projeto, as dependências específicas da documentação estão declaradas em:

```text
docs/docs-requirements.txt
```

Esse arquivo contém, entre outros pacotes:

```text
mkdocs>=1.6.1
mkdocs-material>=9.8.2
mkdocs-glightbox>=0.5.3
mkdocstrings-python>=2.0.11
playwright
```

Além desses pacotes, o arquivo inclui dependências utilizadas pela documentação e por recursos de integração com o projeto.

### 7.1. Instalar as dependências

A partir da raiz do projeto, é possível utilizar:

```powershell
python -m pip install -r docs/docs-requirements.txt
```

Esse comando instala os pacotes declarados no arquivo de requisitos da documentação no ambiente Python ativo.

Se estiver utilizando um ambiente virtual, certifique-se de ativá-lo antes da instalação.

### 7.2. Instalar o Chromium

A instalação do pacote Python Playwright e a instalação do navegador são operações diferentes.

Depois de instalar as dependências, execute:

```powershell
python -m playwright install chromium
```

Esse comando baixa os componentes necessários para executar o Chromium controlado pelo Playwright.

As duas etapas são:

| Comando | Finalidade |
|---|---|
| `python -m pip install -r docs/docs-requirements.txt` | Instala as dependências Python |
| `python -m playwright install chromium` | Instala o navegador Chromium |

**Observação sobre o `uv`:** o repositório não possui `pyproject.toml`, portanto `uv sync` não é o procedimento de instalação deste projeto. Se estiver utilizando `uv` apenas para instalar pacotes, instale o arquivo no ambiente virtual correspondente, por exemplo:

```powershell
uv pip install -r docs/docs-requirements.txt
```

Depois, instale o navegador:

```powershell
python -m playwright install chromium
```

---

## 8. Como executar o `serve_docs.py`?

O script está dentro do diretório `docs/`.

Existem duas maneiras simples de executá-lo.

### 8.1. Executar a partir da raiz do projeto

No terminal, acesse a raiz:

```powershell
cd C:\caminho\do\Kubernetes_guess_game
```

Execute:

```powershell
python docs/serve_docs.py
```

Essa é uma forma conveniente porque não exige entrar manualmente no diretório de documentação.

O script localizará seu próprio diretório e encontrará `docs/mkdocs.yml`.

### 8.2. Executar a partir do diretório docs

Também é possível entrar no diretório em que o script está localizado:

```powershell
cd C:\caminho\do\Kubernetes_guess_game\docs
```

E executar:

```powershell
python serve_docs.py
```

Os dois procedimentos utilizam a mesma configuração e o mesmo diretório de trabalho para o processo MkDocs.

### 8.3. Valores padrão

Quando nenhum argumento é informado, o script utiliza:

```text
Host: 127.0.0.1
Porta: 8000
Navegador: Chromium
Modo headless: desativado
```

O endereço da documentação será:

```text
http://127.0.0.1:8000/
```

### 8.4. Definir outra porta

Para utilizar a porta 9000:

```powershell
python docs/serve_docs.py --port 9000
```

O endereço será:

```text
http://127.0.0.1:9000/
```

### 8.5. Definir outro host

Para configurar o servidor para escutar em todas as interfaces de rede:

```powershell
python docs/serve_docs.py --host 0.0.0.0
```

Isso pode permitir o acesso a partir de outros dispositivos na rede, dependendo das regras de firewall e da configuração da máquina.

**Atenção:** disponibilizar o servidor em `0.0.0.0` não significa que ele esteja publicado na internet. Significa que o processo aceita conexões pelas interfaces de rede da máquina.

### 8.6. Executar sem interface gráfica

Para iniciar o Chromium sem janela visível:

```powershell
python docs/serve_docs.py --headless
```

Nesse modo, o navegador abre a documentação e encerra sua execução sem aguardar a interação do usuário.

Como o processo MkDocs também é encerrado ao término do script, esse argumento não deve ser interpretado como uma opção para manter o servidor em segundo plano.

### 8.7. Combinar argumentos

Os argumentos podem ser combinados:

```powershell
python docs/serve_docs.py --host 127.0.0.1 --port 9000 --headless
```

Nesse exemplo, o script configura o servidor na porta 9000 e abre o Chromium sem interface gráfica.

---

## 9. Diferença entre executar `mkdocs serve` e executar `serve_docs.py`

Os dois comandos possuem objetivos relacionados, mas não são equivalentes.

| Característica | `mkdocs serve` | `serve_docs.py` |
|---|---|---|
| Inicia o servidor MkDocs | Sim | Sim, por meio de subprocesso |
| Utiliza `mkdocs.yml` | Sim | Sim, informa o caminho explicitamente |
| Disponibiliza a documentação localmente | Sim | Sim |
| Define host e porta | Por argumentos do MkDocs | Por argumentos próprios |
| Abre o Chromium automaticamente | Não | Sim, utilizando Playwright |
| Permite configurar modo headless | Não se aplica | Sim |
| Aguarda a disponibilidade HTTP | Não é uma etapa adicional do comando | Sim, por meio de `aguardar_servidor()` |
| Controla o encerramento do processo | Pelo próprio processo MkDocs | Pelo script Python |

Portanto, se o objetivo for apenas disponibilizar a documentação, o comando nativo do MkDocs é suficiente.

O `serve_docs.py` é útil quando se deseja automatizar também a abertura do navegador e centralizar a inicialização do ambiente.

---

## 10. Integração com Docker

É importante diferenciar o ambiente de desenvolvimento local do ambiente de publicação da documentação.

O `serve_docs.py` utiliza o servidor de desenvolvimento do MkDocs e o Playwright para facilitar a visualização local.

Já o processo de publicação em Docker utiliza uma abordagem diferente.

No projeto, o Dockerfile da documentação executa um processo de build em múltiplas etapas:

1. Utiliza uma imagem Python para instalar as dependências.
2. Copia o arquivo `docs/mkdocs.yml`.
3. Copia os arquivos da documentação.
4. Copia os módulos Python utilizados pelo MkDocs.
5. Executa `mkdocs build --clean`.
6. Copia o site estático gerado para uma imagem NGINX.

O fluxo é:

```mermaid
flowchart TD
    A[Arquivos Markdown e configuração] --> B[Imagem Python]
    B --> C[Instalação das dependências]
    C --> D[mkdocs build --clean]
    D --> E[Diretório site]
    E --> F[Imagem NGINX]
    F --> G[Documentação publicada]
```

Nesse cenário, o NGINX serve os arquivos estáticos e não precisa executar o servidor de desenvolvimento do MkDocs.

O Playwright também não precisa permanecer ativo no container de produção apenas para servir a documentação.

As responsabilidades ficam separadas:

| Ambiente | Ferramentas | Finalidade |
|---|---|---|
| Desenvolvimento local | Python + MkDocs + Playwright | Construir, visualizar e inspecionar a documentação |
| Build Docker | Python + MkDocs | Gerar os arquivos estáticos |
| Publicação Docker | NGINX | Servir os arquivos HTML, CSS e JavaScript |

Essa separação evita incluir ferramentas de desenvolvimento desnecessárias no ambiente de publicação.

---

## 11. Problemas comuns e soluções

### 11.1. Comando MkDocs não encontrado

O script utiliza:

```python
shutil.which("mkdocs")
```

Se o executável não estiver disponível no `PATH`, a execução será encerrada.

Verifique se o pacote está instalado no ambiente Python ativo:

```powershell
python -m pip show mkdocs
```

Também é possível verificar:

```powershell
python -m mkdocs --version
```

Se necessário, instale as dependências:

```powershell
python -m pip install -r docs/docs-requirements.txt
```

### 11.2. Playwright não está instalado

Se o script não conseguir importar o Playwright, verifique:

```powershell
python -m pip show playwright
```

Caso não esteja instalado, execute:

```powershell
python -m pip install playwright
```

Ou instale todas as dependências da documentação:

```powershell
python -m pip install -r docs/docs-requirements.txt
```

### 11.3. Erro ao iniciar o Chromium

Se o Playwright estiver instalado, mas o navegador não estiver disponível, execute:

```powershell
python -m playwright install chromium
```

Esse comando instala o navegador necessário para a automação.

### 11.4. Porta já está em utilização

Se outro processo estiver utilizando a porta 8000, o servidor MkDocs poderá falhar ao iniciar.

Uma alternativa é utilizar outra porta:

```powershell
python docs/serve_docs.py --port 9000
```

### 11.5. Erro ao localizar `mkdocs.yml`

O script espera encontrar o arquivo de configuração no mesmo diretório em que está localizado.

A estrutura esperada é:

```text
Kubernetes_guess_game/
└── docs/
    ├── serve_docs.py
    ├── mkdocs.yml
    ├── docs-requirements.txt
    └── docs/
```

Se o script for movido para outro diretório sem que a configuração acompanhe essa mudança, o caminho construído por `docs_dir / "mkdocs.yml"` deixará de corresponder à estrutura esperada.

### 11.6. Navegador abre antes de o servidor estar disponível

O script utiliza `aguardar_servidor()` antes de iniciar o Playwright.

A função tenta acessar o endereço HTTP durante até 30 segundos, realizando novas tentativas em caso de falha de conexão ou timeout.

Se o servidor não responder dentro desse período, uma exceção `TimeoutError` será gerada.

### 11.7. Alterações não aparecem na documentação

Verifique se o servidor continua em execução e se o MkDocs identificou a alteração.

Também é possível atualizar a página manualmente no navegador.

Quando houver alterações em arquivos CSS ou JavaScript, o cache do navegador pode influenciar a visualização. Uma atualização forçada pode ajudar a carregar os arquivos atualizados.

### 11.8. O servidor encerra logo após abrir o navegador

Esse comportamento pode ocorrer quando o script é executado com:

```powershell
python docs/serve_docs.py --headless
```

No código atual, a espera prolongada de 24 horas só acontece quando `headless` é falso.

No modo headless, a página é aberta e o navegador é fechado logo depois. Em seguida, o bloco `finally` encerra o servidor MkDocs.

Se a intenção for manter o servidor disponível para acesso independente do navegador, execute o script no modo gráfico. Ele mantém o servidor ativo e abre o Chromium:

```powershell
python docs/serve_docs.py
```

Evite executar `mkdocs serve` diretamente a partir de `docs/` com o arquivo original `docs/mkdocs.yml`: nesse contexto, `docs_dir: docs` pode apontar para `docs/docs/`. O script prepara a configuração temporária na raiz e evita essa divergência.

```powershell
python docs/serve_docs.py
```

### 11.9. Instalação das dependências sem `pyproject.toml`

O repositório analisado não possui um arquivo `pyproject.toml`.

As dependências do MkDocs e do Playwright estão declaradas em:

```text
docs/docs-requirements.txt
```

Portanto, a instalação deve utilizar esse arquivo:

```powershell
uv pip install -r docs/docs-requirements.txt
```

Depois, instale o Chromium:

```powershell
python -m playwright install chromium
```

---

## 12. Boas práticas

Para manter o script organizado e confiável:

1. **Utilizar caminhos baseados no próprio arquivo:** localizar o `mkdocs.yml` por meio de `Path(__file__).resolve().parent` reduz a dependência do diretório atual do terminal.
2. **Manter a configuração próxima ao script:** preservar `serve_docs.py` e `mkdocs.yml` em `docs/`; o script cria a cópia temporária na raiz para resolver os caminhos relativos.
3. **Instalar as dependências corretas:** utilizar `docs/docs-requirements.txt` para preparar o ambiente de documentação.
4. **Verificar o servidor:** aguardar a disponibilidade HTTP antes de abrir o navegador.
5. **Tratar erros:** apresentar mensagens claras quando houver falha no servidor ou no navegador.
6. **Encerrar processos:** finalizar o servidor quando o script for interrompido.
7. **Separar desenvolvimento e produção:** utilizar `mkdocs serve` durante o desenvolvimento e `mkdocs build` para gerar os arquivos de publicação.
8. **Controlar a exposição de rede:** utilizar `127.0.0.1` quando o acesso for exclusivamente local.
9. **Manter os argumentos documentados conforme o código:** não apresentar parâmetros que não estejam implementados no `argparse`.

## 13. Conclusão

O `serve_docs.py` automatiza a inicialização e a visualização local da documentação, integrando o servidor de desenvolvimento do MkDocs ao navegador Chromium controlado pelo Playwright.

O script utiliza o próprio caminho do arquivo Python para localizar `docs/mkdocs.yml`, cria uma cópia temporária da configuração na raiz do repositório e executa o MkDocs com essa raiz como diretório de trabalho. Isso mantém os caminhos locais alinhados ao build Docker e permite personalizar o host, a porta e o modo de execução do navegador.

O MkDocs permanece responsável por interpretar os arquivos Markdown, aplicar o tema, carregar os estilos e scripts configurados e disponibilizar as páginas por HTTP.

O Playwright automatiza a abertura do navegador, enquanto o Python coordena a execução, aguarda a disponibilidade do servidor e controla o encerramento dos processos.

Essa integração torna o fluxo de desenvolvimento mais simples e reproduzível, permitindo que o desenvolvedor concentre seus esforços na produção e manutenção da documentação.

## Referências

- [MkDocs — Documentação oficial](https://www.mkdocs.org/)
- [MkDocs — Configuração](https://www.mkdocs.org/user-guide/configuration/)
- [MkDocs — Comandos de linha](https://www.mkdocs.org/user-guide/cli/)
- [Playwright para Python](https://playwright.dev/python/)
- [Python — argparse](https://docs.python.org/3/library/argparse.html)
- [Python — pathlib](https://docs.python.org/3/library/pathlib.html)
- [Python — subprocess](https://docs.python.org/3/library/subprocess.html)
- [Python — urllib.request](https://docs.python.org/3/library/urllib.request.html)