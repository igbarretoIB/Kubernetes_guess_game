# API — Guess Game

## 1. Introdução

A API do **Guess Game** é responsável por intermediar a comunicação entre a interface frontend e o backend da aplicação.

Desenvolvida utilizando Python e Flask, ela disponibiliza endpoints HTTP que permitem criar partidas e enviar tentativas de resolução.

A API recebe as requisições realizadas pelo frontend React, interpreta os dados enviados, executa as operações correspondentes e retorna os resultados no formato JSON.

Na implantação Kubernetes, o NGINX recebe sua configuração do ConfigMap do
chart e encaminha a API ao Service `backend:5000`. O navegador acessa o
frontend por port-forward; consulte a
[arquitetura Kubernetes](../inicio/arquitetura.md#arquitetura-kubernetes-do-guess-game).

A arquitetura utiliza as seguintes tecnologias:

| Tecnologia | Responsabilidade |
|---|---|
| React | Interface gráfica e interação com o jogador |
| TypeScript | Tipagem e organização do código frontend |
| NGINX | Servidor web, entrega dos arquivos React e proxy reverso |
| Flask | Framework responsável pela API HTTP |
| Python | Linguagem utilizada no backend |
| Flask-CORS | Suporte ao compartilhamento de recursos entre origens |
| JSON | Formato de comunicação entre frontend e backend |
| Repository Pattern | Abstração do acesso aos dados |
| PostgreSQL | Banco relacional da aplicação |
| Kubernetes / k3d | Orquestração da aplicação |

## 2. Arquitetura da aplicação

A aplicação é dividida em componentes independentes, cada um responsável por uma parte do processamento.

O frontend é desenvolvido com React e disponibiliza a interface do jogo. O NGINX entrega os arquivos estáticos gerados durante a compilação do React e encaminha as requisições destinadas à API para o backend Flask.

O Flask processa as requisições, executa as regras do jogo e utiliza a camada Repository para armazenar ou recuperar informações das partidas.

### 2.2. Fluxo de comunicação entre os componentes

O fluxo de comunicação para a criação de uma partida é:

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Browser as Navegador
    participant React as React
    participant Nginx as NGINX
    participant Flask as Flask API
    participant Routes as Game Routes
    participant Repo as Repository
    participant DB as PostgreSQL

    Usuario->>React: Informa senha
    React->>Nginx: POST /create
    Nginx->>Flask: Proxy para backend:5000/create
    Flask->>Routes: Encaminha para create_game()
    Routes->>Repo: store(game_id, data)
    Repo->>DB: INSERT
    DB-->>Repo: Confirma operação
    Repo-->>Routes: Retorno
    Routes-->>Flask: JSON com game_id
    Flask-->>Nginx: HTTP 200
    Nginx-->>React: Resposta JSON
    React-->>Usuario: Exibe identificador da partida
```

Na tentativa de resolução, o fluxo é semelhante, mas a operação envolve a recuperação dos dados armazenados e a comparação do palpite com a senha da partida.

## 3. Comunicação entre React, NGINX e Flask

Esta seção descreve um dos aspectos mais importantes da arquitetura: como o frontend consegue acessar a API sem precisar conhecer diretamente o endereço interno do backend.

### 3.3. Configuração do proxy reverso

O arquivo `frontend/default.conf` contém a configuração responsável por encaminhar as chamadas:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;

upstream flask_backend {
    zone flask_backend 64k;
    server backend:5000 resolve;
}

server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location = /create {
        proxy_pass http://flask_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /guess/ {
        proxy_pass http://flask_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location = /health {
        proxy_pass http://flask_backend;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

A configuração define quatro comportamentos.

#### A. Rota `/create`

```nginx
location = /create {
    proxy_pass http://flask_backend;
}
```

O operador `=` indica correspondência exata.

Quando o NGINX recebe uma requisição para `/create`, encaminha a chamada ao backend Flask.

Exemplo:

```text
Navegador:
POST http://localhost:8080/create

NGINX:
POST http://backend:5000/create

Flask:
POST /create
```

#### B. Rota `/guess/`

```nginx
location /guess/ {
    proxy_pass http://flask_backend;
}
```

Essa configuração encaminha requisições cujo caminho começa com `/guess/`.

Exemplo:

```text
Navegador:
POST http://localhost:8080/guess/aB12cD34

NGINX:
POST http://backend:5000/guess/aB12cD34

Flask:
POST /guess/aB12cD34
```

O identificador da partida é preservado durante o encaminhamento.

#### C. Rota `/health`

```nginx
location = /health {
    proxy_pass http://flask_backend;
}
```

Encaminha a verificação de saúde ao endpoint `/health` do Flask.

Esse endpoint retorna:

```json
{
    "status": "ok"
}
```

#### D. Rotas do frontend

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Essa configuração é utilizada para entregar a aplicação React.

O NGINX tenta localizar o arquivo ou diretório solicitado. Caso não encontre, retorna o `index.html`.

Esse comportamento permite que o React Router controle a navegação entre páginas como:

- `/`
- `/maker`
- `/breaker`

Sem esse fallback, uma atualização do navegador em uma rota interna poderia resultar em erro 404 do NGINX.

### 3.4. Preservação do caminho no proxy_pass

O projeto utiliza:

```nginx
proxy_pass http://flask_backend;
```

Como não existe uma URI adicional no `proxy_pass`, o NGINX encaminha o caminho original da requisição.

Assim, `/guess/aB12cD34` continua sendo `/guess/aB12cD34` quando chega ao Flask.

Isso é importante porque as rotas do backend foram declaradas com esses caminhos exatos.

### 3.5. Cabeçalhos HTTP encaminhados

Nas rotas `/create` e `/guess/`, o NGINX configura:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

Esses cabeçalhos permitem encaminhar informações da requisição original.

| Cabeçalho | Finalidade |
|---|---|
| `Host` | Preserva o host utilizado na requisição |
| `X-Real-IP` | Informa o endereço IP do cliente observado pelo NGINX |
| `X-Forwarded-For` | Encaminha a cadeia de endereços IP associados aos proxies |

No arquivo atual, esses cabeçalhos estão configurados nas rotas `/create` e `/guess/`. A configuração `/health` utiliza apenas o `proxy_pass`.

## 4. Configuração da URL da API no React

O frontend utiliza a variável de ambiente:

```text
REACT_APP_BACKEND_URL
```

Essa variável é declarada no `frontend/Dockerfile`:

```dockerfile
ARG REACT_APP_BACKEND_URL=""

ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}
```

O argumento é disponibilizado durante o processo de compilação da aplicação React.

Como o projeto utiliza Create React App (`react-scripts`), variáveis com o prefixo `REACT_APP_` podem ser acessadas pelo código frontend por meio de `process.env`.

### 4.2. Variável definida durante o build

É importante compreender que `REACT_APP_BACKEND_URL` é incorporada aos arquivos JavaScript durante a compilação do React.

O processo é:

```mermaid
flowchart TD
    A[Docker Compose] --> B[REACT_APP_BACKEND_URL]
    B --> C[Dockerfile: ARG]
    C --> D[Dockerfile: ENV]
    D --> E[npm run build]
    E --> F[Arquivos JavaScript compilados]
    F --> G[Imagem NGINX]
    G --> H[Navegador]
