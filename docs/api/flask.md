# Flask — Framework Backend da Aplicação

## 1. Introdução ao Flask

O **Flask** é um microframework web desenvolvido em Python, utilizado para criar aplicações web, serviços backend e APIs REST.

Sua principal característica é oferecer uma estrutura simples e flexível para desenvolver aplicações web sem obrigar o desenvolvedor a utilizar uma arquitetura rígida ou um conjunto extenso de ferramentas.

Diferentemente de frameworks mais completos, como Django, o Flask disponibiliza os recursos fundamentais para construir uma aplicação web e permite que funcionalidades adicionais sejam incorporadas conforme a necessidade do projeto.

No **Guess Game**, o Flask é responsável por:

- Receber as requisições HTTP enviadas pelo frontend.
- Identificar e executar os endpoints correspondentes.
- Processar os dados enviados pelo usuário.
- Executar as operações relacionadas ao jogo.
- Interagir com os módulos responsáveis pela persistência.
- Retornar respostas HTTP e JSON.
- Disponibilizar um endpoint para verificar a disponibilidade da aplicação.

A aplicação utiliza o Flask em conjunto com outras bibliotecas, como Flask-CORS e OpenTelemetry, para ampliar suas funcionalidades.

### 1.1. O que é um framework web?

Um framework web é um conjunto de ferramentas, bibliotecas e convenções que facilita o desenvolvimento de aplicações acessíveis por meio de uma rede, normalmente utilizando o protocolo HTTP.

Sem um framework, seria necessário implementar manualmente diversas funcionalidades, como:

- Recebimento e interpretação de requisições HTTP.
- Identificação das URLs solicitadas.
- Tratamento de parâmetros enviados pelo cliente.
- Geração de respostas HTTP.
- Serialização e desserialização de dados.
- Tratamento de erros e exceções.
- Organização dos componentes da aplicação.

O Flask disponibiliza essas funcionalidades por meio de uma interface simples, permitindo que o desenvolvedor concentre seus esforços nas regras de negócio da aplicação.

### 1.2. Por que utilizar Flask?

O Flask é especialmente interessante para projetos que precisam de um backend leve, flexível e de fácil integração com outras tecnologias.

| Característica | Descrição |
|---|---|
| Simplicidade | Possui uma API pequena e relativamente fácil de aprender. |
| Flexibilidade | Permite organizar a aplicação de acordo com as necessidades do projeto. |
| Python | Integra-se diretamente ao ecossistema Python. |
| APIs REST | Permite criar endpoints para comunicação entre sistemas. |
| Extensibilidade | Possibilita incorporar bibliotecas e extensões adicionais. |
| Testabilidade | Disponibiliza ferramentas para testar aplicações sem iniciar um servidor externo. |
| Integração | Pode ser utilizado com bancos de dados, serviços externos, Docker e outros componentes. |

---

## 2. Instalação e dependências

O Flask pode ser instalado utilizando o gerenciador de pacotes `pip`.

```bash
pip install Flask
```

No Guess Game, as dependências do backend estão declaradas no arquivo `requirements.txt`.

As principais bibliotecas relacionadas à aplicação Flask são:

| Dependência | Versão declarada | Finalidade |
|---|---:|---|
| Flask | 3.0.3 | Framework responsável pela aplicação web e pela API. |
| Flask-Cors | 5.0.0 | Permite configurar o compartilhamento de recursos entre diferentes origens. |
| opentelemetry-instrumentation-flask | Sem versão fixada no arquivo | Instrumentação da aplicação Flask com OpenTelemetry. |
| opentelemetry-distro | Sem versão fixada no arquivo | Distribuição de componentes do OpenTelemetry. |
| opentelemetry-distro[otlp] | Sem versão fixada no arquivo | Instalação dos recursos adicionais para integração com OTLP. |

O arquivo também declara dependências utilizadas pelos repositórios de persistência:

- `boto3`: integração com serviços AWS, incluindo DynamoDB.
- `psycopg2-binary`: conexão com PostgreSQL.

Para instalar as dependências declaradas no projeto:

```bash
pip install -r requirements.txt
```

**Importante:** o arquivo `requirements.txt` não fixa versões para os pacotes OpenTelemetry. Portanto, as versões efetivamente instaladas podem variar entre ambientes.

---

## 3. Estrutura de uma aplicação Flask

Uma aplicação Flask pode ser organizada em diferentes módulos, separando a inicialização, as rotas, as regras de negócio e a persistência de dados.

Uma estrutura comum é:

```text
guess_game/
│
├── guess/
│   ├── __init__.py
│   ├── game_routes.py
│   └── discover.py
│
├── repository/
│   ├── __init__.py
│   ├── dynamodb.py
│   ├── entities.py
│   ├── hash.py
│   ├── postgres.py
│   └── sqlite.py
│
├── backend/
│   └── Dockerfile
│
├── tests/
│   └── test_app.py
│
├── run.py
├── requirements.txt
└── docker-compose.yml
```

No Guess Game, cada componente possui uma responsabilidade:

| Arquivo ou diretório | Responsabilidade |
|---|---|
| `run.py` | Ponto de entrada para executar a aplicação Flask. |
| `guess/__init__.py` | Criação e configuração da aplicação por meio de `create_app()`. |
| `guess/game_routes.py` | Declaração das rotas HTTP relacionadas ao jogo. |
| `guess/discover.py` | Implementação da lógica de avaliação dos palpites. |
| `repository/` | Implementação dos mecanismos de armazenamento e recuperação de partidas. |
| `backend/Dockerfile` | Definição da imagem Docker do backend. |
| `tests/test_app.py` | Testes automatizados da aplicação Flask. |
| `requirements.txt` | Dependências Python. |
| `docker-compose.yml` | Orquestração dos serviços da aplicação. |

Essa separação permite que a inicialização, as rotas, as regras de negócio e o acesso aos dados sejam desenvolvidos e mantidos de forma independente.

---

## 4. Criando uma aplicação Flask

A criação de uma aplicação Flask começa pela importação da classe `Flask` e pela instanciação do objeto que representa a aplicação.

Exemplo básico:

```python
from flask import Flask

app = Flask(__name__)


@app.route("/")
def home():
    return "Aplicação Flask em execução!"
```

### 4.1. Entendendo o código

**Importação do Flask**

```python
from flask import Flask
```

Importa a classe responsável por criar a aplicação web.

**Instanciação da aplicação**

```python
app = Flask(__name__)
```

Cria uma instância do Flask.

O parâmetro `__name__` informa ao Flask o nome do módulo que está inicializando a aplicação. Essa informação auxilia o framework a localizar recursos associados ao projeto.

**Declaração de uma rota**

```python
@app.route("/")
def home():
    return "Aplicação Flask em execução!"
```

O decorador `@app.route("/")` associa o endereço `/` à função `home()`.

Quando um cliente acessa essa URL, o Flask executa a função e devolve seu retorno como resposta HTTP.

### 4.2. Executando a aplicação

Uma aplicação simples pode ser executada por meio do método `run()`:

```python
app.run()
```

Por padrão, o servidor de desenvolvimento Flask utiliza a porta 5000 e fica disponível localmente.

O servidor de desenvolvimento é adequado para testes e desenvolvimento, mas não deve ser confundido com um servidor WSGI de produção.

---

## 5. Rotas e métodos HTTP

O roteamento é o mecanismo responsável por associar uma URL a uma função Python.

Quando um cliente realiza uma requisição HTTP, o Flask identifica a rota correspondente e executa a função associada.

### 5.1. Métodos HTTP

O Flask permite definir quais métodos HTTP podem ser utilizados em cada rota.

| Método | Finalidade | Exemplo de utilização |
|---|---|---|
| GET | Consultar informações | Verificar a disponibilidade da API. |
| POST | Criar ou executar uma operação | Criar uma partida ou enviar um palpite. |
| PUT | Substituir um recurso | Atualizar integralmente um recurso. |
| PATCH | Atualizar parcialmente um recurso | Alterar uma informação específica. |
| DELETE | Remover um recurso | Excluir um recurso. |

Exemplo de declaração de uma rota POST:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)


@app.route("/create", methods=["POST"])
def create_game():
    data = request.json

    password = data["password"]

    return jsonify({
        "message": "Partida recebida"
    })
```

O parâmetro `methods=["POST"]` determina que a rota aceita requisições POST.

O objeto `request` permite acessar as informações enviadas pelo cliente. Já `jsonify()` transforma estruturas de dados Python em uma resposta JSON.

**Atenção:** esse exemplo é didático. A implementação efetiva do endpoint `/create` está em `guess/game_routes.py` e é apresentada posteriormente.

### 5.2. Parâmetros na URL

O Flask permite declarar parâmetros variáveis diretamente no endereço da rota.

Exemplo:

```python
@app.route("/games/<game_id>", methods=["GET"])
def get_game(game_id):
    return jsonify({
        "game_id": game_id
    })
```

Uma requisição para:

```text
GET /games/123
```

Fará com que o valor `123` seja recebido pela variável `game_id`.

No Guess Game, o identificador da partida é recebido dessa maneira:

```python
@game_bp.route('/guess/<game_id>', methods=['POST'])
def guess(game_id):
    ...
