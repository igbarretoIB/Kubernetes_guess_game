# Navegação do Frontend — Guess Game

## 1. Introdução

A navegação do frontend do Guess Game é responsável por organizar o acesso às diferentes funcionalidades da aplicação.

O frontend utiliza React, TypeScript e **React Router DOM** para implementar a navegação entre as páginas sem precisar recarregar todo o documento HTML a cada mudança de rota.

A aplicação possui três páginas principais:

- **Home:** tela inicial, com acesso às funcionalidades do jogo.
- **Maker:** página de criação de uma nova partida.
- **Breaker:** página de participação em uma partida existente.

O gerenciamento das rotas é realizado pelo componente `App.tsx`, que utiliza os recursos `BrowserRouter`, `Routes`, `Route` e `Link`, disponibilizados pelo React Router DOM.

Além da navegação interna, o frontend realiza requisições HTTP para a API Flask. Essas requisições são encaminhadas pelo NGINX ao backend.

Este documento apresenta a implementação da navegação, o funcionamento do React Router, os fluxos das páginas e a integração com NGINX e Flask.

As rotas React são compartilhadas pelas duas implantações. O arquivo
`frontend/default.conf` é usado no Compose; no Kubernetes, o ConfigMap do
chart monta a configuração NGINX que encaminha as mesmas rotas ao Service
`backend`. Veja o [guia Kubernetes](../kubernetes/kubernetes.md).

## 2. Arquitetura de navegação

A navegação está organizada em torno do componente principal `App.tsx`.

Estrutura relevante do frontend:

```text
frontend/
├── public/
│   └── index.html
│
├── src/
│   ├── components/
│   │   ├── Home.tsx
│   │   ├── Maker.tsx
│   │   ├── Breaker.tsx
│   │   └── Breaker.test.tsx
│   │
│   ├── App.tsx
│   ├── App.css
│   ├── index.js
│   └── index.css
│
├── Dockerfile
├── default.conf
├── package.json
└── tsconfig.json
```

### 2.1. Responsabilidade dos arquivos

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Disponibilizar o elemento HTML onde o React será montado |
| `index.js` | Inicializar a aplicação React |
| `App.tsx` | Configurar o React Router e organizar as páginas |
| `Home.tsx` | Apresentar a tela inicial |
| `Maker.tsx` | Apresentar a interface de criação de partidas |
| `Breaker.tsx` | Apresentar a interface de participação |
| `App.css` | Definir estilos da aplicação |
| `index.css` | Definir estilos globais |
| `default.conf` | Configurar o NGINX para servir o frontend e encaminhar chamadas à API |

### 2.2. Fluxo de inicialização

O processo de inicialização começa no arquivo `index.html`, que contém o elemento HTML utilizado pelo React.

O arquivo `index.js` cria a raiz da aplicação e renderiza o componente `App`.

Representação:

```mermaid
flowchart TD
    A["Navegador"] --> B["NGINX"]
    B --> C["index.html"]
    C --> D["index.js"]
    D --> E["ReactDOM.createRoot"]
    E --> F["React.StrictMode"]
    F --> G["App.tsx"]
    G --> H["React Router"]
    H --> I["Página correspondente à rota"]
```

O arquivo `index.js` contém:

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';

const root = ReactDOM.createRoot(document.getElementById('root'));

root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

reportWebVitals();
```

A instrução:

```javascript
const root = ReactDOM.createRoot(
    document.getElementById('root')
);
```

localiza o elemento HTML com identificador `root` e cria a raiz onde a aplicação React será renderizada.

Em seguida:

```jsx
<React.StrictMode>
    <App />