```

Alterar uma variável de ambiente no container NGINX depois da compilação não altera automaticamente o valor já incorporado aos arquivos JavaScript.

Para modificar a URL utilizada pelo frontend, é necessário fornecer o valor correto durante o processo de build e reconstruir a imagem.

### 4.3. Execução local do frontend

Quando o React é executado diretamente pelo servidor de desenvolvimento, sem o NGINX do container, a configuração de comunicação precisa ser considerada separadamente.

O código utiliza:

```typescript
const backendUrl = process.env.REACT_APP_BACKEND_URL;
```

Se essa variável não estiver definida, seu valor será `undefined`, e a interpolação da string poderá produzir um caminho como:

```text
undefined/create
```

O `package.json` do projeto não define uma configuração `proxy` para o servidor de desenvolvimento do Create React App.

Uma alternativa para executar frontend e backend separadamente é definir a variável antes de iniciar o React:

```powershell
$env:REACT_APP_BACKEND_URL="http://localhost:5000"
npm start
```

Nesse cenário:

- React: servidor de desenvolvimento, normalmente na porta `3000`.
- Flask: servidor na porta `5000`.
- URL utilizada pelo frontend: `http://localhost:5000`.

Como as origens são diferentes, o navegador passa a aplicar as regras de CORS.

No ambiente Docker Compose, essa configuração não é necessária porque o valor vazio direciona as chamadas ao próprio NGINX.

