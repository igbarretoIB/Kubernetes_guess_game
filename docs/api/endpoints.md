# Endpoints da API — Guess Game

## 1. Introdução

Os endpoints são os pontos de acesso disponibilizados pela API para permitir que outros componentes da aplicação executem operações no backend.

No Guess Game, a API foi desenvolvida utilizando Flask e disponibiliza três endpoints HTTP:

| Método | Endpoint | Responsabilidade |
|---|---|---|
| `POST` | `/create` | Criar uma nova partida |
| `POST` | `/guess/<game_id>` | Enviar e avaliar um palpite |
| `GET` | `/health` | Verificar a disponibilidade do backend |

As duas primeiras rotas são utilizadas diretamente pelas funcionalidades do jogo. A terceira é utilizada para verificar se a aplicação Flask está respondendo.

A comunicação ocorre por meio de requisições HTTP, utilizando JSON para enviar e receber informações.

Este documento descreve os métodos, parâmetros, corpos das requisições, respostas, códigos HTTP, tratamento de erros e a integração dos endpoints com o frontend React, o NGINX e a camada de persistência.

## 2. Arquitetura dos endpoints

Antes de analisar cada endpoint, é importante entender como as requisições chegam ao Flask.

No ambiente Docker Compose, o navegador acessa a aplicação pelo serviço frontend, que executa o NGINX.

O NGINX entrega os arquivos estáticos do React e encaminha as requisições destinadas à API para o serviço backend.

### 2.1. Fluxo de comunicação

```mermaid
flowchart TD
    A[Usuário] --> B[Navegador]
    B --> C[React]
    C --> D[NGINX]
    D --> E{Caminho solicitado}
    E -->|/create| F[Flask: create_game]
    E -->|/guess/game_id| G[Flask: guess]
    E -->|/health| H[Flask: health]
    F --> I[Repository]
    G --> I
    I --> J[(Banco de dados)]
    H --> K[JSON status ok]
    J --> L[Resposta JSON]
    K --> M[NGINX]
    L --> M
    M --> B
```

### 2.2. Endereços utilizados

No ambiente Docker Compose, o navegador acessa o frontend pela porta publicada no host:

```text
http://localhost:8080
```

O NGINX encaminha as chamadas da API para:

```text
http://backend:5000
```

O endereço `backend` é o nome do serviço Flask na rede interna do Docker Compose.

Assim, uma requisição enviada pelo navegador para:

```text
http://localhost:8080/create
```

é encaminhada internamente pelo NGINX para:

```text
http://backend:5000/create
```

O caminho da requisição é preservado durante o encaminhamento.

### 2.3. Rotas da API versus rotas do React

É importante não confundir os caminhos utilizados para navegação no frontend com os endpoints disponibilizados pelo backend.

| Caminho | Tipo | Responsabilidade |
|---|---|---|
| `/` | React | Página inicial |
| `/maker` | React | Interface de criação de partida |
| `/breaker` | React | Interface de envio de palpites |
| `/create` | API Flask | Criar partida |
| `/guess/<game_id>` | API Flask | Avaliar palpite |
| `/health` | API Flask | Verificar disponibilidade |

As rotas `/maker` e `/breaker` são interpretadas pelo React Router. Já `/create`, `/guess/<game_id>` e `/health` são registradas no Flask.

## 3. Visão geral dos endpoints

As rotas do jogo estão declaradas em `guess/game_routes.py`, dentro do Blueprint `game_bp`.

O endpoint `/health` está declarado diretamente na aplicação Flask, dentro da função `create_app()`, no arquivo `guess/__init__.py`.

### 3.1. Tabela de endpoints

| Endpoint | Método | Parâmetros | Corpo JSON | Resposta principal |
|---|---|---|---|---|
| `/create` | POST | Nenhum | `password` | `game_id` |
| `/guess/<game_id>` | POST | `game_id` na URL | `guess` | `result` ou `error` |
| `/health` | GET | Nenhum | Não possui | `status` |

### 3.2. Declaração das rotas no código

O Blueprint é criado em `guess/game_routes.py`:

```python
from flask import Blueprint

game_bp = Blueprint('game_bp', __name__)
```

A rota de criação:

```python
@game_bp.route('/create', methods=['POST'])
def create_game():
    ...
```

A rota de tentativa:

```python
@game_bp.route('/guess/<game_id>', methods=['POST'])
def guess(game_id):
    ...
```

O endpoint de saúde é registrado em `guess/__init__.py`:

```python
@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok'})
```

O Blueprint é associado à aplicação por:

```python
app.register_blueprint(game_bp)
```

Não existe um `url_prefix` configurado no registro. Portanto, os caminhos públicos do Flask são exatamente `/create` e `/guess/<game_id>`.

---

## 4. Endpoint POST /create

### 4.1. Finalidade

O endpoint `/create` é responsável por criar uma nova partida.

Quando o jogador acessa a interface de criação no React e informa uma senha, o frontend envia uma requisição HTTP POST para esse endpoint.

O backend recebe a senha, codifica seu conteúdo em Base64, gera um identificador aleatório e armazena os dados da partida por meio do repositório configurado.

O identificador retornado será utilizado para localizar a partida nas próximas requisições.

### 4.2. Características da requisição