</React.StrictMode>
```

renderiza o componente principal dentro do modo estrito do React.

O componente `App` é responsável pela configuração da navegação.

## 3. React Router DOM

O React Router DOM é uma biblioteca utilizada para implementar navegação baseada em rotas em aplicações React.

Ele permite associar caminhos da URL a componentes específicos.

Por exemplo:

```text
/
```

pode apresentar a página inicial, enquanto:

```text
/maker
```

apresenta a página de criação de partidas.

O React Router permite que a aplicação altere a interface conforme a rota acessada, sem precisar carregar um novo documento HTML a cada navegação interna.

### 3.1. Dependência do projeto

A biblioteca está declarada no arquivo `frontend/package.json`:

```json
{
    "react-router-dom": "^6.22.3"
}
```

A versão declarada pertence à família 6 do React Router DOM.

A biblioteca é instalada juntamente com as demais dependências do frontend:

```bash
npm install
```

Para instalar especificamente o React Router DOM em outro projeto React:

```bash
npm install react-router-dom
```

### 3.2. Principais componentes utilizados

O Guess Game utiliza quatro recursos do React Router DOM:

| Recurso | Função |
|---|---|
| `BrowserRouter` | Habilita o roteamento baseado no histórico e na URL do navegador |
| `Routes` | Agrupa e seleciona a rota correspondente ao endereço atual |
| `Route` | Associa um caminho a um componente React |
| `Link` | Cria links de navegação interna entre as rotas |

Esses recursos são utilizados diretamente em `App.tsx`.

## 4. Implementação do React Router no App.tsx

Arquivo: `frontend/src/App.tsx`.

O componente `App` é o ponto central da navegação do Guess Game.

Ele importa os componentes das páginas, configura o roteador, apresenta o menu de navegação e define as rotas disponíveis.

### 4.1. Código-fonte

```tsx
import React from 'react';
import './App.css';

import {
    BrowserRouter as Router,
    Route,
    Link,
    Routes
} from 'react-router-dom';

import Maker from './components/Maker';
import Breaker from './components/Breaker';
import Home from './components/Home';

function App(): JSX.Element {
    return (
        <Router>
            <div>
                <nav>
                    <ul>
                        <li>
                            <Link to="/">Home</Link>
                        </li>

                        <li>
                            <Link to="/maker">Maker</Link>
                        </li>

                        <li>
                            <Link to="/breaker">Breaker</Link>
                        </li>
                    </ul>
                </nav>

                <Routes>
                    <Route
                        path="/maker"
                        element={<Maker />}
                    />

                    <Route
                        path="/breaker"
                        element={<Breaker />}
                    />

                    <Route
                        path="/"
                        element={<Home />}
                    />
                </Routes>
            </div>
        </Router>
    );
}

export default App;
```

### 4.2. Importação do React Router

```tsx
import {
    BrowserRouter as Router,
    Route,
    Link,
    Routes
} from 'react-router-dom';
```

Essa instrução importa os quatro recursos utilizados na implementação.

O projeto utiliza a sintaxe:

```tsx
BrowserRouter as Router
```

Isso significa que o componente `BrowserRouter` recebe o nome local `Router` dentro do arquivo.

Assim, no JSX, é possível escrever:

```tsx
<Router>
    ...
</Router>
```

em vez de:

```tsx
<BrowserRouter>
    ...
</BrowserRouter>
```

As duas formas representam o mesmo componente.

### 4.3. BrowserRouter

O `BrowserRouter` é o componente responsável por habilitar o roteamento baseado na URL do navegador.

No projeto, ele envolve toda a estrutura principal:

```tsx
<Router>
    <div>
        ...
    </div>
</Router>
```

Como `Router` é o nome utilizado para `BrowserRouter`, essa estrutura estabelece o contexto de navegação para os componentes internos.

O React Router consegue identificar o endereço atual e atualizar a interface de acordo com a rota correspondente.

Por exemplo:

| URL | Rota identificada |
|---|---|
| `http://localhost:8080/` | `/` |
| `http://localhost:8080/maker` | `/maker` |
| `http://localhost:8080/breaker` | `/breaker` |

O `BrowserRouter` utiliza a API de histórico do navegador para controlar as mudanças de endereço.

Isso permite que o usuário utilize os mecanismos de navegação do navegador, como voltar e avançar, respeitando as mudanças de rota realizadas pela aplicação.

### 4.4. Menu de navegação

Dentro do `BrowserRouter`, o componente `App` declara um menu:

```tsx
<nav>
    <ul>
        <li>
            <Link to="/">Home</Link>
        </li>

        <li>
            <Link to="/maker">Maker</Link>
        </li>

        <li>
            <Link to="/breaker">Breaker</Link>
        </li>
    </ul>
</nav>
```

