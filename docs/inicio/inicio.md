# Visão Geral do Projeto — Guess Game

## 1. Apresentação

O **Guess Word Game**, também chamado de Guess Game, é uma aplicação web de adivinhação de palavras desenvolvida com Python e Flask no backend e React com TypeScript no frontend.

O objetivo do jogo é permitir que um jogador crie uma partida definindo uma palavra ou sequência secreta. Após a criação, a aplicação gera um identificador único (`game_id`), que pode ser compartilhado com outro jogador.

O segundo jogador utiliza esse identificador para acessar a partida e tentar descobrir a palavra secreta.

A cada tentativa incorreta, o sistema informa a quantidade de letras que estão nas posições corretas e a quantidade de letras que pertencem à palavra secreta, mas aparecem em posições diferentes.

O projeto disponibiliza o Guess Game em Kubernetes com k3d e Helm. O frontend,
backend e PostgreSQL compõem a aplicação; a documentação MkDocs é servida
separadamente em um container NGINX.

Além da aplicação, o repositório contém testes automatizados e uma documentação técnica desenvolvida com MkDocs.

## 2. Objetivos do projeto

O projeto tem como objetivo implementar uma aplicação web organizada em componentes independentes, permitindo separar as responsabilidades de interface, processamento, persistência e infraestrutura.

Entre os principais objetivos estão:

- Disponibilizar uma interface web para criação e participação em partidas.
- Implementar uma API REST utilizando Flask.
- Separar as regras do jogo da camada de persistência.
- Permitir diferentes mecanismos de armazenamento.
- Utilizar React e TypeScript para desenvolver a interface.
- Distribuir a aplicação em containers Kubernetes.
- Orquestrar a aplicação com k3d, Helm e HPA no backend.
- Disponibilizar a interface e a API por meio do NGINX.
- Documentar a arquitetura, o código e os procedimentos de utilização.
- Organizar testes automatizados para o backend e frontend.

## 3. Funcionalidades

A aplicação possui as seguintes funcionalidades:

- **Criação de partidas:** permite informar uma senha para iniciar um novo jogo.
- **Geração de identificador:** cada partida recebe um identificador aleatório de oito caracteres (`game_id`).
- **Compartilhamento de partidas:** o identificador permite que outro jogador participe da partida.
- **Envio de palpites:** permite informar uma tentativa de descobrir a senha secreta.
- **Validação de tentativas:** verifica se o palpite possui o mesmo tamanho da senha e compara seus caracteres.
- **Feedback das tentativas:** informa quantas letras estão nas posições corretas e quantas estão presentes na senha, mas em posições diferentes.
- **Identificação de acerto:** quando o jogador informa a senha correta, o sistema retorna a mensagem `Correct`.
- **Persistência:** utiliza uma camada de repositórios para armazenar e recuperar os dados das partidas.

## 4. Como funciona o jogo

O funcionamento é dividido em duas etapas principais.

### 4.1. Criação de uma partida

O jogador responsável por criar a partida acessa a página **Maker** e informa a senha que deverá ser descoberta.

Ao enviar o formulário:

1. O frontend obtém a senha informada pelo jogador.
2. Uma requisição HTTP POST é enviada ao endpoint `/create`.
3. O backend recebe a senha por meio de um objeto JSON.
4. A senha é codificada utilizando Base64.
5. A aplicação gera um identificador aleatório de oito caracteres.
6. Os dados da partida são armazenados pelo repositório configurado.
7. O backend retorna o `game_id` ao frontend.
8. O identificador é apresentado na interface para que possa ser compartilhado.

Exemplo de requisição:

```http
POST /create
Content-Type: application/json
```

Corpo JSON:

```json
{
    "password": "senha123"
}
```

Exemplo de resposta:

```json
{
    "game_id": "aB12cD34"
}
```

O identificador apresentado é ilustrativo. O valor real é gerado aleatoriamente pela aplicação.

**Importante:** Base64 é um mecanismo de codificação, não de criptografia. Portanto, não deve ser considerado uma forma segura de proteger senhas em aplicações de produção.

### 4.2. Adivinhação da palavra

O jogador que recebeu o identificador acessa a página **Breaker**.

Nessa tela, deve informar:

- **Game ID:** identificador da partida criada anteriormente.
- **Your Guess:** palavra ou sequência de caracteres que deseja testar.

Ao enviar o formulário:

1. O frontend envia o identificador da partida na URL da requisição.
2. O palpite é enviado no corpo da requisição em formato JSON.
3. O backend recupera os dados da partida utilizando o identificador.
4. A senha armazenada é decodificada de Base64.
5. A classe `Guess` realiza a comparação entre o palpite e a senha secreta.
6. O resultado é devolvido ao frontend e apresentado na interface.

Exemplo de requisição:

```http
POST /guess/aB12cD34
Content-Type: application/json
```

Corpo JSON:

```json
{
    "guess": "palpite"
}
```

### 4.3. Sistema de feedback

A lógica de comparação está implementada na classe `Guess`, localizada no módulo `guess/discover.py`.