| Propriedade | Valor |
|---|---|
| Método HTTP | `POST` |
| Caminho | `/create` |
| Parâmetros de URL | Nenhum |
| Cabeçalho de conteúdo | `Content-Type: application/json` |
| Corpo | Objeto JSON |
| Campo esperado | `password` |
| Resposta | JSON com `game_id` |

### 4.3. Corpo da requisição

O endpoint espera um objeto JSON contendo o campo `password`.

Exemplo:

```json
{
    "password": "testpassword"
}
```

O campo representa a senha secreta que será utilizada durante a partida.

No código, a informação é recuperada por:

```python
password = request.json['password']
```

A propriedade `request.json` permite acessar o conteúdo JSON recebido pelo Flask.

A aplicação procura a chave `password` e utiliza seu valor na criação da partida.

**Atenção:** o código não implementa uma validação explícita de campos obrigatórios, tipo ou tamanho da senha antes de utilizá-la.

### 4.4. Processamento no backend

A função responsável pela operação é `create_game()`, localizada em `guess/game_routes.py`.

O processamento ocorre em seis etapas.

**Etapa 1 — Receber a senha**

```python
password = request.json['password']
```

O Flask recupera a senha enviada no corpo da requisição.

**Etapa 2 — Codificar em Base64**

```python
encoded_password = base64.b64encode(
    password.encode('utf-8')
).decode()
```

O conteúdo é convertido para bytes utilizando UTF-8 e codificado em Base64.

A codificação permite representar os dados em uma string, mas não protege a senha criptograficamente.

**Etapa 3 — Gerar o identificador**

```python
game_id = ''.join(
    random.choices(
        string.ascii_letters + string.digits,
        k=8
    )
)
```

O identificador é formado por oito caracteres escolhidos entre:

- Letras maiúsculas.
- Letras minúsculas.
- Números de 0 a 9.

Exemplo:

```text
aB12cD34
```

O identificador é utilizado como referência para recuperar a partida.

**Etapa 4 — Organizar os dados**

```python
data = {
    'password': f"{encoded_password}",
    'attempts': []
}
```

A aplicação cria um dicionário com a senha codificada e uma lista inicialmente vazia de tentativas.

**Etapa 5 — Armazenar a partida**

```python
current_app.db.store(game_id, data)
```

O método `store()` é chamado no repositório associado à aplicação Flask.

O mecanismo de persistência depende da configuração utilizada na inicialização do backend.

No ambiente Docker Compose atual, a configuração seleciona `PostgresRepository`.

**Etapa 6 — Retornar o identificador**

```python
return jsonify({'game_id': game_id})
```

O Flask converte o dicionário em uma resposta JSON.

### 4.5. Resposta da API

Exemplo:

```json
{
    "game_id": "aB12cD34"
}
```

O valor é gerado aleatoriamente durante a criação. Portanto, o identificador apresentado é apenas ilustrativo.

O frontend utiliza esse valor para identificar a partida.

### 4.6. Código HTTP

O código da rota não especifica explicitamente um status HTTP.

Quando a operação termina normalmente, o Flask retorna:

**200 OK**

O teste automatizado `test_create_game()` confirma esse comportamento:

```python
assert response.status_code == 200

data = response.get_json()

assert 'game_id' in data
assert len(data['game_id']) == 8
```

O teste verifica:

- O retorno HTTP 200.
- A existência do campo `game_id`.
- O tamanho de oito caracteres do identificador.

### 4.7. Tratamento de erros

O código atual não possui um bloco `try/except` na função `create_game()`.

Consequentemente, erros durante o processamento não são convertidos em respostas JSON específicas pela própria rota.

| Situação | Comportamento |
|---|---|
| JSON válido com `password` | Cria a partida e retorna HTTP 200 |
| Campo `password` ausente | Pode gerar `KeyError` não tratado pela rota |
| Corpo sem JSON válido | Pode gerar erro de processamento da requisição |
| Senha com tipo incompatível | Pode gerar erro durante a codificação |
| Falha no repositório | A exceção não é tratada pela rota |

Os erros não tratados normalmente resultam em uma resposta HTTP 500, salvo quando o próprio Flask ou outra camada produz um status específico para a requisição.

**Importante:** a implementação não retorna atualmente um HTTP 400 personalizado para senha ausente ou inválida.

### 4.8. Exemplo de chamada com JavaScript

O frontend utiliza a API Fetch para enviar os dados.

Exemplo equivalente à operação:

```javascript
async function createGame(password) {
    const backendUrl = process.env.REACT_APP_BACKEND_URL;

    const response = await fetch(
        `${backendUrl}/create`,
        {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ password }),
        }
    );

    const data = await response.json();

    return data.game_id;
}
```

No ambiente Docker Compose, `REACT_APP_BACKEND_URL` é configurada como string vazia durante o build. Assim, a chamada utiliza `/create`, e o NGINX encaminha a requisição ao Flask.

### 4.9. Exemplo com cURL

```bash
curl -X POST http://localhost:8080/create \
  -H "Content-Type: application/json" \
  -d '{"password":"testpassword"}'
```

Resposta esperada:

```json
{
    "game_id": "aB12cD34"
}
```

---

## 5. Endpoint POST /guess/<game_id>

### 5.1. Finalidade

O endpoint `/guess/<game_id>` é responsável por receber e avaliar uma tentativa de adivinhação.