Os elementos HTML utilizados são:

| Elemento | Responsabilidade |
|---|---|
| `nav` | Identificar semanticamente uma região de navegação |
| `ul` | Organizar os itens em uma lista |
| `li` | Representar cada item da lista |
| `Link` | Criar o link para uma rota interna |

O menu é declarado fora do componente `Routes`.

Por isso, ele permanece presente enquanto o usuário navega entre Home, Maker e Breaker.

### 4.5. Link

O componente `Link` cria links internos controlados pelo React Router.

Exemplo:

```tsx
<Link to="/maker">Maker</Link>
```

A propriedade `to` informa o destino da navegação.

Quando o usuário clica no link, o React Router altera a rota e apresenta o componente correspondente.

No projeto existem três links:

| Código | Destino | Página |
|---|---|---|
| `<Link to="/">Home</Link>` | `/` | Home |
| `<Link to="/maker">Maker</Link>` | `/maker` | Maker |
| `<Link to="/breaker">Breaker</Link>` | `/breaker` | Breaker |

A navegação com `Link` evita a navegação tradicional por meio de um novo carregamento completo do documento HTML.

**Diferença entre Link e a tag HTML `a`:**

```tsx
<a href="/maker">Maker</a>
```

A tag `a` realiza uma navegação tradicional para o endereço informado.

Já:

```tsx
<Link to="/maker">Maker</Link>
```

utiliza o mecanismo de roteamento do React Router para realizar a navegação interna da SPA.

### 4.6. Routes

O componente `Routes` agrupa as definições das rotas:

```tsx
<Routes>
    ...
</Routes>
```

Ele analisa a URL atual e seleciona a rota correspondente.

No projeto, existem três definições.

### 4.7. Route

O componente `Route` associa um caminho da URL a um elemento React.

Exemplo:

```tsx
<Route
    path="/maker"
    element={<Maker />}
/>
```

Essa declaração significa:

- `path`: define o caminho que será identificado.
- `element`: define o componente que será renderizado quando a rota corresponder.

O atributo `element` recebe um elemento JSX, neste caso `<Maker />`.

As três rotas implementadas são:

```tsx
<Routes>
    <Route path="/maker" element={<Maker />} />
    <Route path="/breaker" element={<Breaker />} />
    <Route path="/" element={<Home />} />
</Routes>
```

| Caminho | Elemento renderizado | Funcionalidade |
|---|---|---|
| `/` | `<Home />` | Apresenta a tela inicial |
| `/maker` | `<Maker />` | Permite criar uma partida |
| `/breaker` | `<Breaker />` | Permite participar de uma partida |

**Observação:** o projeto não declara uma rota específica para caminhos desconhecidos, como `/pagina-inexistente`. Portanto, não há uma página 404 personalizada implementada no `App.tsx`.

### 4.8. Exportação do App

```tsx
export default App;
```

Permite que o componente principal seja importado pelo arquivo `index.js`.

## 5. Fluxo de navegação entre as páginas

A navegação pode ser representada pela seguinte estrutura:

```mermaid
flowchart TD
    A["index.js"] --> B["App.tsx"]
    B --> C["BrowserRouter"]

    C --> D["Menu de navegação"]
    C --> E["Routes"]

    D --> F["Link: Home"]
    D --> G["Link: Maker"]
    D --> H["Link: Breaker"]

    F --> I["Rota /"]
    G --> J["Rota /maker"]
    H --> K["Rota /breaker"]

    E --> I
    E --> J
    E --> K

    I --> L["Home.tsx"]
    J --> M["Maker.tsx"]
    K --> N["Breaker.tsx"]
```

### 5.1. Acesso à página inicial

Quando o usuário acessa:

```text
http://localhost:8080/
```

o React Router identifica a rota `/`.

A declaração correspondente é:

```tsx
<Route path="/" element={<Home />} />
```

O componente `Home` é renderizado.

A tela apresenta:

- Uma mensagem de boas-vindas.
- Um link para criar uma partida.
- Um link para participar de uma partida.

### 5.2. Acesso à página Maker