```

Assim, cada requisição de palpite precisa informar o identificador da partida na URL.

### 5.3. Parâmetros de consulta

Os parâmetros de consulta, também chamados de *query parameters*, são enviados depois do caractere `?` na URL.

Exemplo:

```python
from flask import request


@app.route("/search", methods=["GET"])
def search():
    name = request.args.get("name")

    return jsonify({
        "search": name
    })
```

Uma chamada para:

```text
GET /search?name=guess
```

Permite recuperar o valor por meio de:

```python
request.args.get("name")
```

### 5.4. Dados no corpo da requisição

Em operações POST, PUT e PATCH, é comum enviar informações no corpo da requisição.

No caso de uma API JSON, o cliente envia um objeto JSON e o Flask disponibiliza os dados por meio de `request.json` ou `request.get_json()`.

Exemplo:

```python
@app.route("/users", methods=["POST"])
def create_user():
    data = request.get_json()

    name = data.get("name")
    email = data.get("email")

    return jsonify({
        "name": name,
        "email": email
    }), 201
```

Exemplo de corpo da requisição:

```json
{
    "name": "João",
    "email": "joao@email.com"
}
```

No Guess Game, o corpo JSON é utilizado para enviar a senha durante a criação de uma partida e o palpite durante uma tentativa.

---

## 6. Respostas HTTP e JSON

Uma API precisa devolver respostas que possam ser interpretadas pelo sistema consumidor.

O Flask oferece a função `jsonify()` para transformar estruturas de dados Python em respostas JSON.

Exemplo:

```python
from flask import jsonify


@app.route("/status")
def status():
    return jsonify({
        "application": "Guess Game",
        "status": "online"
    }), 200
```

O número `200` representa o código de status HTTP retornado pela aplicação.

Alguns códigos comuns:

| Código | Significado |
|---|---|
| 200 | Requisição executada com sucesso. |
| 201 | Recurso criado com sucesso. |
| 400 | Requisição inválida. |
| 401 | Autenticação necessária ou inválida. |
| 403 | Acesso proibido. |
| 404 | Recurso ou rota não encontrado. |
| 405 | Método HTTP não permitido. |
| 500 | Erro interno do servidor. |

A escolha correta dos códigos HTTP ajuda o frontend a interpretar o resultado das operações.

**Observação sobre o Guess Game:** uma tentativa incorreta de adivinhar a palavra também retorna HTTP 200. O resultado da tentativa é informado no campo `result` da resposta JSON. Portanto, o código HTTP indica que a requisição foi processada, enquanto o conteúdo JSON informa se o palpite foi correto.

---

## 7. Application Factory — criação da aplicação

O Guess Game utiliza o padrão arquitetural **Application Factory**, implementado pela função `create_app()` no arquivo `guess/__init__.py`.

Esse padrão consiste em criar a instância da aplicação Flask por meio de uma função, em vez de manter toda a inicialização concentrada em uma variável global.

A abordagem permite:

- Criar diferentes instâncias da aplicação.
- Utilizar configurações distintas para cada ambiente.
- Facilitar os testes automatizados.
- Inicializar extensões de maneira organizada.
- Selecionar componentes da aplicação durante a inicialização.

### 7.1. Implementação no Guess Game

O arquivo `guess/__init__.py` importa as dependências necessárias:

```python
import pathlib

from flask import Flask, jsonify
from flask_cors import CORS
from opentelemetry.instrumentation.flask import FlaskInstrumentor

