# Docker: conceitos e principais comandos

!!! note "Docker Compose e Kubernetes são ambientes distintos"
    Os conceitos de imagens e containers também ajudam a entender o k3d.
    Os comandos `docker compose` desta página, porém, atuam na implantação
    Compose, não nos Pods do Guess Game instalados pelo Helm. Use
    [kubectl](../kubernetes/kubectl.md) e o
    [roteiro Kubernetes](../kubernetes/kubernetes.md) para o cluster.
    Confira o contexto antes de qualquer operação e não remova volumes com
    dados que precise preservar.

## 1. Introdução ao Docker

O **Docker** é uma plataforma de virtualização baseada em containers que permite empacotar aplicações e suas dependências em ambientes isolados e reproduzíveis.

Com ele, é possível executar aplicações sem precisar instalar manualmente todas as ferramentas e dependências diretamente no sistema operacional do computador.

O projeto Guess Game utiliza diferentes tecnologias:

- Python para executar o backend Flask.
- React e Node.js para construir o frontend.
- NGINX para disponibilizar a interface e encaminhar as requisições à API.
- PostgreSQL para armazenar os dados.
- MkDocs para gerar a documentação do projeto.

Sem Docker, seria necessário configurar manualmente cada uma dessas tecnologias no computador.

Com Docker, cada componente pode ser executado em seu próprio container, com as configurações e dependências necessárias.

### 1.1. O que é um container?

Um container é uma unidade isolada de execução que contém uma aplicação e os recursos necessários para executá-la.

Diferentemente de uma máquina virtual tradicional, o container não precisa carregar um sistema operacional completo. Ele compartilha o kernel do sistema operacional do ambiente onde o Docker está sendo executado.

Isso proporciona:

- Menor consumo de recursos.
- Inicialização mais rápida.
- Isolamento entre aplicações.
- Facilidade de distribuição.
- Reprodutibilidade dos ambientes.

No contexto do Guess Game, o PostgreSQL, o backend Flask, o frontend React com NGINX e o servidor da documentação são executados em containers independentes.

### 1.2. Docker Engine

O Docker Engine é o componente responsável por construir e executar containers.

Ele possui três componentes principais:

| Componente | Responsabilidade |
|---|---|
| Docker Daemon (`dockerd`) | Gerencia imagens, containers, redes e volumes |
| Docker CLI | Interface de linha de comando utilizada pelo usuário |
| Docker API | Permite que ferramentas e clientes se comuniquem com o Docker Daemon |

Quando executamos um comando como:

```powershell
docker ps
```

O Docker CLI envia uma solicitação ao Docker Daemon, que consulta os containers existentes e retorna os resultados.

No Windows, o Docker Desktop normalmente utiliza o WSL 2 para executar o ambiente Linux necessário aos containers Linux.

### 1.3. Instalação para o Guess Game