O jogador informa o identificador da partida e o palpite que deseja testar.

O backend recupera os dados da partida, decodifica a senha armazenada e utiliza a classe `Guess` para avaliar a tentativa.

O resultado é retornado ao frontend por meio de um objeto JSON.

### 5.2. Características da requisição

| Propriedade | Valor |
|---|---|
| Método HTTP | `POST` |
| Caminho | `/guess/<game_id>` |
| Parâmetro de URL | `game_id` |
| Cabeçalho de conteúdo | `Content-Type: application/json` |
| Corpo | Objeto JSON |
| Campo esperado | `guess` |
| Resposta | JSON com `result` ou `error` |

### 5.3. Parâmetro de rota: game_id

O parâmetro `game_id` é informado diretamente na URL.

Na declaração:

```python
@game_bp.route('/guess/<game_id>', methods=['POST'])
def guess(game_id):
```

O trecho `<game_id>` representa um parâmetro dinâmico.

Exemplo:

```text
/guess/aB12cD34
```

Nesse caso, o Flask recebe:

```python
game_id = "aB12cD34"
```

Esse identificador permite localizar os dados da partida no repositório.

**Importante:** `/guess/` isoladamente não corresponde à rota declarada. É necessário informar o identificador depois da barra.

### 5.4. Corpo da requisição

O endpoint espera um JSON contendo o campo `guess`.

Exemplo:

```json
{
    "guess": "test"
}
```

O valor representa a tentativa enviada pelo jogador.

O backend recupera o campo por:

```python
myguess = request.json['guess']
```

### 5.5. Processamento no backend

A função `guess()` executa a avaliação da tentativa.

**Etapa 1 — Recuperar a partida**

```python
data = current_app.db.retrieve(game_id)
```

O identificador recebido pela URL é utilizado para consultar o repositório.

Quando a partida existe, o resultado é um dicionário contendo seus dados.

Quando a partida não existe, o comportamento depende da implementação do repositório:

- `HashRepository` pode lançar `KeyError`.
- `DynamoDBRepository` pode lançar `KeyError` quando não encontra o item.
- `SQLiteRepository` e `PostgresRepository` retornam `None`.

**Atenção:** a rota atual captura `KeyError`, mas não verifica explicitamente se `retrieve()` retornou `None`. Portanto, os dois comportamentos não são tratados da mesma maneira.

**Etapa 2 — Recuperar o palpite**

```python
myguess = request.json['guess']
```

O Flask recupera a tentativa enviada no JSON.

**Etapa 3 — Decodificar a senha**

```python
decoded_password = base64.b64decode(
    data['password']
).decode()
```

A senha armazenada em Base64 é decodificada para recuperar seu conteúdo original.

**Etapa 4 — Instanciar a classe Guess**

```python
guess = Guess(decoded_password)
```

A classe `Guess`, localizada em `guess/discover.py`, recebe a senha original como palavra que deverá ser descoberta.

**Etapa 5 — Avaliar a tentativa**

```python
guess.attempt(myguess)
```

O método `attempt()` compara o palpite com a palavra secreta.

Ele verifica:

1. Se o tamanho do palpite é menor que o da senha.
2. Se o tamanho do palpite é maior que o da senha.
3. Se as letras estão nas posições corretas.
4. Se existem letras corretas em posições diferentes.
5. Se o palpite corresponde integralmente à palavra secreta.

**Etapa 6 — Retornar o resultado**

Se o palpite estiver incorreto, a classe `Guess` gera `WrongAttempt`.

A rota captura essa exceção:

```python
try:
    guess.attempt(myguess)
except WrongAttempt as e:
    return jsonify({'result': str(e)})
```

A mensagem da exceção é enviada ao frontend.

Se a tentativa estiver correta, a execução continua:

```python
return jsonify({'result': 'Correct'})
```

### 5.6. Resposta para um palpite correto

Quando o palpite corresponde exatamente à senha:

```json
{
    "result": "Correct"
}
```

Código HTTP:

**200 OK**

### 5.7. Resposta para um palpite incorreto

Os palpites incorretos são tratados pela exceção `WrongAttempt`.

A rota retorna a mensagem da exceção no campo `result`.

As mensagens dependem da tentativa.

**Exemplo: palpite menor que a senha**

Considerando a senha `test` e o palpite `tes`:

```json
{
    "result": "Incorrect. Guess is too short"
}
```

**Exemplo: palpite maior que a senha**

Considerando a senha `test` e o palpite `tests`:

```json
{
    "result": "Incorrect. Guess is too long"
}
```

**Exemplo: tamanho correto, mas letras incorretas**

A classe `Guess` calcula quantas letras estão nas posições corretas e quantas aparecem em posições diferentes.

A mensagem é construída no código:

```python
raise WrongAttempt(
    (f"Incorrect, but you gessed "
     f"{correct} {plural('letter', correct)} in correct "
     f"{plural('position', correct)}, "
     f"{wrong} in wrong {plural('position', wrong)}, "
     f"of {len(self.word)} "
     f"{plural('letter', len(self.word))}")
)
```

A grafia `gessed` está presente no código-fonte atual.

A resposta continua sendo HTTP 200, pois a exceção `WrongAttempt` é capturada e transformada em JSON pela própria rota.

