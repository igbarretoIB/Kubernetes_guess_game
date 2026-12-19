# NGINX — Servidor Web e Proxy Reverso

!!! note "Configuração no cluster"
    O frontend usa o ConfigMap do chart, encaminha a API ao Service
    `backend:5000` e é acessado por port-forward. Consulte a
    [arquitetura Kubernetes](../inicio/arquitetura.md#arquitetura-kubernetes-do-guess-game).

**Tecnologia:** NGINX  
**Versão utilizada no frontend:** 1.28-alpine  
**Versão utilizada na documentação:** 1.28-alpine  
**Aplicação:** Guess Game  
**Arquitetura:** React + NGINX + Flask + PostgreSQL + MkDocs  
**Orquestração da aplicação:** Kubernetes

---

# 1. Introdução

## 1.1. O que é NGINX?

O NGINX (pronuncia-se *Engine X*) é um servidor web que também pode atuar como proxy reverso, balanceador de carga e roteador de aplicações.

Em aplicações modernas, ele é frequentemente utilizado como uma camada intermediária entre os clientes e os serviços responsáveis pelo processamento das requisições.

Entre suas principais funcionalidades estão:

- **Web Server:** disponibilização de arquivos HTML, CSS, JavaScript e imagens.
- **Reverse Proxy:** encaminhamento de requisições para aplicações internas.
- **Load Balancer:** distribuição de requisições entre múltiplas instâncias de uma aplicação.
- **Application Routing:** direcionamento de requisições conforme o domínio ou caminho solicitado.
- **SSL/TLS Termination:** gerenciamento de conexões HTTPS.
- **Content Compression:** compressão das respostas HTTP.
- **Caching:** armazenamento temporário de respostas.
- **Access Control:** aplicação de regras de acesso e limites de requisições.

No projeto Guess Game, o NGINX é utilizado em dois serviços:

1. No frontend, disponibiliza os arquivos estáticos da aplicação React e funciona como proxy reverso para a API Flask.
2. Na documentação, disponibiliza os arquivos estáticos gerados pelo MkDocs.

## 1.2. Por que utilizar NGINX no Guess Game?

O projeto possui quatro serviços principais:

- **Database:** PostgreSQL, responsável pelo armazenamento dos dados.
- **Backend:** Flask, responsável pela API e pelas regras de negócio.
- **Frontend:** React, disponibilizado pelo NGINX.
- **Docs:** documentação gerada pelo MkDocs e disponibilizada por outro NGINX.

O NGINX permite disponibilizar os arquivos estáticos sem precisar executar um servidor de desenvolvimento React em produção.

No frontend, também permite centralizar o acesso à API. O navegador faz as requisições para a mesma origem da aplicação, e o NGINX encaminha as chamadas específicas para o backend.

Na documentação, o NGINX atua como servidor HTTP para os arquivos gerados pelo MkDocs.

## 1.3. Portas utilizadas

| Serviço | Tecnologia | Porta interna | Porta no host |
|---|---|---:|---:|
| `database` | PostgreSQL | 5432 | Não publicada |
| `backend` | Flask | 5000 | Não publicada |
| `frontend` | NGINX | 80 | 8080 |
| `docs` | NGINX | 80 | 8081 |

O acesso externo é realizado pelas portas 8080 e 8081.

O backend e o banco de dados são acessados internamente pelos outros containers, conforme as configurações de rede do Docker Compose.

---

# 2. Organização dos arquivos do projeto

O NGINX está integrado aos serviços `frontend` e `docs`.

A estrutura relevante é:

```text
Kubernetes_guess_game/
│
├── docker-compose.yml
│
├── backend/
│   └── Dockerfile
│
├── frontend/
│   ├── Dockerfile
│   ├── default.conf
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   │
│   ├── public/
│   │
│   └── src/
│       ├── App.tsx
│       ├── components/
│       │   ├── Breaker.tsx
│       │   ├── Home.tsx
│       │   └── Maker.tsx
│       │
│       └── mocks/
│           └── handlers.ts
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
├── tests/
│   └── test_app.py
│
└── docs/
    ├── Dockerfile
    ├── docs-nginx.conf
    ├── docs-requirements.txt
    ├── mkdocs.yml
    │
    └── nginx/
        ├── nginx.md
        ├── frontend-nginx.md
        └── docs-nginx.md
```

## 2.1. Responsabilidade dos arquivos relacionados ao NGINX

| Arquivo | Responsabilidade |
|---|---|
| `frontend/Dockerfile` | Construir o React e preparar a imagem final com NGINX |
| `frontend/default.conf` | Configurar o servidor do frontend e o proxy reverso para Flask |
| `docs/Dockerfile` | Construir a documentação e preparar a imagem final com NGINX |
| `docs/docs-nginx.conf` | Configurar o servidor HTTP da documentação |
| `docker-compose.yml` | Coordenar os serviços, portas, redes, volumes e dependências |

Cada configuração tem uma finalidade específica.

O arquivo `frontend/default.conf` não é utilizado pelo container `docs`.

Da mesma forma, o arquivo `docs/docs-nginx.conf` não é utilizado pelo container `frontend`.

Embora ambos utilizem NGINX, são servidores independentes, executados em containers diferentes.

---

# 3. Conceitos fundamentais do NGINX

## 3.1. Servidor Web

Um servidor web recebe requisições HTTP e entrega recursos aos clientes.

Esses recursos podem ser:

- HTML.
- CSS.
- JavaScript.
- Imagens.
- Fontes.
- Arquivos JSON.
- Outros arquivos estáticos.

No Guess Game, o NGINX do frontend disponibiliza os arquivos produzidos durante o build do React.

O NGINX da documentação disponibiliza os arquivos gerados pelo MkDocs.

## 3.2. Proxy reverso

Um proxy reverso é um servidor que recebe requisições dos clientes e as encaminha para outros servidores internos.

O cliente não precisa conhecer diretamente o endereço do servidor de destino.

No Guess Game, o NGINX do frontend recebe uma requisição como:

```http
POST /create HTTP/1.1
Host: localhost:8080
Content-Type: application/json
```

Em seguida, encaminha a solicitação para:

```text
http://backend:5000/create
```

O backend processa a requisição e devolve a resposta ao NGINX, que a retorna ao navegador.

O NGINX não executa a lógica de criação do jogo. Essa responsabilidade pertence ao Flask.

## 3.3. Servidor virtual (`server`)

A diretiva `server` define um servidor HTTP dentro da configuração do NGINX.

Exemplo:

```nginx
server {
    listen 80;
    server_name localhost;
}
```

Nesse exemplo:

- `listen 80`: determina a porta de escuta.
- `server_name localhost`: define o nome do servidor.

No frontend, o servidor escuta na porta 80 e utiliza `localhost` como nome.

Na documentação, o servidor também escuta na porta 80, mas utiliza `server_name _;`, aceitando requisições destinadas a diferentes nomes de host.

## 3.4. Diretiva `location`

A diretiva `location` define como o NGINX deve tratar determinados caminhos de URL.

Exemplo:

```nginx
location /create {
    proxy_pass http://flask_backend;
}
```

Nesse caso, as requisições correspondentes ao caminho `/create` são encaminhadas para o upstream `flask_backend`.

Outro exemplo:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Nesse caso, o NGINX tenta localizar um arquivo ou diretório correspondente à URL e, se não encontrar, entrega o `index.html`.

A diretiva `location` é fundamental para separar o tratamento das requisições da API e dos arquivos do frontend.

## 3.5. Diretiva `proxy_pass`

A diretiva `proxy_pass` informa o destino para o qual uma requisição deve ser encaminhada.

Exemplo:

```nginx
proxy_pass http://flask_backend;
```

O destino `flask_backend` é definido em um bloco `upstream`.

O NGINX encaminha a requisição ao servidor configurado, preservando o método HTTP e o corpo da requisição.

## 3.6. Diretiva `upstream`

A diretiva `upstream` define um grupo de servidores que podem receber requisições encaminhadas pelo NGINX.

Exemplo:

```nginx
upstream flask_backend {
    zone flask_backend 64k;
    least_conn;
    server backend:5000 resolve;
}
```

O grupo declara o serviço `backend` na porta `5000`. Quando o serviço é escalado pelo Docker Compose, o DNS interno pode retornar os endereços IP das diferentes réplicas.

A opção `resolve` permite atualizar dinamicamente os endereços resolvidos, e `least_conn` seleciona a instância com menos conexões ativas. Assim, o balanceamento já faz parte da configuração atual, não sendo apenas uma possibilidade futura.

## 3.7. Diretiva `resolver`

A diretiva `resolver` informa qual servidor DNS será utilizado para resolver nomes de domínio ou serviços.

No Docker, os containers conectados a uma mesma rede podem utilizar os nomes dos serviços como endereços DNS.

O endereço utilizado na configuração do frontend é:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
```

O endereço `127.0.0.11` corresponde ao DNS interno disponibilizado pelo Docker em redes definidas pelo usuário. No projeto, esse DNS pode retornar mais de um endereço para `backend` quando o serviço possui múltiplas réplicas.

Os parâmetros adicionais indicam:

- `valid=10s`: define o tempo de validade dos resultados DNS.
- `ipv6=off`: desativa a consulta de registros IPv6 nesse resolver.

Assim, o NGINX pode resolver o nome `backend` para o endereço IP atual do container Flask.

Isso evita a necessidade de fixar manualmente o endereço IP do backend.

## 3.8. Diretiva `try_files`

A diretiva `try_files` verifica se determinado arquivo ou diretório existe.

Exemplo utilizado pelo frontend:

```nginx
try_files $uri $uri/ /index.html;
```

O NGINX tenta localizar:

1. Um arquivo correspondente ao caminho solicitado.
2. Um diretório correspondente ao caminho solicitado.
3. Caso não encontre, entrega `/index.html`.

Essa configuração é importante para aplicações React que utilizam rotas controladas pelo navegador.

Na documentação, o comportamento é diferente:

```nginx
try_files $uri $uri/ =404;
```

Se o recurso não existir, o NGINX retorna HTTP 404.

Isso evita que uma página inexistente da documentação seja apresentada como se fosse a página inicial do site.

---

# 4. Configuração do NGINX no frontend

O primeiro NGINX está integrado ao serviço `frontend`.

Ele disponibiliza os arquivos estáticos do React e encaminha as requisições da API para o Flask.

O arquivo de configuração é:

```text
frontend/default.conf
```

## 4.1. Configuração completa do frontend

A configuração utilizada pelo projeto é:

```nginx
# DNS interno disponibilizado pelo Docker Engine.
# A consulta periodica permite acompanhar IPs das replicas do servico backend.
resolver 127.0.0.11 valid=10s ipv6=off;

upstream flask_backend {
    # Zona compartilhada em memoria para permitir atualizacao dinamica
    # dos enderecos resolvidos pelo DNS do Docker.
    zone flask_backend 64k;

    # least_conn direciona novas requisicoes para o servidor com menos
    # conexoes ativas. O DNS do Compose pode retornar os IPs das replicas.
    least_conn;
    server backend:5000 resolve;
}

log_format backend_log
    '$remote_addr "$request" '
    'status=$status '
    'upstream=$upstream_addr '
    'upstream_status=$upstream_status';

server {
    listen 80;
    server_name localhost;
    access_log /var/log/nginx/backend_access.log backend_log;

    root /usr/share/nginx/html;
    index index.html;

    # Criacao de partidas
    location = /create {
        proxy_pass http://flask_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Envio de palpites
    location /guess/ {
        proxy_pass http://flask_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Healthcheck da API
    location = /health {
        proxy_pass http://flask_backend;
        proxy_set_header Host $host;
    }

    # Aplicacao React (rotas SPA)
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Essa é a configuração utilizada pelo frontend na execução com Docker
Compose. No Kubernetes, o ConfigMap do chart substitui esse arquivo.

Ela possui quatro partes principais:

1. Resolução DNS e declaração do upstream.
2. Configuração do servidor HTTP.
3. Encaminhamento das rotas da API.
4. Disponibilização do frontend React.

## 4.2. Resolução DNS do Docker

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
```

Essa diretiva permite ao NGINX resolver nomes de serviços utilizando o DNS interno do Docker.

O nome:

```text
backend
```

corresponde ao serviço Flask declarado no `docker-compose.yml`.

O NGINX não precisa conhecer o endereço IP do container.

Quando o Docker recria o container backend, o endereço IP pode mudar. A resolução dinâmica permite que o NGINX atualize o destino conforme os resultados DNS.

## 4.3. Declaração do upstream Flask

```nginx
upstream flask_backend {
    zone flask_backend 64k;
    least_conn;
    server backend:5000 resolve;
}
```

O bloco `upstream` declara o grupo de servidores utilizado pelo proxy reverso.

### `zone flask_backend 64k`

```nginx
zone flask_backend 64k;
```

Cria uma zona de memória compartilhada utilizada pelo grupo de servidores.

Ela permite que os workers do NGINX compartilhem informações sobre os servidores configurados.

Essa zona é necessária para a resolução dinâmica do servidor com `resolve` nessa configuração.

### `server backend:5000 resolve`

```nginx
server backend:5000 resolve;
```

Define o serviço de destino e permite que o NGINX atualize os endereços IP obtidos pelo DNS do Docker.

A configuração atual também utiliza:

```nginx
least_conn;
```

Essa diretiva seleciona o servidor com menos conexões ativas. Quando há empate, o NGINX utiliza seu método de seleção ponderado para desempatar.

O Docker Compose pode criar múltiplas instâncias com:

```powershell
docker compose up -d --scale backend=3
```

O serviço `backend` não possui `container_name` fixo, o que permite a criação dessas réplicas.

| Elemento | Significado |
|---|---|
| `backend` | Nome do serviço no Docker Compose |
| `5000` | Porta interna da aplicação Flask |
| `resolve` | Habilita a resolução dinâmica do nome do servidor |

O NGINX também registra o destino selecionado no arquivo `/var/log/nginx/backend_access.log`, por meio das variáveis `$upstream_addr` e `$upstream_status`. Isso permite verificar quais IPs receberam as requisições:

```powershell
docker compose exec frontend sh -c "grep 'upstream=' /var/log/nginx/backend_access.log | tail -n 40"
```

O nome `flask_backend` é utilizado posteriormente pelas diretivas `proxy_pass`.

Assim, as regras de encaminhamento não precisam repetir o endereço `backend:5000`.

## 4.4. Configuração do servidor HTTP

```nginx
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;
}
```

As diretivas possuem as seguintes funções:

| Diretiva | Função |
|---|---|
| `server` | Define um servidor virtual |
| `listen 80` | Recebe conexões na porta 80 |
| `server_name localhost` | Define o nome do servidor |
| `root` | Define o diretório dos arquivos estáticos |
| `index index.html` | Define o arquivo padrão |

O diretório:

```text
/usr/share/nginx/html
```

é o local para onde o Dockerfile copia os arquivos gerados pelo build do React.

## 4.5. Encaminhamento da rota `/create`

```nginx
location = /create {
    proxy_pass http://flask_backend;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

A expressão:

```nginx
location = /create
```

utiliza correspondência exata.

Isso significa que a regra corresponde ao caminho `/create`, e não a qualquer caminho que comece com esse texto.

Quando o navegador realiza uma chamada:

```http
POST /create HTTP/1.1
Host: localhost:8080
Content-Type: application/json
```

O NGINX encaminha a solicitação para:

```text
http://flask_backend/create
```

Como o `proxy_pass` não adiciona uma URI de substituição, o caminho original é preservado.

### Cabeçalhos encaminhados

O bloco também configura três cabeçalhos:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

| Cabeçalho | Finalidade |
|---|---|
| `Host` | Encaminha o host recebido pelo NGINX |
| `X-Real-IP` | Informa o endereço IP do cliente conectado |
| `X-Forwarded-For` | Mantém informações sobre os endereços IP envolvidos no encaminhamento |

Esses cabeçalhos permitem que o backend receba informações adicionais sobre a requisição original.

## 4.6. Encaminhamento da rota `/guess/`

```nginx
location /guess/ {
    proxy_pass http://flask_backend;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

Essa regra corresponde aos caminhos que utilizam o prefixo `/guess/`.

Exemplo:

```http
GET /guess/123 HTTP/1.1
```

O NGINX encaminha a requisição para:

```text
http://flask_backend/guess/123
```

O prefixo e o restante do caminho são preservados.

Essa rota é utilizada pelas operações de tentativa de adivinhação processadas pelo backend Flask.

Assim como na rota `/create`, são encaminhados os cabeçalhos `Host`, `X-Real-IP` e `X-Forwarded-For`.

## 4.7. Encaminhamento da rota `/health`

```nginx
location = /health {
    proxy_pass http://flask_backend;
}
```

A correspondência é exata.

Quando o NGINX recebe:

```http
GET /health HTTP/1.1
```

ele encaminha a solicitação para:

```text
http://flask_backend/health
```

A resposta é produzida pelo backend Flask.

Essa configuração permite acessar a verificação de saúde do backend utilizando a mesma origem do frontend.

Diferentemente das regras `/create` e `/guess/`, esse bloco não declara explicitamente os cabeçalhos adicionais `proxy_set_header`.

## 4.8. Disponibilização do frontend React

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Essa regra trata as requisições que não foram capturadas pelas regras específicas da API.

Ela permite disponibilizar os arquivos do React.

Por exemplo:

```text
/
 /static/js/main.js
 /static/css/main.css
 /favicon.ico
```

O NGINX tenta localizar os arquivos correspondentes no diretório:

```text
/usr/share/nginx/html
```

Se não encontrar um arquivo ou diretório correspondente, entrega:

```text
/index.html
```

Esse comportamento é importante porque o React utiliza rotas no navegador.

Por exemplo, o usuário pode acessar diretamente:

```text
http://localhost:8080/maker
```

O caminho `/maker` pode não corresponder a um arquivo físico no servidor.

Nesse caso, o NGINX entrega o `index.html`, e o React identifica a rota e apresenta o componente correspondente.

**Importante:** as regras específicas da API são declaradas antes do fallback do frontend. Dessa forma, as chamadas destinadas ao Flask não são tratadas como páginas React.

---

# 5. Configuração do NGINX na documentação

O segundo NGINX está integrado ao serviço `docs`.

Sua responsabilidade é disponibilizar os arquivos estáticos produzidos pelo MkDocs.

O arquivo de configuração é:

```text
docs/docs-nginx.conf
```

Diferentemente do NGINX do frontend, esse servidor não encaminha chamadas para a API Flask.

Ele funciona exclusivamente como servidor HTTP da documentação.

## 5.1. Configuração completa do NGINX da documentação

A configuração utilizada é:

```nginx
# ============================================================
# 1. CONFIGURAÇÃO DO SERVIDOR HTTP
# ============================================================

server {

    # --------------------------------------------------------
    # 1.1. PORTA DE ESCUTA
    # --------------------------------------------------------

    # O NGINX escuta na porta 80 dentro do container.
    # Essa porta será publicada no host pelo Docker Compose.
    listen 80;

    # --------------------------------------------------------
    # 1.2. NOME DO SERVIDOR
    # --------------------------------------------------------

    # Aceita requisições destinadas a qualquer hostname.
    # Em uma aplicação local, poderá ser acessado via localhost
    # ou pelo IP da máquina, dependendo da publicação de portas.
    server_name _;

    # --------------------------------------------------------
    # 1.3. DIRETÓRIO DA DOCUMENTAÇÃO
    # --------------------------------------------------------

    # Define o diretório onde o MkDocs gerou os arquivos estáticos.
    # O Dockerfile copia os arquivos para esse caminho.
    root /usr/share/nginx/html;

    # Define o arquivo padrão servido quando a URL aponta
    # para o diretório raiz ou para um diretório sem arquivo explícito.
    index index.html;

    # --------------------------------------------------------
    # 1.4. ROTEAMENTO DOS ARQUIVOS
    # --------------------------------------------------------

    # Configura o tratamento das requisições HTTP.
    location / {

        # Tenta localizar o recurso solicitado nesta ordem:
        #
        # 1. $uri
        #    Verifica se existe um arquivo com o caminho solicitado.
        #
        # 2. $uri/
        #    Verifica se existe um diretório correspondente.
        #
        # 3. =404
        #    Se o recurso não existir, retorna HTTP 404.
        #
        # Diferente de um frontend SPA, a documentação MkDocs
        # não deve redirecionar páginas inexistentes para index.html.
        try_files $uri $uri/ =404;
    }

    # --------------------------------------------------------
    # 1.5. LOGS
    # --------------------------------------------------------

    # Define o arquivo de log para requisições recebidas.
    access_log /var/log/nginx/access.log;

    # Define o arquivo de log para erros do servidor.
    error_log /var/log/nginx/error.log warn;
}
```

## 5.2. Porta de escuta

```nginx
listen 80;
```

O NGINX recebe conexões HTTP na porta 80 dentro do container.

No Docker Compose, essa porta é publicada na porta 8081 do host:

```yaml
ports:
  - "8081:80"
```

O usuário acessa:

```text
http://localhost:8081
```

## 5.3. Nome do servidor

```nginx
server_name _;
```

O caractere `_` é utilizado como nome convencional para um servidor padrão.

Nesse contexto, permite que o servidor receba requisições sem exigir um nome de domínio específico.

É adequado ao acesso local por `localhost` ou pelo endereço IP do host.

## 5.4. Diretório dos arquivos

```nginx
root /usr/share/nginx/html;
```

Define o diretório em que o NGINX procura os arquivos solicitados.

O Dockerfile da documentação copia os arquivos gerados pelo MkDocs para esse caminho.

A estrutura gerada pelo MkDocs inclui páginas HTML, arquivos CSS, JavaScript, imagens e outros recursos utilizados pelo site.

## 5.5. Arquivo padrão

```nginx
index index.html;
```

Define o arquivo apresentado quando o usuário acessa um diretório sem especificar um arquivo.

Por exemplo:

```text
http://localhost:8081/
```

O NGINX procura o arquivo:

```text
/usr/share/nginx/html/index.html
```

Esse arquivo corresponde à página inicial da documentação.

## 5.6. Roteamento dos arquivos

```nginx
location / {
    try_files $uri $uri/ =404;
}
```

Essa regra verifica se o arquivo ou diretório solicitado existe.

Se existir, o NGINX entrega o recurso.

Se não existir, retorna HTTP 404.

Essa configuração é diferente daquela utilizada pelo frontend.

No React, o fallback para `/index.html` é necessário para permitir que o roteador da aplicação controle as rotas.

Na documentação MkDocs, páginas são geradas como arquivos e diretórios estáticos. Portanto, uma página inexistente deve retornar 404, em vez de carregar a página inicial.

## 5.7. Logs

```nginx
access_log /var/log/nginx/backend_access.log backend_log;
error_log /var/log/nginx/error.log warn;
```

O `access_log` registra as requisições recebidas pelo servidor. No NGINX do frontend, o formato `backend_log` também registra `$upstream_addr` e `$upstream_status`, permitindo identificar a réplica Flask que recebeu cada chamada.

O `error_log` registra erros e mensagens operacionais, utilizando o nível `warn`.

Esses registros podem ser consultados pelos comandos do Docker:

```powershell
docker compose logs -f docs
```

---

# 6. Integração com Docker

## 6.1. Por que existem dois containers NGINX?

O projeto utiliza dois servidores NGINX porque existem duas aplicações web independentes:

1. A interface do Guess Game.
2. O site de documentação.

Cada uma possui seus próprios arquivos estáticos e sua própria configuração de servidor.

| Característica | Frontend | Docs |
|---|---|---|
| Serviço Compose | `frontend` | `docs` |
| Container | `guessgame-frontend` | `guessgame-docs` |
| Imagem final | `nginx:1.28-alpine` | `nginx:1.28-alpine` |
| Arquivo de configuração | `frontend/default.conf` | `docs/docs-nginx.conf` |
| Porta interna | 80 | 80 |
| Porta no host | 8080 | 8081 |
| Conteúdo servido | React | MkDocs |
| Proxy para Flask | Sim | Não |
| Fallback para `index.html` | Sim | Não |
| Diretório de conteúdo | `/usr/share/nginx/html` | `/usr/share/nginx/html` |

Os containers utilizam a mesma porta interna porque são processos isolados.

Não existe conflito entre eles: cada container possui sua própria interface de rede.

O conflito só aconteceria se tentássemos publicar ambos na mesma porta do host.

## 6.2. Dockerfile do frontend

O Dockerfile do frontend utiliza uma estratégia chamada *multi-stage build*.

A primeira etapa utiliza Node.js para instalar as dependências e gerar a versão de produção do React.

A segunda etapa utiliza NGINX para disponibilizar os arquivos gerados.

O Dockerfile real é:

```dockerfile
FROM node:18.17.0-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ARG REACT_APP_BACKEND_URL=""
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}
RUN npm run build
FROM nginx:1.28-alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /app/build /usr/share/nginx/html
COPY default.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Etapa 1 — Construção do React

```dockerfile
FROM node:18.17.0-alpine AS builder
```

Define a imagem Node.js utilizada na compilação.

O nome `builder` identifica essa etapa e permite referenciá-la posteriormente.

```dockerfile
WORKDIR /app
```

Define o diretório de trabalho.

```dockerfile
COPY package.json package-lock.json ./
```

Copia os arquivos de gerenciamento das dependências.

```dockerfile
RUN npm ci
```

Instala as dependências de acordo com o arquivo de lock.

```dockerfile
COPY . .
```

Copia os arquivos do frontend para o container.

```dockerfile
ARG REACT_APP_BACKEND_URL=""
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}
```

Define o argumento de build e o disponibiliza como variável de ambiente durante a construção.

```dockerfile
RUN npm run build
```

Executa o build de produção do React.

Os arquivos gerados ficam em:

```text
/app/build
```

### Etapa 2 — Servidor NGINX

```dockerfile
FROM nginx:1.28-alpine
```

Inicia a etapa final utilizando a imagem NGINX.

```dockerfile
RUN rm -rf /usr/share/nginx/html/*
```

Remove os arquivos padrão existentes no diretório de conteúdo do NGINX.

```dockerfile
COPY --from=builder /app/build /usr/share/nginx/html
```

Copia os arquivos gerados pelo React na primeira etapa para o diretório servido pelo NGINX.

```dockerfile
COPY default.conf /etc/nginx/conf.d/default.conf
```

Instala a configuração específica do projeto.

```dockerfile
EXPOSE 80
```

Documenta a porta interna utilizada pelo servidor HTTP.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

Inicia o NGINX em primeiro plano, mantendo o processo principal do container em execução.

## 6.3. Dockerfile da documentação

O Dockerfile da documentação também utiliza multi-stage build.

A primeira etapa utiliza Python e MkDocs para gerar o site.

A segunda etapa utiliza NGINX para disponibilizar os arquivos gerados.

O Dockerfile real é:

```dockerfile
FROM python:3.12-slim AS docs-builder
WORKDIR /app
COPY requirements.txt .
COPY docs/docs-requirements.txt .
RUN pip install --no-cache-dir \
    -r requirements.txt \
    -r docs-requirements.txt
COPY docs/mkdocs.yml ./mkdocs.yml
COPY docs/ ./docs/
COPY guess/ ./guess/
COPY repository/ ./repository/
RUN mkdocs build --clean

FROM nginx:1.28-alpine AS docs-server
RUN rm -rf /usr/share/nginx/html/*
COPY --from=docs-builder /app/site/ /usr/share/nginx/html/
COPY docs/docs-nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Etapa 1 — Construção da documentação

```dockerfile
FROM python:3.12-slim AS docs-builder
```

Define a imagem Python utilizada para executar o MkDocs.

```dockerfile
WORKDIR /app
```

Define o diretório de trabalho.

```dockerfile
COPY requirements.txt .
COPY docs/docs-requirements.txt .
```

Copia os arquivos de dependências do projeto e da documentação.

```dockerfile
RUN pip install --no-cache-dir \
    -r requirements.txt \
    -r docs-requirements.txt
```

Instala as dependências necessárias para executar o MkDocs e suas extensões.

```dockerfile
COPY docs/mkdocs.yml ./mkdocs.yml
COPY docs/ ./docs/
```

Copia a configuração e os arquivos da documentação.

```dockerfile
COPY guess/ ./guess/
COPY repository/ ./repository/
```

Copia os diretórios do código-fonte utilizados pela documentação, por exemplo, para exibição e análise de código.

```dockerfile
RUN mkdocs build --clean
```

Executa a construção do site.

O resultado é gerado em:

```text
/app/site/
```

### Etapa 2 — Servidor NGINX da documentação

```dockerfile
FROM nginx:1.28-alpine AS docs-server
```

Inicia a etapa final utilizando NGINX.

```dockerfile
RUN rm -rf /usr/share/nginx/html/*
```

Remove os arquivos padrão do NGINX.

```dockerfile
COPY --from=docs-builder /app/site/ /usr/share/nginx/html/
```

Copia os arquivos gerados pelo MkDocs para o diretório servido pelo NGINX.

```dockerfile
COPY docs/docs-nginx.conf /etc/nginx/conf.d/default.conf
```

Instala a configuração específica da documentação.

```dockerfile
EXPOSE 80
```

Documenta a porta HTTP interna.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

Inicia o NGINX em primeiro plano.

### Diferença entre os dois Dockerfiles

| Etapa | Frontend | Docs |
|---|---|---|
| Builder | Node.js | Python |
| Ferramenta de build | npm | MkDocs |
| Resultado | `/app/build` | `/app/site` |
| Servidor final | NGINX | NGINX |
| Diretório servido | `/usr/share/nginx/html` | `/usr/share/nginx/html` |
| Configuração NGINX | `frontend/default.conf` | `docs/docs-nginx.conf` |

A estratégia multi-stage evita que o ambiente completo de desenvolvimento seja incluído na imagem final.

O container final do frontend não precisa do Node.js para disponibilizar os arquivos já compilados.

Da mesma forma, o container final da documentação não precisa do Python nem do MkDocs para servir o site já gerado.

---

# 7. Integração com Docker Compose

## 7.1. Os quatro serviços do projeto

O arquivo `docker-compose.yml` coordena os quatro serviços:

| Serviço | Tecnologia | Responsabilidade |
|---|---|---|
| `database` | PostgreSQL 16 Alpine | Armazenamento dos dados |
| `backend` | Python e Flask | API e regras de negócio |
| `frontend` | React e NGINX | Interface e proxy reverso |
| `docs` | MkDocs e NGINX | Geração e disponibilização da documentação |

O Compose também define portas, redes, volumes, dependências e verificações de saúde.

## 7.2. Serviço frontend

A configuração do frontend utiliza:

```yaml
frontend:
  image: ${FRONTEND_IMAGE:-guessgame-frontend}:${FRONTEND_TAG:-1.0.0}

  build:
    context: ./frontend
    dockerfile: Dockerfile
    args:
      REACT_APP_BACKEND_URL: ""

  container_name: guessgame-frontend

  restart: unless-stopped

  ports:
    - "8080:80"

  depends_on:
    backend:
      condition: service_healthy

  healthcheck:
    test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1/ || exit 1"]
    interval: 10s
    timeout: 5s
    retries: 5

  networks:
    - guessgame-network
```

### Contexto de build

```yaml
build:
  context: ./frontend
  dockerfile: Dockerfile
```

O Docker utiliza a pasta `frontend` como contexto de construção.

O Dockerfile utilizado é:

```text
frontend/Dockerfile
```

Esse Dockerfile gera a aplicação React e prepara o NGINX.

### Publicação de portas

```yaml
ports:
  - "8080:80"
```

Publica a porta 80 do container na porta 8080 do computador host.

O fluxo é:

```text
HOST
localhost:8080
       |
       v
CONTAINER
frontend:80
       |
       v
NGINX
```

### Dependência do backend

```yaml
depends_on:
  backend:
    condition: service_healthy
```

Determina que o frontend aguarde o backend apresentar estado saudável antes de iniciar.

### Healthcheck

O healthcheck executa:

```bash
wget -q -O /dev/null http://127.0.0.1/
```

Essa verificação testa se o NGINX do frontend está respondendo na porta 80 dentro do próprio container.

### Rede

```yaml
networks:
  - guessgame-network
```

Conecta o frontend à rede personalizada utilizada pela aplicação principal.

Isso permite que o NGINX resolva o nome `backend` e encaminhe as chamadas para a API.

## 7.3. Serviço backend

A configuração do backend possui:

```yaml
backend:
  image: ${BACKEND_IMAGE:-guessgame-backend}:${BACKEND_TAG:-1.0.0}

  build:
    context: .
    dockerfile: backend/Dockerfile

  restart: unless-stopped

  expose:
    - "5000"

  depends_on:
    database:
      condition: service_healthy

  networks:
    - guessgame-network
```

O backend disponibiliza internamente a porta 5000.

A configuração `expose` não publica essa porta diretamente no host.

O frontend acessa o backend pela rede Docker utilizando:

```text
backend:5000
```

O backend depende do PostgreSQL e aguarda sua verificação de saúde.

## 7.4. Serviço database

O PostgreSQL é declarado diretamente no Compose utilizando a imagem:

```text
${POSTGRES_IMAGE:-postgres:16-alpine}
```

Sua porta interna é:

```text
5432
```

O backend utiliza o nome do serviço `database` para realizar a conexão.

A comunicação é:

```text
backend
   |
   v
database:5432
   |
   v
PostgreSQL
```

O serviço utiliza o volume nomeado `postgres_data` para preservar os dados.

## 7.5. Serviço docs

A configuração do serviço de documentação é:

```yaml
docs:
  image: ${DOCS_IMAGE:-guessgame-docs}:${DOCS_TAG:-1.0.0}

  build:
    context: .
    dockerfile: ./docs/Dockerfile

  container_name: guessgame-docs

  restart: unless-stopped

  ports:
    - "8081:80"

  healthcheck:
    test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1/ || exit 1"]
    interval: 30s
    timeout: 5s
    retries: 3
    start_period: 10s
```

### Contexto de build

```yaml
build:
  context: .
  dockerfile: ./docs/Dockerfile
```

O contexto de build é a raiz do projeto.

Isso é necessário porque o Dockerfile precisa acessar:

- `requirements.txt`
- `docs/docs-requirements.txt`
- `docs/mkdocs.yml`
- `docs/`
- `guess/`
- `repository/`

### Nome do container

```yaml
container_name: guessgame-docs
```

Define o nome fixo do container.

### Política de reinicialização

```yaml
restart: unless-stopped
```

Define que o container deverá ser reiniciado automaticamente, exceto quando tiver sido parado manualmente.

### Publicação da porta

```yaml
ports:
  - "8081:80"
```

Publica a porta interna 80 na porta 8081 do host.

O acesso é realizado por:

```text
http://localhost:8081
```

### Rede do serviço docs

Diferentemente dos serviços `database`, `backend` e `frontend`, o serviço `docs` não declara explicitamente a rede personalizada `guessgame-network`.

Por isso, ele utiliza a rede padrão criada pelo Docker Compose para o projeto.

O serviço possui healthcheck HTTP próprio, mas não declara `depends_on` nem a rede personalizada `guessgame-network`. Por isso, utiliza a rede padrão do Compose e pode ser construído e iniciado independentemente do backend e do banco de dados.

## 7.6. Comparação das redes

| Serviço | Rede personalizada `guessgame-network` |
|---|---|
| `database` | Sim |
| `backend` | Sim |
| `frontend` | Sim |
| `docs` | Não declarada (usa a rede padrão do Compose) |

A rede personalizada permite a comunicação entre os três serviços da aplicação principal.

O serviço `docs` funciona de forma independente e não precisa acessar o PostgreSQL nem o Flask.

---

# 8. Fluxo completo de uma requisição da aplicação

Vamos acompanhar uma chamada do frontend até o backend.

Considere que o usuário deseja criar um jogo.

## 8.1. Primeira etapa — Navegador

O usuário acessa:

```text
http://localhost:8080
```

O navegador envia uma requisição HTTP ao host.

## 8.2. Segunda etapa — Docker

O Docker recebe a conexão na porta 8080 e encaminha para a porta 80 do container frontend.

```text
localhost:8080
      |
      v
frontend:80
```

## 8.3. Terceira etapa — NGINX

O NGINX recebe a solicitação e identifica o caminho solicitado.

Para a página inicial:

```text
/
```

A regra:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

permite entregar o arquivo `index.html`.

O navegador então carrega a aplicação React.

## 8.4. Quarta etapa — Chamada da API

Quando o usuário inicia um jogo, o React realiza uma chamada à API.

Exemplo ilustrativo:

```typescript
fetch("/create", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    password: "testpassword"
  })
});
```

O navegador solicita:

```text
POST http://localhost:8080/create
```

## 8.5. Quinta etapa — Proxy reverso

O NGINX identifica:

```nginx
location = /create {
    proxy_pass http://flask_backend;
}
```

A requisição é encaminhada para:

```text
backend:5000/create
```

O NGINX preserva o método HTTP, o caminho e o corpo da requisição.

## 8.6. Sexta etapa — Flask

O backend recebe a requisição e executa a rota correspondente.

A aplicação Flask processa os dados e executa a lógica responsável pela criação do jogo.

## 8.7. Sétima etapa — Persistência

Quando necessário, o backend utiliza a camada de repositório para acessar o mecanismo de persistência configurado.

No ambiente Docker Compose atual, o banco configurado é PostgreSQL.

O fluxo é:

```text
Flask
  |
  v
Repository
  |
  v
PostgreSQL
```

## 8.8. Oitava etapa — Resposta

A resposta percorre o caminho inverso:

```text
PostgreSQL
    |
    v
Flask
    |
    v
NGINX
    |
    v
Navegador
```

O React recebe a resposta e atualiza a interface.

---

# 9. Mapeamento das rotas no NGINX

O NGINX do frontend possui três regras específicas de encaminhamento para o backend e uma regra de fallback para o React.

| Caminho | Tipo de correspondência | Destino | Responsabilidade |
|---|---|---|---|
| `/create` | Exata (`=`) | `backend:5000` | Criação de jogos |
| `/guess/` | Prefixo | `backend:5000` | Operações de tentativa |
| `/health` | Exata (`=`) | `backend:5000` | Verificação de saúde |
| `/` | Prefixo geral | Arquivos React | Interface e rotas do frontend |

É importante observar a diferença entre:

```nginx
location = /create
```

e:

```nginx
location /guess/
```

A primeira utiliza correspondência exata.

A segunda utiliza correspondência por prefixo.

Além disso, as rotas `/create` e `/health` não são equivalentes a `/create/` e `/health/`, pois foram declaradas com correspondência exata.

O caminho completo é preservado porque o `proxy_pass` utiliza o upstream sem uma URI de substituição.

---

# 10. Comandos para administrar o NGINX

Os comandos abaixo devem ser executados no diretório raiz do projeto, onde está o arquivo `docker-compose.yml`.

## 10.1. Iniciar os serviços

Construir as imagens e iniciar os quatro serviços:

```powershell
docker compose up -d --build
```

## 10.2. Verificar os containers

```powershell
docker compose ps
```

Os containers relacionados ao NGINX são:

```text
guessgame-frontend
guessgame-docs
```

## 10.3. Consultar os logs do frontend

```powershell
docker compose logs -f frontend
```

Esse comando permite acompanhar os logs do NGINX responsável pela aplicação React.

## 10.4. Consultar os logs da documentação

```powershell
docker compose logs -f docs
```

Esse comando permite acompanhar os logs do NGINX responsável pelo site MkDocs.

## 10.5. Validar a configuração do frontend

```powershell
docker compose exec frontend nginx -t
```

O comando testa a sintaxe da configuração do NGINX dentro do container.

Se a configuração estiver correta, o NGINX informará que a sintaxe está válida e que o teste foi bem-sucedido.

## 10.6. Exibir a configuração carregada pelo frontend

```powershell
docker compose exec frontend nginx -T
```

O comando testa e exibe a configuração completa carregada pelo NGINX.

É útil para verificar se o arquivo `frontend/default.conf` foi copiado corretamente durante a construção da imagem.

## 10.7. Validar a configuração da documentação

```powershell
docker compose exec docs nginx -t
```

Esse comando valida a configuração do NGINX da documentação.

## 10.8. Exibir a configuração da documentação

```powershell
docker compose exec docs nginx -T
```

Permite verificar o conteúdo de configuração efetivamente carregado pelo servidor.

## 10.9. Recarregar o NGINX do frontend

Após uma alteração de configuração, execute:

```powershell
docker compose exec frontend nginx -t
```

Se o teste for aprovado:

```powershell
docker compose exec frontend nginx -s reload
```

## 10.10. Recarregar o NGINX da documentação

Para validar a configuração:

```powershell
docker compose exec docs nginx -t
```

Depois:

```powershell
docker compose exec docs nginx -s reload
```

**Atenção:** os arquivos de configuração são copiados para as imagens durante o build. Se a alteração foi feita no arquivo original do computador e não existe um bind mount configurado para ele, será necessário reconstruir o serviço para incorporar a nova versão.

Reconstruir o frontend:

```powershell
docker compose up -d --build frontend
```

Reconstruir a documentação:

```powershell
docker compose up -d --build docs
```

## 10.11. Encerrar os serviços

```powershell
docker compose down
```

Esse comando encerra e remove os containers e as redes criadas pelo Compose.

O volume nomeado do PostgreSQL é preservado por padrão.

---

# 11. Testando a integração

## 11.1. Testar o frontend

Acesse:

```text
http://localhost:8080
```

A interface do Guess Game deverá ser carregada.

Esse teste verifica a publicação da porta e a entrega dos arquivos estáticos pelo NGINX do frontend.

## 11.2. Testar a documentação

Acesse:

```text
http://localhost:8081
```

A página inicial da documentação deverá ser apresentada.

Esse teste verifica a publicação da porta e a entrega dos arquivos estáticos gerados pelo MkDocs.

## 11.3. Testar o endpoint de saúde

No PowerShell:

```powershell
Invoke-WebRequest http://localhost:8080/health
```

A requisição chega ao NGINX do frontend e é encaminhada para o Flask.

Um retorno bem-sucedido indica que a rota de saúde do backend respondeu corretamente.

## 11.4. Testar a criação do jogo

```powershell
$body = @{
    password = "testpassword"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:8080/create" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

O teste utiliza a porta pública do frontend.

O caminho percorrido será:

```text
PowerShell
    |
    v
localhost:8080
    |
    v
NGINX
    |
    v
backend:5000
    |
    v
Flask /create
```

O retorno esperado deve respeitar o contrato definido pela API.

## 11.5. Testar a conectividade direta com o backend

Também é possível testar o backend a partir do container frontend.

Por exemplo:

```powershell
docker compose exec frontend wget -qO- http://backend:5000/health
```

Esse comando utiliza o nome DNS interno do serviço Docker.

Ele não passa pela porta publicada no host nem pelo roteamento de proxy do NGINX.

O objetivo é verificar a conectividade entre os containers.

**Observação:** esse teste depende da disponibilidade do `wget` na imagem utilizada.

## 11.6. Testar uma página inexistente da documentação

Para verificar o comportamento da configuração `try_files`, solicite um caminho inexistente:

```powershell
Invoke-WebRequest `
    -Uri "http://localhost:8081/pagina-inexistente" `
    -SkipHttpErrorCheck
```

A configuração do NGINX da documentação utiliza:

```nginx
try_files $uri $uri/ =404;
```

Portanto, um recurso inexistente deve resultar em HTTP 404.

---

# 12. NGINX nativo no Windows versus NGINX no Docker

Durante o desenvolvimento, é importante diferenciar o ambiente de estudos do ambiente efetivamente utilizado pela aplicação.

| Característica | NGINX Windows | NGINX no Guess Game |
|---|---|---|
| Ambiente | Windows | Container Linux |
| Executável | `nginx.exe` | `nginx` |
| Configuração principal | `conf/nginx.conf` | `/etc/nginx/nginx.conf` |
| Configuração do frontend | Arquivo local | `/etc/nginx/conf.d/default.conf` |
| Configuração da documentação | Arquivo local, se configurado | `/etc/nginx/conf.d/default.conf` |
| Porta interna | 80, por padrão | 80 |
| Porta de acesso frontend | Depende da configuração | 8080 |
| Porta de acesso docs | Depende da configuração | 8081 |
| Inicialização | `.\nginx.exe` | Docker Compose |
| Reinicialização da configuração | `nginx.exe -s reload` | `nginx -s reload` |
| Resolução de serviços | DNS ou configuração local | DNS interno Docker |
| Backend | Endereço configurado manualmente | `backend:5000` |

A instalação nativa é útil para estudar o funcionamento do NGINX e testar diretivas.

Já as imagens NGINX dentro dos containers são as utilizadas pela arquitetura de execução do Guess Game.

---

# 13. Troubleshooting — Problemas comuns

## 13.1. Erro 502 Bad Gateway no frontend

Esse erro indica que o NGINX não conseguiu obter uma resposta válida do backend.

Verifique:

1. Se o container backend está em execução.
2. Se o Flask está escutando na porta 5000.
3. Se o backend está conectado à rede `guessgame-network`.
4. Se o nome `backend` corresponde ao serviço declarado no Compose.
5. Se o DNS interno do Docker está resolvendo o serviço.

Comandos:

```powershell
docker compose ps
docker compose logs backend
docker compose logs frontend
```

Também é possível testar a conectividade:

```powershell
docker compose exec frontend wget -qO- http://backend:5000/health
```

## 13.2. Erro 404 ao atualizar uma rota React

Se a página inicial funciona, mas uma rota interna do React retorna 404 ao ser acessada diretamente, verifique:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Essa regra é responsável pelo fallback da aplicação SPA.

## 13.3. Erro de resolução DNS

Se o NGINX não conseguir resolver:

```text
backend
```

verifique:

- Se os containers estão conectados à mesma rede.
- Se o serviço está corretamente declarado no Compose.
- Se o DNS interno está configurado.
- Se a configuração do `upstream` é compatível com a versão do NGINX utilizada.

No projeto, a configuração utiliza:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;

upstream flask_backend {
    zone flask_backend 64k;
    least_conn;
    server backend:5000 resolve;
}
```

## 13.4. Alterações no `default.conf` não são aplicadas

O arquivo de configuração do frontend é copiado durante a construção da imagem.

Alterar somente o arquivo no Windows não altera automaticamente o arquivo dentro do container.

Reconstrua a imagem:

```powershell
docker compose up -d --build frontend
```

Para a documentação:

```powershell
docker compose up -d --build docs
```

## 13.5. Erro 404 na documentação

Se a página inicial funciona, mas uma página interna retorna 404, verifique:

1. Se o arquivo foi gerado pelo MkDocs.
2. Se o caminho solicitado corresponde à estrutura do site.
3. Se a configuração `root` aponta para `/usr/share/nginx/html`.
4. Se o Dockerfile copiou corretamente `/app/site/`.
5. Se a regra `try_files` está configurada corretamente.

Para consultar os arquivos dentro do container:

```powershell
docker compose exec docs ls -la /usr/share/nginx/html
```

## 13.6. Erro de configuração do NGINX

Para verificar a sintaxe:

```powershell
docker compose exec frontend nginx -t
```

Ou:

```powershell
docker compose exec docs nginx -t
```

Para consultar a configuração carregada:

```powershell
docker compose exec frontend nginx -T
```

Ou:

```powershell
docker compose exec docs nginx -T
```

## 13.7. Porta já está em utilização

Se o Docker não conseguir publicar a porta 8080 ou 8081, pode existir outro processo utilizando a mesma porta.

No PowerShell:

```powershell
netstat -ano | findstr :8080
```

Para verificar a porta da documentação:

```powershell
netstat -ano | findstr :8081
```

O último número apresentado corresponde ao PID do processo.

Para identificar o processo:

```powershell
Get-Process -Id NUMERO_PID
```

É possível encerrar o processo responsável, se apropriado, ou alterar a porta publicada no Compose.

## 13.8. Erro de CORS

Quando o React utiliza chamadas relativas, como:

```typescript
fetch("/create")
```

e o acesso é realizado pela mesma origem:

```text
http://localhost:8080
```

a chamada passa pelo NGINX e chega ao Flask sem mudar a origem percebida pelo navegador.

Isso normalmente elimina a necessidade de CORS para esse fluxo específico.

Se o frontend chamar diretamente:

```text
http://localhost:5000/create
```

a origem será diferente e será necessário avaliar a configuração de CORS no backend.

---

# 14. Boas práticas aplicadas ao projeto

A arquitetura do Guess Game utiliza algumas práticas importantes:

1. **Separação de responsabilidades:** React, Flask, PostgreSQL e documentação são organizados em serviços independentes.
2. **Ponto único de entrada para o frontend:** o navegador acessa a aplicação pela porta 8080.
3. **Proxy reverso:** as chamadas da API são encaminhadas internamente ao Flask.
4. **Servidor separado para documentação:** o site MkDocs é disponibilizado pela porta 8081.
5. **DNS do Docker:** o backend é localizado pelo nome do serviço, sem depender de IP fixo.
6. **Isolamento de portas:** a porta 5000 do Flask não precisa ser publicada diretamente no host.
7. **Multi-stage build:** Node.js e Python são utilizados nas etapas de construção, enquanto NGINX é utilizado nas imagens finais.
8. **Fallback SPA:** o React consegue resolver rotas internas mesmo em acessos diretos.
9. **Tratamento de 404 na documentação:** páginas inexistentes retornam erro HTTP 404.
10. **Configuração versionada:** as regras dos dois servidores NGINX ficam no repositório.

## 14.1. Diferença entre os dois servidores

É importante não confundir as responsabilidades:

| Responsabilidade | NGINX frontend | NGINX docs |
|---|---|---|
| Servir arquivos estáticos | Sim | Sim |
| Servir React | Sim | Não |
| Servir MkDocs | Não | Sim |
| Encaminhar requisições para Flask | Sim | Não |
| Utilizar `upstream` | Sim | Não |
| Utilizar `resolver` Docker | Sim | Não |
| Fallback para `index.html` | Sim | Não |
| Retornar 404 para arquivos inexistentes | Conforme o tratamento do frontend | Sim |

---

# 15. Conclusão

No Guess Game, o NGINX exerce duas funções distintas.

O primeiro servidor NGINX está integrado ao frontend. Ele disponibiliza os arquivos estáticos do React e atua como proxy reverso, encaminhando as chamadas da API para o Flask.

O segundo servidor NGINX está integrado ao serviço de documentação. Ele disponibiliza os arquivos estáticos gerados pelo MkDocs.

A arquitetura utiliza quatro serviços coordenados pelo Docker Compose:

```text
                 DOCKER COMPOSE
                        |
        +---------------+---------------+
        |               |               |
        v               v               v
    DATABASE          BACKEND          DOCS
    PostgreSQL        Flask            MkDocs
        |               |               |
        |               v               v
        |            FRONTEND       NGINX
        |            React +        Documentação
        |            NGINX              |
        |               |               |
        v               v               v
   Persistência     localhost:8080  localhost:8081
```

Cada tecnologia possui uma responsabilidade específica:

- **React:** interface e interação com o usuário.
- **NGINX do frontend:** servidor web e proxy reverso.
- **Flask:** API e regras de negócio.
- **PostgreSQL:** persistência dos dados.
- **MkDocs:** geração da documentação.
- **NGINX da documentação:** disponibilização do site de documentação.
- **Docker:** empacotamento e execução dos serviços.
- **Docker Compose:** orquestração dos containers e das redes.

Essa separação facilita a manutenção, permite reconstruir cada serviço individualmente e mantém a arquitetura organizada.

---

# 16. Referências oficiais

### NGINX

- [NGINX — Documentação oficial](https://nginx.org/en/docs/)
- [NGINX — Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
- [NGINX — Reverse Proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [NGINX — Upstream Module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [NGINX — Core Module](https://nginx.org/en/docs/ngx_core_module.html)

### Docker

- [Docker — Networking](https://docs.docker.com/engine/network/)
- [Docker Compose — Services](https://docs.docker.com/reference/compose-file/services/)
- [Docker Compose — Networks](https://docs.docker.com/reference/compose-file/networks/)
- [Docker — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

### React

- [React — Documentação oficial](https://react.dev/)