No Windows, instale e inicie o
[Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)
com containers Linux. Para usar uma distribuição WSL, habilite sua integração
nas configurações do Docker Desktop. No Ubuntu nativo ou na OVA, consulte a
[instalação do Docker Engine](https://docs.docker.com/engine/install/ubuntu/)
e do [plugin Compose](https://docs.docker.com/compose/install/linux/).
Verifique instalações existentes antes de alterá-las.

O [guia do usuário](../guia_do_usuario.md#11-configurar-as-ferramentas)
reúne a preparação de Docker, Git, k3d, kubectl e Helm para Windows e
Linux/WSL. Docker executa os nós do k3d; Compose é usado para servir a
documentação, separadamente do chart.

Para verificar se o Docker está funcionando:

```powershell
docker version
docker info
docker compose version
```

O primeiro comando deve mostrar cliente e servidor Docker. O segundo apresenta
informações gerais; o terceiro confirma que o Compose está disponível.

---

## 2. Conceitos fundamentais

Antes de trabalhar com os comandos, é importante entender os principais componentes da arquitetura Docker.

### 2.1. Dockerfile

O `Dockerfile` é um arquivo de configuração utilizado para construir uma imagem Docker.

Ele descreve, passo a passo, como preparar o ambiente necessário para executar determinada aplicação.

Entre suas responsabilidades estão:

- Definir a imagem-base.
- Configurar o diretório de trabalho.
- Instalar dependências.
- Copiar arquivos da aplicação.
- Definir variáveis de ambiente.
- Configurar portas.
- Determinar o comando de inicialização.

Cada instrução do Dockerfile participa do processo de construção da imagem.

#### Principais instruções

| Instrução | Finalidade |
|---|---|
| `FROM` | Define a imagem-base |
| `WORKDIR` | Define o diretório de trabalho |
| `COPY` | Copia arquivos do contexto de build para a imagem |
| `ADD` | Copia arquivos e oferece funcionalidades adicionais |
| `RUN` | Executa comandos durante a construção da imagem |
| `ENV` | Define variáveis de ambiente |
| `EXPOSE` | Documenta a porta utilizada pela aplicação |
| `CMD` | Define o comando padrão de inicialização |
| `ENTRYPOINT` | Define o executável principal do container |
| `ARG` | Define argumentos disponíveis durante o build |
| `USER` | Define o usuário utilizado na execução |
| `VOLUME` | Declara um ponto de montagem para dados persistentes |

É importante diferenciar `RUN`, `CMD` e `ENTRYPOINT`:

- `RUN`: executa durante a construção da imagem.
- `CMD`: define o comando padrão executado quando o container inicia.
- `ENTRYPOINT`: define o processo principal do container.

### 2.2. Docker Image

Uma imagem Docker é um pacote que contém os arquivos, bibliotecas, dependências e configurações necessários para executar uma aplicação.

Ela funciona como um modelo para criar containers.

O fluxo é:

```text
Dockerfile
    |
    v
docker build
    |
    v
Imagem Docker
    |
    v
docker run
    |
    v
Container em execução
```

Uma imagem pode ser utilizada para criar vários containers.

As imagens são compostas por camadas. O Docker reutiliza camadas que não foram modificadas, o que pode acelerar a construção de novas versões.

### 2.3. Docker Image Repository

Um Image Repository é um repositório utilizado para armazenar e distribuir imagens Docker.

O exemplo mais conhecido é o Docker Hub.

É possível encontrar imagens oficiais de tecnologias como:

- Python.
- PostgreSQL.
- Node.js.
- NGINX.

Exemplo:

```powershell
docker pull python:3.12-slim
```

Esse comando baixa a imagem Python 3.12 slim do registro configurado, normalmente o Docker Hub.

A identificação de uma imagem geralmente segue o formato:

```text
nome-do-repositorio:tag
```

Exemplos:

```text
python:3.12-slim
postgres:16-alpine
nginx:1.28-alpine
node:18.17.0-alpine
```

**Atenção:** o termo Repository também pode ter outros significados no desenvolvimento de software:

| Conceito | Significado |
|---|---|
| Git Repository | Repositório que armazena o código-fonte e seu histórico |
| Docker Image Repository | Repositório que armazena imagens Docker |
| Pasta `repository/` do Guess Game | Camada de acesso e persistência de dados do backend |

Esses conceitos não devem ser confundidos.

### 2.4. Container

O container é a instância executável de uma imagem Docker.

Quando executamos:

```powershell
docker run nginx:1.28-alpine
```

O Docker utiliza a imagem para criar e iniciar um container.

Cada container possui:

- Identificador.
- Nome.
- Estado de execução.
- Configurações de rede.
- Sistema de arquivos próprio.
- Processo principal.

Os containers são efêmeros por padrão: alterações realizadas apenas em seu sistema de arquivos podem ser perdidas quando ele é removido.

Para preservar dados, utilizamos volumes ou outros mecanismos de persistência.

### 2.5. Docker Compose

O Docker Compose é uma ferramenta utilizada para definir e gerenciar aplicações compostas por múltiplos containers.

Sua configuração é normalmente declarada em um arquivo:

```text
docker-compose.yml
```

Nesse arquivo, são declarados os serviços, imagens, builds, redes, volumes, portas, variáveis de ambiente e dependências.

No Guess Game, o Docker Compose permite inicializar toda a infraestrutura com um único comando.

O projeto possui quatro serviços:

| Serviço | Tecnologia | Responsabilidade |
|---|---|---|
| `database` | PostgreSQL 16 Alpine | Armazenamento dos dados |
| `backend` | Python e Flask | API e regras de negócio |
| `frontend` | React e NGINX | Interface da aplicação e encaminhamento das requisições |
| `docs` | MkDocs e NGINX | Geração e disponibilização da documentação |

#### Diferença entre Docker e Docker Compose

| Docker | Docker Compose |
|---|---|
| Plataforma e conjunto de ferramentas para containers | Ferramenta para definir e gerenciar aplicações multicontainer |
| Pode executar containers individualmente | Coordena vários serviços |
| Utiliza comandos como `docker run` | Utiliza comandos como `docker compose up` |
| Pode construir imagens com `docker build` | Pode construir imagens a partir dos serviços declarados |

### 2.6. Volumes

Volumes são mecanismos utilizados para armazenar dados fora do ciclo de vida dos containers.

Eles permitem preservar informações mesmo quando um container é removido ou recriado.

No Guess Game, o PostgreSQL utiliza o volume `postgres_data`.

Exemplo simplificado:

```yaml
services:
  database:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Nesse exemplo:

- `postgres_data` é o volume gerenciado pelo Docker.
- `/var/lib/postgresql/data` é o diretório de dados do PostgreSQL dentro do container.

O volume permite preservar os dados do banco durante a recriação do container.

#### Tipos de montagem

| Tipo | Descrição |
|---|---|
| Volume nomeado | Gerenciado pelo Docker e identificado por um nome |
| Bind mount | Associa um diretório ou arquivo do host ao container |
| tmpfs | Armazena dados temporariamente em memória |

### 2.7. Redes Docker

As redes Docker permitem a comunicação entre containers.

No Guess Game, os serviços `database`, `backend` e `frontend` estão conectados à rede personalizada `guessgame-network`.

O serviço `docs` não declara essa rede no Compose e, portanto, utiliza a rede padrão criada pelo Docker Compose para o projeto.

Dentro de uma mesma rede, os containers podem se comunicar utilizando os nomes dos serviços como endereços DNS.

Por exemplo:

```text
backend -> database:5432
frontend -> backend:5000
```

O uso dos nomes dos serviços evita a necessidade de configurar manualmente os endereços IP dos containers.

### 2.8. Portas e publicação de portas

As portas permitem que aplicações disponibilizadas dentro de containers sejam acessadas por outros serviços ou pelo computador host.

No Docker Compose, a configuração `ports` publica uma porta do container no host.

Exemplo:

```yaml
ports:
  - "8080:80"
```

A sintaxe é:

```text
PORTA_HOST:PORTA_CONTAINER
```

No exemplo:

- `8080`: porta utilizada no computador host.
- `80`: porta utilizada dentro do container.

Já a configuração `expose` documenta uma porta interna disponibilizada pelo serviço, sem publicá-la diretamente no host.

No Guess Game:

| Serviço | Porta interna | Porta no host | Acesso |
|---|---:|---:|---|
| `database` | 5432 | Não publicada | Comunicação interna |
| `backend` | 5000 | Não publicada | Comunicação interna |
| `frontend` | 80 | 8080 | `http://localhost:8080` |
| `docs` | 80 | 8081 | `http://localhost:8081` |

O backend disponibiliza a porta 5000 internamente por meio de `expose`. O NGINX do frontend encaminha as requisições para a API.

### 2.9. Variáveis de ambiente

Variáveis de ambiente permitem configurar uma aplicação sem precisar alterar diretamente seu código.

No Docker Compose, podem ser declaradas na seção `environment`.

No Guess Game, o PostgreSQL recebe as seguintes configurações:

```yaml
environment:
  POSTGRES_DB: guessgame
  POSTGRES_USER: guessuser
  POSTGRES_PASSWORD: guesspassword
```

O backend recebe as configurações de conexão com o banco:

```yaml
environment:
  FLASK_DB_TYPE: postgres
  FLASK_DB_NAME: guessgame
  FLASK_DB_USER: guessuser
  FLASK_DB_PASSWORD: guesspassword
  FLASK_DB_HOST: database
```

O host utilizado pelo backend é `database`, que corresponde ao nome do serviço PostgreSQL no Compose.

O frontend recebe o argumento de build `REACT_APP_BACKEND_URL` com valor vazio, permitindo que as chamadas utilizem o encaminhamento configurado no NGINX.

**Atenção:** as credenciais apresentadas são as configurações existentes no arquivo Compose do projeto. Em ambientes de produção, senhas não devem ficar expostas diretamente no arquivo de configuração.

---

## 3. Arquitetura Docker do Guess Game

O projeto utiliza Docker Compose para construir e executar quatro serviços independentes.

### 3.1. Estrutura dos arquivos Docker

A estrutura relacionada à infraestrutura Docker é:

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
│   └── default.conf
│
└── docs/
    ├── Dockerfile
    ├── docs-nginx.conf
    ├── docs-requirements.txt
    └── mkdocs.yml
```

Cada Dockerfile possui uma finalidade específica:

| Arquivo | Responsabilidade |
|---|---|
| `backend/Dockerfile` | Construir a imagem da API Flask |
| `frontend/Dockerfile` | Construir o React e disponibilizar os arquivos pelo NGINX |
| `docs/Dockerfile` | Gerar a documentação com MkDocs e disponibilizá-la pelo NGINX |
| `docker-compose.yml` | Definir e coordenar os quatro serviços |

### 3.2. Funcionamento da arquitetura

O fluxo de inicialização é coordenado pelo Docker Compose.

```text
                  DOCKER COMPOSE
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
    DATABASE           BACKEND          DOCS
    PostgreSQL         Flask            MkDocs + NGINX
        |                |                |
        |                v                |
        |             FRONTEND            |
        |             React + NGINX       |
        |                |                |
        v                v                v
  Banco de dados    localhost:8080   localhost:8081
```

A inicialização respeita as dependências configuradas:

1. O PostgreSQL é iniciado e passa por uma verificação de saúde.
2. O backend aguarda o PostgreSQL apresentar estado saudável.
3. O frontend aguarda o backend apresentar estado saudável.
4. O serviço de documentação é independente dessas dependências.

A documentação é construída durante o build de sua imagem e disponibilizada por um container NGINX.

### 3.3. Integração entre os serviços

A comunicação entre os serviços ocorre da seguinte forma:

| Origem | Destino | Comunicação |
|---|---|---|
| Backend | Database | PostgreSQL em `database:5432` |
| Frontend | Backend | API Flask em `backend:5000`, por encaminhamento do NGINX |
| Usuário | Frontend | HTTP em `localhost:8080` |
| Usuário | Docs | HTTP em `localhost:8081` |

O frontend não precisa acessar diretamente a porta 5000 do host. As requisições são encaminhadas pelo NGINX, conforme as regras definidas em `frontend/default.conf`.

O serviço `docs` disponibiliza a documentação separadamente, por meio de seu próprio NGINX.

---

## 4. Principais comandos Docker

Os comandos a seguir permitem administrar imagens, containers, volumes e redes individualmente.

### 4.1. Verificar instalação e funcionamento

Verificar a versão do Docker:

```powershell
docker --version
```

Verificar a versão do Docker Compose:

```powershell
docker compose version
```

Exibir informações gerais:

```powershell
docker info
```

Consultar informações do cliente e do servidor:

```powershell
docker version
```

### 4.2. Comandos para imagens

Listar imagens disponíveis:

```powershell
docker images
```

Baixar uma imagem:

```powershell
docker pull postgres:16-alpine
```

Construir uma imagem:

```powershell
docker build -t minha-imagem:1.0 .
```

Remover uma imagem:

```powershell
docker rmi nome-da-imagem
```

Remover imagens não utilizadas:

```powershell
docker image prune
```

Inspecionar uma imagem:

```powershell
docker image inspect postgres:16-alpine
```

Consultar o histórico de construção de uma imagem:

```powershell
docker history nome-da-imagem
```

### 4.3. Comandos para containers

Listar containers em execução:

```powershell
docker ps
```

Listar todos os containers, inclusive os parados:

```powershell
docker ps -a
```

Iniciar um container parado:

```powershell
docker start nome-ou-id
```

Parar um container:

```powershell
docker stop nome-ou-id
```

Reiniciar um container:

```powershell
docker restart nome-ou-id
```

Remover um container parado:

```powershell
docker rm nome-ou-id
```

Forçar a remoção de um container:

```powershell
docker rm -f nome-ou-id
```

Consultar os logs:

```powershell
docker logs nome-ou-id
```

Acompanhar os logs em tempo real:

```powershell
docker logs -f nome-ou-id
```

Inspecionar um container:

```powershell
docker inspect nome-ou-id
```

Monitorar o consumo de recursos:

```powershell
docker stats
```

Consultar os processos executados dentro do container:

```powershell
docker top nome-ou-id
```

### 4.4. Executar comandos dentro de containers

O comando `docker exec` permite executar comandos em um container que já está em execução.

Sintaxe:

```powershell
docker exec [OPÇÕES] CONTAINER COMANDO
```

Abrir um terminal interativo:

```powershell
docker exec -it nome-do-container sh
```

Executar um comando sem abrir um terminal interativo:

```powershell
docker exec nome-do-container comando
```

Abrir um terminal utilizando o usuário root:

```powershell
docker exec -u root -it nome-do-container sh
```

O parâmetro `-it` permite interagir com o terminal do container.

### 4.5. Comandos para volumes

Listar volumes:

```powershell
docker volume ls
```

Inspecionar o volume do PostgreSQL:

```powershell
docker volume inspect postgres_data
```

Criar um volume:

```powershell
docker volume create meu_volume
```

Remover um volume:

```powershell
docker volume rm meu_volume
```

Remover volumes não utilizados:

```powershell
docker volume prune
```

**Atenção:** não remova o volume `postgres_data` sem ter certeza de que os dados podem ser descartados.

### 4.6. Comandos para redes

Listar redes:

```powershell
docker network ls
```

Inspecionar a rede personalizada do projeto:

```powershell
docker network inspect guessgame-network
```

Criar uma rede:

```powershell
docker network create minha-rede
```

Remover uma rede:

```powershell
docker network rm minha-rede
```

Conectar um container a uma rede:

```powershell
docker network connect minha-rede nome-do-container
```

Desconectar um container de uma rede:

```powershell
docker network disconnect minha-rede nome-do-container
```

---

## 5. Principais comandos Docker Compose

Os comandos a seguir devem ser executados no diretório raiz do projeto, onde está localizado o arquivo `docker-compose.yml`.

O Docker Compose identifica automaticamente o arquivo de configuração padrão.

### 5.1. Construir e iniciar os serviços

Construir as imagens e iniciar todos os serviços em segundo plano:

```powershell
docker compose up -d --build
```

O parâmetro `-d` executa os containers em segundo plano.

O parâmetro `--build` solicita a construção das imagens antes da inicialização.

Esse comando considera os quatro serviços:

- `database`
- `backend`
- `frontend`
- `docs`

### 5.2. Iniciar os serviços sem reconstruir as imagens

```powershell
docker compose up -d
```

Utilize esse comando quando as imagens já estiverem construídas e não houver necessidade de reconstruí-las.

### 5.3. Parar os serviços

```powershell
docker compose stop
```

Interrompe os containers sem removê-los.

Os dados armazenados no volume do PostgreSQL são preservados.

### 5.4. Iniciar serviços parados

```powershell
docker compose start
```

Inicia novamente os containers que foram parados anteriormente.

### 5.5. Reiniciar os serviços

```powershell
docker compose restart
```

Reinicia os containers dos serviços.

### 5.6. Remover containers e redes

```powershell
docker compose down
```

Esse comando:

- Para os containers.
- Remove os containers.
- Remove as redes criadas pelo Compose.

Os volumes nomeados não são removidos por padrão.

### 5.7. Remover também os volumes

```powershell
docker compose down -v
```

Esse comando remove também os volumes nomeados declarados no Compose.

No Guess Game, isso significa que o volume `postgres_data` será removido e os dados persistidos do PostgreSQL serão perdidos.

**Atenção:** utilize esse comando somente quando realmente desejar apagar os dados do banco.

### 5.8. Consultar os serviços

Listar os serviços e seus estados:

```powershell
docker compose ps
```

Listar também os containers parados:

```powershell
docker compose ps -a
```

Consultar os processos em execução nos containers:

```powershell
docker compose top
```

### 5.9. Consultar os logs

Consultar os logs de todos os serviços:

```powershell
docker compose logs
```

Acompanhar os logs em tempo real:

```powershell
docker compose logs -f
```

Consultar os logs de um serviço específico:

```powershell
docker compose logs -f database
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f docs
```

O parâmetro `-f` acompanha continuamente as novas mensagens.

Para interromper a visualização, pressione `Ctrl + C`. Isso não encerra os containers.

### 5.10. Executar comandos em serviços

O comando `docker compose exec` permite executar comandos dentro de um serviço em execução.

Sintaxe:

```powershell
docker compose exec SERVICO COMANDO
```

Abrir o terminal do backend:

```powershell
docker compose exec backend sh
```

Abrir o terminal do frontend:

```powershell
docker compose exec frontend sh
```

Abrir o terminal do serviço de documentação:

```powershell
docker compose exec docs sh
```

Abrir o terminal do banco de dados:

```powershell
docker compose exec database sh
```

Consultar a versão do Python no backend:

```powershell
docker compose exec backend python --version
```

Acessar o PostgreSQL:

```powershell
docker compose exec database psql -U guessuser -d guessgame
```

O usuário e o banco utilizados nesse comando correspondem às variáveis configuradas no serviço `database` do Compose.

### 5.11. Reconstruir um serviço específico

Reconstruir e iniciar somente o backend:

```powershell
docker compose up -d --build backend
```

Reconstruir e iniciar somente o frontend:

```powershell
docker compose up -d --build frontend
```

Reconstruir e iniciar somente a documentação:

```powershell
docker compose up -d --build docs
```

O serviço `database` utiliza a imagem `postgres:16-alpine`, declarada diretamente no Compose. Não possui Dockerfile próprio.

### 5.12. Validar o arquivo Compose

Validar e exibir a configuração interpretada pelo Docker Compose:

```powershell
docker compose config
```

Esse comando ajuda a identificar erros de sintaxe, problemas de configuração e inconsistências no arquivo.

---

## 6. Exemplos práticos utilizando o Guess Game

Nesta seção são apresentados comandos aplicados diretamente à estrutura do projeto.

### 6.1. Acessar a pasta do projeto

Antes de executar os comandos, entre no diretório raiz onde está o `docker-compose.yml`.

No PowerShell:

```powershell
cd "C:\caminho\para\Kubernetes_guess_game"
```

Confirme se o arquivo está presente:

```powershell
Get-ChildItem
```

O arquivo `docker-compose.yml` deve aparecer na listagem.

### 6.2. Construir e iniciar a aplicação

Para construir as imagens e iniciar os quatro serviços:

```powershell
docker compose up -d --build
```

O Docker Compose construirá as imagens dos serviços que utilizam Dockerfiles e utilizará a imagem declarada para o PostgreSQL.

Após a execução, a aplicação poderá ser acessada por:

| Serviço | Endereço |
|---|---|
| Frontend | `http://localhost:8080` |
| Documentação | `http://localhost:8081` |

O PostgreSQL e o backend não possuem portas publicadas diretamente no host.

### 6.3. Entender o mapeamento das portas

O mapeamento configurado no projeto é:

```text
FRONTEND
Host:      localhost:8080
               |
               v
Container: frontend:80
               |
               v
             NGINX
               |
               v
          backend:5000


DOCUMENTAÇÃO
Host:      localhost:8081
               |
               v
Container: docs:80
               |
               v
             NGINX
               |
               v
          Arquivos MkDocs


BANCO DE DADOS
Container: database:5432
```

A porta 8080 permite acessar a aplicação web. A porta 8081 permite acessar a documentação.

A comunicação entre o frontend e o backend ocorre internamente, por meio do encaminhamento configurado no NGINX.

### 6.4. Verificar os containers em execução

```powershell
docker compose ps
```

Os serviços com `container_name` fixo utilizam os nomes abaixo. O serviço `backend` não define um nome fixo, pois precisa permitir múltiplas réplicas:

| Serviço | Nome do container |
|---|---|
| `database` | `guessgame-database` |
| `backend` | Nome gerado pelo Compose, por exemplo `projeto-backend-1` |
| `frontend` | `guessgame-frontend` |
| `docs` | `guessgame-docs` |

O estado dos containers pode ser consultado nessa listagem. Para ver as instâncias do backend, utilize `docker compose ps backend`.

Os quatro serviços (`database`, `backend`, `frontend` e `docs`) possuem verificações de saúde configuradas no Compose.

### 6.5. Consultar os logs do backend

```powershell
docker compose logs -f backend
```

Esse comando permite acompanhar as mensagens geradas pela aplicação Flask.

É útil para investigar:

- Erros durante a inicialização.
- Problemas de conexão com o banco.
- Erros durante o processamento das requisições.
- Exceções da aplicação.

### 6.6. Consultar os logs do PostgreSQL

```powershell
docker compose logs -f database
```

Esse comando permite acompanhar as mensagens do PostgreSQL.

É útil para verificar:

- Inicialização do banco.
- Criação do banco configurado.
- Problemas de autenticação.
- Falhas de conexão.
- Problemas relacionados à persistência.

### 6.7. Consultar os logs do frontend

```powershell
docker compose logs -f frontend
```

Esse comando permite acompanhar as mensagens do container NGINX responsável por disponibilizar a aplicação React.

### 6.8. Consultar os logs da documentação

```powershell
docker compose logs -f docs
```

Esse comando permite acompanhar as mensagens do NGINX que disponibiliza os arquivos gerados pelo MkDocs.

Caso o build da documentação falhe, o comando `docker compose up -d --build docs` também permite acompanhar a reconstrução e identificar erros durante o processo.

### 6.9. Testar o acesso à aplicação

Com os containers em execução, abra:

```text
http://localhost:8080
```

Esse endereço disponibiliza a interface do Guess Game.

A documentação pode ser acessada em:

```text
http://localhost:8081
```

Também é possível testar o acesso pelo PowerShell:

```powershell
Invoke-WebRequest -Uri "http://localhost:8080"
```

Para testar a documentação:

```powershell
Invoke-WebRequest -Uri "http://localhost:8081"
```

### 6.10. Acessar o container do backend

Para abrir um terminal dentro do container:

```powershell
docker compose exec backend sh
```

Dentro do container, é possível executar:

```sh
python --version
```

Para sair:

```sh
exit
```

### 6.11. Acessar o container do frontend

```powershell
docker compose exec frontend sh
```

O container do frontend utiliza NGINX para disponibilizar os arquivos estáticos da aplicação React.

Para sair:

```sh
exit
```

### 6.12. Acessar o container da documentação

```powershell
docker compose exec docs sh
```

O container disponibiliza os arquivos estáticos gerados durante a construção da documentação.

Para sair:

```sh
exit
```

### 6.13. Validar a configuração do NGINX do frontend

Para verificar a sintaxe da configuração do NGINX:

```powershell
docker compose exec frontend nginx -t
```

Se a configuração estiver correta, o NGINX apresentará uma mensagem indicando que a sintaxe está válida.

Para recarregar a configuração:

```powershell
docker compose exec frontend nginx -s reload
```

Se o arquivo de configuração foi alterado durante o desenvolvimento e está incorporado à imagem, reconstrua o serviço:

```powershell
docker compose up -d --build frontend
```

### 6.14. Acessar o PostgreSQL

Para abrir o terminal interativo do PostgreSQL:

```powershell
docker compose exec database psql -U guessuser -d guessgame
```

O comando utiliza:

| Parâmetro | Significado |
|---|---|
| `database` | Nome do serviço PostgreSQL no Compose |
| `psql` | Cliente de linha de comando do PostgreSQL |
| `-U guessuser` | Usuário configurado no banco |
| `-d guessgame` | Banco de dados utilizado |

Dentro do `psql`, alguns comandos úteis são:

Listar os bancos de dados:

```sql
\l
```

Listar as tabelas:

```sql
\dt
```

Consultar a estrutura de uma tabela:

```sql
\d nome_da_tabela
```

Executar uma consulta SQL:

```sql
SELECT * FROM nome_da_tabela;
```

Sair do PostgreSQL:

```sql
\q
```

**Importante:** o usuário configurado no projeto é `guessuser`. Portanto, não utilize `-U postgres` nos exemplos de acesso ao banco deste projeto.

---

## 7. Construção individual das imagens

O Docker Compose já realiza a construção das imagens necessárias. Entretanto, também é possível construir cada imagem individualmente utilizando `docker build`.

Os comandos abaixo devem ser executados na raiz do projeto.

### 7.1. Construir a imagem do backend

```powershell
docker build `
    -t guessgame-backend:1.0 `
    -f backend/Dockerfile .
```

Explicação:

- `docker build`: inicia a construção da imagem.
- `-t guessgame-backend:1.0`: define o nome e a tag da imagem.
- `-f backend/Dockerfile`: informa o caminho do Dockerfile.
- `.`: define a raiz do projeto como contexto de build.

### 7.2. Construir a imagem do frontend

O contexto de build do frontend é o diretório `frontend`.

```powershell
docker build `
    -t guessgame-frontend:1.0 `
    -f frontend/Dockerfile frontend
```

Nesse comando:

- `-t`: define o nome da imagem.
- `-f`: indica o Dockerfile.
- `frontend`: define o contexto de build.

### 7.3. Construir a imagem da documentação

O Dockerfile da documentação utiliza a raiz do projeto como contexto de build, pois precisa acessar os diretórios `docs/`, `guess/` e `repository/`.

```powershell
docker build `
    -t guessgame-docs:1.0 `
    -f docs/Dockerfile .
```

### 7.4. Listar as imagens construídas

```powershell
docker images
```

A listagem permite verificar as imagens disponíveis localmente.

**Observação:** a construção individual das imagens não substitui a configuração do Docker Compose. Para iniciar os serviços com as redes, volumes e dependências definidas no projeto, utilize `docker compose up`.

---

## 8. Diagnóstico e solução de problemas

Esta seção apresenta comandos úteis para investigar problemas durante a execução do projeto.

### 8.1. Docker não está iniciado

Se aparecer uma mensagem indicando que não foi possível conectar ao Docker Daemon, verifique se o Docker Desktop está iniciado.

Execute:

```powershell
docker version
```

Se o servidor não estiver disponível, abra o Docker Desktop e aguarde sua inicialização.

### 8.2. Porta já está em utilização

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

### 8.3. Container não inicia

Consulte o estado dos serviços:

```powershell
docker compose ps -a
```

Consulte os logs do serviço com problema:

```powershell
docker compose logs backend
```

Para os demais serviços, substitua `backend` pelo nome correspondente:

```powershell
docker compose logs database
docker compose logs frontend
docker compose logs docs
```

Os logs normalmente apresentam informações sobre erros de inicialização, dependências ausentes ou configurações inválidas.

### 8.4. Problemas de comunicação entre containers

Verifique as redes disponíveis:

```powershell
docker network ls
```

Inspecione a rede personalizada:

```powershell
docker network inspect guessgame-network
```

No projeto, a rede `guessgame-network` conecta o PostgreSQL, o backend e o frontend.

O serviço `docs` utiliza a rede padrão do projeto, pois não declara a rede personalizada no Compose.

Lembre-se de que:

- O backend acessa o PostgreSQL por `database:5432`.
- O frontend acessa o backend por `backend:5000`, por meio do NGINX.
- `localhost` dentro de um container representa o próprio container, e não outro serviço.

### 8.5. Alterações no código não aparecem

Quando arquivos são incorporados à imagem durante o build, alterações realizadas no código-fonte podem exigir a reconstrução da imagem.

Reconstruir o backend:

```powershell
docker compose up -d --build backend
```

Reconstruir o frontend:

```powershell
docker compose up -d --build frontend
```

Reconstruir a documentação:

```powershell
docker compose up -d --build docs
```

Se houver alterações no `docker-compose.yml`, valide a configuração:

```powershell
docker compose config
```

Depois, recrie os serviços conforme necessário:

```powershell
docker compose up -d --build
```

### 8.6. Limpeza de recursos

Para remover containers parados que não são mais utilizados:

```powershell
docker container prune
```

Para remover imagens não utilizadas:

```powershell
docker image prune
```

Para remover redes não utilizadas:

```powershell
docker network prune
```

Para remover volumes não utilizados:

```powershell
docker volume prune
```

**Atenção:** comandos de limpeza podem remover recursos que não estão sendo utilizados no momento. Verifique os recursos antes de executar essas operações.

---

## 9. Referência rápida de comandos

| Objetivo | Comando |
|---|---|
| Verificar versão do Docker | `docker --version` |
| Verificar versão do Compose | `docker compose version` |
| Listar imagens | `docker images` |
| Listar containers ativos | `docker ps` |
| Listar todos os containers | `docker ps -a` |
| Construir uma imagem | `docker build -t nome:tag .` |
| Baixar uma imagem | `docker pull imagem:tag` |
| Iniciar container | `docker start container` |
| Parar container | `docker stop container` |
| Remover container | `docker rm container` |
| Ver logs | `docker logs -f container` |
| Executar comando no container | `docker exec -it container sh` |
| Listar volumes | `docker volume ls` |
| Listar redes | `docker network ls` |
| Iniciar projeto | `docker compose up -d` |
| Construir e iniciar | `docker compose up -d --build` |
| Parar projeto | `docker compose stop` |
| Reiniciar projeto | `docker compose restart` |
| Remover containers e redes | `docker compose down` |
| Remover containers, redes e volumes | `docker compose down -v` |
| Ver serviços | `docker compose ps` |
| Ver logs de todos os serviços | `docker compose logs -f` |
| Ver logs de um serviço | `docker compose logs -f serviço` |
| Executar comando em um serviço | `docker compose exec serviço comando` |
| Reconstruir backend | `docker compose up -d --build backend` |
| Reconstruir frontend | `docker compose up -d --build frontend` |
| Reconstruir documentação | `docker compose up -d --build docs` |
| Validar Compose | `docker compose config` |
| Acessar PostgreSQL | `docker compose exec database psql -U guessuser -d guessgame` |

---

## 10. Fluxo recomendado de trabalho no Guess Game

Durante o desenvolvimento, é possível utilizar o seguinte fluxo:

### 10.1. Inicializar o projeto

Na raiz do projeto:

```powershell
docker compose up -d --build
```

Esse comando constrói as imagens necessárias e inicia os quatro serviços.

### 10.2. Verificar os containers

```powershell
docker compose ps
```

Verifique se os serviços foram iniciados corretamente.

### 10.3. Consultar os logs

```powershell
docker compose logs -f
```

Se algum serviço apresentar erro, consulte seus logs individualmente.

### 10.4. Acessar a aplicação

Frontend:

```text
http://localhost:8080
```

Documentação:

```text
http://localhost:8081
```

### 10.5. Reconstruir somente o serviço alterado

Se houver alteração no backend:

```powershell
docker compose up -d --build backend
```

Se houver alteração no frontend:

```powershell
docker compose up -d --build frontend
```

Se houver alteração na documentação:

```powershell
docker compose up -d --build docs
```

### 10.6. Encerrar o ambiente

Para parar e remover os containers e as redes:

```powershell
docker compose down
```

Esse comando preserva o volume nomeado do PostgreSQL.

## 11. Comandos de validação da infraestrutura

Os comandos a seguir foram utilizados para verificar os serviços, as réplicas, a API e a persistência do banco no projeto Guess Game.

### 11.1. Verificar serviços e réplicas

```powershell
docker compose ps
docker compose ps backend
```

### 11.2. Escalar o backend

```powershell
docker compose up -d --scale backend=3
```

O Compose cria tres containers para o servico `backend`. Para conferir a quantidade e o estado das réplicas, utilize `docker compose ps backend`.

### 11.3. Testar a API através do NGINX

```powershell
Invoke-RestMethod http://localhost:8080/health
```

A requisição passa pelo NGINX do frontend e e encaminhada ao upstream Flask. Para inspecionar a configuração ativa e os destinos registrados nos logs:

```powershell
docker compose exec frontend nginx -T
docker compose logs --tail=100 frontend
```

### 11.4. Verificar a persistência do PostgreSQL

```powershell
# Consulta a quantidade de partidas armazenadas.
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"

# Reinicia somente o banco e verifica seu healthcheck.
docker compose restart database
docker compose ps database

# Repete a consulta para comparar os registros.
docker compose exec database psql -U guessuser -d guessgame -c "SELECT COUNT(*) AS total_partidas FROM game;"
```

No teste documentado, a consulta retornou oito partidas antes e depois do reinício, com o container PostgreSQL novamente em estado `healthy`. Não utilize `docker compose down -v` durante esse teste: a opção `-v` remove os volumes do projeto.

### 11.5. Inspecionar a política de reinicialização

```powershell
$backendId = (docker compose ps -q backend | Select-Object -First 1).Trim()
docker inspect $backendId --format 'Status={{.State.Status}} | Restart={{.HostConfig.RestartPolicy.Name}} | RestartCount={{.RestartCount}}'
```

`RestartCount` informa quantas vezes o container foi reiniciado. Para testar a política, e necessário provocar a terminacao do processo principal em ambiente de desenvolvimento; executar `docker stop` e observar o container parado nao comprova a reinicialização automatica.

---

## 12. Considerações finais

O Docker permite padronizar os ambientes de execução das aplicações, enquanto o Docker Compose facilita a administração de projetos compostos por vários serviços.

No Guess Game, os quatro serviços são coordenados pelo arquivo `docker-compose.yml`:

- `database`: armazena os dados no PostgreSQL.
- `backend`: disponibiliza a API Flask e as regras de negócio.
- `frontend`: disponibiliza a interface React por meio do NGINX.
- `docs`: disponibiliza a documentação gerada pelo MkDocs por meio do NGINX.

Com os comandos apresentados, é possível construir imagens, iniciar e parar containers, consultar logs, acessar os serviços, administrar volumes e redes e investigar problemas de execução.

O comando mais utilizado durante o desenvolvimento será:

```powershell
docker compose up -d --build
```

Ele constrói as imagens necessárias e inicia a infraestrutura definida no projeto.

Para encerrar o ambiente sem apagar os dados persistidos:

```powershell
docker compose down
```

Essa combinação permite manter um fluxo de desenvolvimento organizado, reproduzível e alinhado à arquitetura Docker implementada no Guess Game.