**Importante:** um palpite incorreto não é considerado erro HTTP na implementação atual. É uma resposta válida da regra de negócio do jogo.

### 5.8. Resposta para uma partida não encontrada

O código atual possui um tratamento para `KeyError`:

```python
try:
    data = current_app.db.retrieve(game_id)
    myguess = request.json['guess']
    decoded_password = base64.b64decode(data['password']).decode()
    guess = Guess(decoded_password)
    guess.attempt(myguess)
except WrongAttempt as e:
    return jsonify({'result': str(e)})
except KeyError:
    current_app.logger.warning(f"Game {game_id} not found")
    return jsonify({'error': 'Game not found'}), 404

return jsonify({'result': 'Correct'})
```

Quando uma exceção `KeyError` ocorre durante o bloco `try`, a rota retorna:

```json
{
    "error": "Game not found"
}
```

Código HTTP:

**404 Not Found**

Entretanto, é importante observar que o `try/except` abrange mais operações do que apenas a recuperação da partida.

Por isso, um `KeyError` causado pela ausência do campo `guess` no JSON ou pela ausência da chave `password` nos dados também pode ser interpretado como partida não encontrada.

**Limitação importante:** quando `retrieve(game_id)` retorna `None`, a expressão `data['password']` gera `TypeError`, pois não é possível acessar uma chave de um objeto `None`.

Essa exceção não é capturada pelo `except KeyError`. Portanto, nesse cenário, a rota não retorna o JSON de erro 404 apresentado acima. Normalmente, o Flask responde com HTTP 500.

### 5.9. Diferenças entre os contratos dos repositórios

As implementações de persistência não possuem o mesmo comportamento quando uma partida não existe:

| Repositório | Resultado de `retrieve(game_id)` sem correspondência |
|---|---|
| `HashRepository` | Lança `KeyError` |
| `DynamoDBRepository` | Lança `KeyError` quando não encontra o item |
| `SQLiteRepository` | Retorna `None` |
| `PostgresRepository` | Retorna `None` |

A rota atual captura `KeyError`, mas não normaliza o retorno `None`.

Consequentemente:

- Com um repositório que lança `KeyError`, a rota retorna HTTP 404.
- Com um repositório que retorna `None`, o acesso posterior a `data['password']` gera `TypeError`, normalmente resultando em HTTP 500.

Assim, a resposta para uma partida inexistente depende do mecanismo de persistência selecionado.

Além disso, como o tratamento de `KeyError` abrange o processamento inteiro, a ausência de outras chaves, como `guess` ou `password`, também pode resultar na mensagem `Game not found`.

### 5.10. Tabela de respostas

| Situação | Resposta JSON | Código HTTP |
|---|---|---|
| Palpite correto | `{"result": "Correct"}` | 200 |
| Palpite muito curto | `{"result": "Incorrect. Guess is too short"}` | 200 |
| Palpite muito longo | `{"result": "Incorrect. Guess is too long"}` | 200 |
| Palpite incorreto com tamanho correto | `{"result": "Mensagem da tentativa"}` | 200 |
| `KeyError` durante o processamento | `{"error": "Game not found"}` | 404 |
| Repositório retorna `None` | Erro não tratado (`TypeError`) | Geralmente 500 |
| Outra exceção não tratada | Resposta de erro do Flask | Geralmente 500 |

### 5.11. Exemplo com JavaScript

A chamada utilizada pelo frontend segue esta estrutura:

```javascript
async function sendGuess(gameId, guess) {
    const backendUrl = process.env.REACT_APP_BACKEND_URL;

    const response = await fetch(
        `${backendUrl}/guess/${gameId}`,
        {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ guess }),
        }
    );

    const data = await response.json();

    if (response.status === 404) {
        throw new Error('Game not found');
    }

    return data.result;
}
```

A URL é montada dinamicamente com o identificador da partida.

O corpo da requisição contém o palpite.

No ambiente Docker, o caminho relativo é recebido pelo NGINX e encaminhado ao Flask.

### 5.12. Exemplo com cURL

```bash
curl -X POST http://localhost:8080/guess/aB12cD34 \
  -H "Content-Type: application/json" \
  -d '{"guess":"test"}'
```

Resposta quando o palpite está correto:

```json
{
    "result": "Correct"
}
```

---

## 6. Endpoint GET /health

### 6.1. Finalidade

O endpoint `/health` verifica se a aplicação Flask está respondendo às requisições HTTP.

É um endpoint de verificação de saúde (*health check*), utilizado principalmente pelo Docker Compose para monitorar a disponibilidade do backend.

Diferentemente das rotas de jogo, não exige identificador, senha ou corpo JSON.

### 6.2. Características da requisição

| Propriedade | Valor |
|---|---|
| Método HTTP | `GET` |
| Caminho | `/health` |
| Parâmetros | Nenhum |
| Corpo da requisição | Não necessário |
| Resposta | JSON com `status` |

### 6.3. Implementação no Flask

O endpoint está registrado diretamente em `guess/__init__.py`, dentro de `create_app()`:

```python
@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok'})
```

O método `jsonify()` converte o dicionário Python em uma resposta JSON.

### 6.4. Resposta

Quando a aplicação responde normalmente:

```json
{
    "status": "ok"
}
```

Código HTTP:

**200 OK**

### 6.5. Exemplo com cURL

```bash
curl http://localhost:8080/health
```