## 5. Frontend React e chamadas à API

O frontend está localizado no diretório `frontend/src`.

A aplicação utiliza React Router para organizar a navegação e componentes independentes para cada funcionalidade.

### 5.1. Navegação da aplicação

O arquivo `App.tsx` configura as rotas da interface:

```tsx
<Routes>
    <Route path="/maker" element={<Maker />} />
    <Route path="/breaker" element={<Breaker />} />
    <Route path="/" element={<Home />} />
</Routes>
```

Cada caminho apresenta uma tela diferente:

| Rota frontend | Componente | Finalidade |
|---|---|---|
| `/` | `Home` | Página inicial |
| `/maker` | `Maker` | Criação de partidas |
| `/breaker` | `Breaker` | Envio de palpites |

Essas rotas são rotas de navegação do React, não endpoints da API Flask.

O NGINX utiliza o fallback para `index.html`, permitindo que o React Router interprete os caminhos.

### 5.2. Componente Maker — criação de partidas

O arquivo `frontend/src/components/Maker.tsx` implementa a interface responsável pela criação de uma partida.

O componente utiliza os hooks `useState` para controlar os dados digitados e armazenar o identificador retornado pela API.

```tsx
const [password, setPassword] = useState<string>('');
const [gameId, setGameId] = useState<string>('');
```

O estado `password` armazena a senha informada pelo jogador.

O estado `gameId` armazena o identificador recebido do backend.

#### Envio da requisição

O método `handleSubmit()` realiza a chamada HTTP:

```tsx
const backendUrl = process.env.REACT_APP_BACKEND_URL;

const response = await fetch(`${backendUrl}/create`, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ password }),
    signal: signal,
});
```

Entendendo os parâmetros:

| Elemento | Finalidade |
|---|---|
| `fetch()` | Realiza uma requisição HTTP |
| `${backendUrl}/create` | Define o caminho do endpoint |
| `method: 'POST'` | Informa o método HTTP |
| `Content-Type` | Indica que o corpo utiliza JSON |
| `JSON.stringify()` | Converte o objeto JavaScript em texto JSON |
| `body` | Envia a senha para a API |
| `signal` | Permite cancelar a requisição por meio do AbortController |

O componente também utiliza `AbortController` para definir um limite de cinco segundos para a requisição.

#### Corpo enviado ao backend

```json
{
    "password": "testpassword"
}
```

O Flask recebe o JSON, gera o identificador da partida e armazena os dados utilizando o repositório configurado.

#### Resposta recebida

```json
{
    "game_id": "aB12cD34"
}
```

O frontend interpreta a resposta:

```tsx
const data = await response.json();
setGameId(data.game_id);
```

O identificador é armazenado no estado do componente e exibido na interface.

### 5.3. Componente Breaker — envio de palpites

O arquivo `frontend/src/components/Breaker.tsx` implementa a tela para participar de uma partida existente.

O componente utiliza os seguintes estados:

```tsx
const [gameId, setGameId] = useState<string>('');
const [guess, setGuess] = useState<string>('');
const [result, setResult] = useState<string>('');
const [error, setError] = useState<string>('');
```

| Estado | Finalidade |
|---|---|
| `gameId` | Identificador da partida |
| `guess` | Palpite informado pelo jogador |
| `result` | Resultado retornado pela API |
| `error` | Mensagem de erro apresentada na interface |

#### Envio da requisição

O método `handleSubmit()` utiliza:

```tsx
const backendUrl = process.env.REACT_APP_BACKEND_URL;

const response = await fetch(`${backendUrl}/guess/${gameId}`, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ guess }),
});
```

O identificador da partida é inserido diretamente na URL.

O palpite é enviado no corpo JSON.

Exemplo:

```text
POST /guess/aB12cD34
```

Corpo:

```json
{
    "guess": "test"
}
```

#### Tratamento da resposta

O componente verifica se a API retornou HTTP 404:

```tsx
if (response.status === 404) {
    throw new Error('Game not found');
}
```

Quando a resposta não representa esse erro, o componente interpreta o JSON:

```tsx
const data = await response.json();

setResult(`Result: ${data.result}`);
setError('');
```

Caso ocorra uma exceção, o componente registra o erro no console e apresenta a mensagem `Game not found`.

**Observação:** o tratamento atual do frontend utiliza uma mensagem genérica para exceções. Portanto, problemas de rede e outros erros também podem resultar nessa mensagem, mesmo quando a partida não é necessariamente inexistente.

