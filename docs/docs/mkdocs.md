# MkDocs — Documentação e geração de sites

## 1. O que é o MkDocs?

O **MkDocs** é uma ferramenta de código aberto desenvolvida em Python para criação de sites de documentação a partir de arquivos escritos em Markdown.

Seu principal objetivo é transformar documentos de texto (`.md`) em um site estático organizado, navegável e acessível por meio de um navegador.

Diferentemente de um sistema de gerenciamento de conteúdo tradicional, o MkDocs não exige um banco de dados ou um servidor de aplicação para disponibilizar a documentação. Ele processa os arquivos Markdown, aplica um tema visual e gera um conjunto de arquivos estáticos, como HTML, CSS e JavaScript.

Esses arquivos podem ser hospedados em diferentes ambientes, por exemplo:

- Servidores NGINX ou Apache.
- GitHub Pages.
- Serviços de hospedagem de sites estáticos.
- Containers Docker.
- Infraestruturas de armazenamento e distribuição de conteúdo.

### 1.1. Para que serve?

O MkDocs é utilizado para centralizar e organizar informações técnicas de um projeto.

Entre suas principais aplicações estão:

- Documentação de APIs e endpoints.
- Explicação da arquitetura de sistemas.
- Documentação de classes, funções e módulos.
- Tutoriais de instalação e configuração.
- Guias de utilização de aplicações.
- Documentação de infraestrutura e implantação.
- Diagramas de arquitetura e fluxos de processamento.
- Referências técnicas para desenvolvedores e usuários.

No projeto Guess Game, o MkDocs transforma os documentos Markdown em um site
técnico que apresenta a arquitetura Kubernetes, o backend Flask, o frontend
React, o banco de dados, os testes e os procedimentos de utilização.

### 1.2. Como funciona o MkDocs?

O funcionamento pode ser dividido em quatro etapas:

1. **Produção do conteúdo:** os documentos são escritos em arquivos Markdown (`.md`).
2. **Configuração:** o arquivo `mkdocs.yml` define o nome do site, o tema, os plugins, as extensões, os arquivos de navegação e os recursos visuais.
3. **Processamento:** o MkDocs lê os documentos, interpreta o Markdown, executa as extensões e aplica o tema configurado.
4. **Geração do site:** o resultado é convertido em arquivos estáticos, normalmente armazenados no diretório `site/`.

O fluxo geral pode ser representado da seguinte maneira:

```mermaid
flowchart TD
    A["Arquivos Markdown (.md)"] --> B["Configuração mkdocs.yml"]
    B --> C["MkDocs"]
    C --> D["Extensões Markdown"]
    C --> E["Plugins"]
    C --> F["Tema Material"]
    D --> G["Processamento dos documentos"]
    E --> G
    F --> G
    G --> H["Site estático"]
    H --> I["HTML, CSS, JavaScript e imagens"]
    I --> J["Servidor NGINX"]
    J --> K["Navegador do usuário"]
```

O MkDocs é responsável pela geração do site. O NGINX, por sua vez, disponibiliza os arquivos gerados aos usuários por meio de requisições HTTP.

É importante diferenciar essas responsabilidades: o MkDocs não é o servidor web utilizado para disponibilizar a versão de produção da documentação. Ele é o gerador do conteúdo.

---

## 2. Estrutura de um projeto MkDocs

Um projeto MkDocs normalmente possui dois elementos fundamentais:

- Um arquivo de configuração chamado `mkdocs.yml`.
- Um diretório contendo os documentos Markdown.

Uma estrutura convencional é:

```text
projeto/
│
├── mkdocs.yml
│
├── docs/
│   ├── index.md
│   ├── guia_do_usuario.md
│   │
│   ├── api/
│   │   ├── api.md
│   │   └── endpoints.md
│   │
│   ├── backend/
│   │   ├── backend.md
│   │   └── repository.md
│   │
│   ├── kubernetes/
│   │   ├── kubernetes.md
│   │   └── manifestos.md
│   │
│   ├── stylesheets/
│   ├── javascripts/
│   └── imagens/
│
└── site/
```

### 2.1. Arquivo `mkdocs.yml`

O `mkdocs.yml` é o arquivo central de configuração do projeto.

Nele são declarados:

- Nome e descrição do site.
- Diretório dos documentos.
- Tema visual.
- Estrutura de navegação.
- Extensões Markdown.
- Plugins.
- Arquivos CSS e JavaScript adicionais.
- Configurações de recursos visuais e comportamento.

O arquivo utiliza a linguagem YAML, que permite representar configurações por meio de pares de chave e valor, listas e estruturas hierárquicas.

Exemplo simplificado:

```yaml
site_name: Guess Game
site_description: Documentação técnica do Guess Game

docs_dir: docs
site_dir: site

theme:
  name: material

nav:
  - Início: index.md
  - API:
      - Visão geral: api/api.md
      - Endpoints: api/endpoints.md
  - Kubernetes:
      - Guia Kubernetes: kubernetes/kubernetes.md
      - Manifestos: kubernetes/manifestos.md
```

Nesse exemplo:

- `site_name` define o título do site.
- `site_description` define uma descrição da documentação.
- `docs_dir` informa onde estão os arquivos Markdown.
- `site_dir` define onde o site gerado será armazenado.
- `theme` seleciona o tema visual.
- `nav` determina a organização dos menus de navegação.

O exemplo é ilustrativo. Os valores definitivos devem acompanhar o arquivo de configuração efetivamente utilizado no projeto.

### 2.2. Diretório `docs/`

O diretório `docs/` armazena o conteúdo que será processado pelo MkDocs.

Cada arquivo `.md` representa uma página da documentação.

A organização em subdiretórios permite separar os assuntos por domínio, tornando o projeto mais fácil de manter.

No Guess Game, a documentação está organizada em áreas como:

| Diretório | Responsabilidade |
|---|---|
| `inicio/` | Apresentação, problema e arquitetura geral |
| `api/` | API Flask e seus endpoints |
| `backend/` | Código e componentes do backend |
| `frontend/` | React, TypeScript, componentes e navegação |
| `kubernetes/` | k3d, kubectl, Helm, manifestos e testes do cluster |
| `nginx/` | Configuração e funcionamento do NGINX |
| `testes/` | Testes automatizados e ferramentas |
| `referencias/` | Referências técnicas e módulos |