Quando o usuário acessa:

```text
http://localhost:8080/maker
```

o React Router identifica a rota `/maker`.

A declaração correspondente é:

```tsx
<Route path="/maker" element={<Maker />} />
```

O componente `Maker` é renderizado.

Nessa página, o usuário pode informar uma senha e enviar o formulário de criação de partida.

### 5.3. Acesso à página Breaker

Quando o usuário acessa:

```text
http://localhost:8080/breaker
```

o React Router identifica a rota `/breaker`.

A declaração correspondente é:

```tsx
<Route path="/breaker" element={<Breaker />} />
```

O componente `Breaker` é renderizado.

Nessa página, o usuário informa o identificador de uma partida e seu palpite.

## 6. Navegação dentro do componente Home

Arquivo: `frontend/src/components/Home.tsx`.

O componente Home também utiliza o React Router, por meio do componente `Link`.

Código:

```tsx
import React from 'react';
import { Link } from 'react-router-dom';

const Home: React.FC = () => {
    return (
        <div>
            <h1>Welcome to the Guess Word Game</h1>

            <Link to="/maker">Create a Game</Link>
            <br />

            <Link to="/breaker">Join a Game</Link>
        </div>
    );
};

export default Home;
```

O Home apresenta duas opções:

| Link | Destino | Objetivo |
|---|---|---|
| Create a Game | `/maker` | Abrir a página de criação |
| Join a Game | `/breaker` | Abrir a página de participação |

O `Link` importado de `react-router-dom` utiliza o contexto criado pelo `BrowserRouter` no componente `App`.

Isso permite que a página inicial realize a navegação interna sem implementar manualmente o controle das rotas.

O componente Home não utiliza estados locais, hooks de navegação ou chamadas à API.

## 7. Diferença entre rotas do frontend e endpoints da API

É importante distinguir as rotas utilizadas para navegar entre páginas dos endpoints utilizados para executar operações no backend.

Embora ambos utilizem caminhos na URL, possuem responsabilidades diferentes.

### 7.1. Rotas do frontend

As rotas do frontend são configuradas pelo React Router.

Elas determinam qual componente será apresentado ao usuário.

No Guess Game:

| Rota | Componente | Responsabilidade |
|---|---|---|
| `/` | Home | Apresentar a página inicial |
| `/maker` | Maker | Apresentar a criação de partidas |
| `/breaker` | Breaker | Apresentar a participação |

Essas rotas são declaradas em `App.tsx`.

### 7.2. Endpoints da API

Os endpoints da API são implementados pelo Flask e executam operações no backend.

No projeto:

| Método | Endpoint | Responsabilidade |
|---|---|---|
| POST | `/create` | Criar uma partida |
| POST | `/guess/<game_id>` | Processar uma tentativa |
| GET | `/health` | Verificar a resposta da aplicação Flask |

Esses caminhos não representam páginas React.

Eles são utilizados em requisições HTTP.

### 7.3. Comparação

| Característica | Rota do frontend | Endpoint da API |
|---|---|---|
| Responsável | React Router | Flask |
| Objetivo | Navegar entre interfaces | Executar operações |
| Exemplo | `/maker` | `/create` |
| Resultado | Renderização de componente | Resposta HTTP |
| Configuração | `App.tsx` | Rotas Flask |
| Intermediário na arquitetura Docker | NGINX entrega a SPA | NGINX encaminha ao backend |

### 7.4. Exemplo prático

Quando o usuário clica em:

```tsx
<Link to="/maker">Maker</Link>
```

ocorre uma navegação para a página de criação.

O componente `Maker` é renderizado.

Quando o usuário envia o formulário dessa página, o componente executa:

```tsx
fetch(`${backendUrl}/create`, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ password }),
});
```

Nesse segundo momento, não ocorre uma navegação para outra página.

O frontend realiza uma requisição HTTP para o endpoint `/create`.

A resposta recebida é processada pelo componente e utilizada para atualizar a interface.

Portanto:

- `/maker` é uma rota de navegação do frontend.
- `/create` é um endpoint da API Flask.

Essa separação é fundamental para compreender a arquitetura da aplicação.