## 6. Backend Flask

O backend está implementado em Python e utiliza o framework Flask.

A estrutura principal relacionada à API é:

```text
Kubernetes_guess_game/
│
├── run.py
│
├── guess/
│   ├── __init__.py
│   ├── game_routes.py
│   └── discover.py
│
└── repository/
    ├── __init__.py
    ├── entities.py
    ├── hash.py
    ├── sqlite.py
    ├── postgres.py
    └── dynamodb.py
```

### 6.1. Arquivo run.py

O arquivo `run.py` é o ponto de entrada da aplicação Flask:

```python
from guess import create_app

app = create_app()

if __name__ == '__main__':
    app.run(debug=True)
```

A função `create_app()` cria e configura a instância Flask.

Quando executado diretamente, o arquivo inicia o servidor de desenvolvimento do Flask.

No container backend, o Dockerfile inicia o Flask CLI com:

```dockerfile
CMD [
    "flask",
    "--app",
    "run.py",
    "run",
    "--host=0.0.0.0",
    "--port=5000"
]
```

O endereço `0.0.0.0` permite que o serviço receba conexões pelas interfaces de rede do container, inclusive as provenientes do NGINX.

A aplicação escuta na porta `5000`.

### 6.2. Application Factory

O arquivo `guess/__init__.py` implementa a função `create_app()`.

Ela é responsável por:

- Criar a aplicação Flask.
- Carregar variáveis de ambiente.
- Configurar CORS.
- Registrar a instrumentação OpenTelemetry para Flask.
- Selecionar a implementação de persistência.
- Registrar o blueprint das rotas.
- Criar o endpoint `/health`.

Trecho de inicialização:

```python
app = Flask(__name__)

app.config.from_prefixed_env()

CORS(app)

app.config.update(config or {})
```

O método `from_prefixed_env()` carrega variáveis de ambiente com o prefixo `FLASK_`.

Por exemplo:

```text
FLASK_DB_TYPE=postgres
```

fica disponível na aplicação como:

```python
app.config["DB_TYPE"]
```

### 6.3. Registro das rotas

O arquivo `guess/__init__.py` importa e registra o blueprint:

```python
from .game_routes import game_bp

app.register_blueprint(game_bp)
```

O blueprint organiza as rotas relacionadas ao jogo.

Além disso, a própria função `create_app()` registra a rota `/health`:

```python
@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok'})
```

Esse endpoint é utilizado para verificar se o backend está respondendo.

## 7. Seleção da camada de persistência

A aplicação possui quatro implementações de repositório.

A seleção acontece durante a execução de `create_app()`, antes do registro das rotas.

O objeto escolhido fica disponível por meio de:

```python
app.db
```

As rotas acessam esse objeto por meio de `current_app.db`.

### 7.1. Repositórios disponíveis

| Repositório | Tecnologia | Característica |
|---|---|---|
| `HashRepository` | Dicionário Python | Armazenamento em memória |
| `SQLiteRepository` | SQLite | Banco relacional em arquivo |
| `PostgresRepository` | PostgreSQL | Banco relacional em servidor |
| `DynamoDBRepository` | Amazon DynamoDB | Banco NoSQL gerenciado |

Todas as implementações seguem a interface definida em `repository/entities.py`.

Os principais métodos são:

```python
store(id, data)
retrieve(id)
```

Dessa forma, as rotas não precisam implementar operações diferentes para cada banco.

### 7.2. Seleção do HashRepository

Quando a aplicação está em modo de teste:

```python
if app.config.get('TESTING'):
    app.db = hash.HashRepository()
```

O `HashRepository` é selecionado automaticamente.

Essa implementação armazena os dados em memória e é utilizada pelos testes automatizados.

### 7.3. Seleção do SQLite

Quando a configuração `DB_TYPE` recebe `sqlite`:

```python
elif db_type == 'sqlite':
    path = "{}/db/database.db".format(
        pathlib.Path(__file__).parent.parent.absolute()
    )

    app.db = sqlite.SQLiteRepository(
        app.config.get('DB_PATH', path)
    )
```

A aplicação instancia o repositório SQLite e utiliza o caminho configurado em `DB_PATH`, ou o caminho padrão definido no código.

### 7.4. Seleção do DynamoDB