from repository import dynamodb, hash, sqlite, postgres
```

Cada importação possui uma finalidade:

| Importação | Finalidade |
|---|---|
| `pathlib` | Manipulação de caminhos do sistema de arquivos. |
| `Flask` | Criação da aplicação web. |
| `jsonify` | Geração de respostas JSON. |
| `CORS` | Configuração de compartilhamento de recursos entre origens. |
| `FlaskInstrumentor` | Instrumentação da aplicação Flask com OpenTelemetry. |
| `dynamodb`, `hash`, `sqlite`, `postgres` | Implementações dos mecanismos de persistência. |

A função principal é:

```python
def create_app(config=None):
```

O argumento `config` permite receber um dicionário opcional com configurações adicionais ou sobrescritas.

### 7.2. Instanciando a aplicação

O primeiro passo é criar o objeto Flask:

```python
app = Flask(__name__)
```

Esse objeto representa a aplicação e concentra as configurações, rotas, extensões e demais componentes associados ao Flask.

### 7.3. Carregando configurações do ambiente

Em seguida, o projeto executa:

```python
app.config.from_prefixed_env()
```

Esse método carrega variáveis de ambiente que possuem o prefixo `FLASK_`.

O prefixo é removido quando a variável é armazenada em `app.config`.

Por exemplo:

```text
FLASK_DB_TYPE=postgres
```

É disponibilizada como:

```python
app.config["DB_TYPE"]
```

Outros exemplos:

| Variável de ambiente | Chave em `app.config` |
|---|---|
| `FLASK_DB_TYPE` | `DB_TYPE` |
| `FLASK_DB_NAME` | `DB_NAME` |
| `FLASK_DB_USER` | `DB_USER` |
| `FLASK_DB_PASSWORD` | `DB_PASSWORD` |
| `FLASK_DB_HOST` | `DB_HOST` |
| `FLASK_DB_PATH` | `DB_PATH` |
| `FLASK_DB_TABLE_NAME` | `DB_TABLE_NAME` |

O método `from_prefixed_env()` também permite interpretar valores como JSON, conforme o comportamento do Flask. Isso é útil para configurações que precisam representar listas, dicionários, números ou valores booleanos.

**Importante:** a factory atual não imprime `app.config`, evitando expor
credenciais carregadas do ambiente. Em logs adicionais, registre somente
informações não sensíveis.

### 7.4. Configurando CORS

O projeto importa e utiliza Flask-CORS:

```python
from flask_cors import CORS
```

Dentro de `create_app()`:

```python
CORS(app)
```

CORS significa *Cross-Origin Resource Sharing*.

É um mecanismo de segurança dos navegadores que controla quando uma aplicação web pode acessar recursos disponibilizados por outra origem.

Uma origem é definida pela combinação de:

- Protocolo.
- Domínio ou endereço IP.
- Porta.

Por exemplo:

```text
Frontend: http://localhost:8080
Backend:  http://localhost:5000
```

Como as portas são diferentes, essas URLs representam origens distintas.

O navegador pode bloquear requisições entre essas origens quando o servidor não fornece os cabeçalhos CORS apropriados.

O Flask-CORS facilita essa configuração.

No Guess Game, a implementação atual é:

```python
CORS(app)
```

Isso ativa o suporte CORS utilizando os padrões da extensão, sem declarar explicitamente uma lista de origens permitidas no código.

**Atenção:** não existe no código atual uma configuração específica restringindo o acesso a `localhost:8080`. Em ambientes produtivos, é recomendável configurar explicitamente as origens, os métodos e os cabeçalhos que devem ser permitidos.

Exemplo de configuração mais restritiva:

```python
CORS(
    app,
    resources={
        r"/*": {
            "origins": [
                "http://localhost:8080"
            ]
        }
    }
)
```

Esse exemplo demonstra uma alternativa de configuração. Ele não representa a configuração atualmente utilizada pelo projeto.

### 7.5. Aplicando configurações adicionais

Depois de carregar as variáveis de ambiente e inicializar o CORS, o código executa:

```python
app.config.update(config or {})
```

Esse comando aplica as configurações recebidas pelo argumento `config`.

O operador `or {}` garante que, quando nenhum dicionário for fornecido, um dicionário vazio seja utilizado.

A ordem atual da inicialização é:

1. Criar a instância Flask.
2. Carregar as variáveis de ambiente com prefixo `FLASK_`.
3. Imprimir a configuração no terminal.
4. Inicializar o CORS.
5. Aplicar as configurações recebidas pelo argumento `config`.

Isso significa que os valores fornecidos por `config` podem sobrescrever os valores carregados do ambiente em `app.config`.

**Detalhe importante:** como `CORS(app)` é executado antes de `app.config.update(config or {})`, as configurações aplicadas posteriormente não reconfiguram automaticamente a extensão CORS já inicializada.

### 7.6. Instrumentação com OpenTelemetry

O projeto também utiliza OpenTelemetry para instrumentar a aplicação Flask.

A importação é:

```python
from opentelemetry.instrumentation.flask import FlaskInstrumentor
```

E a inicialização ocorre por meio de:

```python
FlaskInstrumentor().instrument_app(app)
```

OpenTelemetry é um conjunto de ferramentas e padrões para observabilidade de aplicações.

A observabilidade permite coletar informações que ajudam a compreender o comportamento de um sistema em execução.

Os principais sinais de observabilidade são:

| Sinal | Finalidade |
|---|---|
| Traces | Acompanhar o caminho de uma requisição entre diferentes componentes. |
| Metrics | Medir indicadores de desempenho e utilização. |
| Logs | Registrar eventos e informações sobre a execução. |

A instrumentação do Flask permite que as requisições HTTP sejam acompanhadas por meio de traces, quando a infraestrutura de telemetria está devidamente configurada.

No Guess Game, a chamada:

```python
FlaskInstrumentor().instrument_app(app)
```

registra a instrumentação na instância Flask.

Entretanto, essa chamada isoladamente não configura um coletor, um exportador OTLP ou um destino para armazenamento dos dados de telemetria.

Para enviar os dados a uma plataforma de observabilidade, é necessário configurar os componentes correspondentes do OpenTelemetry.

---

## 8. Configuração dos mecanismos de persistência

Depois de configurar a aplicação, a factory seleciona o mecanismo responsável por armazenar os dados das partidas.

Essa seleção é feita por meio da configuração:

```python
DB_TYPE
```

O código utiliza:

```python
if app.config.get('TESTING'):
    app.db = hash.HashRepository()