A comparação considera dois tipos de correspondência:

- **Letras na posição correta:** caracteres que correspondem à senha secreta e ocupam exatamente a mesma posição.
- **Letras na posição incorreta:** caracteres que existem na senha secreta, mas aparecem em posições diferentes no palpite.

O sistema também verifica se o palpite possui o mesmo tamanho da senha secreta.

Exemplos de resultados produzidos pela aplicação:

| Situação | Resultado |
|---|---|
| Palpite menor que a senha | `Incorrect. Guess is too short` |
| Palpite maior que a senha | `Incorrect. Guess is too long` |
| Palpite incorreto com o tamanho correto | Mensagem indicando as quantidades de letras nas posições corretas e incorretas |
| Palpite correto | `Correct` |
| Partida não encontrada em repositórios que sinalizam a ausência por `KeyError` | `Game not found` |

A comparação é realizada primeiro pelas posições corretas e depois pelas letras presentes em posições diferentes, evitando contar novamente uma letra já considerada como correspondência na posição correta.

## 5. Arquitetura da aplicação

O projeto está organizado em componentes com responsabilidades distintas.

### 5.1. Visão geral

| Componente | Responsabilidade |
|---|---|
| Frontend | Interface React e interação com os jogadores |
| Backend | API Flask e regras de processamento |
| Guess | Lógica de comparação entre senha e palpite |
| Repository | Abstração dos mecanismos de persistência |
| PostgreSQL | Armazenamento das partidas no cluster |
| NGINX | Disponibilização do frontend e encaminhamento das requisições da API |
| Kubernetes / k3d | Orquestração da aplicação |
| Helm / HPA | Instalação do chart e autoscaling do backend |
| MkDocs | Geração e disponibilização da documentação técnica |

### 5.2. Fluxo de comunicação

O navegador acessa o frontend disponibilizado pelo NGINX. A interface React realiza as requisições HTTP para a API Flask, que processa as operações e acessa o repositório configurado.

```mermaid
flowchart TD
    A["Usuário"] --> B["Navegador"]
    B --> C["NGINX - Frontend"]
    C --> D["Aplicação React"]
    D --> E["Requisições HTTP"]
    E --> C
    C --> F["API Flask"]
    F --> G["Regras do jogo - Guess"]
    F --> H["Repository"]
    H --> I["Banco de dados"]
```