Além dos documentos, o diretório também pode conter arquivos complementares:

- `stylesheets/`: folhas de estilo CSS.
- `javascripts/`: scripts personalizados.
- Diretórios de imagens e diagramas.
- Arquivos auxiliares utilizados pelas páginas.

### 2.3. Diretório `site/`

O diretório `site/` é o resultado da compilação da documentação.

Ele é criado pelo comando:

```powershell
mkdocs build
```

Após a execução, o MkDocs gera uma estrutura semelhante a:

```text
site/
├── index.html
├── assets/
│   ├── stylesheets/
│   └── javascripts/
├── api/
├── backend/
├── kubernetes/
└── ...
```

Os arquivos Markdown originais são convertidos em páginas HTML.

No repositório, a configuração está em `docs/mkdocs.yml` e os arquivos
Markdown do site ficam em `docs/`. No build Docker, esse arquivo é copiado
para `/app/mkdocs.yml`, os documentos para `/app/docs/` e o site é gerado
em `/app/site/`. Para a execução local, `docs/serve_docs.py` prepara uma
cópia temporária da configuração na raiz do projeto.

O diretório `site/` não deve ser confundido com o diretório `docs/`:

- `docs/`: contém os arquivos-fonte da documentação.
- `site/`: contém o site já processado e pronto para ser disponibilizado.

---

## 3. Instalação do MkDocs

O MkDocs é desenvolvido em Python e pode ser instalado por meio do gerenciador de pacotes `pip`.

### 3.1. Criar um ambiente virtual

É recomendável utilizar um ambiente virtual para isolar as dependências da documentação.

No Windows:

```powershell
python -m venv .venv
```

Ativação:

```powershell
.\.venv\Scripts\Activate.ps1
```

No Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

O ambiente virtual evita que as bibliotecas utilizadas pelo MkDocs interfiram nas dependências de outros projetos Python.

### 3.2. Instalar o MkDocs

Instalação básica:

```bash
pip install mkdocs
```

Para utilizar o tema Material:

```bash
pip install mkdocs-material
```

Para instalar o recurso de documentação automática de código Python:

```bash
pip install mkdocstrings[python]
```

Outros plugins e extensões precisam ser instalados conforme as funcionalidades utilizadas pelo projeto.

No projeto Guess Game, as dependências da documentação estão centralizadas em `docs/docs-requirements.txt`. Esse arquivo inclui MkDocs, Material, GLightbox e Mkdocstrings, entre outras ferramentas. A configuração efetiva continua sendo definida em `docs/mkdocs.yml`: instalar um pacote não ativa automaticamente sua funcionalidade.

As extensões `pymdownx.tabbed` e `pymdownx.tasklist` fazem parte do pacote `pymdown-extensions`. Antes de utilizá-las, confirme que o pacote está disponível no ambiente de build; se necessário, declare-o explicitamente em `docs/docs-requirements.txt`.


Uma alternativa é manter todas as dependências em um arquivo `requirements.txt` ou equivalente, permitindo instalar o conjunto completo de bibliotecas com um único comando.

Exemplo:

```bash
pip install -r requirements.txt
```

**Importante:** a instalação de um plugin Python e sua habilitação no `mkdocs.yml` são etapas diferentes. O pacote precisa estar instalado e também precisa ser declarado na configuração quando sua integração exigir isso.

### 3.3. Verificar a instalação

Para verificar a versão:

```bash
mkdocs --version
```

Para consultar os comandos disponíveis:

```bash
mkdocs --help
```

---

## 4. Principais comandos do MkDocs

O MkDocs disponibiliza comandos para criar, executar, validar e gerar a documentação.

### 4.1. Criar um projeto

```bash
mkdocs new .
```

O comando inicializa uma estrutura básica de documentação no diretório atual.

Normalmente, são criados:

- `mkdocs.yml`.
- `docs/index.md`.

Esse comando é utilizado principalmente na criação inicial de um projeto. Em uma documentação já estruturada, não é necessário executá-lo novamente.

### 4.2. Executar o servidor de desenvolvimento

```bash
mkdocs serve
```

Esse comando inicia um servidor local para visualizar a documentação durante o desenvolvimento.

Por padrão, o acesso ocorre em:

```text
http://127.0.0.1:8000/
```

Também é possível definir endereço e porta:

```bash
mkdocs serve --dev-addr 127.0.0.1:8000
```

O servidor monitora as alterações nos arquivos e reconstrói a documentação quando identifica modificações.

Esse comportamento é conhecido como *live reload*.

Assim, o desenvolvedor pode editar um arquivo Markdown e visualizar o resultado atualizado no navegador sem executar manualmente o processo de compilação a cada alteração.

### 4.3. Construir a documentação

```bash
mkdocs build
```

Esse comando processa os arquivos Markdown e gera o site estático no diretório configurado em `site_dir`.

Para realizar uma compilação limpa:

```bash
mkdocs build --clean
```

A opção `--clean` remove o conteúdo anterior do diretório de saída antes de gerar o novo site.

Isso ajuda a evitar que arquivos antigos permaneçam na documentação compilada.

### 4.4. Validar a documentação

```bash
mkdocs build --strict
```

A opção `--strict` faz com que avisos encontrados durante a compilação sejam tratados como erros.

É útil para identificar problemas como:

- Links internos quebrados.
- Referências para arquivos inexistentes.
- Problemas de configuração.
- Avisos emitidos por plugins.

Esse comando é especialmente importante antes de publicar a documentação.

### 4.5. Publicar pelo GitHub Pages

O MkDocs também disponibiliza:

```bash
mkdocs gh-deploy
```

Esse comando publica o conteúdo no GitHub Pages quando o repositório e as permissões estão configurados para isso. É uma alternativa genérica do MkDocs, não o fluxo de publicação utilizado pelo container de documentação do Guess Game.

No projeto Guess Game, a disponibilização da documentação por meio do container NGINX é uma alternativa de hospedagem. Não se deve confundir esse processo com a publicação no GitHub Pages.