else:
    db_type = app.config.get('DB_TYPE', 'dynamodb')
```

O comportamento é diferente conforme o ambiente.

### 8.1. Repositório em memória para testes

Quando a configuração `TESTING` é verdadeira:

```python
if app.config.get('TESTING'):
    app.db = hash.HashRepository()
```

A aplicação utiliza `HashRepository`.

Esse repositório mantém os dados em memória e é utilizado nos testes automatizados.

A vantagem é que os testes não precisam estabelecer conexão com um banco de dados externo.

### 8.2. SQLite

Quando `DB_TYPE` recebe o valor `sqlite`:

```python
if db_type == 'sqlite':
    path = "{}/db/database.db".format(
        pathlib.Path(__file__).parent.parent.absolute()
    )

    app.db = sqlite.SQLiteRepository(
        app.config.get('DB_PATH', path)
    )
```

O projeto calcula um caminho padrão para o arquivo do banco de dados:

```text
db/database.db
```

Esse caminho pode ser sobrescrito pela variável de configuração `DB_PATH`.

Assim, é possível definir um local diferente para o arquivo SQLite sem alterar o código-fonte.

### 8.3. DynamoDB

Quando `DB_TYPE` recebe o valor `dynamodb`:

```python
elif db_type == 'dynamodb':
    db_table_name = app.config.get(
        'DB_TABLE_NAME',
        'GameTable'
    )

    app.db = dynamodb.DynamoDBRepository(
        db_table_name
    )
```

O projeto utiliza `DynamoDBRepository`.

O nome da tabela é obtido pela configuração `DB_TABLE_NAME`.

Caso ela não seja informada, o código utiliza:

```text
GameTable
```

### 8.4. PostgreSQL

Quando `DB_TYPE` recebe o valor `postgres`:

```python
elif db_type == 'postgres':
    db_string = (
        f"dbname={app.config.get('DB_NAME')} "
        f"user={app.config.get('DB_USER')} "
        f"password={app.config.get('DB_PASSWORD')} "
        f"host={app.config.get('DB_HOST')}"
    )

    try:
        app.db = postgres.PostgresRepository(db_string)

    except Exception as e:
        app.logger.error(
            f"Error connecting to database: {e}"
        )
        raise e
```

O código monta uma string de conexão utilizando as configurações:

| Configuração | Finalidade |
|---|---|
| `DB_NAME` | Nome do banco de dados. |
| `DB_USER` | Usuário de conexão. |
| `DB_PASSWORD` | Senha de conexão. |
| `DB_HOST` | Endereço do servidor PostgreSQL. |

Em seguida, instancia `PostgresRepository`.

Caso ocorra uma exceção durante a inicialização do repositório, o erro é registrado no logger da aplicação e propagado novamente.

Isso significa que a inicialização da aplicação não continua normalmente quando a conexão ou a criação do repositório falha.

### 8.5. Resumo da seleção do banco

| Ambiente ou configuração | Repositório utilizado |
|---|---|
| `TESTING=True` | `HashRepository` |
| `DB_TYPE=sqlite` | `SQLiteRepository` |
| `DB_TYPE=dynamodb` | `DynamoDBRepository` |
| `DB_TYPE=postgres` | `PostgresRepository` |

**Atenção:** o código atual não possui um bloco `else` para tratar valores desconhecidos de `DB_TYPE`. Se a configuração receber um valor não reconhecido, `app.db` poderá não ser criado. Uma melhoria seria validar a configuração e lançar uma exceção explícita.

---

## 9. Registrando as rotas da aplicação

Depois de configurar o repositório, a factory importa o blueprint de rotas:

```python
from .game_routes import game_bp
```

Em seguida, registra esse blueprint:

```python
app.register_blueprint(game_bp)
```

Um **Blueprint** é um recurso do Flask utilizado para organizar rotas em módulos independentes.

Em vez de declarar todas as rotas diretamente no arquivo principal, é possível separá-las em diferentes arquivos e registrá-las na aplicação.

No Guess Game, as rotas relacionadas ao jogo estão em:

```text
guess/game_routes.py
```

O blueprint é declarado da seguinte maneira:

```python
from flask import Blueprint