No Kubernetes, o navegador usa um port-forward para o Service `frontend`.
O ConfigMap do chart configura o NGINX para encaminhar a API ao Service
`backend:5000`; o backend acessa `database:5432` por Services e DNS do
cluster. O PVC fornece armazenamento ao banco e o HPA ajusta as réplicas do
backend. Veja o [diagrama Kubernetes](arquitetura.md#arquitetura-kubernetes-do-guess-game).

### 5.3. Endpoints principais

A API disponibiliza as seguintes rotas:

| Método | Endpoint | Responsabilidade |
|---|---|---|
| POST | `/create` | Criar uma partida |
| POST | `/guess/<game_id>` | Enviar e avaliar um palpite |
| GET | `/health` | Verificar a disponibilidade do backend |

O endpoint `/health` permite verificar a disponibilidade do backend.

A descrição detalhada dos endpoints está disponível na seção de documentação da API.

## 6. Tecnologias utilizadas

### 6.1. Backend

O backend é responsável por receber as requisições HTTP, executar as regras do jogo e realizar as operações de persistência.

Principais tecnologias:

- **Python:** linguagem utilizada no desenvolvimento do backend.
- **Flask:** framework responsável pela criação da aplicação web e disponibilização da API.
- **Flask-CORS:** biblioteca utilizada para configurar o compartilhamento de recursos entre origens.
- **Base64:** utilizado para codificar e decodificar a senha armazenada.
- **psycopg2:** biblioteca utilizada para comunicação com PostgreSQL.
- **boto3:** biblioteca utilizada na integração com Amazon DynamoDB.
- **OpenTelemetry:** utilizado para instrumentação da aplicação Flask.

### 6.2. Frontend

O frontend disponibiliza a interface gráfica utilizada pelos jogadores.

Principais tecnologias:

- **React:** biblioteca utilizada para construir a interface baseada em componentes.
- **TypeScript:** adiciona tipagem estática ao JavaScript.
- **React Router:** responsável pelo gerenciamento da navegação entre as páginas.
- **Fetch API:** utilizada para realizar as requisições HTTP ao backend.

### 6.3. Infraestrutura

Na implantação da aplicação, são utilizados:

- **Docker:** runtime dos containers que compõem os nós do k3d; também é usado
  para construir e servir o container independente da documentação.
- **k3d/k3s e Kubernetes:** cluster local e orquestração dos componentes da
  aplicação.
- **Helm e HPA:** instalação dos recursos e autoscaling do backend.
- **PostgreSQL:** banco de dados utilizado pela aplicação Kubernetes.
- **NGINX:** servidor web responsável por disponibilizar o frontend e encaminhar as requisições destinadas à API.
- **MkDocs:** ferramenta utilizada para gerar a documentação técnica.
- **Material for MkDocs:** tema utilizado na apresentação da documentação.

## 7. Mecanismos de persistência

O backend utiliza uma camada de repositórios para separar as regras do jogo da implementação de armazenamento.

As rotas acessam o repositório por meio de `current_app.db`, sem depender diretamente de um banco de dados específico.

O projeto disponibiliza diferentes implementações:

- **HashRepository:** armazenamento em memória, utilizado automaticamente quando a aplicação é executada em modo de teste (`TESTING=True`).
- **SQLiteRepository:** armazenamento utilizando SQLite.
- **PostgresRepository:** armazenamento utilizando PostgreSQL.
- **DynamoDBRepository:** armazenamento utilizando Amazon DynamoDB.

### 7.1. Seleção do mecanismo de persistência

A função `create_app`, localizada em `guess/__init__.py`, seleciona o mecanismo de persistência de acordo com a configuração `DB_TYPE`.

Quando a aplicação não está em modo de teste e não existe uma configuração específica de banco, o mecanismo padrão é o DynamoDB.

No chart Kubernetes, o backend recebe `FLASK_DB_TYPE=postgres` e
`FLASK_DB_HOST=database`; o usuário e a senha vêm de um Secret didático.
O banco armazena os dados em um PVC. O prefixo `FLASK_` é removido durante o
carregamento das configurações pelo Flask; assim, `FLASK_DB_TYPE` é
disponibilizado como `DB_TYPE`.

### 7.2. Responsabilidade do Repository

A camada Repository permite que a aplicação utilize diferentes mecanismos de armazenamento sem precisar modificar as rotas do jogo.

As implementações concretas seguem o contrato definido em `repository/entities.py`.

Essa organização separa:

- Regras de negócio: comparação e validação dos palpites.
- API: recebimento das requisições e devolução das respostas.
- Persistência: armazenamento e recuperação dos dados das partidas.

## 8. Estrutura geral do projeto

A organização do código-fonte está dividida em diretórios com responsabilidades específicas.

| Diretório ou arquivo | Responsabilidade |
|---|---|
| `frontend/` | Interface React, componentes, estilos e configuração do NGINX |
| `guess/` | Aplicação Flask, endpoints e regras do jogo |
| `repository/` | Implementações dos mecanismos de persistência |
| `tests/` | Testes automatizados do backend |
| `docs/` | Documentação técnica e guia de utilização |
| `backend/` | Código-fonte do backend Flask |
| `k8s/guessgame/` | Chart Helm e templates da implantação Kubernetes |
| `docker-compose.yml` | Construção e execução do serviço independente da documentação |
| `requirements.txt` | Dependências Python do projeto |

O diretório `docs/` possui sua própria organização, incluindo arquivos Markdown, imagens, configurações do MkDocs, estilos e scripts JavaScript utilizados na documentação.

## 9. Testes automatizados

O projeto possui estrutura de testes automatizados para verificar o comportamento da aplicação.

As principais ferramentas documentadas são:

- **Pytest:** utilizado nos testes do backend Python.
- **Jest:** utilizado nos testes do frontend React.
- **Cypress:** utilizado nos testes end-to-end da interface.

Os testes permitem verificar componentes e funcionalidades em diferentes níveis, desde unidades isoladas até fluxos de utilização da aplicação.

A documentação específica de cada ferramenta apresenta os procedimentos e exemplos correspondentes.

## 10. Melhorias futuras

Algumas funcionalidades podem ser consideradas para evoluções futuras:

- Implementar autenticação de usuários.
- Permitir que usuários consultem e recuperem partidas criadas anteriormente.
- Implementar um limite de tentativas por partida.
- Melhorar a apresentação visual do feedback das tentativas.
- Implementar mecanismos seguros de armazenamento das senhas.
- Adicionar funcionalidades de gerenciamento e encerramento de partidas.
- Ampliar a observabilidade e o monitoramento da aplicação.
- Expandir a cobertura dos testes automatizados.

## 11. Documentação do projeto

A documentação está organizada em seções para apresentar tanto o funcionamento da aplicação quanto os detalhes técnicos da implementação.

- **Início:** apresentação do projeto, problema, visão geral e arquitetura.
- **Guia do usuário:** instruções para executar e utilizar o jogo.
- **Backend:** estrutura da aplicação Flask, regras e camada de persistência.
- **API:** descrição dos endpoints e comunicação entre frontend e backend.
- **Frontend:** componentes React, navegação, JavaScript, TypeScript, HTML e CSS.
- **Kubernetes:** conceitos, manifestos, kubectl, k3d, Helm e testes do cluster.
- **NGINX:** configuração do servidor web e proxy reverso.
- **Testes:** ferramentas e testes automatizados.
- **Documentação:** configuração do MkDocs, estilos e scripts.
- **GitHub:** versionamento, repositório e automações.
- **Referência técnica:** código Python e módulos.

Para obter instruções de instalação, inicialização e utilização da aplicação
no Kubernetes, consulte o [Guia do Usuário](../guia_do_usuario.md).