Resposta:

```json
{
    "status": "ok"
}
```

### 6.6. Utilização pelo Docker Compose

O serviço backend utiliza um healthcheck que consulta o próprio Flask na porta `5000`.

O endpoint permite verificar se a aplicação está respondendo, sem precisar criar uma partida ou acessar diretamente uma funcionalidade do jogo.

É importante diferenciar:

- O endpoint `/health` verifica a resposta HTTP da aplicação Flask.
- O healthcheck do PostgreSQL verifica a disponibilidade do servidor de banco.
- O healthcheck do frontend verifica a disponibilidade do NGINX.

Essas verificações monitoram componentes diferentes.

**Limitação da implementação atual:** o endpoint apenas retorna `status: ok`. Ele não verifica explicitamente a conexão com o banco de dados nem a disponibilidade do repositório.

Portanto, uma resposta HTTP 200 em `/health` não garante, isoladamente, que todas as operações da aplicação funcionarão.

---

## 7. Códigos HTTP e tratamento de erros

Os códigos HTTP indicam o resultado da requisição do ponto de vista do protocolo.

No Guess Game, o código HTTP e o resultado da regra de negócio são informações diferentes.

Por exemplo, uma tentativa incorreta retorna HTTP 200 porque a requisição foi processada normalmente, mesmo que o jogador não tenha acertado a senha.

### 7.1. Códigos observados nas rotas

| Código | Significado | Situação |
|---|---|---|
| `200 OK` | Requisição processada normalmente | Criação, tentativa correta, tentativa incorreta e healthcheck |
| `404 Not Found` | Recurso não encontrado | `KeyError` capturado durante o processamento da rota de palpite |
| `405 Method Not Allowed` | Método HTTP não permitido | Método diferente do declarado para uma rota existente |
| `500 Internal Server Error` | Erro interno | Exceções não tratadas durante o processamento |

O código 405 é o comportamento padrão do Flask quando uma rota existente é acessada com um método não permitido.

O código 500 pode ocorrer quando uma exceção não é capturada pela implementação da rota. Um exemplo é o `TypeError` causado quando o repositório retorna `None` e a rota tenta acessar `data['password']`.

### 7.2. Diferença entre erro HTTP e erro do jogo

Considere duas situações:

**Situação A — Palpite incorreto**

O jogador envia um palpite válido, mas não descobre a senha.

A aplicação processa a tentativa e retorna uma mensagem:

```json
{
    "result": "Incorrect. Guess is too short"
}
```

HTTP 200.

**Situação B — Erro durante a recuperação da partida**

O backend encontra uma `KeyError` durante o processamento.

A aplicação retorna:

```json
{
    "error": "Game not found"
}
```

HTTP 404.

A primeira situação representa um resultado válido da regra do jogo. A segunda representa um problema na localização ou no processamento dos dados da partida.

Se o repositório retornar `None`, entretanto, o comportamento será diferente: a rota poderá gerar um `TypeError` não tratado, normalmente resultando em HTTP 500.

### 7.3. Tratamentos que ainda não estão implementados

O código atual não possui tratamento personalizado para todas as entradas inválidas.

Entre os pontos que podem ser melhorados estão:

- Validação do corpo JSON.
- Validação dos campos obrigatórios.
- Validação do tipo de dado da senha e do palpite.
- Padronização das respostas de erro.
- Tratamento uniforme de partidas inexistentes entre os repositórios.
- Separação entre erro de requisição e erro de persistência.

A documentação descreve o comportamento atual, e não um comportamento idealizado que ainda não foi implementado.

---

## 8. Integração com o frontend React

O frontend utiliza os endpoints por meio da API Fetch do JavaScript.

As principais chamadas estão nos componentes:

```text
frontend/
└── src/
    └── components/
        ├── Maker.tsx
        └── Breaker.tsx
```

### 8.1. Maker.tsx — criação da partida

O componente `Maker.tsx` permite que o usuário informe uma senha e crie uma partida.

O estado utilizado para armazenar a senha é:

```tsx
const [password, setPassword] = useState<string>('');
```

O identificador retornado pela API é armazenado em:

```tsx
const [gameId, setGameId] = useState<string>('');
```

A chamada HTTP utiliza:

```tsx
const response = await fetch(`${backendUrl}/create`, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ password }),
    signal: signal,
});
```

Depois, a resposta é convertida em JSON:

```tsx
const data = await response.json();
setGameId(data.game_id);
```

O identificador retornado é apresentado na interface para que o usuário possa utilizar a partida.

O componente também utiliza `AbortController` para permitir o cancelamento da requisição após o limite de tempo configurado.

### 8.2. Breaker.tsx — envio de palpites

O componente `Breaker.tsx` permite informar o identificador da partida e o palpite.

Os estados principais são:

```tsx
const [gameId, setGameId] = useState<string>('');
const [guess, setGuess] = useState<string>('');
const [result, setResult] = useState<string>('');
const [error, setError] = useState<string>('');
```

A requisição é realizada por:

```tsx
const response = await fetch(
    `${backendUrl}/guess/${gameId}`,
    {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
        },
        body: JSON.stringify({ guess }),
    }
);
```

O componente verifica especificamente o status 404:

```tsx
if (response.status === 404) {
    throw new Error('Game not found');
}
```