game_bp = Blueprint('game_bp', __name__)
```

As rotas são associadas ao blueprint por meio de decoradores:

```python
@game_bp.route('/create', methods=['POST'])
```

Depois que o blueprint é registrado na aplicação, suas rotas passam a fazer parte da API Flask.

As principais rotas do projeto são:

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/create` | Criar uma nova partida. |
| POST | `/guess/<game_id>` | Enviar um palpite para uma partida. |
| GET | `/health` | Verificar a disponibilidade da aplicação. |

A implementação detalhada dos endpoints está documentada em [Endpoints da API](endpoints.md).

---

## 10. Endpoint de saúde da aplicação

A factory também declara uma rota diretamente na instância Flask:

```python
@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok'})
```

Essa rota disponibiliza uma resposta simples para verificar se a aplicação Flask está respondendo.

Uma requisição:

```http
GET /health
```

Retorna:

```json
{
    "status": "ok"
}
```

O código HTTP padrão dessa resposta é 200.

**Importante:** esse endpoint verifica se a aplicação Flask consegue responder à requisição. Ele não realiza uma consulta ao PostgreSQL, SQLite ou DynamoDB e, portanto, não comprova sozinho a disponibilidade do banco de dados.

No Docker Compose, esse endpoint também é utilizado como referência para a verificação de saúde do backend.

---

## 11. O ponto de entrada `run.py`

O arquivo `run.py` é o ponto de entrada utilizado para executar a aplicação localmente.

Seu conteúdo real é:

```python
"""Ponto de entrada da aplicação Flask."""

from guess import create_app

app = create_app()

if __name__ == '__main__':
    app.run(debug=True)
```

### 11.1. Importando a factory

```python
from guess import create_app
```

Importa a função `create_app()` disponibilizada pelo pacote `guess`.

A função está definida em:

```text
guess/__init__.py
```

### 11.2. Criando a aplicação

```python
app = create_app()
```

Executa a factory e cria uma instância Flask configurada.

Durante essa inicialização, são executadas as etapas já apresentadas:

1. Criação do objeto Flask.
2. Carregamento das variáveis de ambiente.
3. Inicialização do CORS.
4. Aplicação das configurações adicionais.
5. Instrumentação com OpenTelemetry.
6. Seleção do repositório.
7. Registro do blueprint.
8. Criação do endpoint `/health`.

### 11.3. Executando o servidor

```python
if __name__ == '__main__':
    app.run(debug=True)
```

A condição verifica se `run.py` está sendo executado diretamente.

Quando isso acontece, o método `app.run()` inicia o servidor de desenvolvimento Flask com o modo debug habilitado.

O modo debug oferece recursos úteis durante o desenvolvimento, como:

- Mensagens detalhadas de erro.
- Depuração interativa.
- Recarregamento automático durante alterações no código.

**Atenção:** o arquivo atual utiliza `debug=True` diretamente. Essa configuração não deve ser utilizada em produção, pois o modo debug pode expor informações internas da aplicação.

### 11.4. Executando localmente

Com as dependências instaladas e as configurações necessárias definidas:

```bash
python run.py
```

A aplicação ficará disponível, por padrão, em:

```text
http://127.0.0.1:5000
```

O endpoint de saúde pode ser testado acessando:

```text
http://127.0.0.1:5000/health
```

---

## 12. Configuração por variáveis de ambiente

O Flask permite configurar uma aplicação utilizando variáveis de ambiente.

No Guess Game, esse recurso é implementado por:

```python
app.config.from_prefixed_env()
```

O método procura variáveis iniciadas com `FLASK_` e disponibiliza seus valores em `app.config`, removendo o prefixo.

### 12.1. Exemplo de configuração

Para utilizar PostgreSQL, a aplicação precisa receber as seguintes variáveis:

```text
FLASK_DB_TYPE=postgres
FLASK_DB_NAME=guessgame
FLASK_DB_USER=guessuser
FLASK_DB_PASSWORD=guesspassword
FLASK_DB_HOST=database
```

O código poderá acessar esses valores da seguinte maneira:

```python
db_type = app.config.get('DB_TYPE')
db_name = app.config.get('DB_NAME')
db_user = app.config.get('DB_USER')
db_password = app.config.get('DB_PASSWORD')
db_host = app.config.get('DB_HOST')
```