---

## 5. Temas do MkDocs

O MkDocs separa o conteúdo da documentação de sua apresentação visual.

O tema define como os documentos serão exibidos no navegador.

O MkDocs possui um tema padrão, mas permite instalar temas adicionais para modificar a aparência e adicionar funcionalidades.

Um dos temas mais utilizados é o **Material for MkDocs**.

## 5.1. Material for MkDocs

O Material for MkDocs é um tema que amplia os recursos visuais e de navegação do MkDocs.

Ele oferece uma interface moderna e responsiva, adequada para documentação técnica de aplicações e bibliotecas.

Entre seus principais recursos estão:

- Navegação lateral.
- Barra superior.
- Pesquisa integrada.
- Suporte a modo claro e escuro.
- Navegação por abas.
- Blocos de código com realce de sintaxe.
- Avisos e caixas informativas.
- Tabelas e elementos de conteúdo aprimorados.
- Suporte a diagramas Mermaid por meio da configuração apropriada.
- Personalização de cores, fontes e ícones.

Para instalar:

```bash
pip install mkdocs-material
```

Para habilitar:

```yaml
theme:
  name: material
```

### 5.2. Personalização do Material

O Material permite configurar diferentes aspectos da interface.

Um exemplo simplificado:

```yaml
theme:
  name: material

  palette:
    - scheme: default
      primary: indigo
      accent: blue
      toggle:
        icon: material/brightness-7
        name: Ativar modo escuro

    - scheme: slate
      primary: indigo
      accent: blue
      toggle:
        icon: material/brightness-4
        name: Ativar modo claro

  features:
    - navigation.tabs
    - navigation.sections
    - navigation.top
    - navigation.instant
    - content.code.copy
    - search.highlight
```

Nesse exemplo:

**`name`**

Define o tema Material.

**`palette`**

Configura as paletas de cores do site.

**`scheme`**

Define o esquema visual. O valor `default` representa o modo claro e `slate` é uma opção de modo escuro.

**`primary`**

Define a cor principal utilizada pelo tema.

**`accent`**

Define a cor de destaque de elementos da interface.

**`toggle`**

Configura o controle para alternar entre as paletas.

**`features`**

Ativa funcionalidades adicionais do tema.

Algumas funcionalidades:

| Recurso | Finalidade |
|---|---|
| `navigation.tabs` | Organiza a navegação em abas |
| `navigation.sections` | Agrupa itens da navegação em seções |
| `navigation.top` | Disponibiliza um controle para voltar ao topo |
| `navigation.instant` | Permite navegação instantânea entre páginas |
| `content.code.copy` | Adiciona botão para copiar blocos de código |
| `search.highlight` | Destaca os termos encontrados na pesquisa |

Os recursos disponíveis dependem da versão instalada do Material for MkDocs.

#### Melhorias de navegação recomendadas para o Guess Game

A configuração atual já utiliza recursos de navegação do Material, como `navigation.sections`, `navigation.top` e `navigation.instant`. Como a documentação possui várias seções principais, vale considerar a ativação de `navigation.tabs`:

```yaml
theme:
  name: material
  features:
    - navigation.tabs
    - navigation.sections
    - navigation.instant
    - navigation.top
```

`navigation.tabs` organiza as seções principais em abas na parte superior do site. É uma alteração pequena e não exige instalar outro plugin. A aparência final depende da estrutura declarada em `nav`.

Também é possível habilitar ações para visualizar e editar o arquivo-fonte no GitHub. Para isso, primeiro é necessário conhecer o endereço real do repositório, a branch utilizada e o caminho em que os documentos estão armazenados. Não se deve preencher `repo_url` ou `edit_uri` com valores fictícios:

```yaml
repo_url: https://github.com/igbarretoIB/Kubernetes_guess_game
repo_name: igbarretoIB/Kubernetes_guess_game
edit_uri: edit/main/docs/

theme:
  name: material
  features:
    - content.action.view
    - content.action.edit
```

Esses valores apontam para o repositório do projeto e supõem que a documentação esteja na branch `main`. Os arquivos-fonte estão no diretório `docs/` da raiz do repositório; por isso, o caminho de edição é `edit/main/docs/`, e não `edit/main/docs/docs/`. Se a documentação for publicada em outra branch, ajuste `edit_uri`. Durante a construção Docker, `docs/mkdocs.yml` é copiado para `/app/mkdocs.yml`, e `docs/` é copiado para `/app/docs/`, mantendo `docs_dir: docs`.


### 5.3. CSS personalizado

O Material permite adicionar folhas de estilo próprias.

Por exemplo:

```yaml
extra_css:
  - stylesheets/extra.css
```

O arquivo CSS pode ser utilizado para personalizar:

- Cores institucionais.
- Tipografia.
- Espaçamento.
- Aparência de tabelas.
- Caixas de informação.
- Diagramas.
- Componentes específicos da documentação.

A vantagem é separar a identidade visual do conteúdo Markdown e das configurações do tema.

No projeto, os arquivos de estilo ficam organizados no diretório `docs/stylesheets/`.

### 5.4. JavaScript personalizado

O MkDocs também permite carregar scripts adicionais:

```yaml
extra_javascript:
  - javascripts/mermaid-init.js
```

Os arquivos JavaScript podem complementar o comportamento do tema e implementar funcionalidades que não estão disponíveis diretamente nas configurações padrão.

No projeto, há scripts personalizados relacionados à inicialização e à visualização de diagramas.

É importante observar que CSS e JavaScript personalizados não substituem os plugins Python do MkDocs. São mecanismos diferentes de extensão do site.

---

## 6. Extensões Markdown

O Markdown tradicional possui uma sintaxe relativamente simples.

Por exemplo:

```markdown
# Título

Este é um parágrafo.

**Texto em negrito**

- Primeiro item
- Segundo item
```

Entretanto, uma documentação técnica normalmente exige recursos adicionais, como:

- Blocos de código avançados.
- Abas.
- Caixas informativas.
- Listas de tarefas.
- Diagramas.
- Fórmulas matemáticas.
- Inclusão de trechos de outros arquivos.