Se a resposta não for 404, o JSON é interpretado e o resultado é armazenado:

```tsx
const data = await response.json();

setResult(`Result: ${data.result}`);
setError('');
```

O resultado é apresentado na interface.

**Observação:** o tratamento atual do componente não diferencia todas as possíveis falhas HTTP. Outros erros, inclusive problemas de rede, podem terminar apresentados por meio de uma mensagem genérica.

---

## 9. Integração com o NGINX

O NGINX é responsável por receber as requisições do navegador e encaminhar os caminhos destinados à API para o backend Flask.

O arquivo responsável pela configuração é:

```text
frontend/default.conf
```

Esse arquivo configura o NGINX na versão Docker Compose. Na versão
Kubernetes, o ConfigMap `guessgame-frontend-nginx` do chart monta outra
configuração no mesmo caminho, com `proxy_pass http://backend:5000` para as
rotas da API. Os trechos de upstream abaixo são específicos do Compose.

### 9.1. Configuração do upstream

O NGINX define o backend:

```nginx
upstream flask_backend {
    zone flask_backend 64k;
    server backend:5000 resolve;
}
```

O endereço `backend:5000` representa o serviço Flask na rede interna do Docker.

### 9.2. Encaminhamento das rotas

A configuração utiliza blocos `location` para identificar as requisições.

**Criação de partidas:**

```nginx
location = /create {
    proxy_pass http://flask_backend;
}
```

**Envio de palpites:**

```nginx
location /guess/ {
    proxy_pass http://flask_backend;
}
```

**Verificação de saúde:**

```nginx
location = /health {
    proxy_pass http://flask_backend;
}
```

O `proxy_pass` encaminha a requisição ao upstream definido anteriormente.

Como o projeto utiliza `proxy_pass` sem uma URI adicional, o caminho original é preservado.

Exemplo:

```text
Navegador:
POST http://localhost:8080/guess/aB12cD34

NGINX:
POST http://backend:5000/guess/aB12cD34

Flask:
POST /guess/aB12cD34
```

### 9.3. Rotas não destinadas à API

As demais requisições são tratadas pelo bloco:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Esse comportamento permite entregar o frontend React e utilizar o React Router para controlar a navegação.

---

## 10. Integração com Docker Compose

O Docker Compose define os serviços responsáveis por executar os componentes da aplicação.

A comunicação entre eles ocorre pela rede interna do Docker.

### 10.1. Serviço backend

O backend executa a aplicação Flask na porta `5000`.

O serviço utiliza as configurações de banco de dados:

```yaml
environment:
  FLASK_DB_TYPE: postgres
  FLASK_DB_NAME: guessgame
  FLASK_DB_USER: guessuser
  FLASK_DB_PASSWORD: guesspassword
  FLASK_DB_HOST: database
```

A configuração seleciona o `PostgresRepository`.

### 10.2. Serviço frontend

O frontend publica a aplicação pela porta `8080` do host:

```yaml
ports:
  - "8080:80"
```

O navegador acessa o NGINX por `http://localhost:8080`.

O frontend é construído com `REACT_APP_BACKEND_URL` vazio, permitindo utilizar caminhos relativos como `/create` e `/guess/...`.

### 10.3. Serviço database

O serviço `database` executa o PostgreSQL.

O backend utiliza o nome `database` para acessar o banco pela rede interna.

### 10.4. Resumo da comunicação

```mermaid
flowchart LR
    A[Navegador] -->|localhost:8080| B[NGINX]
    B -->|Arquivos estáticos| A
    B -->|backend:5000/create| C[Flask]
    B -->|backend:5000/guess/id| C
    B -->|backend:5000/health| C
    C --> D[PostgresRepository]
    D --> E[(database:5432)]
```

O backend não precisa ter sua porta publicada externamente para que o NGINX consiga acessá-lo.

A comunicação interna utiliza o DNS do Docker Compose.

---

## 11. Camada Repository e persistência

Os endpoints de criação e envio de palpites utilizam a camada Repository para armazenar e recuperar os dados das partidas.

A API não executa comandos SQL diretamente nas funções das rotas.

Em vez disso, utiliza:

```python
current_app.db.store(game_id, data)
```

para armazenar uma partida.

Na recuperação:

```python
data = current_app.db.retrieve(game_id)
```

O repositório é selecionado durante a inicialização da aplicação, dentro de `create_app()`.

### 11.1. Implementações disponíveis

| Classe | Tecnologia | Utilização |
|---|---|---|
| `HashRepository` | Dicionário Python | Testes automatizados |
| `SQLiteRepository` | SQLite | Banco local em arquivo |
| `PostgresRepository` | PostgreSQL | Banco relacional em servidor |
| `DynamoDBRepository` | Amazon DynamoDB | Banco NoSQL na AWS |

### 11.2. Configuração utilizada nos testes

Os testes inicializam a aplicação com:

```python
app = create_app({
    'TESTING': True
})
```

Quando `TESTING=True`, o backend utiliza:

```python
app.db = hash.HashRepository()
```

Assim, os testes não precisam acessar um banco externo.

### 11.3. Configuração utilizada no Docker Compose

No ambiente Docker Compose:

```text
FLASK_DB_TYPE=postgres
```

Portanto, a aplicação utiliza `PostgresRepository`.