## 8. Fluxos funcionais do jogo

### 8.1. Fluxo de criação de partida

O fluxo de criação começa na página inicial e segue para o componente Maker.

```mermaid
flowchart TD
    A["Usuário acessa a aplicação"] --> B["Home"]
    B --> C["Clica em Create a Game"]
    C --> D["React Router: /maker"]
    D --> E["Renderiza Maker"]
    E --> F["Usuário informa password"]
    F --> G["Envia formulário"]
    G --> H["POST /create"]
    H --> I["NGINX encaminha para Flask"]
    I --> J["Backend cria partida"]
    J --> K["Retorna game_id"]
    K --> L["Maker atualiza estado gameId"]
    L --> M["Identificador apresentado na tela"]
```

Etapas:

1. O usuário acessa a rota `/`.
2. O componente Home apresenta o link `Create a Game`.
3. O usuário clica no link.
4. O React Router altera a rota para `/maker`.
5. O componente Maker é renderizado.
6. O usuário informa a senha.
7. O formulário é enviado.
8. O componente realiza uma requisição `POST /create`.
9. O NGINX encaminha a requisição para o backend Flask.
10. O backend processa a criação.
11. A API retorna o identificador `game_id`.
12. O componente atualiza seu estado e apresenta o identificador.

### 8.2. Fluxo de participação

O fluxo de participação utiliza o componente Breaker.

```mermaid
flowchart TD
    A["Usuário acessa a aplicação"] --> B["Home"]
    B --> C["Clica em Join a Game"]
    C --> D["React Router: /breaker"]
    D --> E["Renderiza Breaker"]
    E --> F["Informa game_id"]
    F --> G["Informa guess"]
    G --> H["Envia formulário"]
    H --> I["POST /guess/game_id"]
    I --> J["NGINX encaminha para Flask"]
    J --> K["Backend recupera partida"]
    K --> L["Processa tentativa"]
    L --> M["Retorna resultado"]
    M --> N["Breaker atualiza result ou error"]
    N --> O["Resultado apresentado na interface"]
```

Etapas:

1. O usuário acessa a rota `/`.
2. O componente Home apresenta o link `Join a Game`.
3. O usuário clica no link.
4. O React Router altera a rota para `/breaker`.
5. O componente Breaker é renderizado.
6. O usuário informa o identificador da partida.
7. O usuário informa seu palpite.
8. O formulário é enviado.
9. O componente realiza uma requisição `POST /guess/<game_id>`.
10. O NGINX encaminha a requisição para o backend.
11. O Flask processa a tentativa.
12. A API retorna o resultado.
13. O componente atualiza o estado `result` ou `error`.
14. A interface apresenta a resposta.

**Importante:** a navegação entre Maker e Breaker não compartilha automaticamente o estado `gameId`. O identificador apresentado pelo Maker precisa ser utilizado pelo participante no campo correspondente do Breaker. Não há, nesses componentes, uma implementação de Context API ou armazenamento compartilhado para transportar esse valor automaticamente.

## 9. Navegação SPA e atualização da interface

O Guess Game utiliza React com React Router DOM para implementar uma navegação do tipo Single Page Application (SPA).

Em uma SPA, o navegador carrega a estrutura principal da aplicação e o JavaScript controla a atualização das interfaces.

A mudança de rota não exige, normalmente, o carregamento de um novo documento HTML.

### 9.1. Navegação tradicional

Em uma navegação tradicional, a solicitação de uma nova página pode provocar uma nova resposta HTML do servidor.

```mermaid
flowchart TD
    A["Usuário acessa página A"] --> B["Solicitação HTTP"]
    B --> C["Servidor"]
    C --> D["HTML da página A"]
    D --> E["Usuário acessa página B"]
    E --> F["Nova solicitação HTTP"]
    F --> G["Servidor"]
    G --> H["HTML da página B"]
```

### 9.2. Navegação com React Router

No Guess Game, o React Router controla as mudanças de rota dentro da aplicação.

```mermaid
flowchart TD
    A["Navegador carrega aplicação"] --> B["React inicializa"]
    B --> C["BrowserRouter"]
    C --> D["URL atual"]
    D --> E["Routes identifica correspondência"]
    E --> F["Componente da rota"]
    F --> G["Usuário interage"]
    G --> H["Link altera rota"]
    H --> D
```