Quando `DB_TYPE` recebe `dynamodb`:

```python
elif db_type == 'dynamodb':
    db_table_name = app.config.get(
        'DB_TABLE_NAME',
        'GameTable'
    )

    app.db = dynamodb.DynamoDBRepository(db_table_name)
```

A aplicação instancia o repositório DynamoDB e utiliza a tabela indicada em `DB_TABLE_NAME`.

O valor padrão é `GameTable`.

A tabela precisa existir e o ambiente deve possuir as credenciais, região e permissões necessárias para acessar o serviço.

### 7.5. Seleção do PostgreSQL

Quando `DB_TYPE` recebe `postgres`:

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

A aplicação monta a string de conexão e instancia `PostgresRepository`.

O banco utilizado depende das variáveis de ambiente carregadas pelo Flask.

### 7.7. Fluxo de seleção

```mermaid
flowchart TD
    A[create_app] --> B{TESTING=True?}
    B -->|Sim| C[HashRepository]
    B -->|Não| D[Consultar DB_TYPE]

    D --> E{Tipo de banco}
    E -->|sqlite| F[SQLiteRepository]
    E -->|postgres| G[PostgresRepository]
    E -->|dynamodb| H[DynamoDBRepository]

    C --> I[app.db]
    F --> I
    G --> I
    H --> I

    I --> J[Rotas Flask]
```

**Atenção:** o código define `dynamodb` como valor padrão de `DB_TYPE` quando a configuração não é informada. Também não possui um tratamento explícito para um valor desconhecido de `DB_TYPE`; nesse caso, `app.db` pode não ser inicializado.

Para compreender detalhadamente cada implementação, consulte [Persistência e Repository](../backend/repository.md).

## 8. Endpoints da API

O projeto possui três endpoints registrados no Flask.

| Método | Endpoint | Responsabilidade |
|---|---|---|
| POST | `/create` | Criar uma nova partida |
| POST | `/guess/<game_id>` | Enviar um palpite para uma partida |
| GET | `/health` | Verificar a disponibilidade do backend |

Os caminhos `/` e `/maker` e `/breaker` são rotas do frontend React, não endpoints Flask.

### 8.1. Criação de partida

**Endpoint:**

```text
POST /create
```

A rota é declarada em `guess/game_routes.py`:

```python
@game_bp.route('/create', methods=['POST'])
def create_game():
```

O frontend envia um JSON contendo a senha:

```json
{
    "password": "testpassword"
}
```

O backend:

1. Recupera o campo `password`.
2. Codifica a senha em Base64.
3. Gera um identificador aleatório de oito caracteres.
4. Cria o dicionário com os dados da partida.
5. Armazena os dados utilizando `current_app.db.store()`.
6. Retorna o identificador da partida.

A resposta é:

```json
{
    "game_id": "aB12cD34"
}
```

O código não define explicitamente outro status HTTP, portanto o Flask retorna HTTP 200.

### 8.2. Envio de palpite

**Endpoint:**

```text
POST /guess/<game_id>
```

A rota é declarada em `guess/game_routes.py`:

```python
@game_bp.route('/guess/<game_id>', methods=['POST'])
def guess(game_id):
```

O identificador da partida é recebido como parâmetro da URL.

O frontend envia o palpite no corpo JSON:

```json
{
    "guess": "test"
}
```

O backend:

1. Recupera a partida por meio de `current_app.db.retrieve(game_id)`.
2. Recupera o campo `guess` do JSON.
3. Decodifica a senha armazenada em Base64.
4. Instancia a classe `Guess`.
5. Executa a comparação por meio de `guess.attempt()`.
6. Retorna o resultado da tentativa.

Quando o palpite está correto:

```json
{
    "result": "Correct"
}
```

Quando está incorreto, a API retorna uma mensagem descritiva:

```json
{
    "result": "Incorrect. Guess is too short"
}
```

A mensagem exata depende da tentativa realizada e das regras de comparação.

As tentativas incorretas são retornadas com HTTP 200, pois a exceção `WrongAttempt` é capturada dentro da rota e transformada em uma resposta JSON.

Quando ocorre uma `KeyError` durante o processamento, a rota retorna:

```json
{
    "error": "Game not found"
}
```

com HTTP 404.

O tratamento atual captura `KeyError` de maneira abrangente. Isso significa que uma ausência de chave no JSON enviado também pode ser interpretada como partida não encontrada.