A documentação detalhada das implementações está em [Persistência e Repository](../backend/repository.md).

---

## 12. Testes automatizados dos endpoints

Os testes das rotas estão implementados em:

```text
tests/test_app.py
```

O projeto utiliza Pytest e o cliente de testes do Flask.

O cliente permite simular requisições HTTP diretamente na aplicação, sem iniciar o NGINX ou um servidor Flask externo.

### 12.1. Fixture client

```python
@pytest.fixture
def client():
    app = create_app({'TESTING': True})

    with app.test_client() as client:
        yield client
```

A fixture:

1. Cria uma aplicação Flask em modo de teste.
2. Seleciona o `HashRepository`.
3. Cria o cliente HTTP de testes.
4. Disponibiliza o cliente para os testes.

### 12.2. Teste de criação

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

O teste verifica:

- A criação da partida.
- O retorno HTTP 200.
- A existência do identificador.
- O tamanho de oito caracteres.

### 12.3. Teste de palpites

```python
def test_guess(client):
    create_response = client.post(
        '/create',
        json={'password': 'test'}
    )

    game_id = create_response.get_json()['game_id']

    guess_response = client.post(
        f'/guess/{game_id}',
        json={'guess': 'test'}
    )

    assert guess_response.status_code == 200
    assert guess_response.get_json()['result'] == "Correct"
```

O teste cria uma partida e envia a senha correta.

Depois, verifica uma tentativa incorreta:

```python
wrong_guess_response = client.post(
    f'/guess/{game_id}',
    json={'guess': 'wrong'}
)

assert wrong_guess_response.status_code == 200

assert wrong_guess_response.get_json()['result'].startswith(
    "Incorrect"
)
```

Por fim, testa uma partida inexistente:

```python
wrong_game_id = client.post(
    '/guess/xxxxxx',
    json={'guess': 'test'}
)

assert wrong_game_id.status_code == 404
```

### 12.4. Cobertura dos testes atuais

O arquivo `tests/test_app.py` possui três funções: `test_create_game()`,
`test_guess()` e `test_app_does_not_print_database_password()`. A última
verifica que a senha não é impressa pela factory.

Os cenários de palpite correto, incorreto e partida inexistente estão agrupados dentro de `test_guess()`.

| Cenário | Testado? |
|---|---|
| Criar uma partida | Sim |
| Verificar o identificador de oito caracteres | Sim |
| Enviar palpite correto | Sim |
| Enviar palpite incorreto | Sim |
| Consultar partida inexistente usando HashRepository | Sim |
| Enviar JSON sem `password` | Não |
| Enviar JSON sem `guess` | Não |
| Enviar conteúdo que não seja JSON | Não |
| Verificar `/health` | Não |
| Testar os diferentes repositórios | Não |
| Simular retorno `None` de `retrieve()` | Não |

**Limitação:** o teste de partida inexistente utiliza o `HashRepository`, que lança `KeyError`. Não existe um teste específico para o comportamento dos repositórios que retornam `None`, como o PostgreSQL.

### 12.5. Executar os testes

Na raiz do projeto:

```powershell
uv run pytest tests/test_app.py -v
```

Para executar todos os testes:

```powershell
uv run pytest -v
```

---

## 13. Testes manuais da API

Além dos testes automatizados, é possível utilizar ferramentas como cURL, Postman, Insomnia ou a extensão REST Client do VS Code.

### 13.1. Criar uma partida

```bash
curl -X POST http://localhost:8080/create \
  -H "Content-Type: application/json" \
  -d '{"password":"test"}'
```

Anote o `game_id` retornado.

### 13.2. Enviar uma tentativa correta

Substitua o identificador pelo valor retornado anteriormente:

```bash
curl -X POST http://localhost:8080/guess/SEU_GAME_ID \
  -H "Content-Type: application/json" \
  -d '{"guess":"test"}'
```

Resposta esperada:

```json
{
    "result": "Correct"
}
```

### 13.3. Enviar uma tentativa incorreta

```bash
curl -X POST http://localhost:8080/guess/SEU_GAME_ID \
  -H "Content-Type: application/json" \
  -d '{"guess":"wrong"}'
```

A resposta será um JSON com `result` contendo a mensagem de tentativa incorreta.

### 13.4. Consultar uma partida inexistente

```bash
curl -i -X POST http://localhost:8080/guess/xxxxxx \
  -H "Content-Type: application/json" \
  -d '{"guess":"test"}'
```

Com o `HashRepository`, a resposta esperada é HTTP 404:

```json
{
    "error": "Game not found"
}
```

**Observação:** esse comportamento é específico do contrato do `HashRepository`. Com o `PostgresRepository`, que retorna `None` quando não encontra a partida, o código atual pode gerar um erro HTTP 500.

### 13.5. Verificar a saúde da API

```bash
curl -i http://localhost:8080/health
```

Resposta esperada:

```json
{
    "status": "ok"
}
```

---

## 14. Pontos de atenção e melhorias possíveis

A documentação dos endpoints também permite identificar pontos que podem ser aprimorados no código.

### 14.1. Validar os dados recebidos

Atualmente, as rotas acessam diretamente as propriedades do JSON:

```python
request.json['password']
```

e:

```python
request.json['guess']
```

Uma melhoria seria verificar:

- Se o corpo da requisição contém JSON.
- Se o campo obrigatório existe.
- Se o valor recebido é uma string.
- Se o valor possui tamanho permitido.
- Se o conteúdo atende às regras do jogo.

### 14.2. Tratamento de partidas inexistentes

As implementações de repositório mantêm contratos diferentes quando uma partida não existe: `HashRepository` e `DynamoDBRepository` podem lançar `KeyError`, enquanto SQLite e PostgreSQL retornam `None`.

A rota `guess()` captura `KeyError`, mas não verifica explicitamente se `retrieve()` retornou `None`.

Dessa forma, quando o repositório retorna `None`, a tentativa de acessar `data['password']` gera `TypeError`, que não é capturado pelo tratamento atual.

O teste `test_guess()` verifica uma partida inexistente utilizando o `HashRepository`, mas não simula o retorno `None`.

Uma melhoria seria tratar explicitamente os dois contratos, garantindo que uma partida inexistente produza a mesma resposta HTTP 404 independentemente da tecnologia de persistência utilizada.

### 14.3. Separar os erros de requisição dos erros de persistência

A rota `guess()` possui um bloco `try/except` que abrange a recuperação da partida e as operações seguintes.

Por isso, uma `KeyError` causada pela ausência da chave `guess` no JSON ou da chave `password` nos dados também pode ser interpretada como partida não encontrada.

Uma implementação mais robusta deveria diferenciar:

- Partida inexistente.
- Campo obrigatório ausente.
- JSON inválido.
- Erro de conexão com banco.
- Falha interna durante o processamento.

O tratamento de exceções deve ser organizado para que cada situação produza uma resposta apropriada.

### 14.4. Padronizar os códigos HTTP

O projeto retorna HTTP 200 para tentativas incorretas.

Esse comportamento é válido porque a requisição foi processada e o resultado da regra do jogo foi produzido.

Entretanto, seria possível padronizar a estrutura das respostas e utilizar códigos HTTP apropriados para erros de entrada, autenticação ou indisponibilidade de infraestrutura, conforme a necessidade da aplicação.

### 14.5. Melhorar a geração dos identificadores

O identificador atual utiliza:

```python
random.choices(
    string.ascii_letters + string.digits,
    k=8
)
```

Para aplicações com requisitos maiores de segurança e unicidade, seria interessante utilizar um gerador criptograficamente seguro, como `secrets`, e avaliar o tamanho do identificador.

### 14.6. Melhorar o armazenamento das senhas

O código utiliza Base64 para armazenar a senha da partida.

Base64 é apenas uma codificação reversível.

Em uma aplicação real, o armazenamento de segredos deve utilizar mecanismos criptográficos apropriados ao objetivo, como funções de derivação de senha com salt, por exemplo Argon2id, bcrypt ou scrypt.

### 14.7. Ampliar os testes

Seria interessante adicionar testes para:

- JSON sem campos obrigatórios.
- Corpo de requisição inválido.
- Palpite vazio.
- Palpite com tipo incorreto.
- Identificador inexistente em cada implementação de Repository.
- Retorno `None` pelo método `retrieve()`.
- Endpoint `/health`.
- Métodos HTTP não permitidos.
- Falhas de conexão com o banco.

---

## 15. Referências da documentação

Documentação interna:

- [Visão geral da API](api.md)
- [Flask](flask.md)
- [Visão geral do Backend](../backend/backend.md)
- [Pacote Guess](../backend/guess.md)
- [Persistência e Repository](../backend/repository.md)
- [Frontend](../frontend/frontend.md)
- [React](../frontend/react.md)
- [NGINX](../nginx/frontend-nginx.md)

Documentação oficial:

- [Flask — Routing](https://flask.palletsprojects.com/en/stable/quickstart/#routing)
- [Flask — Request](https://flask.palletsprojects.com/en/stable/api/#incoming-request-data)
- [Flask — JSON](https://flask.palletsprojects.com/en/stable/api/#json-support)
- [MDN — HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN — Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [NGINX — Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Docker Compose](https://docs.docker.com/compose/)

## 16. Considerações finais

A API do Guess Game possui três endpoints responsáveis pelas principais operações do backend:

- `POST /create`: cria uma partida, gera um identificador e armazena os dados.
- `POST /guess/<game_id>`: recupera uma partida e avalia o palpite enviado.
- `GET /health`: verifica se a aplicação Flask está respondendo.

As rotas do jogo estão organizadas no Blueprint `game_bp`, enquanto o endpoint de saúde é registrado diretamente na aplicação Flask.

A comunicação com o frontend acontece por meio do NGINX no ambiente Docker Compose. O NGINX recebe os caminhos `/create`, `/guess/...` e `/health` e encaminha as requisições ao serviço Flask.

A persistência é realizada pela camada Repository, que permite utilizar diferentes tecnologias de armazenamento. No ambiente Docker Compose atual, o repositório selecionado é o PostgreSQL, enquanto os testes automatizados utilizam o HashRepository.

É importante considerar que o tratamento atual de partidas inexistentes depende do contrato de cada repositório: `KeyError` resulta em HTTP 404, enquanto o retorno `None` pode provocar um `TypeError` não tratado.

Com essa arquitetura, a aplicação mantém separadas as responsabilidades de interface, roteamento HTTP, regras de negócio e persistência, facilitando a manutenção e a evolução do Guess Game.