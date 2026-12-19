# Backend — Flask

## 1. Introdução

O backend é a camada responsável pelo processamento das regras de negócio e pela disponibilização dos serviços da aplicação Guess Game.

Ele foi desenvolvido utilizando **Python e Flask**, um microframework utilizado para construir aplicações web e APIs HTTP.

Na arquitetura da aplicação, o backend recebe as requisições encaminhadas pelo frontend, processa as operações solicitadas, interage com a camada de persistência e devolve as respostas para o cliente.

Suas principais responsabilidades são:

- Disponibilizar os endpoints da API.
- Criar e gerenciar partidas.
- Processar as tentativas de adivinhação.
- Aplicar as regras de negócio do jogo.
- Consultar e persistir informações por meio dos repositórios.
- Disponibilizar o endpoint de verificação de saúde `/health`.
- Retornar respostas HTTP e dados JSON para o frontend.

## 2. Arquitetura do backend

O chart Kubernetes instala frontend, backend e banco como Deployments e
Services; a documentação MkDocs é servida separadamente. Veja a
[arquitetura Kubernetes](../inicio/arquitetura.md#arquitetura-kubernetes-do-guess-game).

O backend funciona como intermediário entre a interface do usuário e a camada de persistência.

### 2.1. Fluxo de comunicação

```mermaid
flowchart TD
    A["Navegador do usuário"] --> B["Frontend React"]
    B --> C["NGINX"]
    C -->|"Requisições HTTP"| D["Backend Flask"]
    D --> E["Rotas e regras de negócio"]
    E --> F["Camada Repository"]
    F --> G["Banco de dados / mecanismo de persistência"]
    G --> F
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

O fluxo de uma requisição acontece da seguinte maneira:

1. O usuário realiza uma ação na interface React.
2. O frontend envia uma requisição HTTP.
3. O NGINX recebe a requisição e identifica se ela deve ser encaminhada ao backend.
4. O NGINX encaminha a chamada para o serviço Flask.
5. O backend identifica a rota correspondente.
6. A aplicação executa a lógica necessária.
7. Quando necessário, utiliza um repositório para consultar ou persistir dados.
8. O backend constrói a resposta HTTP.
9. O NGINX devolve a resposta ao frontend.
10. O React atualiza a interface com o resultado recebido.

No Compose, o navegador acessa a porta publicada no host e a comunicação
interna usa a rede Docker. No Kubernetes, o acesso documentado usa
port-forward e o NGINX encaminha a API ao Service `backend:5000`.

## 3. Estrutura de diretórios e arquivos

Um detalhe importante deste projeto é que o código do backend está distribuído entre a raiz do projeto e dois pacotes Python: `guess/` e `repository/`.

A pasta `backend/` contém o Dockerfile responsável pela construção da imagem do serviço, mas não concentra todo o código Python da aplicação.

A estrutura relevante é:

```text
Kubernetes_guess_game/
│
├── backend/
│   └── Dockerfile
│
├── guess/
│   └── ...
│
├── repository/
│   └── ...
│
├── run.py
│
├── requirements.txt
│
├── docker-compose.yml
│
├── frontend/
│   └── ...
│
└── docs/
    └── ...
```

Os diretórios `guess/` e `repository/` contêm os módulos utilizados pela aplicação. O detalhamento de seus arquivos e responsabilidades está nos documentos específicos:

- [Módulo Guess](guess.md)
- [Camada Repository](repository.md)

### 3.1. Diretório backend/

O diretório `backend/` contém o Dockerfile do serviço.

```text
backend/
└── Dockerfile
```

O Dockerfile define:

- A imagem base Python.
- As variáveis de ambiente do processo.
- O diretório de trabalho do container.
- A instalação das dependências.
- A cópia dos arquivos necessários.
- A porta utilizada pela aplicação.
- O comando de inicialização do Flask.

O arquivo não contém sozinho a implementação da aplicação. Ele prepara o ambiente para executar os módulos Python localizados na raiz do projeto.

### 3.2. Diretório guess/

O pacote `guess/` concentra os componentes relacionados à aplicação do jogo.

Ele participa da criação da aplicação Flask, da organização das rotas e da implementação das regras de negócio.

Seu conteúdo deve ser entendido em conjunto com o arquivo `run.py`, que fornece o ponto de entrada utilizado para iniciar a aplicação.

Veja a documentação específica em [guess.md](guess.md).

### 3.3. Diretório repository/

O pacote `repository/` implementa a camada de persistência.

Essa camada separa as operações de armazenamento e recuperação de dados das regras de negócio do jogo.

O projeto possui diferentes implementações de repositório, incluindo PostgreSQL, SQLite, DynamoDB e `HashRepository`.

Isso permite que a lógica da aplicação utilize uma interface de persistência sem precisar concentrar todas as particularidades de cada mecanismo de armazenamento nas rotas.

Veja [repository.md](repository.md) para conhecer as implementações e suas responsabilidades.

### 3.4. Arquivo run.py

O arquivo `run.py` está localizado na raiz do projeto.

Ele é o ponto de entrada utilizado pelo comando Flask para localizar a aplicação.

No container, o comando de inicialização é:

```bash
flask --app run.py run --host=0.0.0.0 --port=5000
```

O parâmetro `--app run.py` informa ao Flask qual módulo deve ser utilizado para localizar a aplicação.

O detalhamento da inicialização e da configuração Flask está em [flask.md](../api/flask.md).

### 3.5. Arquivo requirements.txt

O arquivo `requirements.txt` está localizado na raiz do projeto e contém as dependências Python utilizadas pelo backend.

Durante a construção da imagem, o Docker copia esse arquivo para o container e instala as dependências com `pip`.

O trecho correspondente do Dockerfile é:

```dockerfile
COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt
```

A instalação ocorre durante o build da imagem, não sendo necessário executar manualmente o `pip install` a cada inicialização do container.

## 4. Tecnologias utilizadas

### 4.1. Python

Python é a linguagem utilizada para implementar a lógica do backend.

Entre suas responsabilidades estão:

- Processar os dados recebidos pelas requisições.
- Executar as regras do jogo.
- Organizar os módulos da aplicação.
- Interagir com os repositórios.
- Construir as respostas retornadas pela API.

### 4.2. Flask

Flask é o framework web utilizado para disponibilizar a aplicação por meio de requisições HTTP.

Ele permite:

- Criar e configurar a aplicação web.
- Declarar rotas.
- Associar funções a endpoints.
- Receber parâmetros e dados enviados pelo cliente.
- Retornar respostas HTTP.
- Integrar componentes Python.

### 4.3. PostgreSQL

O PostgreSQL é o banco de dados relacional utilizado pelo ambiente Docker da aplicação.

O serviço é executado em um container independente, e o backend realiza a conexão utilizando o nome do serviço `database` como host.

O banco não precisa ser instalado diretamente no container Flask.

### 4.4. Docker

Docker é utilizado para empacotar e executar o backend em um container independente.

Isso permite que a aplicação tenha um ambiente controlado, com versão de Python, dependências e configuração de inicialização definidas.

## 5. Dockerfile do backend

O arquivo responsável pela construção da imagem está localizado em:

```text
backend/Dockerfile
```

Seu conteúdo é:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

COPY run.py .
COPY guess/ ./guess/
COPY repository/ ./repository/

EXPOSE 5000

CMD ["flask", "--app", "run.py", "run", "--host=0.0.0.0", "--port=5000"]
```

### 5.1. Imagem base

```dockerfile
FROM python:3.12-slim
```

Define a imagem base utilizada para construir o container.

Nesse caso, é utilizada a versão Python 3.12 em uma distribuição slim, que possui uma instalação mais enxuta que uma imagem completa.

### 5.2. Variáveis de ambiente

```dockerfile
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
```

Essas variáveis configuram o comportamento do interpretador Python.

| Variável | Função |
|---|---|
| `PYTHONDONTWRITEBYTECODE=1` | Evita a criação de arquivos `.pyc` durante a execução. |
| `PYTHONUNBUFFERED=1` | Evita o buffer de saída do Python, permitindo que mensagens sejam encaminhadas aos logs do container mais imediatamente. |

### 5.3. Diretório de trabalho

```dockerfile
WORKDIR /app
```

Define `/app` como diretório de trabalho dentro do container.

As instruções seguintes que utilizam caminhos relativos serão executadas em relação a esse diretório.

### 5.4. Cópia das dependências

```dockerfile
COPY requirements.txt .
```

Copia o arquivo de dependências da raiz do contexto de build para o diretório `/app`.

Em seguida:

```dockerfile
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt
```

Atualiza o instalador `pip` e instala as bibliotecas declaradas no arquivo `requirements.txt`.

A opção `--no-cache-dir` evita manter o cache de pacotes na imagem.

### 5.5. Cópia dos módulos Python

```dockerfile
COPY run.py .
COPY guess/ ./guess/
COPY repository/ ./repository/
```

Essas instruções são particularmente importantes para compreender a estrutura do projeto.

O Docker copia para o container:

- `run.py`, o ponto de entrada da aplicação;
- `guess/`, o pacote com os componentes do jogo;
- `repository/`, o pacote responsável pela persistência.

Ao final, a estrutura relevante dentro do container fica semelhante a:

```text
/app/
│
├── run.py
├── requirements.txt
│
├── guess/
│   └── ...
│
└── repository/
    └── ...
```

Observe que os arquivos são copiados a partir da raiz do contexto de build, e não de dentro de `backend/`.

### 5.6. Porta da aplicação

```dockerfile
EXPOSE 5000
```

Documenta a porta utilizada pelo processo Flask dentro do container.

Essa instrução, isoladamente, não publica a porta diretamente na máquina host.

No projeto, o acesso ao backend ocorre pela rede Docker, principalmente por meio do NGINX do frontend.

### 5.7. Comando de inicialização

```dockerfile
CMD ["flask", "--app", "run.py", "run", "--host=0.0.0.0", "--port=5000"]
```

Define o comando executado quando o container é iniciado.

Os parâmetros são:

| Parâmetro | Função |
|---|---|
| `flask` | Executa a interface de linha de comando do Flask. |
| `--app run.py` | Indica o módulo utilizado para localizar a aplicação. |
| `run` | Inicia o servidor de desenvolvimento do Flask. |
| `--host=0.0.0.0` | Permite que o processo receba conexões pelas interfaces de rede do container. |
| `--port=5000` | Define a porta TCP utilizada pelo servidor. |

O endereço `0.0.0.0` é importante porque o servidor precisa aceitar conexões originadas de outros containers, e não somente conexões locais dentro do próprio container.

## 6. Inicialização da aplicação Flask

A inicialização do backend envolve o ponto de entrada `run.py`, a localização da aplicação Flask e o comando de execução configurado no Dockerfile.

### 6.1. Ponto de entrada

O comando:

```bash
flask --app run.py run --host=0.0.0.0 --port=5000
```

faz com que o Flask carregue o módulo `run.py`.

O módulo disponibiliza a aplicação para execução pelo servidor Flask.

### 6.2. Factory da aplicação

O projeto utiliza o padrão de criação de aplicação por meio de uma função `create_app`.

Esse padrão é conhecido como *Application Factory*.

Em vez de concentrar toda a configuração da aplicação em um objeto global criado diretamente durante a importação do módulo, uma função de fábrica permite construir e configurar a aplicação.

Conceitualmente, o fluxo é:

```mermaid
flowchart TD
    A["Comando flask --app run.py"] --> B["Carregamento de run.py"]
    B --> C["Localização da aplicação"]
    C --> D["Criação/configuração da aplicação"]
    D --> E["Registro dos componentes e rotas"]
    E --> F["Inicialização do servidor Flask"]
    F --> G["Aplicação disponível na porta 5000"]
```

A função `create_app` é importante para organizar a configuração e a inicialização dos componentes da aplicação.

O detalhamento de sua implementação, dos registros de rotas e das configurações está no documento [flask.md](../api/flask.md).

## 7. Configuração por variáveis de ambiente

O backend utiliza variáveis de ambiente para receber configurações do ambiente de execução.

No Docker Compose, o serviço backend configura os parâmetros de conexão com o PostgreSQL.

O trecho correspondente é:

```yaml
environment:
  FLASK_DB_TYPE: postgres
  FLASK_DB_NAME: guessgame
  FLASK_DB_USER: guessuser
  FLASK_DB_PASSWORD: guesspassword
  FLASK_DB_HOST: database
```

Essas variáveis são disponibilizadas para o processo Flask dentro do container.

| Variável | Valor no Compose | Finalidade |
|---|---|---|
| `FLASK_DB_TYPE` | `postgres` | Identifica o mecanismo de persistência configurado no ambiente Docker. |
| `FLASK_DB_NAME` | `guessgame` | Nome do banco de dados. |
| `FLASK_DB_USER` | `guessuser` | Usuário de conexão. |
| `FLASK_DB_PASSWORD` | `guesspassword` | Senha de conexão. |
| `FLASK_DB_HOST` | `database` | Nome do serviço PostgreSQL na rede Docker. |

**Importante:** esses valores representam a configuração declarada no Compose utilizado no projeto. Em ambientes reais, credenciais devem ser protegidas e não devem ser publicadas em repositórios.

O nome `database` é resolvido pelo DNS interno do Docker, permitindo que o backend localize o container PostgreSQL sem depender de um endereço IP fixo.

## 8. Comunicação entre backend e banco de dados

O backend não precisa conhecer o endereço IP interno do PostgreSQL.

A conexão é realizada utilizando o nome do serviço:

```text
database
```

Na rede Docker, o nome do serviço funciona como nome DNS.

O fluxo simplificado é:

```mermaid
flowchart LR
    A["Backend Flask"] -->|"Host: database"| B["DNS interno Docker"]
    B --> C["Container PostgreSQL"]
    C --> D["Porta 5432"]
```

A porta `5432` é a porta padrão do PostgreSQL dentro do ambiente Docker.

O backend utiliza a camada `repository/` para organizar as operações de persistência.

Essa separação evita que todas as regras de negócio precisem implementar diretamente os detalhes de conexão e armazenamento.

## 9. Inicialização com Docker Compose

O serviço backend é declarado no arquivo `docker-compose.yml`.

O Compose é responsável por construir a imagem, configurar o ambiente e iniciar o container.

O trecho principal da configuração é:

```yaml
backend:
  image: ${BACKEND_IMAGE:-guessgame-backend}:${BACKEND_TAG:-1.0.0}

  build:
    context: .
    dockerfile: backend/Dockerfile

  restart: unless-stopped

  environment:
    FLASK_DB_TYPE: postgres
    FLASK_DB_NAME: guessgame
    FLASK_DB_USER: guessuser
    FLASK_DB_PASSWORD: guesspassword
    FLASK_DB_HOST: database

  depends_on:
    database:
      condition: service_healthy

  expose:
    - "5000"

  healthcheck:
    test:
      - CMD
      - python
      - -c
      - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"

    interval: 10s
    timeout: 5s
    retries: 5
    start_period: 20s

  networks:
    - guessgame-network
```

### 9.1. Contexto de build

```yaml
build:
  context: .
  dockerfile: backend/Dockerfile
```

O contexto de build é a raiz do projeto.

Isso é necessário porque o Dockerfile utiliza arquivos que estão fora do diretório `backend/`, como:

- `requirements.txt`;
- `run.py`;
- `guess/`;
- `repository/`.

O caminho do Dockerfile é relativo ao contexto de build.

### 9.2. Escalabilidade do serviço

O serviço `backend` não define `container_name`. Essa ausência é intencional: um nome fixo impediria o Docker Compose de criar várias instâncias do mesmo serviço.

É possível iniciar três réplicas com:

```powershell
docker compose up -d --scale backend=3
```

O Compose cria nomes próprios para cada container, mantendo o nome lógico do serviço `backend` para a resolução DNS. O NGINX utiliza esse nome para encaminhar as requisições às réplicas.

### 9.3. Política de reinicialização

```yaml
restart: unless-stopped
```

Define que o Docker deve reiniciar o container em situações de encerramento, exceto quando ele tiver sido explicitamente parado.

Essa política é aplicada pelo Docker Engine. Ela não é uma configuração executada pelo Flask nem uma instrução do Dockerfile.

### 9.4. Dependência do banco de dados

```yaml
depends_on:
  database:
    condition: service_healthy
```

Determina que o backend depende do serviço `database` e deve aguardar que ele seja considerado saudável pelo Docker Compose antes de iniciar.

Isso organiza a ordem de inicialização dos serviços.

### 9.5. Exposição da porta

```yaml
expose:
  - "5000"
```

Documenta a porta interna utilizada pelo backend.

O uso de `expose` não publica a porta no host. Outros serviços conectados à mesma rede Docker podem acessar o backend pela porta `5000`.

No projeto, o NGINX utiliza o endereço interno:

```text
http://backend:5000
```

### 9.6. Healthcheck

O serviço backend possui uma verificação de saúde configurada no Compose.

O comando é:

```yaml
healthcheck:
  test:
    - CMD
    - python
    - -c
    - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"

  interval: 10s
  timeout: 5s
  retries: 5
  start_period: 20s
```

A verificação executa uma requisição HTTP para o endpoint `/health` dentro do próprio container.

| Parâmetro | Valor | Significado |
|---|---:|---|
| `interval` | 10s | Intervalo entre verificações. |
| `timeout` | 5s | Tempo máximo permitido para cada verificação. |
| `retries` | 5 | Tentativas malsucedidas consecutivas antes de marcar o container como não saudável. |
| `start_period` | 20s | Período inicial de tolerância para a inicialização da aplicação. |

Se a requisição falhar, o comando retorna erro e a verificação é considerada malsucedida.

Esse mecanismo permite ao Docker identificar se o backend está respondendo ao endpoint de saúde.

**Importante:** o healthcheck apenas identifica o estado de saúde do container. Uma falha nessa verificação não significa, por si só, que o Docker reiniciará automaticamente o container. A política `restart: unless-stopped` e o healthcheck possuem responsabilidades diferentes.

## 10. Endpoints disponibilizados pelo backend

O backend disponibiliza endpoints HTTP para que o frontend execute as operações do jogo.

As rotas são encaminhadas pelo NGINX, que direciona as chamadas para o Flask.

As principais rotas documentadas no projeto são:

| Método | Endpoint | Finalidade |
|---|---|---|
| `POST` | `/create` | Criação de uma partida. |
| `POST` | `/guess/<game_id>` | Processamento das tentativas de adivinhação. |
| `GET` | `/health` | Verificação de saúde da aplicação. |

O comportamento detalhado de cada endpoint, seus métodos HTTP, parâmetros, corpos das requisições e respostas está documentado em:

- [API](../api/api.md)
- [Endpoints](../api/endpoints.md)

## 11. Execução local do backend

Além de executar a aplicação por Docker, é possível compreender a inicialização do Flask em um ambiente Python local.

A execução local depende de:

- Python instalado;
- Dependências do projeto instaladas;
- Código-fonte disponível;
- Configurações de ambiente necessárias para a persistência escolhida.

Na raiz do projeto, o arquivo de dependências pode ser instalado com:

```bash
pip install -r requirements.txt
```

O comando de inicialização utilizado pelo projeto é:

```bash
flask --app run.py run --host=0.0.0.0 --port=5000
```

Para execução local, é necessário que o ambiente esteja configurado de acordo com o mecanismo de persistência que será utilizado.

No ambiente Docker, essas configurações são fornecidas pelo serviço backend no `docker-compose.yml`.

## 12. Comandos para administrar o backend

Os comandos abaixo devem ser executados no diretório em que está localizado o arquivo `docker-compose.yml`.

### 12.1. Construir e iniciar o backend

```bash
docker compose up -d --build backend
```

Reconstrói a imagem do backend e inicia o serviço em segundo plano.

### 12.2. Consultar o estado dos containers

```bash
docker compose ps
```

Permite verificar se os containers backend estão em execução e se seus healthchecks estão saudáveis.

### 12.3. Consultar os logs

```bash
docker compose logs backend
```

Exibe os registros do serviço.

Para acompanhar os logs continuamente:

```bash
docker compose logs -f backend
```

### 12.4. Acessar o terminal do container

```bash
docker compose exec backend sh
```

Abre um terminal dentro de um container em execução do serviço backend.

### 12.5. Verificar as rotas Flask

```bash
docker compose exec backend flask --app run.py routes
```

Exibe as rotas que o Flask reconhece na aplicação carregada.

### 12.6. Verificar a saúde do backend

```bash
docker compose exec backend python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/health').status)"
```

Executa uma chamada ao endpoint de saúde a partir do próprio container.

### 12.7. Reiniciar o backend

```bash
docker compose restart backend
```

Reinicia os containers do serviço sem reconstruir sua imagem.

### 12.8. Parar o backend

```bash
docker compose stop backend
```

Interrompe os containers do serviço sem removê-los.

## 13. Diagnóstico de problemas comuns

| Problema | Possível causa | Verificação |
|---|---|---|
| Backend não inicia | Erro no comando de inicialização ou na aplicação Flask. | Consultar `docker compose logs backend`. |
| Erro ao importar módulos Python | Arquivos ausentes ou estrutura de cópia incorreta no Dockerfile. | Conferir `run.py`, `guess/` e `repository/` dentro de `/app`. |
| Erro de conexão com PostgreSQL | Variáveis de ambiente incorretas ou banco indisponível. | Conferir as variáveis `FLASK_DB_*` e o estado do serviço `database`. |
| Container marcado como unhealthy | Endpoint `/health` não responde corretamente. | Testar a rota dentro do container e consultar os logs. |
| Erro 502 no frontend | NGINX não conseguiu obter resposta do backend. | Verificar se o backend está saudável e acessível pela rede Docker. |
| Porta indisponível | Processo não iniciou ou porta interna incorreta. | Conferir o comando Flask e os logs do container. |

### 13.1. Conferir os arquivos dentro do container

Para verificar se os arquivos necessários foram copiados corretamente:

```bash
docker compose exec backend ls -la /app
```

Para conferir os diretórios:

```bash
docker compose exec backend ls -la /app/guess
docker compose exec backend ls -la /app/repository
```

Esses comandos ajudam a identificar problemas relacionados ao contexto de build ou às instruções `COPY` do Dockerfile.

## 14. Documentação relacionada

Os componentes do backend são explicados em documentos específicos para facilitar a compreensão e a manutenção do projeto.

| Documento | Conteúdo |
|---|---|
| [guess.md](guess.md) | Estrutura do pacote `guess/`, aplicação do jogo e regras de negócio. |
| [repository.md](repository.md) | Camada de persistência e implementações de repositório. |
| [flask.md](../api/flask.md) | Inicialização, configuração e funcionamento do Flask. |
| [api.md](../api/api.md) | Arquitetura e funcionamento da API. |
| [endpoints.md](../api/endpoints.md) | Rotas, métodos HTTP, parâmetros e respostas. |
| [frontend-nginx.md](../nginx/frontend-nginx.md) | Encaminhamento das chamadas do frontend para o backend. |
| [backend.md](../testes/backend.md) | Testes automatizados do backend. |

## 15. Considerações finais

O backend é responsável por executar as regras de negócio do Guess Game e disponibilizar os recursos necessários para a comunicação com o frontend.

Sua implementação utiliza Python e Flask, enquanto a camada `repository/` organiza o acesso aos mecanismos de persistência.

A estrutura do projeto separa o Dockerfile, localizado em `backend/`, dos módulos Python, localizados na raiz do projeto em `run.py`, `guess/` e `repository/`.

Essa organização é importante para compreender o contexto de build, as instruções de cópia do Dockerfile e a inicialização correta da aplicação.

Com o Docker Compose, o backend é executado em containers independentes, conectado ao banco de dados e acessível ao frontend por meio do NGINX.