### 8.3. Verificação de saúde

**Endpoint:**

```text
GET /health
```

A rota é registrada diretamente em `guess/__init__.py`.

Resposta:

```json
{
    "status": "ok"
}
```

O endpoint é utilizado pelo healthcheck do serviço backend e também pode ser acessado pelo NGINX.

## 9. Comunicação com o banco de dados

A camada Repository é utilizada pelas rotas para armazenar e recuperar as informações das partidas.

O código utiliza:

```python
current_app.db.store(game_id, data)
```

para persistir os dados.

Na recuperação:

```python
data = current_app.db.retrieve(game_id)
```

A rota não precisa conhecer os comandos SQL ou as chamadas específicas do DynamoDB.

No ambiente Docker Compose, o fluxo é:

```mermaid
flowchart TD
    A[POST /create ou POST /guess] --> B[Flask]
    B --> C[Game Routes]
    C --> D[current_app.db]
    D --> E[PostgresRepository]
    E --> F[(PostgreSQL)]
```

A configuração atual do Compose seleciona PostgreSQL, mas a aplicação também disponibiliza SQLite, DynamoDB e HashRepository.

As diferenças de funcionamento, estruturas de dados e configuração de cada implementação estão descritas em [repository.md](../backend/repository.md).

## 10. CORS — Cross-Origin Resource Sharing

CORS é um mecanismo de segurança dos navegadores que controla quando uma página pode realizar requisições para uma origem diferente daquela que a disponibilizou.

Uma origem é definida pela combinação de:

- Protocolo.
- Host.
- Porta.

Por exemplo:

```text
http://localhost:3000
http://localhost:5000
```

Esses endereços representam origens diferentes porque utilizam portas distintas.

### 10.1. Configuração no Flask

O projeto importa Flask-CORS:

```python
from flask_cors import CORS
```

E configura:

```python
CORS(app)
```

Essa configuração aplica o suporte CORS à aplicação Flask utilizando os padrões da extensão.

O código não define uma lista explícita de origens autorizadas.

### 10.3. CORS na execução local

Quando o React e o Flask são executados separadamente, por exemplo:

```text
React: http://localhost:3000
Flask: http://localhost:5000
```

o navegador identifica origens diferentes.

Nesse cenário, a configuração `CORS(app)` permite o compartilhamento de recursos conforme os padrões da extensão.

Em ambientes de produção, recomenda-se restringir as origens autorizadas aos domínios realmente utilizados pela aplicação.

## 12. Execução da aplicação

### 12.2. Execução local do backend

Com o ambiente Python configurado e as dependências instaladas:

```powershell
uv sync
```

Execute:

```powershell
uv run python run.py
```

O servidor Flask será disponibilizado no endereço padrão:

```text
http://127.0.0.1:5000
```

Essa execução utiliza o servidor de desenvolvimento do Flask.

### 12.3. Execução local do frontend

Entre no diretório:

```powershell
cd frontend
```

Instale as dependências:

```powershell
npm ci
```

Configure o endereço do backend:

```powershell
$env:REACT_APP_BACKEND_URL="http://localhost:5000"
```

Inicie o React:

```powershell
npm start
```

O frontend poderá ser acessado normalmente na porta padrão `3000` do Create React App.

Nesse modo de execução, o navegador chama o Flask diretamente, em vez de utilizar o proxy reverso do NGINX configurado no container frontend.

## 13. Testes da API

O projeto utiliza Pytest para testar as rotas Flask.

Os testes estão localizados em:

```text
tests/test_app.py
```

A fixture de teste inicializa a aplicação com:

```python
app = create_app({
    "TESTING": True
})
```

Com essa configuração, a aplicação utiliza `HashRepository`, evitando a dependência de um banco de dados externo.

### 13.1. Teste de criação

O teste verifica a criação de uma partida:

```python
def test_create_game(client):

    response = client.post(
        '/create',
        json={'password': 'testpassword'}
    )

    assert response.status_code == 200

    data = response.get_json()

    assert 'game_id' in data
```

São verificadas:

- A disponibilidade do endpoint.
- A aceitação do método POST.
- A resposta HTTP 200.
- A presença do campo `game_id`.

### 13.2. Teste de tentativa

O projeto também verifica:

- Uma tentativa correta.
- Uma tentativa incorreta.
- Uma partida inexistente.

A execução dos testes pode ser realizada com:

```powershell
uv run pytest -v
```

Para executar somente o arquivo de testes da API:

```powershell
uv run pytest tests/test_app.py -v
```

## 14. Segurança e pontos de atenção

A arquitetura atual separa adequadamente a interface, o proxy reverso, a API e a persistência. Entretanto, existem aspectos importantes para uma aplicação em produção.

### 14.1. Senhas e Base64

O backend utiliza Base64 para codificar a senha da partida.

Base64 não é criptografia e pode ser revertido facilmente.

Para aplicações reais, recomenda-se utilizar um mecanismo apropriado de armazenamento seguro de senhas, como Argon2id, bcrypt ou scrypt, conforme o modelo de autenticação adotado.

### 14.2. Validação dos dados

As rotas acessam diretamente propriedades do JSON recebido:

```python
request.json['password']
```

e:

```python
request.json['guess']
```

É importante validar se o corpo da requisição existe, se possui o formato esperado e se os campos são válidos.

### 14.3. CORS

A configuração atual utiliza:

```python
CORS(app)
```

Sem uma lista explícita de origens autorizadas.

Para produção, recomenda-se configurar as origens, métodos e cabeçalhos necessários de acordo com o ambiente.

### 14.4. Servidor de aplicação

O Dockerfile atual inicia o backend com:

```dockerfile
flask --app run.py run --host=0.0.0.0 --port=5000
```

Esse comando utiliza o servidor de desenvolvimento do Flask.

Para uma implantação de produção, recomenda-se utilizar um servidor WSGI apropriado, como Gunicorn, com configuração adequada de processos, workers e timeouts.

### 14.5. Credenciais

As credenciais do PostgreSQL estão declaradas diretamente no Docker Compose.

Para ambientes reais, recomenda-se utilizar secrets ou mecanismos externos de gerenciamento de credenciais.

### 14.6. Erros HTTP

O código atual retorna HTTP 200 tanto para palpites corretos quanto para incorretos.

Isso significa que a aplicação utiliza o campo `result` para distinguir os resultados da regra de negócio, e não um código HTTP diferente para cada situação.

Também é importante observar que o frontend não verifica `response.ok` no componente `Maker`. Ele tenta interpretar a resposta como JSON e acessar `game_id`.

Esses comportamentos devem ser considerados em futuras melhorias de validação e tratamento de erros.

## 15. Referências da documentação

Para aprofundar o funcionamento dos componentes, consulte:

- [Backend — Visão geral](../backend/backend.md)
- [Pacote Guess](../backend/guess.md)
- [Persistência e Repository](../backend/repository.md)
- [Endpoints da API](endpoints.md)
- [Flask](flask.md)
- [Frontend — Visão geral](../frontend/frontend.md)
- [React](../frontend/react.md)

Documentação oficial das tecnologias:

- [React](https://react.dev/)
- [Create React App](https://create-react-app.dev/)
- [React Router](https://reactrouter.com/)
- [NGINX](https://nginx.org/en/docs/)
- [NGINX — Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Flask](https://flask.palletsprojects.com/)
- [Flask-CORS](https://flask-cors.readthedocs.io/)
- [Docker Compose](https://docs.docker.com/compose/)
- [PostgreSQL](https://www.postgresql.org/docs/)

## 16. Considerações finais

A API do Guess Game é responsável por processar as operações do jogo e disponibilizar os recursos utilizados pelo frontend.

A comunicação no ambiente Docker ocorre por meio de uma arquitetura com três componentes principais:

1. **React:** apresenta a interface, coleta os dados e realiza as chamadas HTTP.
2. **NGINX:** entrega os arquivos estáticos e encaminha as chamadas destinadas à API.
3. **Flask:** processa as requisições, executa as regras do jogo e acessa a camada de persistência.

O NGINX utiliza a rede interna do Docker para encaminhar as chamadas ao serviço `backend:5000`. O navegador, por sua vez, acessa a aplicação pela porta `8080`, sem precisar conhecer o endereço interno do backend.

A camada Repository permite selecionar diferentes mecanismos de persistência. Embora o projeto disponibilize PostgreSQL, SQLite, DynamoDB e HashRepository, o ambiente Docker Compose atual utiliza PostgreSQL, enquanto os testes automatizados utilizam HashRepository.

Essa separação entre interface, servidor web, API e persistência torna a aplicação mais organizada e facilita sua manutenção e evolução.