Quando o usuário utiliza um `Link`, o React Router atualiza o endereço e seleciona o componente correspondente.

O menu declarado no `App.tsx` permanece presente porque está fora do bloco `Routes`.

### 9.3. Vantagens para a aplicação

A navegação SPA permite:

- Alterar o conteúdo sem recarregar todo o documento.
- Manter a estrutura principal da interface.
- Separar as páginas em componentes independentes.
- Organizar a navegação por URLs.
- Permitir o uso dos botões voltar e avançar do navegador.
- Separar navegação visual de chamadas HTTP ao backend.

## 10. Integração do React Router com NGINX

O React Router controla a navegação no navegador, mas o NGINX participa da entrega inicial da aplicação e do tratamento das solicitações HTTP.

O arquivo responsável pela configuração é:

```text
frontend/default.conf
```

### 10.1. Entrega do frontend

O NGINX serve os arquivos estáticos gerados pelo processo de build do React.

O diretório utilizado dentro do container é:

```text
/usr/share/nginx/html
```

O navegador acessa a aplicação por:

```text
http://localhost:8080
```

No Docker Compose, a porta externa `8080` é mapeada para a porta `80` do container frontend.

### 10.2. Fallback para a SPA

A configuração do NGINX contém:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Essa diretiva é importante para o funcionamento do React Router com `BrowserRouter`.

Quando o usuário acessa diretamente:

```text
http://localhost:8080/maker
```

o NGINX recebe uma solicitação HTTP para `/maker`.

Como `/maker` é uma rota lógica da aplicação React, e não necessariamente um arquivo físico no diretório de arquivos estáticos, o NGINX utiliza o fallback:

```nginx
/index.html
```

O navegador recebe o documento principal, inicializa o React e o React Router identifica a rota `/maker`.

O componente Maker é então renderizado.

Fluxo:

```mermaid
sequenceDiagram
    actor U as Usuário
    participant N as NGINX
    participant B as Navegador
    participant R as React Router

    U->>B: Acessa /maker diretamente
    B->>N: GET /maker
    N->>N: Verifica arquivo e diretório
    N->>B: Entrega /index.html
    B->>B: Executa JavaScript
    B->>R: Inicializa BrowserRouter
    R->>R: Identifica /maker
    R-->>B: Renderiza Maker
```

O fallback não cria a rota `/maker`. Ele apenas permite que o React Router receba a solicitação e determine qual componente deve ser exibido.

### 10.3. Encaminhamento das chamadas à API

O NGINX também encaminha os endpoints da API Flask.

Na configuração do projeto, os caminhos tratados são:

- `/create`
- `/guess/`
- `/health`

O fluxo de comunicação é:

```mermaid
flowchart TD
    A["Navegador"] --> B["NGINX - localhost:8080"]

    B --> C{"Caminho solicitado"}

    C -->|Arquivos e rotas SPA| D["Entrega de arquivos ou fallback"]
    C -->|/create| E["Proxy para backend:5000"]
    C -->|/guess/| E
    C -->|/health| E

    E --> F["API Flask"]
    F --> G["Processamento"]
    G --> H["Resposta HTTP"]
    H --> B
    B --> I["Navegador"]
```

O NGINX utiliza o nome do serviço Docker:

```text
backend:5000
```

Esse endereço é resolvido dentro da rede Docker compartilhada pelos serviços.

### 10.4. Por que o frontend utiliza o mesmo host para API e interface?

O frontend utiliza a variável `REACT_APP_BACKEND_URL` para definir a base das chamadas HTTP.

No Docker Compose, o valor passado durante o build é uma string vazia.

Assim, as chamadas realizadas por `Maker.tsx` e `Breaker.tsx` utilizam caminhos relativos, como:

```tsx
fetch(`${backendUrl}/create`, ...);
```

e:

```tsx
fetch(`${backendUrl}/guess/${gameId}`, ...);
```

Com a variável vazia, os caminhos resultantes são:

```text
/create
/guess/<game_id>
```