Para isso, o MkDocs pode utilizar extensões do Python-Markdown e extensões do pacote PyMdown Extensions.

Essas extensões são declaradas na seção `markdown.extensions` do `mkdocs.yml`.

### 6.1. PyMdown Extensions

O PyMdown Extensions é um conjunto de extensões que amplia os recursos de formatação do Markdown.

Sua instalação pode ser realizada com:

```bash
pip install pymdown-extensions
```

A seguir estão algumas extensões importantes para documentação técnica.

### 6.2. `admonition`

Permite criar caixas de destaque para informações importantes.

Exemplo:

```markdown
!!! note "Observação"
    Esta é uma informação complementar.

!!! warning "Atenção"
    Este procedimento pode causar perda de dados.
```

Os principais tipos incluem:

- `note`: observações.
- `tip`: dicas.
- `warning`: alertas.
- `danger`: informações críticas.
- `success`: indicações de sucesso.

Esse recurso é útil para destacar cuidados em comandos Docker, configurações de ambiente e procedimentos de instalação.

### 6.3. `pymdownx.details`

Permite criar blocos expansíveis e recolhíveis.

Exemplo:

```markdown
??? info "Mostrar detalhes"

    Este conteúdo aparece quando o usuário
    expande o bloco.
```

Também é possível utilizar blocos inicialmente abertos:

```markdown
???+ note "Detalhes técnicos"

    Este bloco começa expandido.
```

É útil para apresentar explicações complementares sem deixar as páginas excessivamente longas.

### 6.4. `pymdownx.superfences`

Amplia a capacidade de criação de blocos de código.

Exemplo:

````markdown
```python
def somar(a, b):
    return a + b
```
````

É especialmente importante para documentação de programação, pois permite trabalhar com blocos de código e integrações de renderização, conforme a configuração utilizada.

Uma aplicação relevante é a integração com Mermaid para exibir diagramas escritos diretamente no Markdown.

### 6.5. `pymdownx.tabbed`

> **Status no Guess Game:** a extensão é uma melhoria recomendada, mas ainda precisa ser adicionada à seção `markdown_extensions` do `docs/mkdocs.yml` para ser utilizada nas páginas.



Permite organizar conteúdos em abas.

Exemplo:

```markdown
=== "Windows"

    ```powershell
    docker compose up -d
    ```

=== "Linux"

    ```bash
    docker compose up -d
    ```
```

Esse recurso é interessante quando um procedimento possui comandos diferentes para cada sistema operacional.

### 6.6. `pymdownx.highlight`

Adiciona recursos de realce de sintaxe aos blocos de código.

Por exemplo, permite que trechos Python, YAML, JavaScript, Dockerfile e SQL sejam apresentados com cores e identificação de elementos da linguagem.

Isso melhora a leitura e facilita a identificação de palavras-chave, funções, strings e comentários.

### 6.7. `pymdownx.inlinehilite`

Permite aplicar realce de sintaxe em pequenos trechos de código dentro de parágrafos.

Exemplo:

```markdown
A função `#!python print()` apresenta uma mensagem no terminal.
```

É útil para destacar elementos técnicos no meio de uma explicação.

### 6.8. `pymdownx.snippets`

Permite incluir trechos de arquivos externos dentro de documentos Markdown.

Isso ajuda a evitar a duplicação de exemplos de código em várias páginas.

Por exemplo, um trecho de configuração pode ser mantido em um arquivo único e reutilizado em diferentes documentos.

### 6.9. `pymdownx.emoji`

Permite inserir emojis e ícones utilizando uma sintaxe específica.

Exemplo:

```markdown
:material-check-circle:
:material-alert:
:material-information:
```

A renderização depende dos recursos e das configurações disponíveis no tema.

### 6.10. `attr_list`

Permite adicionar atributos HTML a elementos Markdown.

Por exemplo:

```markdown
## Título personalizado
{: #titulo-personalizado }
```

Pode ser utilizado para configurar identificadores, classes e outros atributos compatíveis.

### 6.11. `toc`

A extensão `toc` cria identificadores para os títulos e permite construir um índice de conteúdo.

Exemplo:

```markdown
[Instalação](#instalacao)

## Instalação
```

Também permite configurar o título do índice e outros parâmetros, dependendo da configuração utilizada.

### 6.12. `tables`

Habilita a criação de tabelas usando a sintaxe Markdown.

Exemplo:

```markdown
| Serviço | Tecnologia |
|---|---|
| Backend | Flask |
| Frontend | React |
| Banco de dados | PostgreSQL |
```

As tabelas são importantes para documentar configurações, parâmetros, endpoints e componentes do sistema.

### 6.13. `pymdownx.tasklist`

Permite transformar itens de listas Markdown em caixas de seleção. É útil para checklists de instalação, implantação e validação.

Exemplo:

```markdown
- [x] Instalar as dependências
- [ ] Executar os testes
- [ ] Validar a documentação
```

Para habilitar a extensão, adicione-a à seção `markdown_extensions`:

```yaml
markdown_extensions:
  - pymdownx.tasklist:
      custom_checkbox: true
```

> **Status no Guess Game:** esta extensão é uma sugestão de melhoria. Ela não aparece na configuração atual e só terá efeito depois de ser habilitada.

### 6.13. Como declarar as extensões?

Um exemplo de configuração:

```yaml
markdown_extensions:
  - admonition
  - attr_list
  - tables
  - toc:
      permalink: true

  - pymdownx.details
  - pymdownx.superfences
  - pymdownx.tabbed
  - pymdownx.highlight
  - pymdownx.inlinehilite
  - pymdownx.snippets
  - pymdownx.emoji
```

Esse bloco é um exemplo de configuração possível. A relação definitiva de extensões habilitadas deve ser conferida no `mkdocs.yml` do projeto.

---

## 7. Plugins do MkDocs

As extensões Markdown e os plugins possuem responsabilidades diferentes.

As extensões modificam principalmente a interpretação e a formatação do conteúdo Markdown.

Os plugins ampliam o funcionamento do MkDocs e podem atuar em etapas como:

- Leitura dos arquivos.
- Processamento das páginas.
- Geração do site.
- Inclusão de metadados.
- Integração com código-fonte.
- Organização e apresentação de recursos.

Um plugin precisa estar instalado no ambiente Python e habilitado na seção `plugins` do `mkdocs.yml`.

A seguir estão os principais plugins e integrações relevantes para a documentação do projeto.

## 7.1. Material for MkDocs

O Material é um tema, não um plugin Python convencional.

Ele é responsável pela aparência e por diversos recursos de navegação do site.

Sua configuração é realizada em `theme`, enquanto os plugins propriamente ditos são declarados em `plugins`.

Essa distinção é importante para compreender a estrutura do `mkdocs.yml`.

## 7.2. Mkdocstrings

O **Mkdocstrings** é uma ferramenta que permite gerar documentação automaticamente a partir do código-fonte.

Em vez de escrever manualmente toda a documentação de cada classe, função e módulo, é possível utilizar as docstrings presentes no próprio código Python.

Isso é particularmente útil para documentar o backend Flask e seus módulos auxiliares.

### Como funciona?

Considere o seguinte código Python:

```python
def somar(a: int, b: int) -> int:
    """
    Soma dois números inteiros.

    Args:
        a: Primeiro número.
        b: Segundo número.

    Returns:
        Resultado da soma.
    """
    return a + b
```

A função possui uma docstring que descreve sua finalidade, parâmetros e retorno.

Com o Mkdocstrings, uma página Markdown pode solicitar a documentação desse objeto:

````markdown
# Referência de funções

::: modulo.somar
````

O Mkdocstrings identifica o objeto Python e gera uma apresentação formatada de sua documentação.

### Instalação

Para utilizar o handler Python:

```bash
pip install "mkdocstrings[python]"
```

O pacote inclui a integração necessária para interpretar elementos do Python.

### Configuração

Um exemplo de configuração:

```yaml
plugins:
  - search
  - mkdocstrings:
      handlers:
        python:
          options:
            docstring_style: google
            show_source: true
            show_root_heading: true
```

**`plugins`**

Declara os plugins utilizados pelo MkDocs.

**`mkdocstrings`**

Habilita a geração automática de documentação.

**`handlers`**

Define os mecanismos utilizados para interpretar diferentes linguagens ou fontes de documentação.

**`python`**

Seleciona o handler responsável pelo código Python.

**`docstring_style`**

Define o padrão de interpretação das docstrings.

O estilo `google` utiliza uma organização semelhante a:

```python
def calcular_media(valores: list[float]) -> float:
    """
    Calcula a média de uma lista de valores.

    Args:
        valores: Lista de valores numéricos.

    Returns:
        Média aritmética dos valores.

    Raises:
        ValueError: Se a lista estiver vazia.
    """
```

**`show_source`**

Quando habilitado, permite apresentar o código-fonte associado ao objeto documentado.

**`show_root_heading`**

Controla a apresentação do título principal do objeto documentado.

### Como utilizar no projeto?

O Mkdocstrings pode ser utilizado para documentar módulos como:

- `guess/__init__.py`.
- `guess/game_routes.py`.
- `guess/discover.py`.
- `repository/postgres.py`.
- `repository/sqlite.py`.
- `repository/dynamodb.py`.
- `repository/entities.py`.

A sintaxe `:::` é utilizada para solicitar a documentação automática de um objeto ou módulo.

Exemplo:

````markdown
# Módulo de persistência

::: repository.postgres
````

O resultado depende da configuração do handler, da organização dos pacotes Python e da capacidade de o ambiente encontrar os módulos.

**Importante:** o Mkdocstrings não cria automaticamente boas docstrings. Para obter uma documentação útil, as funções, classes e módulos precisam estar documentados adequadamente no código-fonte.

## 7.3. Mermaid

O Mermaid é uma ferramenta que permite criar diagramas utilizando texto.

Ele não é, por si só, um plugin Python obrigatório do MkDocs. Sua integração pode ser realizada por meio de extensões Markdown e JavaScript.

É útil para documentar:

- Arquitetura da aplicação.
- Fluxo de comunicação entre serviços.
- Processamento de requisições.
- Sequência de execução.
- Estrutura de banco de dados.
- Fluxos de implantação.
- Relacionamento entre componentes.

Exemplo de fluxograma:

```mermaid
flowchart TD
    A["Navegador"] --> B["NGINX"]
    B --> C["Frontend React"]
    C --> D["API Flask"]
    D --> E["PostgreSQL"]
```

Exemplo de diagrama de sequência:

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant B as Backend
    participant D as Banco de dados

    U->>F: Envia requisição
    F->>B: Chama endpoint
    B->>D: Consulta dados
    D-->>B: Retorna resultado
    B-->>F: Resposta HTTP
    F-->>U: Atualiza interface
```

### Integração com o MkDocs

Uma abordagem comum é utilizar `pymdownx.superfences` com uma configuração personalizada para reconhecer blocos `mermaid`.

Exemplo:

```yaml
markdown_extensions:
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
```

A biblioteca Mermaid precisa estar disponível no navegador e ser inicializada por um script JavaScript.

Dependendo da versão e da estratégia de integração, essa inicialização pode ser feita por um arquivo personalizado.

No projeto, existem scripts JavaScript dedicados à inicialização e à visualização de diagramas Mermaid.

## 7.4. MkDocs GLightbox

O `mkdocs-glightbox` é um plugin que melhora a visualização de imagens na documentação.

Ele permite abrir imagens em uma visualização ampliada, normalmente sobreposta à página.

É útil para:

- Capturas de tela da aplicação.
- Diagramas de arquitetura.
- Imagens de configurações.
- Exemplos visuais de interfaces.
- Ilustrações técnicas.

Instalação:

```bash
pip install mkdocs-glightbox
```

Configuração:

```yaml
plugins:
  - search
  - glightbox
```

Exemplo de utilização:

```markdown
![Tela inicial do sistema](assets/home.png)
```

Quando habilitado e configurado, o plugin pode adicionar o comportamento de ampliação às imagens compatíveis.

## 7.5. Git Revision Date Localized

O `mkdocs-git-revision-date-localized-plugin` permite apresentar informações de data associadas ao histórico de versionamento Git dos documentos.

Ele utiliza os registros de alterações do Git para identificar quando uma página foi modificada.

Instalação:

```bash
pip install mkdocs-git-revision-date-localized-plugin
```

Configuração:

```yaml
plugins:
  - search
  - git-revision-date-localized:
      enable_creation_date: true
```

O recurso pode ser utilizado para apresentar informações como:

- Data de criação do documento.
- Data da última atualização.
- Histórico de modificação associado ao Git.

### Por que utilizar?

Em projetos de software, a documentação muda conforme a aplicação evolui.

A informação de última atualização ajuda o leitor a avaliar a atualidade de uma página.

### Dependência do Git

O plugin depende do histórico de versionamento disponível no repositório.

Se um documento ainda não possui commits associados, o plugin pode não conseguir recuperar sua data original.

Por isso, é importante manter os documentos versionados e considerar o comportamento do plugin em ambientes de build que recebem apenas uma cópia parcial do repositório.

## 7.6. MathJax

O MathJax é uma biblioteca JavaScript utilizada para renderizar expressões matemáticas em páginas web.

É útil quando a documentação precisa apresentar:

- Equações.
- Fórmulas.
- Notação matemática.
- Expressões científicas.
- Símbolos e operadores.

Exemplo de expressão:

```markdown
A média aritmética é definida por:

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n}x_i
$$
```

Uma configuração comum utiliza a extensão `pymdownx.arithmatex` para preparar as expressões matemáticas e o MathJax para renderizá-las no navegador.

Exemplo:

```yaml
markdown_extensions:
  - pymdownx.arithmatex:
      generic: true

extra_javascript:
  - javascripts/mathjax.js
  - https://unpkg.com/mathjax@3/es5/tex-mml-chtml.js
```

A extensão Markdown e a biblioteca JavaScript atuam em etapas diferentes:

1. `pymdownx.arithmatex` reconhece e prepara as expressões.
2. O MathJax interpreta a notação matemática.
3. O navegador apresenta a expressão formatada.

## 7.7. svg-pan-zoom

O `svg-pan-zoom` é uma biblioteca JavaScript que permite ampliar e movimentar imagens SVG.

Na documentação, pode ser utilizada em conjunto com os diagramas gerados pelo Mermaid.

Ela não é um plugin Python do MkDocs.

Sua finalidade é complementar a visualização de diagramas complexos, permitindo:

- Zoom pela roda do mouse.
- Ampliação e redução.
- Movimento por arraste.
- Melhor exploração de diagramas grandes.

A integração exige que a biblioteca seja carregada no navegador e que um script personalizado inicialize o comportamento nos SVGs gerados pelo Mermaid.

No projeto, essa funcionalidade é tratada por scripts JavaScript próprios.

---

## 8. O que está habilitado atualmente e o que é melhoria proposta

É importante não confundir uma ferramenta explicada neste guia com uma funcionalidade efetivamente habilitada no projeto. O `docs/mkdocs.yml` é a fonte de verdade para saber o que o build utiliza.

| Recurso | Situação na configuração atual |
|---|---|
| Material for MkDocs | Habilitado como tema |
| Pesquisa (`search`) | Habilitada |
| GLightbox | Habilitado |
| Mkdocstrings | Habilitado com handler Python |
| Mermaid | Integrado por `pymdownx.superfences` e JavaScript personalizado |
| CSS personalizado | Habilitado por `extra_css` |
| JavaScript personalizado | Habilitado por `extra_javascript` |
| Abas principais (`navigation.tabs`) | Recomendado; ainda não habilitado |
| Ações de editar/visualizar no GitHub | Recomendadas; dependem da URL e branch reais do repositório |
| Abas dentro das páginas (`pymdownx.tabbed`) | Recomendado; ainda não habilitado |
| Checklists (`pymdownx.tasklist`) | Recomendado; ainda não habilitado |
| Data de revisão Git | Opcional; plugin ainda não habilitado |
| MathJax | Não configurado como parte do build atual |
| `svg-pan-zoom` | Não deve ser confundido com o visualizador de diagramas já implementado; a interação atual é feita pelo JavaScript personalizado do projeto |

As quatro primeiras melhorias podem ser implementadas separadamente. Para o plugin de data Git, além de instalar a dependência, o processo de build precisa preservar o histórico Git necessário para calcular as datas.

---

## 8.1. Extensões, plugins, temas e bibliotecas JavaScript: diferenças

Embora todos possam ampliar a documentação, cada recurso possui uma responsabilidade diferente.

| Recurso | Categoria | Responsabilidade |
|---|---|---|
| Material for MkDocs | Tema | Aparência e navegação |
| PyMdown Extensions | Extensões Markdown | Ampliar a sintaxe Markdown; somente as extensões declaradas em `markdown_extensions` ficam ativas |
| Mkdocstrings | Plugin | Gerar documentação a partir do código |
| GLightbox | Plugin | Ampliar a visualização de imagens |
| Git Revision Date Localized | Plugin | Recuperar datas do histórico Git |
| Mermaid | Biblioteca de diagramas | Gerar diagramas a partir de texto |
| MathJax | Biblioteca JavaScript | Renderizar fórmulas matemáticas |
| svg-pan-zoom | Biblioteca JavaScript | Ampliar e movimentar SVGs |

Essa separação ajuda a entender onde cada configuração deve ser declarada:

- `theme`: tema visual.
- `markdown_extensions`: extensões Markdown.
- `plugins`: plugins do MkDocs.
- `extra_css`: folhas de estilo.
- `extra_javascript`: scripts e bibliotecas JavaScript.

---

## 9. Estrutura de configuração do MkDocs

O arquivo `mkdocs.yml` reúne as configurações necessárias para gerar o site.

A seguir está um exemplo didático que demonstra como essas seções podem ser organizadas.

```yaml
site_name: Guess Game
site_description: Documentação técnica do Guess Game

docs_dir: docs
site_dir: site

theme:
  name: material

plugins:
  - search
  - mkdocstrings:
      handlers:
        python:
          options:
            docstring_style: google
            show_source: true
  - glightbox
  - git-revision-date-localized

markdown_extensions:
  - admonition
  - attr_list
  - tables
  - toc:
      permalink: true
  - pymdownx.details
  - pymdownx.superfences
  - pymdownx.tabbed
  - pymdownx.highlight
  - pymdownx.inlinehilite
  - pymdownx.arithmatex:
      generic: true

extra_css:
  - stylesheets/extra.css

extra_javascript:
  - javascripts/mermaid-init.js
```

Esse exemplo não deve ser copiado como substituto automático da configuração existente. Ele serve para demonstrar a organização dos principais elementos.

Uma configuração real pode conter opções adicionais, parâmetros específicos dos plugins, navegação, fontes, paletas, ícones e outros recursos.

---

## 10. Organização da navegação

A navegação é um dos elementos mais importantes de uma documentação técnica.

O MkDocs permite declarar a estrutura do menu por meio da chave `nav`.

Exemplo:

```yaml
nav:
  - Início:
      - Apresentação: index.md
      - Problema: inicio/problema.md
      - Arquitetura: inicio/arquitetura.md

  - API:
      - Visão geral: api/api.md
      - Endpoints: api/endpoints.md
      - Flask: api/flask.md

  - Backend:
      - Backend: backend/backend.md
      - Guess: backend/guess.md
      - Repository: backend/repository.md

  - Frontend:
      - Introdução: frontend/frontend.md
      - React: frontend/react.md
      - TypeScript: frontend/typescript.md
      - Componentes: frontend/componentes.md

  - Kubernetes:
      - Guia Kubernetes: kubernetes/kubernetes.md
      - Manifestos: kubernetes/manifestos.md

  - Testes:
      - Visão geral: testes/testes.md
      - Backend: testes/backend.md
      - Jest: testes/jest.md
      - Cypress: testes/cypress.md
```

Cada item associa um nome apresentado ao usuário ao caminho de um arquivo Markdown.

Por exemplo:

```yaml
- Guia Kubernetes: kubernetes/kubernetes.md
```

Significa que o menu apresentará o texto `Guia Kubernetes` e, quando
selecionado, abrirá o documento correspondente.

A navegação declarada deve apontar para arquivos existentes dentro do diretório de documentação.

---

## 11. Como escrever uma página Markdown?

Cada página é escrita utilizando a sintaxe Markdown.

Exemplo:

```markdown
# Kubernetes no Guess Game

## 1. Introdução

O Kubernetes coordena a execução da aplicação e mantém os recursos
declarados no cluster.

## 2. Principais recursos

- Deployments
- Services
- PersistentVolumeClaims

## 3. Exemplo de recurso

```yaml
apiVersion: apps/v1
kind: Deployment
```
```

O MkDocs interpreta essa estrutura e a transforma em uma página HTML.

A documentação pode conter:

- Títulos e subtítulos.
- Parágrafos.
- Listas.
- Tabelas.
- Links.
- Imagens.
- Blocos de código.
- Diagramas.
- Caixas informativas.
- Fórmulas matemáticas.

Uma boa prática é dividir assuntos extensos em diferentes arquivos, mantendo cada documento responsável por um tema específico.

---

## 12. Processo de desenvolvimento da documentação

O desenvolvimento pode ser realizado em um fluxo iterativo.

### Etapa 1 — Editar o conteúdo

Criar ou modificar os arquivos `.md` dentro do diretório de documentação.

Por exemplo:

```text
docs/kubernetes/kubernetes.md
```

### Etapa 2 — Executar o servidor local

```bash
mkdocs serve
```

### Etapa 3 — Visualizar no navegador

Acessar:

```text
http://127.0.0.1:8000/
```

O servidor permite acompanhar as alterações durante o desenvolvimento.

### Etapa 4 — Corrigir problemas

Verificar:

- Links quebrados.
- Imagens que não carregam.
- Erros de sintaxe Markdown.
- Problemas de renderização dos diagramas.
- Referências incorretas no menu.
- Problemas de documentação automática do Python.

### Etapa 5 — Construir o site

```bash
mkdocs build --clean
```

### Etapa 6 — Validar a compilação

```bash
mkdocs build --strict
```

### Etapa 7 — Disponibilizar o site

Após uma compilação bem-sucedida, o diretório `site/` contém os arquivos estáticos que podem ser servidos pelo NGINX.

---

## 13. Integração com Docker

No projeto Guess Game, a documentação também é executada em um container independente.

A arquitetura separa a geração do site da sua disponibilização.

O processo utiliza duas etapas:

1. Uma imagem Python instala o MkDocs e suas dependências e executa a compilação.
2. Uma imagem NGINX recebe os arquivos estáticos gerados e disponibiliza o site.

O Dockerfile utiliza uma construção multi-stage.

O estágio de build possui as dependências necessárias para processar os arquivos Markdown.

O estágio final utiliza o NGINX para servir apenas o conteúdo compilado.

Essa separação reduz a quantidade de ferramentas necessárias na imagem de execução.

### 13.1. Fluxo de construção

```mermaid
flowchart TD
    A["Arquivos Markdown"] --> B["mkdocs.yml"]
    B --> C["Imagem Python"]
    C --> D["Instalação das dependências"]
    D --> E["mkdocs build --clean"]
    E --> F["Diretório site/"]
    F --> G["Imagem NGINX"]
    G --> H["Arquivos estáticos"]
    H --> I["Acesso pelo navegador"]
```

### 13.2. Disponibilização pelo Docker Compose

No Docker Compose, o serviço de documentação pode ser configurado como um serviço independente.

Exemplo:

```yaml
services:
  docs:
    build:
      context: .
      dockerfile: docs/Dockerfile
    container_name: guessgame-docs
    restart: unless-stopped
    ports:
      - "8081:80"
```

Nesse exemplo:

- `build` indica que a imagem será construída a partir de um Dockerfile.
- `context` define o contexto de construção.
- `dockerfile` identifica o caminho do Dockerfile.
- `container_name` define o nome do container.
- `restart` define a política de reinicialização.
- `ports` publica a porta HTTP do NGINX no computador host.

A documentação poderá ser acessada pela porta publicada, por exemplo:

```text
http://localhost:8081/
```

O caminho e as instruções de cópia do Dockerfile precisam estar alinhados ao contexto de build e à localização real do `mkdocs.yml`.

---

## 14. Diferença entre MkDocs e NGINX

É importante compreender que as duas ferramentas não desempenham a mesma função.

| Característica | MkDocs | NGINX |
|---|---|---|
| Função | Gerar documentação | Servir conteúdo |
| Entrada | Markdown e configuração YAML | Arquivos estáticos |
| Processamento | Converte documentos em HTML | Responde às requisições HTTP |
| Execução | Build ou servidor de desenvolvimento | Servidor web |
| Resultado | Site estático | Conteúdo acessível pelo navegador |

O MkDocs transforma os documentos em um site.

O NGINX disponibiliza o resultado para os usuários.

No ambiente de produção, não é necessário manter o servidor de desenvolvimento do MkDocs em execução. O NGINX consegue servir diretamente os arquivos estáticos gerados.

---

## 15. Boas práticas para documentação técnica

Algumas práticas ajudam a manter a documentação organizada e confiável.

### 15.1. Separar os assuntos

Evitar concentrar toda a documentação em um único arquivo.

É preferível separar:

- Arquitetura.
- API.
- Backend.
- Frontend.
- Banco de dados.
- Kubernetes.
- NGINX.
- Testes.

### 15.2. Manter os documentos atualizados

Sempre que uma rota, componente, configuração ou serviço for alterado, a documentação correspondente deve ser revisada.

### 15.3. Documentar o código com docstrings

O Mkdocstrings depende de documentação presente no código-fonte.

As funções e classes devem apresentar informações sobre:

- Objetivo.
- Parâmetros.
- Tipos de dados.
- Retorno.
- Exceções.
- Comportamentos relevantes.

### 15.4. Validar os links

Links internos devem apontar para arquivos existentes.

Referências quebradas prejudicam a navegação e podem ser identificadas durante a compilação.

### 15.5. Evitar duplicação

Quando um mesmo trecho de código for utilizado em várias páginas, considerar o uso de recursos de inclusão de trechos, como `pymdownx.snippets`.

### 15.6. Versionar a documentação

Os arquivos Markdown e o `mkdocs.yml` devem permanecer versionados junto ao código do projeto.

Isso permite rastrear alterações e manter a documentação associada à evolução da aplicação.

### 15.7. Validar antes de disponibilizar

Executar:

```bash
mkdocs build --strict
```

antes de disponibilizar uma nova versão.

---

## 16. MkDocs e Zensical

O Material for MkDocs é uma solução bastante utilizada para documentação técnica.

O Zensical é uma alternativa desenvolvida pela equipe responsável pelo Material for MkDocs, com o objetivo de dar continuidade à evolução desse ecossistema.

É importante distinguir os projetos:

- **MkDocs:** gerador de documentação.
- **Material for MkDocs:** tema para MkDocs.
- **Zensical:** ferramenta de documentação que busca oferecer uma evolução do ecossistema Material.

A migração não deve ser realizada apenas pela troca do nome de uma dependência.

É necessário verificar a compatibilidade de:

- Configurações YAML.
- Plugins.
- Extensões Markdown.
- CSS personalizado.
- JavaScript personalizado.
- Recursos de navegação.
- Ferramentas de documentação automática.

Como o projeto utiliza personalizações e integrações específicas, qualquer migração deve ser validada em um ambiente separado antes de substituir a ferramenta atual.

---

## 17. Resumo da arquitetura de documentação do Guess Game

A documentação do Guess Game utiliza arquivos Markdown como fonte, uma configuração central em `docs/mkdocs.yml` e recursos adicionais para gerar um site estático.

Os componentes efetivamente utilizados são:

| Componente | Responsabilidade |
|---|---|
| MkDocs | Gerar o site de documentação |
| `docs/mkdocs.yml` | Centralizar as configurações do site |
| Markdown | Armazenar o conteúdo das páginas |
| Material for MkDocs | Definir a interface e a navegação |
| Plugin `search` | Disponibilizar a pesquisa |
| GLightbox | Ampliar imagens compatíveis |
| Mkdocstrings | Gerar referências a partir do código Python |
| `pymdownx.superfences` | Processar blocos de código e a integração Mermaid configurada |
| Mermaid | Representar arquiteturas e fluxos |
| CSS e JavaScript personalizados | Ajustar a identidade visual e os recursos interativos do projeto |
| NGINX | Disponibilizar os arquivos estáticos gerados |

Algumas funcionalidades apresentadas neste documento são possibilidades de evolução, e não componentes ativos da configuração atual:

- `navigation.tabs`: abas para as seções principais.
- `content.action.edit` e `content.action.view`: atalhos para o repositório GitHub, após configurar a URL e o caminho corretos.
- `pymdownx.tabbed`: abas dentro do conteúdo das páginas.
- `pymdownx.tasklist`: checklists com caixas de seleção.
- `mkdocs-git-revision-date-localized-plugin`: datas de revisão calculadas a partir do histórico Git.

O processo de produção pode ser resumido em:

```mermaid
flowchart TD
    A["Código-fonte e documentos Markdown"] --> B["Configuração docs/mkdocs.yml"]
    B --> C["MkDocs no estágio Python"]
    C --> D["Tema Material, plugins e extensões"]
    D --> E["Geração do diretório site/"]
    E --> F["Imagem NGINX"]
    F --> G["Container de documentação"]
    G --> H["Navegador"]
```

No projeto, o Dockerfile de documentação realiza o build em uma imagem Python e copia o conteúdo de `site/` para uma imagem NGINX. O NGINX serve os arquivos estáticos pela porta publicada no host. Assim, o ambiente de produção não precisa manter `mkdocs serve` em execução.

A principal regra de manutenção é manter alinhados os arquivos Markdown, a navegação `nav`, os recursos CSS/JavaScript e as dependências declaradas. Antes de disponibilizar alterações, execute uma compilação limpa e valide se os links, imagens, diagramas e páginas continuam funcionando.
