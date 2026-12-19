# `mkdocs.yml` — Configuração e gerenciamento da documentação

## 1. Introdução

O arquivo `mkdocs.yml` é o principal arquivo de configuração do MkDocs.

Ele centraliza as definições necessárias para construir, organizar, personalizar e disponibilizar um site de documentação.

O MkDocs utiliza esse arquivo para identificar:

- Nome, descrição e autor do site;
- Repositório de origem e caminho para edição das páginas;
- Diretório dos arquivos Markdown;
- Diretório de saída do site;
- Tema visual e recursos de navegação;
- Integração com o repositório GitHub;
- Plugins;
- Estrutura do menu;
- Extensões Markdown;
- Arquivos CSS personalizados;
- Arquivos JavaScript;
- Informações de direitos autorais.

Em vez de configurar cada funcionalidade individualmente durante a execução, o MkDocs consulta o `mkdocs.yml` e utiliza as definições encontradas para gerar o site.

No projeto Guess Game, esse arquivo integra a documentação técnica do backend,
frontend, API, testes, Kubernetes, NGINX e demais componentes da aplicação.
Ele também configura a navegação por abas, os atalhos para o repositório
GitHub, as listas de tarefas e as datas de revisão calculadas a partir do
histórico Git.

## 2. O que é YAML?