O navegador envia as requisições ao mesmo host que serve a aplicação.

O NGINX identifica os caminhos e encaminha as chamadas para o backend.

Isso evita que o código do frontend precise utilizar diretamente o nome interno do container `backend`.

## 11. Configuração da URL do backend

O Dockerfile do frontend declara:

```dockerfile
ARG REACT_APP_BACKEND_URL=""
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}
```

O Docker Compose informa:

```yaml
build:
  context: ./frontend
  dockerfile: Dockerfile
  args:
    REACT_APP_BACKEND_URL: ""
```

Essa variável é utilizada pelo código React:

```tsx
const backendUrl = process.env.REACT_APP_BACKEND_URL;
```

É importante compreender que, no Create React App, variáveis com prefixo `REACT_APP_` são incorporadas ao bundle durante a construção da aplicação.

Portanto:

- O valor é definido durante o build.
- Não é uma configuração dinâmica lida automaticamente pelo navegador a cada inicialização do container.
- Alterar o argumento normalmente exige reconstruir a imagem para gerar um novo bundle.

No ambiente Docker do projeto, a variável vazia permite que as chamadas utilizem caminhos relativos e sejam encaminhadas pelo NGINX.

## 12. Navegação, estados e persistência de informações

A navegação entre rotas não significa que todos os estados dos componentes serão compartilhados.

No Guess Game, cada página gerencia seus próprios estados locais.

### 12.1. Estados locais

O componente Maker possui:

```tsx
const [password, setPassword] = useState<string>('');
const [gameId, setGameId] = useState<string>('');
```

O componente Breaker possui:

```tsx
const [gameId, setGameId] = useState<string>('');
const [guess, setGuess] = useState<string>('');
const [result, setResult] = useState<string>('');
const [error, setError] = useState<string>('');
```

Esses estados pertencem aos respectivos componentes.

O `gameId` do Maker e o `gameId` do Breaker são estados independentes, mesmo possuindo o mesmo nome.

### 12.2. Compartilhamento de dados entre páginas

Existem diferentes formas de compartilhar informações entre componentes React:

| Estratégia | Finalidade |
|---|---|
| Props | Transmitir dados de um componente pai para um filho |
| Context API | Compartilhar dados entre componentes sem passar props em todos os níveis |
| Estado em componente pai | Centralizar informações utilizadas por componentes filhos |
| URL | Representar informações no endereço da aplicação |
| `sessionStorage` | Armazenar dados durante a sessão da aba |
| `localStorage` | Manter dados no armazenamento local do navegador |

Essas são possibilidades oferecidas pelo ecossistema React e pelo navegador.

**Na implementação atual, os componentes Home, Maker e Breaker não utilizam Context API, armazenamento local ou um estado global compartilhado para transportar o identificador da partida entre páginas.**

O usuário precisa informar o `game_id` no Breaker.

## 13. Rotas não encontradas

O `App.tsx` declara três rotas:

```tsx
<Routes>
    <Route path="/maker" element={<Maker />} />
    <Route path="/breaker" element={<Breaker />} />
    <Route path="/" element={<Home />} />
</Routes>
```

Não existe uma rota curinga (`*`) para tratar endereços desconhecidos.

Uma implementação futura poderia adicionar:

```tsx
<Route
    path="*"
    element={<NotFound />}
/>
```

Nesse exemplo, `NotFound` seria um componente responsável por apresentar uma página de erro de navegação.

Essa rota não faz parte da implementação atual.

É importante também diferenciar uma rota React não encontrada de um endpoint da API que retorna HTTP 404. São situações distintas e tratadas em camadas diferentes.

## 14. Testes da navegação

A navegação pode ser validada por testes de componentes e testes de ponta a ponta.

O projeto possui testes com Jest, Testing Library e Cypress.

### 14.1. Teste do componente App

O arquivo:

```text
frontend/src/App.test.tsx
```

contém testes relacionados à renderização dos links de navegação.

Entre os elementos verificados estão:

- Home.
- Maker.
- Breaker.

Esses testes ajudam a verificar se o menu principal está sendo apresentado corretamente.

### 14.2. Testes E2E com Cypress