Observe que o prefixo `FLASK_` não faz parte das chaves utilizadas no código Python.

### 12.2. Configuração no Docker Compose

No Guess Game, as variáveis de ambiente do backend são declaradas no serviço `backend` do arquivo `docker-compose.yml`.

Exemplo da configuração utilizada:

```yaml
services:
  backend:
    environment:
      FLASK_DB_TYPE: postgres
      FLASK_DB_NAME: guessgame
      FLASK_DB_USER: guessuser
      FLASK_DB_PASSWORD: guesspassword
      FLASK_DB_HOST: database
```

O serviço `database` representa o container PostgreSQL.

O valor:

```yaml
FLASK_DB_HOST: database
```

não utiliza `localhost` porque os serviços estão conectados à mesma rede Docker.

O Docker Compose disponibiliza resolução DNS interna, permitindo que o backend encontre o banco de dados pelo nome do serviço.

Assim, a conexão utiliza o endereço lógico:

```text
database
```

### 12.3. Diferença entre configurações de ambiente e argumento `config`

O método `create_app()` também aceita um dicionário de configurações:

```python
app = create_app({
    'TESTING': True
})
```

Esse mecanismo é especialmente útil nos testes.

Existem duas fontes de configuração utilizadas pela factory:

| Fonte | Como é carregada | Exemplo |
|---|---|---|
| Variáveis de ambiente | `app.config.from_prefixed_env()` | `FLASK_DB_TYPE=postgres` |
| Dicionário Python | `app.config.update(config or {})` | `{'TESTING': True}` |

A ordem de execução é importante: o dicionário passado à factory é aplicado depois das variáveis de ambiente.

Portanto, quando a mesma chave estiver presente nas duas fontes, o valor do dicionário poderá sobrescrever o valor carregado do ambiente.

---

## 13. Testando a aplicação Flask

O Flask disponibiliza um cliente de testes que permite simular requisições HTTP sem iniciar um servidor externo.

No Guess Game, os testes são implementados em:

```text
tests/test_app.py
```

O projeto utiliza Pytest para organizar e executar os testes.

### 13.1. Fixture de inicialização

O arquivo de testes declara uma fixture:

```python
import pytest

from guess import create_app


@pytest.fixture
def client():
    app = create_app({'TESTING': True})

    with app.test_client() as client:
        yield client
```

Essa fixture executa três operações:

1. Cria uma instância da aplicação utilizando `create_app()`.
2. Ativa a configuração `TESTING=True`.
3. Disponibiliza o cliente de testes do Flask.

Como `TESTING=True`, a factory seleciona automaticamente:

```python
app.db = hash.HashRepository()
```

Assim, os testes não dependem de uma conexão com PostgreSQL ou DynamoDB.

### 13.2. Testando a criação de uma partida

Exemplo utilizado no projeto:

```python
def test_create_game(client):
    response = client.post(
        '/create',
        json={'password': 'testpassword'}
    )

    assert response.status_code == 200

    data = response.get_json()

    assert 'game_id' in data
    assert len(data['game_id']) == 8
```

O teste:

- Envia uma requisição POST.
- Informa a senha no corpo JSON.
- Verifica se a resposta possui status HTTP 200.
- Verifica se a resposta contém `game_id`.
- Confere se o identificador possui oito caracteres.

### 13.3. Testando um palpite

O cliente também permite testar o endpoint de palpites:

```python
response = client.post(
    f'/guess/{game_id}',
    json={'guess': 'test'}
)
```

O teste verifica a resposta do endpoint para diferentes cenários:

- Palpite correto.
- Palpite incorreto.
- Identificador de partida inexistente.

Essa abordagem permite validar o comportamento da API diretamente, sem precisar executar o frontend ou iniciar o servidor HTTP.

---

## 14. Integração do Flask com Docker e Nginx

No Guess Game, o Flask não é acessado diretamente pelo navegador durante a execução da aplicação em Docker.

A comunicação ocorre por meio do Nginx, que recebe as requisições do frontend e encaminha as chamadas da API para o backend.

O fluxo simplificado é:

```mermaid
flowchart TD
    A["Navegador do usuário"] --> B["Frontend React"]
    B --> C["Nginx"]
    C --> D["Backend Flask"]
    D --> E["Blueprint game_bp"]
    E --> F["Regras do jogo"]
    E --> G["Repositórios"]
    G --> H["PostgreSQL"]
```

O endereço utilizado pelo navegador é:

```text
http://localhost:8080
```

O Nginx encaminha as requisições correspondentes à API para o serviço backend.

Na rede interna do Docker Compose, o backend é acessível pelo nome:

```text
http://backend:5000
```

Nesse endereço:

- `backend` representa o nome do serviço definido no Docker Compose.
- `5000` representa a porta utilizada pela aplicação Flask dentro do container.

No Kubernetes, o nome `backend` identifica o Service na rede do cluster;
o ConfigMap do frontend aponta para esse mesmo endereço e o usuário acessa
a porta local usando port-forward. O DNS e a configuração NGINX são
diferentes dos usados pelo Compose.

O Nginx atua como proxy reverso, encaminhando as chamadas para as rotas Flask.

Essa organização permite que o navegador acesse a aplicação por um único endereço, sem precisar conhecer diretamente o endereço interno do backend.

Para compreender o encaminhamento das requisições, consulte
[Nginx — Frontend](../nginx/frontend-nginx.md) e a
[arquitetura Kubernetes](../inicio/arquitetura.md#arquitetura-kubernetes-do-guess-game).

---

## 15. Boas práticas e pontos de melhoria

A implementação atual funciona como estrutura de um projeto de estudo, mas existem alguns pontos que podem ser aprimorados.

### 15.1. Não imprimir todas as configurações

A factory atual não imprime a configuração completa, pois isso poderia
expor informações sensíveis nos logs. Preserve esse cuidado ao alterar
o registro de eventos.

Uma alternativa é registrar somente informações não sensíveis:

```python
app.logger.info(
    "Tipo de banco configurado: %s",
    app.config.get("DB_TYPE")
)
```

### 15.2. Restringir as origens do CORS

Atualmente:

```python
CORS(app)
```

A configuração utiliza os padrões da extensão.

Em produção, recomenda-se declarar explicitamente quais origens podem acessar a API.

### 15.3. Não utilizar debug em produção

O arquivo `run.py` utiliza:

```python
app.run(debug=True)
```

Esse modo é adequado ao desenvolvimento local, mas deve ser substituído por uma configuração apropriada para produção.

### 15.4. Validar o tipo de banco de dados

A factory possui condições para SQLite, DynamoDB e PostgreSQL, mas não possui tratamento explícito para valores desconhecidos.

Uma melhoria seria:

```python
else:
    raise ValueError(
        f"Tipo de banco de dados não suportado: {db_type}"
    )
```

Esse exemplo representa uma melhoria sugerida, não um trecho existente no código atual.

### 15.5. Configurar a observabilidade

A instrumentação OpenTelemetry já está presente, mas a aplicação precisa de uma configuração adicional para exportar os dados de telemetria para um coletor ou plataforma de observabilidade.

### 15.6. Separar configurações por ambiente

É recomendável organizar as configurações de desenvolvimento, testes e produção de forma independente.

O padrão Application Factory facilita essa separação, pois permite fornecer configurações diferentes ao criar cada instância da aplicação.

### 15.7. Utilizar um servidor apropriado em produção

O `app.run()` do Flask é destinado ao desenvolvimento.

Em produção, recomenda-se utilizar um servidor WSGI apropriado, com configuração de processos, logs e recursos adequados ao ambiente.

---

## 16. Referências oficiais

Para aprofundar o conhecimento sobre o Flask e suas extensões:

- [Flask — Documentação oficial](https://flask.palletsprojects.com/)
- [Flask — Quickstart](https://flask.palletsprojects.com/en/stable/quickstart/)
- [Flask — Application Factories](https://flask.palletsprojects.com/en/stable/patterns/appfactories/)
- [Flask — Configuration](https://flask.palletsprojects.com/en/stable/config/)
- [Flask — Testing](https://flask.palletsprojects.com/en/stable/testing/)
- [Flask-CORS — Documentação](https://flask-cors.readthedocs.io/)
- [OpenTelemetry — Documentação](https://opentelemetry.io/docs/)

---

## 17. Considerações finais

O Flask fornece a estrutura necessária para desenvolver o backend de uma aplicação web utilizando Python.

No Guess Game, sua implementação utiliza o padrão Application Factory para organizar a inicialização, carregar configurações, configurar o CORS, habilitar a instrumentação OpenTelemetry, selecionar o mecanismo de persistência e registrar as rotas da API.

O arquivo `run.py` funciona como ponto de entrada para a execução local, enquanto `guess/__init__.py` concentra a criação e configuração da aplicação.

A utilização de variáveis de ambiente permite configurar o backend de acordo com o ambiente de execução, enquanto a factory facilita a criação de instâncias específicas para testes.

Compreender esses componentes é fundamental para entender como o Flask se integra ao React, ao Nginx, ao Docker Compose e aos repositórios de persistência do Guess Game.