YAML (*YAML Ain't Markup Language*) é um formato de serialização de dados utilizado para representar configurações de maneira estruturada e legível.

É bastante utilizado em ferramentas de desenvolvimento, automação, infraestrutura e integração contínua.

O YAML organiza as informações por meio de:

- Chaves e valores;
- Listas;
- Estruturas hierárquicas;
- Tipos de dados;
- Indentação.

Diferentemente de formatos como JSON, o YAML não exige o uso de chaves e vírgulas para delimitar todas as estruturas.

Por exemplo:

```yaml
site_name: Guess Game

theme:
  name: material
  language: pt-BR

plugins:
  - search
  - glightbox
```

Nesse exemplo:

- `site_name` é uma chave;
- `Guess Game` é o valor associado;
- `theme` é uma estrutura que contém outras propriedades;
- `plugins` é uma lista de elementos.

### 2.1. Indentação

A indentação é fundamental no YAML, pois determina a hierarquia das informações.

Exemplo:

```yaml
theme:
  name: material
  language: pt-BR
```

As propriedades `name` e `language` pertencem à configuração `theme`.

Outro exemplo:

```yaml
nav:
  - Início:
      - Apresentação: index.md
      - Arquitetura: inicio/arquitetura.md
```

Nesse caso, `Início` é uma seção de navegação que contém duas páginas.

**Importante:** YAML utiliza espaços para definir a hierarquia. Não é recomendado utilizar tabulações para fazer a indentação.

## 3. Para que serve o `mkdocs.yml`?

O arquivo permite configurar praticamente toda a estrutura do site de documentação.

Suas principais responsabilidades são:

| Configuração | Responsabilidade |
|---|---|
| Metadados | Define nome, descrição e autor |
| Repositório | Define o endereço do GitHub e os caminhos de visualização e edição |
| Diretórios | Define onde estão os documentos e onde será gerado o site |
| Tema | Define a aparência e a interface |
| Features | Ativa funcionalidades do tema |
| Plugins | Adiciona funcionalidades ao MkDocs |
| Navegação | Organiza o menu e as páginas |
| Extensões Markdown | Amplia os recursos disponíveis nos documentos |
| CSS | Personaliza a aparência |
| JavaScript | Adiciona funcionalidades e interatividade |
| Copyright | Define os direitos autorais apresentados no site |

A principal vantagem é centralizar essas configurações em um único arquivo.

Isso torna a documentação mais fácil de manter, reproduzir e publicar.

---

## 4. Estrutura geral do arquivo

Um arquivo `mkdocs.yml` pode conter diversas seções.

Uma estrutura simplificada seria:

```yaml
site_name: Guess Game
site_description: Documentação técnica e guia do usuário da aplicação Guess Game
site_author: Igor Barreto e Fernando Augusto Medeiros Silva

repo_url: https://github.com/igbarretoIB/Kubernetes_guess_game
repo_name: igbarretoIB/Kubernetes_guess_game
edit_uri: edit/main/docs/

docs_dir: docs
site_dir: site

theme:
  name: material
  language: pt-BR
  features:
    - navigation.tabs
    - navigation.instant
    - content.action.view
    - content.action.edit

plugins:
  - search
  - git-revision-date-localized:
      enable_creation_date: true
      type: date
  - glightbox:
      zoomable: true
      draggable: true
      auto_caption: true
  - mkdocstrings:
      default_handler: python

markdown_extensions:
  - admonition
  - attr_list
  - md_in_html
  - tables
  - toc:
      permalink: true
  - pymdownx.details
  - pymdownx.tabbed:
      alternate_style: true
  - pymdownx.tasklist:
      custom_checkbox: true
  - pymdownx.superfences
  - pymdownx.snippets:
      base_path: .

extra_css:
  - stylesheets/puc-minas.css
  - stylesheets/architecture-viewer.css

extra_javascript:
  - https://unpkg.com/mermaid@11/dist/mermaid.min.js
  - javascripts/mermaid-init.js
  - javascripts/architecture-viewer.js

copyright: Copyright © 2026 Guess Game
```

Cada seção possui uma finalidade específica.

A seguir, são apresentados os principais parâmetros e suas aplicações no Guess Game.

---

## 5. Metadados do site

Os metadados identificam a documentação e fornecem informações gerais sobre o projeto.

No arquivo do Guess Game:

```yaml
site_name: Guess Game
site_description: Documentação técnica e guia do usuário da aplicação Guess Game
site_author: Igor Barreto e Fernando Augusto Medeiros Silva
```

### 5.1. `site_name`

Define o nome do site de documentação.

```yaml
site_name: Guess Game
```

Esse nome é utilizado pelo MkDocs e pelo tema para identificar o projeto em diferentes áreas da interface.

Pode aparecer no cabeçalho, na identificação do site e nos metadados das páginas, dependendo do tema.

### 5.2. `site_description`

Define uma descrição geral da documentação.

```yaml
site_description: Documentação técnica e guia do usuário da aplicação Guess Game
```

Essa propriedade apresenta o objetivo do site.

Ela também pode ser utilizada pelo tema para gerar metadados HTML, como a descrição da página inicial.

### 5.3. `site_author`

Define o responsável ou os responsáveis pela documentação.

```yaml
site_author: Igor Barreto e Fernando Augusto Medeiros Silva
```

Essa informação pode ser utilizada na geração de metadados do site e por funcionalidades do tema.

---

## 6. Diretórios da documentação

O MkDocs precisa saber onde estão os documentos de entrada e onde deve armazenar o site gerado.

No projeto:

```yaml
docs_dir: docs
site_dir: site
```

### 6.1. `docs_dir`

Define o diretório que contém os arquivos-fonte da documentação.

```yaml
docs_dir: docs
```

O diretório indicado por `docs_dir` contém os arquivos-fonte da documentação. No repositório Guess Game, os arquivos Markdown, imagens, folhas de estilo e scripts utilizados pelo site estão organizados dentro de `docs/`. O arquivo `mkdocs.yml`, o Dockerfile e os arquivos auxiliares de execução também ficam nesse diretório.

A estrutura relevante do repositório é:

```text
projeto/
├── docs/
│   ├── mkdocs.yml
│   ├── index.md
│   ├── guia_do_usuario.md
│   ├── assets/
│   ├── api/
│   ├── backend/
│   ├── frontend/
│   ├── github/
│   ├── inicio/
│   ├── nginx/
│   ├── referencias/
│   ├── testes/
│   ├── stylesheets/
│   ├── javascripts/
│   ├── docs/                 # páginas que documentam o próprio MkDocs
│   ├── docs-requirements.txt
│   ├── Dockerfile
│   └── serve_docs.py
├── guess/
└── repository/
```

No build do Docker, o Dockerfile copia `docs/mkdocs.yml` para `/app/mkdocs.yml` e o conteúdo de `docs/` para `/app/docs/`. Assim, `docs_dir: docs` aponta para `/app/docs/` durante essa construção. Os caminhos em `nav`, `extra_css` e `extra_javascript` são relativos ao diretório-fonte usado pelo MkDocs e precisam corresponder aos arquivos copiados para esse contexto.

### 6.2. `site_dir`

Define o diretório em que o MkDocs gera o site final.

```yaml
site_dir: site
```

Quando o comando abaixo é executado:

```bash
mkdocs build
```

O MkDocs processa os arquivos-fonte e gera os arquivos estáticos no diretório `site/`.

O resultado contém recursos como:

- Arquivos HTML;
- CSS;
- JavaScript;
- Imagens;
- Fontes;
- Outros arquivos necessários para a publicação.

O diretório `site/` representa o resultado da construção da documentação, e não o local em que os documentos Markdown são editados.

### 6.3. Diferença entre `docs_dir` e `site_dir`

| Propriedade | Função |
|---|---|
| `docs_dir` | Diretório de origem da documentação |
| `site_dir` | Diretório de saída do site gerado |

O fluxo é:

```text
docs/
   |
   | Markdown, imagens, CSS e JavaScript
   |
   v
MkDocs
   |
   | Processamento e geração
   |
   v
site/
   |
   | HTML, CSS, JavaScript e recursos finais
   |
   v
Publicação
```

---

## 7. Configuração do tema Material

O tema define a aparência e a estrutura da interface da documentação.

No projeto:

```yaml
theme:
  name: material
  language: pt-BR
```

### 7.1. `name`

```yaml
name: material
```

Define o tema utilizado pelo MkDocs.

Nesse caso, o projeto utiliza o Material for MkDocs.

O tema oferece uma interface moderna e responsiva, com recursos como:

- Navegação lateral;
- Barra superior;
- Pesquisa;
- Abas;
- Blocos de código;
- Botões de navegação;
- Suporte a dispositivos móveis;
- Integração com extensões Markdown.

### 7.2. `language`

```yaml
language: pt-BR
```

Define o idioma da interface do tema.

A configuração `pt-BR` indica português do Brasil.

Isso permite que os elementos da interface fornecidos pelo tema sejam apresentados no idioma correspondente, quando houver tradução disponível.

É importante distinguir o idioma da interface do idioma do conteúdo: o texto dos arquivos Markdown continua sendo escrito pelo autor.

## 8. Funcionalidades do tema Material

A seção `theme.features` ativa recursos específicos do Material for MkDocs. No Guess Game, ela controla as abas principais, a navegação instantânea, os elementos de pesquisa e as ações disponíveis nos blocos de conteúdo.

A configuração atual é:

```yaml
theme:
  name: material
  language: pt-BR
  features:
    - navigation.tabs
    - navigation.instant
    - navigation.instant.progress
    - navigation.sections
    - navigation.expand
    - navigation.top
    - navigation.footer
    - search.suggest
    - search.highlight
    - content.code.copy
    - content.code.annotate
    - content.action.view
    - content.action.edit
```

### 8.1. `navigation.tabs`

Organiza as seções de primeiro nível declaradas em `nav` como abas na região superior da documentação.

No Guess Game, as abas representam áreas como Início, Guia do usuário,
Backend, Frontend, Testes, Kubernetes, API, NGINX, documentação, GitHub e
Referência técnica. Ao selecionar uma aba, o usuário navega pelo grupo
correspondente.

Essa funcionalidade melhora o acesso às grandes áreas do projeto. Ela não substitui a hierarquia de páginas definida em `nav`; apenas altera a forma como as seções principais são apresentadas.

### 8.2. `navigation.instant`

Ativa a navegação instantânea do Material. A navegação entre páginas pode ocorrer sem uma recarga completa do documento, proporcionando uma experiência mais próxima de uma aplicação web.

Uma consequência importante é que scripts personalizados precisam considerar a navegação instantânea: nem toda mudança de página equivale a um novo carregamento completo do navegador. Isso é especialmente relevante para `mermaid-init.js` e `architecture-viewer.js`, que precisam identificar e processar conteúdo inserido ou atualizado no DOM.

### 8.3. `navigation.instant.progress`

Adiciona uma indicação visual de progresso durante a navegação instantânea. Complementa `navigation.instant` ao informar que a transição entre páginas está acontecendo.

### 8.4. `navigation.sections`

Organiza a navegação lateral em seções. É útil porque a documentação está
dividida em áreas como Backend, Frontend, Testes, Kubernetes, API, NGINX,
Documentação, GitHub e Referência técnica.

### 8.5. `navigation.expand`

Permite expandir automaticamente os grupos da navegação lateral, facilitando a visualização da hierarquia de páginas.

### 8.6. `navigation.top`

Adiciona um recurso para retornar ao início da página. É útil em documentos extensos.

### 8.7. `navigation.footer`

Ativa recursos de navegação no rodapé, como links para a página anterior e a próxima, conforme a estrutura de navegação e o comportamento do tema.

### 8.8. `search.suggest`

Ativa sugestões durante a utilização da pesquisa, ajudando o usuário a localizar páginas e termos relevantes.

### 8.9. `search.highlight`

Destaca na página os termos pesquisados a partir dos resultados de busca, facilitando a identificação das informações relevantes.

### 8.10. `content.code.copy`

Adiciona um botão para copiar o conteúdo dos blocos de código. É útil para comandos de terminal, configurações YAML e exemplos de código.

### 8.11. `content.code.annotate`

Ativa o suporte a anotações em blocos de código. As anotações permitem explicar trechos específicos de um exemplo sem interromper o próprio código.

### 8.12. `content.action.view`

Habilita a ação para visualizar o arquivo-fonte da página no repositório configurado. O endereço é montado a partir de `repo_url` e do caminho relativo do documento.

### 8.13. `content.action.edit`

Habilita a ação para editar o arquivo-fonte da página no repositório. O caminho de edição é definido por `edit_uri`.

Essas duas ações dependem de uma configuração correta do repositório. Se a branch ou o caminho dos arquivos mudar, `edit_uri` precisa acompanhar a estrutura real. O link abre o GitHub; a edição e o commit continuam sujeitos às permissões e à autenticação do usuário.

---

## 9. Plugins do MkDocs

Plugins são extensões que adicionam funcionalidades ao processo de construção da documentação.

Diferentemente das extensões Markdown, que atuam principalmente no processamento do conteúdo, os plugins podem interagir com diferentes etapas do ciclo de construção do site.

No Guess Game:

```yaml
plugins:
  - search

  - git-revision-date-localized:
      enable_creation_date: true
      type: date

  - glightbox:
      zoomable: true
      draggable: true
      auto_caption: true

  - mkdocstrings:
      default_handler: python
      handlers:
        python:
          paths:
            - .
          options:
            docstring_style: google
            docstring_section_style: table
            show_source: true
            show_signature: true
            show_signature_annotations: true
            show_root_heading: true
            show_category_heading: true
            members_order: source
            separate_signature: true
            inherited_members: true
```

O projeto utiliza quatro plugins: `search`, `git-revision-date-localized`, `glightbox` e `mkdocstrings`.

### 9.1. Plugin Search

```yaml
- search
```

O plugin `search` implementa o mecanismo de pesquisa da documentação.

Ele indexa o conteúdo das páginas para permitir que o usuário pesquise informações por palavras-chave.

É integrado ao tema Material e trabalha em conjunto com as funcionalidades:

- `search.suggest`;
- `search.highlight`.

A configuração básica não exige parâmetros adicionais.

### 9.2. Plugin Git Revision Date Localized

O `git-revision-date-localized-plugin` apresenta informações de data associadas ao histórico Git das páginas, como a data da última revisão. Com `enable_creation_date: true`, também pode apresentar a data de criação quando essa informação estiver disponível no histórico.

No Guess Game:

```yaml
- git-revision-date-localized:
    enable_creation_date: true
    type: date
```

- `enable_creation_date: true` habilita a apresentação da data de criação quando o plugin consegue identificá-la.
- `type: date` define a apresentação em formato de data, em vez de um formato relativo como “há alguns dias”.

O plugin depende do histórico Git para calcular essas informações. Se o build for executado em um ambiente que recebeu apenas uma cópia dos arquivos, sem o diretório `.git` ou sem histórico suficiente, as datas podem não ser calculadas corretamente. Isso precisa ser considerado no Dockerfile e no processo de CI/CD.

A instalação do pacote Python também é necessária. No projeto, a dependência está declarada em `docs/docs-requirements.txt` como `mkdocs-git-revision-date-localized-plugin`.

### 9.3. Plugin GLightbox

O GLightbox permite apresentar imagens em uma visualização ampliada, normalmente em uma sobreposição sobre a página.

No projeto:

```yaml
- glightbox:
    zoomable: true
    draggable: true
    auto_caption: true
```

Esse plugin é útil para documentos que apresentam:

- Capturas de tela;
- Diagramas;
- Imagens de arquitetura;
- Interfaces da aplicação;
- Ilustrações técnicas.

#### `zoomable`

```yaml
zoomable: true
```

Permite ampliar as imagens na visualização do GLightbox.

#### `draggable`

```yaml
draggable: true
```

Permite movimentar a imagem ampliada, conforme o comportamento disponibilizado pelo plugin.

#### `auto_caption`

```yaml
auto_caption: true
```

Ativa a geração automática de legendas a partir das informações disponíveis nas imagens, conforme os critérios suportados pelo plugin.

O GLightbox complementa o visualizador de diagramas do projeto, mas possui uma finalidade diferente.

| Recurso | Responsabilidade |
|---|---|
| GLightbox | Ampliar imagens incorporadas às páginas |
| `architecture-viewer.js` | Ampliar diagramas Mermaid e permitir zoom e arraste do SVG |

### 9.4. Plugin Mkdocstrings

O Mkdocstrings permite gerar documentação automaticamente a partir do código-fonte.

No projeto, ele é configurado para trabalhar com Python.

```yaml
- mkdocstrings:
    default_handler: python
```

Esse plugin é particularmente útil para documentar:

- Classes;
- Funções;
- Métodos;
- Módulos;
- Parâmetros;
- Tipos de retorno;
- Docstrings.

Em vez de manter manualmente toda a documentação das funções, é possível extrair informações diretamente do código Python.

Por exemplo:

```python
def create_game(password: str) -> dict:
    """
    Cria uma nova partida.

    Args:
        password: Senha utilizada para acessar a partida.

    Returns:
        Informações da partida criada.
    """
```

Uma página Markdown pode utilizar uma diretiva do Mkdocstrings:

```markdown
::: repository.sqlite
```

Essa diretiva é um exemplo de como solicitar a documentação automática de um módulo.

O caminho apresentado precisa corresponder ao módulo Python efetivamente importável pelo ambiente do MkDocs.

#### 9.4.1. `handlers`

```yaml
handlers:
  python:
```

Define as configurações específicas do manipulador Python.

O handler é responsável por interpretar e documentar elementos da linguagem Python.

#### 9.4.2. `paths`

```yaml
paths:
  - .
```

Define caminhos adicionais utilizados na resolução dos módulos Python.

O ponto `.` representa o diretório atual de trabalho do processo que executa o MkDocs.

No projeto, essa configuração ajuda o Mkdocstrings a localizar os módulos Python para gerar a documentação.

É importante que o diretório de execução e os caminhos de importação sejam compatíveis com a estrutura real do projeto.

#### 9.4.3. `options`

As opções personalizam a apresentação e a extração da documentação.

**`docstring_style: google`**

```yaml
docstring_style: google
```

Define o estilo Google para interpretação das docstrings.

Esse estilo organiza as informações em seções como:

- `Args`;
- `Returns`;
- `Raises`;
- `Examples`.

Exemplo:

```python
def calculate_score(points: int, multiplier: float) -> float:
    """
    Calcula a pontuação final.

    Args:
        points: Quantidade de pontos obtidos.
        multiplier: Multiplicador aplicado à pontuação.

    Returns:
        Pontuação final calculada.
    """
```

**`docstring_section_style: table`**

```yaml
docstring_section_style: table
```

Define a apresentação das seções das docstrings em formato de tabela.

Isso facilita a leitura de parâmetros, descrições e outras informações documentadas.

**`show_source: true`**

```yaml
show_source: true
```

Permite apresentar o código-fonte associado aos elementos documentados.

Isso facilita a consulta da implementação original.

**`show_signature: true`**

```yaml
show_signature: true
```

Exibe a assinatura das funções e métodos.

Exemplo:

```python
def create_game(password: str) -> dict:
```

**`show_signature_annotations: true`**

```yaml
show_signature_annotations: true
```

Exibe as anotações de tipo presentes nas assinaturas.

Por exemplo:

```python
def calculate_total(price: float, quantity: int) -> float:
```

Os tipos `float` e `int` ajudam a compreender os valores esperados e o tipo de retorno.

**`show_root_heading: true`**

```yaml
show_root_heading: true
```

Exibe o título do elemento principal documentado.

Isso ajuda a identificar o módulo, classe ou objeto apresentado.

**`show_category_heading: true`**

```yaml
show_category_heading: true
```

Permite exibir cabeçalhos de categorias dos membros documentados, conforme a organização produzida pelo handler.

**`members_order: source`**

```yaml
members_order: source
```

Mantém a ordem dos membros conforme aparecem no código-fonte.

Isso facilita a comparação entre a documentação e a implementação.

**`separate_signature: true`**

```yaml
separate_signature: true
```

Apresenta a assinatura separadamente do texto descritivo da documentação.

Isso melhora a organização visual das informações.

**`inherited_members: true`**

```yaml
inherited_members: true
```

Inclui membros herdados na documentação dos objetos, conforme o comportamento do handler Python.

Essa opção é útil quando classes estendem outras classes e reutilizam métodos ou atributos herdados.

---

## 10. Configuração da navegação

A propriedade `nav` define a estrutura, os rótulos e a ordem das páginas no menu da documentação. As abas principais ativadas por `navigation.tabs` são formadas a partir dos grupos de primeiro nível declarados aqui.

No Guess Game, a navegação está organizada em áreas temáticas:

O arquivo também declara `exclude_docs: docker/**`. Os arquivos antigos da
Unidade I permanecem no repositório, mas não são incluídos no site publicado;
a navegação e os guias ativos apresentam a implantação Kubernetes.

```yaml
nav:
  - Início:
      - Apresentação: index.md
      - Visão geral do projeto: inicio/inicio.md
      - O problema: inicio/problema.md
      - Arquitetura: inicio/arquitetura.md

  - Guia do usuário:
      - Como jogar: guia_do_usuario.md

  - Backend:
      - Visão geral: backend/backend.md
      - Pacote Guess: backend/guess.md
      - Persistência e Repository: backend/repository.md

  - Frontend:
      - Visão geral: frontend/frontend.md
      - Componentes React: frontend/componentes.md
      - Navegação: frontend/navegacao.md
      - HTML: frontend/html.md
      - CSS: frontend/css.md
      - JavaScript: frontend/javascript.md
      - React: frontend/react.md
      - TypeScript: frontend/typescript.md

  - Testes:
      - Visão geral: testes/testes.md
      - Backend - Pytest: testes/backend.md
      - Frontend - Jest: testes/jest.md
      - Testes E2E - Cypress: testes/cypress.md
      - Pytest: testes/pytest.md

  - Kubernetes:
      - Guia Kubernetes: kubernetes/kubernetes.md
      - Manifestos: kubernetes/manifestos.md
      - Guia do kubectl: kubernetes/kubectl.md
      - Guia do k3d: kubernetes/k3d.md
      - Guia do Helm Charts: kubernetes/helm.md
      - Guia do HPA: kubernetes/hpa.md
      - Construção e testes: kubernetes/construcao-testes.md

  - API:
      - Visão geral: api/api.md
      - Endpoints: api/endpoints.md
      - Flask: api/flask.md

  - nginx:
      - nginx: nginx/nginx.md
      - frontend-nginx: nginx/frontend-nginx.md
      - docs-nginx: nginx/docs-nginx.md

  - documentação:
      - mkdocs: docs/mkdocs.md
      - mkdocs-yml: docs/mkdocs-yml.md
      - java-script: docs/docs-javascripts.md
      - stylesheets: docs/docs-stylesheets.md
      - serve-docs: docs/serve-docs.md

  - github:
      - gh: github/gh.md
      - github: github/github.md
      - github-actions: github/github-actions.md

  - Referência técnica:
      - Código Python: referencias/python.md
      - Módulos: referencias/modulos.md
```

### 10.1. Como funciona a navegação?

Cada item do primeiro nível representa uma seção principal. Os itens internos representam páginas dessa seção. O texto antes dos dois-pontos é o rótulo mostrado na interface; o caminho depois dos dois-pontos aponta para o arquivo Markdown dentro de `docs_dir`.

### 10.2. Relação entre `nav` e `navigation.tabs`

`nav` define a estrutura lógica da documentação. `navigation.tabs` altera a apresentação das seções de primeiro nível, exibindo-as como abas na parte superior do site. Portanto, para criar, renomear ou reorganizar uma aba, é necessário alterar a seção correspondente em `nav`.

### 10.3. Adicionando uma nova página

Para adicionar uma página:

1. Crie o arquivo Markdown dentro do diretório-fonte da documentação.
2. Adicione o caminho à seção apropriada de `nav`.
3. Confirme que o caminho está relativo a `docs_dir` e corresponde ao nome real do arquivo.
4. Execute a compilação do MkDocs para validar a navegação e os links.

Exemplo:

```yaml
  - Backend:
      - Visão geral: backend/backend.md
      - Novo módulo: backend/novo-modulo.md
```

### 10.4. Navegação explícita

O projeto utiliza uma lista `nav` explícita para controlar a ordem, os agrupamentos e os rótulos das páginas. Ao adicionar um arquivo Markdown, inclua-o na navegação se ele precisar aparecer no menu. A presença do arquivo no diretório, por si só, não garante que ele apareça na estrutura de navegação definida manualmente.

---

## 11. Extensões Markdown

As extensões Markdown ampliam a sintaxe padrão do Markdown.

Elas permitem criar recursos mais avançados sem precisar escrever HTML manualmente para cada componente.

No projeto:

```yaml
markdown_extensions:
  - admonition
  - attr_list
  - md_in_html
  - tables
  - toc:
      permalink: true

  - pymdownx.details
  - pymdownx.tabbed:
      alternate_style: true
  - pymdownx.tasklist:
      custom_checkbox: true
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format

  - pymdownx.snippets:
      base_path: .
```

Cada extensão possui uma finalidade.

### 11.1. `admonition`

Permite criar blocos de aviso, informação, atenção e observação.

Exemplo:

```markdown
!!! warning "Atenção"

    Este é um aviso importante sobre a configuração.
```

O Material for MkDocs aplica estilos visuais aos blocos de admonition.

Eles são úteis para destacar:

- Informações importantes;
- Alertas;
- Cuidados;
- Recomendações;
- Observações técnicas.

### 11.2. `attr_list`

Permite adicionar atributos HTML a elementos Markdown.

Por exemplo:

```markdown
![Tela inicial do Guess Game](assets/home.png){ width="800" }
```

Nesse exemplo, o atributo `width` é associado à imagem.

Também pode ser utilizado para adicionar classes, identificadores e outros atributos suportados.

Isso permite personalizar elementos sem escrever toda a estrutura HTML manualmente.

### 11.3. `pymdownx.tabbed`

Permite agrupar conteúdos em abas dentro de uma mesma página. No Guess Game,
pode ser utilizado para apresentar alternativas sem duplicar páginas, por
exemplo comandos para Windows PowerShell e Linux/WSL.

A configuração atual é:

```yaml
- pymdownx.tabbed:
    alternate_style: true
```

A opção `alternate_style: true` utiliza o estilo alternativo de abas disponibilizado pelo PyMdown Extensions.

Exemplo em Markdown:

````markdown
=== "Windows PowerShell"

    ```powershell
    kubectl -n guessgame get pods
    ```

=== "Linux / macOS"

    ```bash
    kubectl -n guessgame get pods
    ```
````

Os títulos entre aspas tornam-se os rótulos das abas. O conteúdo indentado pertence à aba correspondente.

### 11.4. `pymdownx.tasklist`

Permite transformar itens de lista com a sintaxe de tarefas do Markdown em caixas de seleção.

No Guess Game:

```yaml
- pymdownx.tasklist:
    custom_checkbox: true
```

A opção `custom_checkbox: true` utiliza caixas de seleção estilizadas pelo PyMdown Extensions.

Exemplo:

```markdown
- [x] Instalar as dependências
- [ ] Executar os testes
- [ ] Validar a documentação
```

Essa extensão é útil para checklists de instalação, execução, validação e implantação. As caixas são elementos visuais da documentação; não representam, por si só, um sistema persistente de acompanhamento de tarefas.

### 11.5. `md_in_html`

Permite interpretar conteúdo Markdown dentro de estruturas HTML.

Exemplo:

```html
<div class="custom-section">

## Título da seção

Este conteúdo utiliza Markdown dentro de um elemento HTML.

</div>
```

Essa extensão é útil quando é necessário combinar a flexibilidade do HTML com a simplicidade do Markdown.

### 11.6. `tables`

Habilita a criação de tabelas usando a sintaxe Markdown.

Exemplo:

```markdown
| Componente | Tecnologia |
|---|---|
| Backend | Flask |
| Frontend | React |
| Banco de dados | PostgreSQL |
```

As tabelas são utilizadas frequentemente na documentação técnica para organizar parâmetros, funcionalidades e comparações.

### 11.7. `toc`

A extensão `toc` cria uma estrutura de índice a partir dos títulos do documento.

No projeto:

```yaml
- toc:
    permalink: true
```

A opção `permalink: true` adiciona links permanentes aos títulos.

Isso permite que cada seção possua uma âncora própria.

Por exemplo, um título:

```markdown
## Configuração do Docker
```

pode ser acessado diretamente por meio de uma URL com uma âncora correspondente.

Essa funcionalidade facilita referências internas e navegação em documentos extensos.

### 11.8. `pymdownx.details`

Permite criar blocos expansíveis e recolhíveis.

Exemplo:

```markdown
??? info "Detalhes da configuração"

    Este conteúdo pode ser expandido ou recolhido pelo usuário.
```

Também é possível utilizar blocos inicialmente abertos:

```markdown
???+ note "Informação adicional"

    Este bloco começa expandido.
```

É útil para esconder detalhes complementares sem remover informações da documentação.

### 11.9. `pymdownx.superfences`

A extensão SuperFences amplia o suporte a blocos de código.

Ela permite trabalhar com blocos de código personalizados e diferentes linguagens.

No projeto:

```yaml
- pymdownx.superfences:
    custom_fences:
      - name: mermaid
        class: mermaid
        format: !!python/name:pymdownx.superfences.fence_code_format
```

Essa configuração declara uma cerca personalizada chamada `mermaid`.

Ela permite que blocos como:

````markdown
```mermaid
flowchart TD
    A[Usuário] --> B[Frontend]
    B --> C[Backend]
```
````

sejam reconhecidos e processados como elementos com a classe CSS `mermaid`.

O atributo:

```yaml
class: mermaid
```

define a classe associada ao bloco.

Já:

```yaml
format: !!python/name:pymdownx.superfences.fence_code_format
```

referencia a função Python utilizada para formatar o bloco de código.

O resultado é um elemento HTML que pode ser identificado pelo JavaScript do Mermaid.

É importante compreender que essa configuração, isoladamente, não desenha o diagrama. Ela prepara o conteúdo para que a biblioteca Mermaid execute a renderização.

### 11.10. `pymdownx.snippets`

Permite incluir trechos de arquivos externos dentro dos documentos Markdown.

No projeto:

```yaml
- pymdownx.snippets:
    base_path: .
```

A propriedade `base_path` define o caminho-base utilizado na resolução dos arquivos incluídos.

Por exemplo, um documento pode incorporar um trecho de outro arquivo por meio de uma diretiva de snippet.

Exemplo ilustrativo:

```markdown
--8<-- "caminho/para/arquivo.md"
```

Isso permite reutilizar conteúdo e evitar duplicação entre páginas.

A resolução do caminho depende do diretório-base configurado e do local em que os arquivos estão armazenados.

---

## 12. Configuração dos arquivos CSS

A propriedade `extra_css` permite adicionar folhas de estilo personalizadas ao site.

No Guess Game:

```yaml
extra_css:
  - stylesheets/puc-minas.css
  - stylesheets/architecture-viewer.css
```

O MkDocs adiciona referências a esses arquivos nas páginas geradas.

### 12.1. `puc-minas.css`

É responsável pela identidade visual geral da documentação.

Personaliza:

- Cabeçalho;
- Abas;
- Área principal;
- Área de conteúdo;
- Títulos;
- Links;
- Tabelas;
- Blocos de código;
- Navegação lateral;
- Responsividade.

### 12.2. `architecture-viewer.css`

É responsável pela aparência do visualizador ampliado dos diagramas.

Personaliza:

- Diagramas interativos;
- Janela modal;
- Barra de ferramentas;
- Botões de zoom;
- Área de visualização;
- Cursores de arraste;
- Estados de foco;
- Responsividade.

A separação permite manter os estilos gerais independentes dos componentes específicos.

Os detalhes da implementação estão documentados em `docs-stylesheets.md`.

---

## 13. Configuração dos arquivos JavaScript

A propriedade `extra_javascript` permite carregar scripts adicionais nas páginas da documentação.

No Guess Game:

```yaml
extra_javascript:
  - https://unpkg.com/mermaid@11/dist/mermaid.min.js
  - javascripts/mermaid-init.js
  - javascripts/architecture-viewer.js
```

O projeto utiliza três scripts com responsabilidades complementares.

### 13.1. Biblioteca Mermaid

```yaml
- https://unpkg.com/mermaid@11/dist/mermaid.min.js
```

Carrega a biblioteca Mermaid a partir de um CDN.

O Mermaid transforma definições textuais de diagramas em representações gráficas.

Exemplo:

````markdown
```mermaid
flowchart TD
    A[Usuário] --> B[Frontend]
    B --> C[API]
```
````

A biblioteca interpreta essa definição e gera uma representação SVG.

A versão principal da URL está especificada como 11.

Como o recurso é externo, seu carregamento depende da disponibilidade do CDN e do acesso à rede.

### 13.2. `mermaid-init.js`

```yaml
- javascripts/mermaid-init.js
```

É responsável por controlar a inicialização e a renderização dos diagramas Mermaid no projeto.

Entre suas responsabilidades estão:

- Identificar blocos `.mermaid`;
- Preparar os elementos para renderização;
- Carregar a biblioteca Mermaid;
- Inicializar a biblioteca;
- Executar a renderização;
- Detectar novos diagramas adicionados à página.

O script também utiliza `MutationObserver` para acompanhar alterações na estrutura do DOM.

Isso é importante porque a navegação instantânea do Material pode alterar o conteúdo da página sem realizar uma recarga completa.

### 13.3. `architecture-viewer.js`

```yaml
- javascripts/architecture-viewer.js
```

É responsável pela interação com os diagramas já renderizados.

Suas funcionalidades incluem:

- Identificar diagramas SVG;
- Tornar os diagramas interativos;
- Abrir o visualizador modal;
- Implementar zoom;
- Permitir arraste;
- Restaurar a visualização;
- Fechar o modal;
- Suportar interação por teclado.

O script trabalha em conjunto com o arquivo `architecture-viewer.css`.

### 13.4. Relação entre os scripts

| Recurso | Responsabilidade |
|---|---|
| Mermaid | Gerar os diagramas a partir de texto |
| `mermaid-init.js` | Inicializar e renderizar os diagramas |
| `architecture-viewer.js` | Implementar zoom, arraste e visualização ampliada |
| `architecture-viewer.css` | Definir a apresentação visual do visualizador |

A ordem declarada em `extra_javascript` é importante para organizar o carregamento dos recursos.

No caso do projeto, o Mermaid é declarado antes dos scripts que dependem de sua funcionalidade.

O `mermaid-init.js` também utiliza importação dinâmica da biblioteca Mermaid, conforme sua implementação. Portanto, o carregamento externo declarado e a importação dinâmica precisam ser considerados em conjunto ao avaliar a inicialização da biblioteca.

---

## 14. Configuração de copyright

A última propriedade do arquivo é:

```yaml
copyright: Copyright © 2026 Guess Game
```

Define a informação de direitos autorais da documentação.

O tema pode utilizar esse texto na apresentação do rodapé ou em outros elementos relacionados aos metadados do site.

A propriedade permite manter a identificação de autoria e os direitos de utilização do conteúdo.

---

## 15. Fluxo completo de construção da documentação

O `mkdocs.yml` integra todas as configurações utilizadas durante a construção do site.

O fluxo pode ser representado da seguinte maneira:

```mermaid
flowchart TD
    A[mkdocs.yml] --> B[Leitura das configurações]
    B --> C[Localização dos arquivos Markdown]
    B --> D[Carregamento do tema Material]
    B --> E[Inicialização dos plugins]
    B --> F[Ativação das extensões Markdown]
    B --> G[Carregamento dos arquivos CSS e JavaScript]

    C --> H[Processamento do conteúdo]
    D --> H
    E --> H
    F --> H

    H --> I[Geração das páginas HTML]
    G --> J[Referências a CSS e JavaScript]
    I --> K[Site gerado]
    J --> K
```

O processo de construção envolve diferentes etapas:

1. O MkDocs lê o arquivo de configuração.
2. Identifica os diretórios de origem e saída.
3. Carrega o tema Material.
4. Inicializa os plugins configurados.
5. Processa os arquivos Markdown com as extensões habilitadas.
6. Organiza as páginas conforme a navegação.
7. Incorpora as referências aos arquivos CSS e JavaScript.
8. Gera o site estático.

O resultado é uma documentação HTML pronta para ser servida localmente ou publicada em um servidor web.

---

## 16. Como validar a configuração?

Após alterar o `mkdocs.yml`, é importante verificar se a configuração está correta.

### 16.1. Verificar a versão do MkDocs

```bash
mkdocs --version
```

### 16.2. Construir a documentação

```bash
mkdocs build
```

Esse comando verifica a configuração e processa os arquivos da documentação.

Se houver problemas de sintaxe YAML, plugins ausentes ou referências inválidas, o processo poderá apresentar mensagens de erro ou avisos.

### 16.3. Construir com limpeza do diretório de saída

```bash
mkdocs build --clean
```

A opção `--clean` remove o conteúdo anterior do diretório de saída antes de gerar novamente o site.

Isso ajuda a evitar arquivos antigos que não deveriam permanecer na versão final.

### 16.4. Executar o servidor local

```bash
mkdocs serve
```

O servidor local permite verificar visualmente:

- Navegação;
- Tema;
- Pesquisa;
- Imagens;
- Diagramas Mermaid;
- Estilos CSS;
- Funcionalidades JavaScript;
- Links entre páginas.

### 16.5. Executar pelo script do projeto

O projeto também possui o script `serve_docs.py`, que automatiza a inicialização do servidor e a abertura do Chromium pelo Playwright.

```bash
python serve_docs.py
```

Dessa forma, é possível validar a documentação em um navegador sem precisar abrir manualmente o endereço local.

---

## 17. Pontos de atenção na configuração atual do Guess Game

A configuração apresentada está organizada em seções claras e utiliza recursos adequados para uma documentação técnica.

Entretanto, existem alguns detalhes que merecem atenção.

### 17.1. Consistência dos caminhos da navegação

Os caminhos definidos em `nav` precisam corresponder aos arquivos existentes dentro do diretório-fonte. Na configuração atual, a seção de referência técnica utiliza `referencias/python.md` e `referencias/modulos.md`, com o diretório no plural.

Ao mover ou renomear um arquivo, atualize também o caminho correspondente em `nav`. A compilação do MkDocs ajuda a identificar referências para arquivos inexistentes.

### 17.2. Consistência do diretório de documentação

A configuração declara:

```yaml
docs_dir: docs
```

Isso significa que os caminhos utilizados em `nav`, `extra_css` e `extra_javascript` são resolvidos em relação ao diretório de documentação.

Por exemplo:

```yaml
extra_css:
  - stylesheets/puc-minas.css
```

Corresponde a:

```text
docs/stylesheets/puc-minas.css
```

Não é necessário incluir `docs/` no caminho.

### 17.3. Dependências dos plugins

Os plugins precisam estar instalados no mesmo ambiente Python utilizado para executar o MkDocs.

As dependências da documentação são declaradas em `docs/docs-requirements.txt`. Entre os pacotes relevantes para a configuração atual estão:

- `mkdocs`;
- `mkdocs-material`;
- `mkdocs-glightbox`;
- `mkdocstrings-python`;
- `mkdocs-git-revision-date-localized-plugin`.

O Material for MkDocs utiliza PyMdown Extensions para recursos como `pymdownx.tabbed`, `pymdownx.tasklist`, `pymdownx.details`, `pymdownx.superfences` e `pymdownx.snippets`.

A instalação de um pacote e sua ativação são etapas distintas: o plugin de revisão, por exemplo, precisa estar instalado e também declarado em `plugins`. Da mesma forma, as extensões PyMdown precisam estar declaradas em `markdown_extensions` para serem utilizadas pelo processador Markdown.

O arquivo de dependências também pode conter pacotes que não estão habilitados como plugins no `mkdocs.yml`. A presença de `mkdocs-api-autonav` na lista de pacotes, por exemplo, não ativa esse plugin automaticamente.

### 17.4. Mermaid e versão externa

A configuração utiliza:

```yaml
- https://unpkg.com/mermaid@11/dist/mermaid.min.js
```

Isso significa que a biblioteca é carregada externamente.

A disponibilidade do Mermaid depende do acesso ao CDN.

Além disso, o `mermaid-init.js` apresentado anteriormente realiza uma importação dinâmica de:

```javascript
https://unpkg.com/mermaid@10.9.3/dist/mermaid.esm.min.mjs
```

Existe, portanto, uma diferença de versões e de formas de carregamento entre os dois recursos.

Isso merece revisão: o projeto declara o Mermaid 11 no `extra_javascript`, mas o script também importa dinamicamente o Mermaid 10.9.3.

Para evitar inconsistências, é recomendável definir uma única estratégia de carregamento e utilizar uma versão compatível de maneira consistente.

Não basta trocar a URL sem verificar se o código de inicialização é compatível com o formato da biblioteca utilizado.

### 17.5. Histórico Git e datas de revisão

O plugin `git-revision-date-localized` calcula as datas de revisão a partir do histórico Git. O build precisa ter acesso ao repositório e aos commits relevantes.

O Dockerfile de documentação constrói o site em uma etapa Python e copia o resultado para uma imagem NGINX. Se o contexto de build ou as instruções de cópia não disponibilizarem o diretório `.git` ao estágio Python, o plugin poderá não encontrar o histórico necessário. Portanto, a funcionalidade deve ser validada no build real do container, não apenas em uma execução local dentro de um clone completo.

Não é recomendável copiar `.git` para a imagem final do NGINX: o histórico é necessário no estágio de construção, enquanto a imagem final deve receber apenas os arquivos estáticos gerados.

### 17.6. Scripts e navegação instantânea

O Material utiliza navegação instantânea, o que significa que a mudança de página pode acontecer sem recarregar completamente o documento.

Os scripts personalizados precisam considerar esse comportamento.

No projeto, o uso de `MutationObserver` permite identificar alterações na árvore DOM e processar elementos adicionados dinamicamente.

Isso é relevante para:

- Renderização dos diagramas;
- Identificação dos SVGs;
- Ativação do visualizador;
- Reprocessamento de elementos após a navegação.

### 17.7. Documentação automática do Python

O Mkdocstrings utiliza:

```yaml
paths:
  - .
```

Esse caminho depende do diretório de trabalho em que o MkDocs é executado.

É importante verificar se o ambiente consegue importar os módulos `guess` e `repository`.

Também é necessário garantir que as diretivas `::: ...` utilizadas nos documentos Markdown correspondam aos módulos e objetos efetivamente existentes.

### 17.8. Configuração do Snippets

O projeto utiliza:

```yaml
- pymdownx.snippets:
    base_path: .
```

O ponto representa o diretório-base para a resolução dos arquivos incluídos.

É importante conferir onde os arquivos de snippets estão armazenados e se os caminhos utilizados nas diretivas Markdown são compatíveis com essa configuração.

---

## 18. Conclusão

O `mkdocs.yml` é o elemento central da configuração da documentação do Guess Game.

Ele conecta os arquivos Markdown, o tema Material, os plugins, as extensões, os estilos CSS e os scripts JavaScript em uma única estrutura de configuração.

Sua organização permite separar o conteúdo da documentação da forma como ele é apresentado e das funcionalidades disponíveis ao usuário.

No projeto, o arquivo desempenha um papel importante ao integrar:

- A documentação técnica e o guia do usuário;
- A navegação organizada por abas e áreas da aplicação;
- Os atalhos para visualizar e editar páginas no GitHub;
- O tema Material em português;
- A pesquisa de conteúdo;
- As datas de revisão calculadas pelo histórico Git;
- As abas internas e listas de tarefas em páginas Markdown;
- A visualização ampliada de imagens;
- A documentação automática do código Python;
- Os diagramas Mermaid;
- O visualizador interativo de arquitetura;
- A identidade visual personalizada.

Com essa configuração centralizada, o projeto consegue manter uma documentação estruturada, navegável, extensível e preparada para execução local e publicação em ambiente de produção.