O projeto possui um teste de ponta a ponta em:

```text
frontend/cypress/e2e/fulltest.cy.ts
```

O fluxo automatizado contempla:

1. Acesso à página inicial.
2. Criação de uma partida.
3. Obtenção do identificador da partida.
4. Acesso à página de participação.
5. Envio de uma tentativa.
6. Verificação do resultado.

O Cypress permite validar o comportamento da aplicação a partir da perspectiva do navegador e do usuário.

### 14.3. Validação manual das rotas

Com a aplicação em execução, as rotas podem ser verificadas diretamente no navegador.

| Endereço | Resultado esperado |
|---|---|
| `http://localhost:8080/` | Exibir Home |
| `http://localhost:8080/maker` | Exibir Maker |
| `http://localhost:8080/breaker` | Exibir Breaker |

Também é importante testar o acesso direto às rotas, digitando os endereços na barra do navegador ou atualizando a página.

Isso permite verificar se o fallback do NGINX está funcionando corretamente em conjunto com o `BrowserRouter`.

## 15. Resumo da navegação implementada

| Recurso | Arquivo | Utilização |
|---|---|---|
| `BrowserRouter` | `App.tsx` | Gerencia o roteamento baseado na URL |
| `Routes` | `App.tsx` | Agrupa e seleciona as rotas |
| `Route` | `App.tsx` | Associa caminhos aos componentes |
| `Link` | `App.tsx` e `Home.tsx` | Realiza navegação interna |
| `Home` | `components/Home.tsx` | Página inicial |
| `Maker` | `components/Maker.tsx` | Página de criação |
| `Breaker` | `components/Breaker.tsx` | Página de participação |
| `default.conf` | `frontend/default.conf` | Entrega a SPA e encaminha chamadas à API |
| `REACT_APP_BACKEND_URL` | Dockerfile e componentes | Define a base das chamadas HTTP |

### 15.1. Rotas do frontend

| Caminho | Componente |
|---|---|
| `/` | Home |
| `/maker` | Maker |
| `/breaker` | Breaker |

### 15.2. Endpoints do backend

| Método | Caminho | Componente consumidor |
|---|---|---|
| POST | `/create` | Maker |
| POST | `/guess/<game_id>` | Breaker |
| GET | `/health` | Não chamado diretamente pelos componentes analisados |

## 16. Conclusão

O Guess Game implementa a navegação do frontend utilizando efetivamente o React Router DOM.

O componente `App.tsx` configura o `BrowserRouter`, declara as rotas por meio de `Routes` e `Route` e disponibiliza links de navegação com `Link`.

Essa organização separa a aplicação em três páginas independentes: Home, Maker e Breaker.

O NGINX complementa essa arquitetura ao entregar os arquivos estáticos e fornecer o fallback necessário para que o `BrowserRouter` funcione também quando o usuário acessa diretamente uma rota interna.

As chamadas HTTP realizadas pelos componentes Maker e Breaker seguem outro fluxo: são encaminhadas pelo NGINX para a API Flask, que processa as operações de criação e participação.

Assim, a arquitetura separa claramente três responsabilidades:

1. **React Router:** controla a navegação entre páginas.
2. **NGINX:** entrega o frontend e encaminha as requisições HTTP.
3. **Flask:** implementa a API e processa as operações do jogo.

## 17. Documentação relacionada

- [Frontend](frontend.md): arquitetura e organização geral do frontend.
- [Componentes React](componentes.md): estrutura, estados, eventos e hooks dos componentes.
- [React](react.md): conceitos e recursos da biblioteca React.
- [TypeScript](typescript.md): tipagem e utilização do TypeScript.
- [JavaScript](javascript.md): fundamentos da linguagem.
- [NGINX do Frontend](../nginx/frontend-nginx.md): configuração do servidor e proxy reverso.
- [API](../api/api.md): arquitetura da API Flask.
- [Endpoints](../api/endpoints.md): métodos, parâmetros e respostas dos endpoints.
- [Testes com Jest](../testes/jest.md): testes unitários e de componentes.
- [Testes com Cypress](../testes/cypress.md): testes de ponta a ponta.