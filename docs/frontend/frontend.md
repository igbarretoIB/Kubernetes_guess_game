# Frontend — Arquitetura e funcionamento da aplicação

## 1. Introdução

O frontend do **Guess Game** é responsável pela interface gráfica e pela interação do usuário com o sistema.

É por meio dele que o jogador pode:

- Acessar a página inicial.
- Criar uma nova partida.
- Informar a palavra secreta de uma partida.
- Receber um identificador para compartilhar a partida.
- Participar de uma partida existente.
- Enviar palpites.
- Visualizar os resultados retornados pelo backend.

A aplicação foi desenvolvida utilizando React e TypeScript, com navegação por React Router e comunicação com o backend por meio de requisições HTTP utilizando a API `fetch()` do JavaScript.

A arquitetura é organizada em componentes, permitindo separar as páginas e suas funcionalidades.

O frontend também utiliza Nginx para disponibilizar os arquivos estáticos da aplicação e encaminhar as requisições destinadas à API Flask.

No cluster Kubernetes, o NGINX recebe sua configuração do ConfigMap do chart,
encaminha ao Service `backend:5000` e o frontend é acessado por port-forward.

---

## 2. Tecnologias utilizadas

O frontend utiliza diferentes tecnologias e bibliotecas, cada uma responsável por uma parte da aplicação.

| Tecnologia | Responsabilidade |
|---|---|
| React 18 | Construção da interface por componentes. |
| TypeScript | Tipagem estática do código JavaScript. |
| React Router DOM 6 | Navegação entre as páginas da aplicação. |
| JavaScript | Execução da lógica no navegador. |
| HTML / JSX | Estrutura dos elementos da interface. |
| CSS | Estilização dos componentes e páginas. |
| Fetch API | Comunicação HTTP com o backend Flask. |
| Jest | Execução de testes automatizados. |
| React Testing Library | Testes de renderização e interação dos componentes. |
| Cypress | Testes de ponta a ponta (E2E). |
| Nginx | Distribuição dos arquivos estáticos e proxy reverso para a API. |
| Docker | Construção e execução do frontend em containers. |

### 2.1. Dependências do projeto

As dependências estão declaradas em:

```text
frontend/package.json
```

As principais dependências são:

```json
{
    "dependencies": {
        "@testing-library/react": "^13.4.0",
        "@testing-library/user-event": "^13.5.0",
        "jest": "^29.7.0",
        "react": "^18.2.0",
        "react-dom": "^18.2.0",
        "react-router-dom": "^6.22.3",
        "react-scripts": "5.0.1",
        "ts-node": "^10.9.2",
        "web-vitals": "^2.1.4"
    },
    "devDependencies": {
        "@testing-library/jest-dom": "^6.6.3",
        "@types/jest": "^29.5.12",
        "@types/mocha": "^10.0.6",
        "cypress": "^13.16.0",
        "jest-fetch-mock": "^3.0.3",
        "typescript": "^4.4.2"
    }
}
```

O projeto utiliza Create React App por meio do pacote `react-scripts`, responsável por disponibilizar comandos de desenvolvimento, testes e compilação.

### 2.2. Scripts disponíveis

O arquivo `package.json` define os seguintes scripts:

```json
{
    "scripts": {
        "start": "react-scripts start",
        "build": "react-scripts build",
        "test": "react-scripts test",
        "eject": "react-scripts eject"
    }
}
```

| Comando | Finalidade |
|---|---|
| `npm start` | Inicia o servidor de desenvolvimento React. |
| `npm run build` | Compila e otimiza a aplicação para produção. |
| `npm test` | Executa os testes automatizados configurados pelo React Scripts. |
| `npm run eject` | Expõe as configurações internas do Create React App. |

O comando `eject` é uma operação que altera a estrutura de configuração do projeto e normalmente não é necessária para o desenvolvimento cotidiano.

---

## 3. Organização dos diretórios e arquivos

O código-fonte do frontend está concentrado no diretório `frontend/`.

Sua estrutura principal é:

```text
frontend/
│
├── public/
│   ├── index.html
│   ├── favicon.ico
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
│
├── src/
│   ├── components/
│   │   ├── Home.tsx
│   │   ├── Maker.tsx
│   │   ├── Breaker.tsx
│   │   └── Breaker.test.tsx
│   │
│   ├── mocks/
│   │   └── handlers.ts
│   │
│   ├── App.tsx
│   ├── App.css
│   ├── App.test.tsx
│   ├── index.js
│   ├── index.css
│   ├── logo.svg
│   ├── reportWebVitals.js
│   └── setupTests.ts
│
├── cypress/
│   ├── e2e/
│   │   └── fulltest.cy.ts
│   ├── fixtures/
│   └── support/
│
├── Dockerfile
├── default.conf
├── package.json
├── package-lock.json
├── tsconfig.json
├── jest.config.ts
└── cypress.config.ts
```

### 3.1. Diretório public/

Contém os arquivos estáticos utilizados como base da aplicação web.

O principal arquivo é:

```text
public/index.html
```

Ele contém o documento HTML inicial que será entregue ao navegador.

Um trecho importante é:

```html
<body>
    <noscript>
        You need to enable JavaScript to run this app.
    </noscript>

    <div id="root"></div>
</body>
```

O elemento:

```html
<div id="root"></div>
```

é o ponto de montagem da aplicação React.

O React utiliza esse elemento para renderizar os componentes e construir a interface.

Os demais arquivos, como favicon, imagens e manifest, complementam os recursos estáticos da aplicação.

### 3.2. Diretório src/

Contém o código-fonte da aplicação React.

É nesse diretório que estão:

- O ponto de entrada da aplicação.
- O componente principal.
- Os componentes das páginas.
- Os arquivos CSS.
- Os testes.
- As configurações de suporte aos testes.

### 3.3. Diretório src/components/

Agrupa os componentes que representam as páginas e funcionalidades do jogo.

Atualmente, existem três componentes principais:

| Componente | Responsabilidade |
|---|---|
| `Home.tsx` | Página inicial e acesso às funcionalidades. |
| `Maker.tsx` | Formulário para criar uma partida. |
| `Breaker.tsx` | Formulário para participar de uma partida e enviar palpites. |

### 3.4. Diretório cypress/

Contém os arquivos relacionados aos testes de ponta a ponta.

O arquivo principal do fluxo de teste é:

```text
cypress/e2e/fulltest.cy.ts
```

Ele percorre o fluxo de criação de uma partida e envio de palpites, simulando a navegação de um usuário.

### 3.5. Arquivos de configuração

| Arquivo | Finalidade |
|---|---|
| `package.json` | Dependências e scripts do projeto. |
| `package-lock.json` | Registro das versões instaladas das dependências. |
| `tsconfig.json` | Configuração do compilador TypeScript. |
| `jest.config.ts` | Configuração dos testes Jest. |
| `cypress.config.ts` | Configuração dos testes Cypress. |
| `Dockerfile` | Construção da imagem Docker do frontend. |
| `default.conf` | Configuração do Nginx utilizado pelo frontend. |

---

## 4. Arquitetura do frontend

O frontend utiliza uma arquitetura baseada em componentes React.

O componente principal `App.tsx` controla a navegação e determina qual página será apresentada.

Os componentes `Home`, `Maker` e `Breaker` representam as telas acessíveis pelo usuário.

A comunicação com a API está implementada diretamente nos componentes `Maker` e `Breaker`.

### 4.1. Visão geral da arquitetura

```mermaid
flowchart TD
    A["Navegador"] --> B["public/index.html"]
    B --> C["src/index.js"]
    C --> D["App.tsx"]
    D --> E["React Router"]
    E --> F["Home.tsx"]
    E --> G["Maker.tsx"]
    E --> H["Breaker.tsx"]
    G --> I["Fetch API"]
    H --> I
    I --> J["Nginx"]
    J --> K["Backend Flask"]
```

O fluxo funciona da seguinte maneira:

1. O navegador recebe o documento HTML.
2. O React é inicializado pelo arquivo `index.js`.
3. O componente `App.tsx` é renderizado.
4. O React Router identifica a rota atual.
5. O componente correspondente é apresentado.
6. Quando necessário, `Maker` ou `Breaker` realizam requisições HTTP.
7. O Nginx encaminha as chamadas da API ao backend Flask.
8. O backend processa a requisição e devolve uma resposta JSON.
9. O componente atualiza seu estado e apresenta o resultado ao usuário.

### 4.2. Separação de responsabilidades

A arquitetura apresenta três níveis principais:

| Camada | Componentes | Responsabilidade |
|---|---|---|
| Inicialização | `index.js`, `App.tsx` | Inicializar o React e organizar a navegação. |
| Interface | `Home`, `Maker`, `Breaker` | Apresentar as telas e receber as interações do usuário. |
| Comunicação | `fetch()` dentro de `Maker` e `Breaker` | Enviar requisições e interpretar respostas da API. |

**Observação:** o projeto não possui atualmente um módulo centralizado de serviços HTTP ou uma camada separada de acesso à API. As chamadas `fetch()` estão declaradas diretamente nos componentes que utilizam os endpoints.

---

## 5. Inicialização da aplicação React

O ponto de entrada do frontend é:

```text
src/index.js
```

Esse arquivo é responsável por inicializar o React e renderizar o componente principal.

### 5.1. Importações

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
```

Cada importação possui uma finalidade:

| Importação | Responsabilidade |
|---|---|
| `React` | Disponibiliza a biblioteca React. |
| `ReactDOM` | Integra a aplicação React ao documento HTML. |
| `index.css` | Carrega os estilos globais. |
| `App` | Importa o componente raiz. |
| `reportWebVitals` | Disponibiliza a função de medição de métricas de desempenho. |

### 5.2. Criando a raiz React

```javascript
const root = ReactDOM.createRoot(
    document.getElementById('root')
);
```

O método `createRoot()` cria a raiz da aplicação React.

O argumento:

```javascript
document.getElementById('root')
```

localiza o elemento HTML em que a aplicação será renderizada.

Esse elemento está declarado em `public/index.html`.

### 5.3. Renderizando a aplicação

```javascript
root.render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
```

O método `render()` apresenta o componente `App` na página.

O `React.StrictMode` ativa verificações adicionais durante o desenvolvimento, ajudando a identificar práticas potencialmente problemáticas.

Ele não representa um componente visual apresentado ao usuário.

### 5.4. Métricas de desempenho

O arquivo também executa:

```javascript
reportWebVitals();
```

A função pertence ao conjunto de recursos gerado pelo Create React App para medição de métricas de desempenho.

No código atual, ela é chamada sem um callback de envio ou registro personalizado de resultados.

---

## 6. Componente principal App.tsx

O arquivo:

```text
src/App.tsx
```

define o componente raiz da aplicação.

Sua responsabilidade é organizar a navegação e disponibilizar o menu principal.

### 6.1. Importações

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
```

As importações incluem:

| Elemento | Finalidade |
|---|---|
| `React` | Biblioteca utilizada para construir os componentes. |
| `App.css` | Estilos principais da aplicação. |
| `BrowserRouter` | Gerencia a navegação baseada na URL do navegador. |
| `Route` | Associa um caminho a um componente. |
| `Link` | Cria links para navegação interna. |
| `Routes` | Organiza as rotas disponíveis. |
| `Maker` | Tela de criação de partidas. |
| `Breaker` | Tela de envio de palpites. |
| `Home` | Página inicial. |

### 6.2. Declarando o componente

```tsx
function App(): JSX.Element {
```

O componente `App` é uma função que retorna um elemento JSX.

O tipo `JSX.Element` indica que seu retorno representa um elemento da interface React.

### 6.3. Configurando a navegação

O componente utiliza:

```tsx
<Router>
    ...
</Router>
```

O `BrowserRouter` mantém a navegação sincronizada com a URL do navegador, utilizando a History API.

Isso permite navegar entre páginas sem recarregar completamente o documento HTML.

### 6.4. Menu principal

O menu é declarado por meio de elementos HTML:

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

O componente `Link` realiza a navegação interna.

Diferentemente de um link HTML tradicional que aponta para outra página, ele permite que o React Router altere a rota sem solicitar uma nova página completa ao servidor.

### 6.5. Declaração das rotas

```tsx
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
```

Cada elemento `Route` associa um caminho ao componente que deverá ser renderizado.

As rotas atuais são:

| URL | Componente | Funcionalidade |
|---|---|---|
| `/` | `Home` | Página inicial. |
| `/maker` | `Maker` | Criação de uma partida. |
| `/breaker` | `Breaker` | Participação em uma partida. |

O código atual não declara uma rota personalizada para páginas inexistentes.

---

## 7. Componentes da aplicação

Os componentes são unidades independentes da interface que podem possuir estrutura JSX, estados, funções e eventos.

No Guess Game, cada componente principal representa uma etapa da utilização do jogo.

<figure markdown="span">
  ![Página inicial do Guess Game](../assets/home.png)
  <figcaption>Página inicial — Home.</figcaption>
</figure>

<figure markdown="span">
  ![Tela de criação de partida](../assets/maker.png)
  <figcaption>Tela de criação — Maker.</figcaption>
</figure>

<figure markdown="span">
  ![Tela de envio de palpites](../assets/breaker.png)
  <figcaption>Tela de participação — Breaker.</figcaption>
</figure>

### 7.1. Home.tsx — Página inicial

O arquivo:

```text
src/components/Home.tsx
```

representa a página inicial.

Sua responsabilidade é apresentar a aplicação e disponibilizar os atalhos para as duas funcionalidades principais.

Implementação:

```tsx
import React from 'react';
import { Link } from 'react-router-dom';

const Home: React.FC = () => {
    return (
        <div>
            <h1>Welcome to the Guess Word Game</h1>

            <Link to="/maker">
                Create a Game
            </Link>

            <br />

            <Link to="/breaker">
                Join a Game
            </Link>
        </div>
    );
};

export default Home;
```

#### Entendendo o componente

A declaração:

```tsx
const Home: React.FC = () => {
```

define um componente funcional React utilizando o tipo `React.FC`.

O componente retorna um elemento JSX contendo:

- Um título de apresentação.
- Um link para criar uma partida.
- Um link para participar de uma partida.

O primeiro link utiliza:

```tsx
<Link to="/maker">
```

O segundo utiliza:

```tsx
<Link to="/breaker">
```

Ambos utilizam React Router para navegar entre as telas.

**Responsabilidade do Home:** apresentar as opções de navegação. Ele não realiza chamadas à API e não possui estados próprios.

---

### 7.2. Maker.tsx — Criação de partidas

O arquivo:

```text
src/components/Maker.tsx
```

implementa a funcionalidade de criação de uma nova partida.

O usuário informa uma palavra secreta, e o componente envia essa informação para o backend por meio do endpoint:

```http
POST /create
```

O backend cria a partida e devolve um identificador.

#### Importações

```tsx
import React, {
    useState,
    ChangeEvent,
    FormEvent
} from 'react';
```

| Importação | Finalidade |
|---|---|
| `React` | Construção do componente. |
| `useState` | Gerenciamento do estado local. |
| `ChangeEvent` | Tipagem do evento de alteração do campo de entrada. |
| `FormEvent` | Tipagem do evento de envio do formulário. |

#### Estados do componente

O componente declara dois estados:

```tsx
const [password, setPassword] = useState<string>('');
const [gameId, setGameId] = useState<string>('');
```

| Estado | Finalidade |
|---|---|
| `password` | Armazena a palavra digitada pelo usuário. |
| `gameId` | Armazena o identificador retornado pela API. |

O hook `useState()` permite manter informações entre as renderizações do componente.

Quando uma função `set...` é executada, o React atualiza o estado e renderiza novamente a interface conforme necessário.

#### Campo controlado

O formulário possui um campo de texto:

```tsx
<input
    name="passcode"
    type="text"
    value={password}
    onChange={handlePasswordChange}
/>
```

Esse campo é controlado pelo estado `password`.

O valor exibido no campo sempre corresponde ao estado do componente.

A função responsável por atualizar esse valor é:

```tsx
const handlePasswordChange = (
    event: ChangeEvent<HTMLInputElement>
) => {
    setPassword(event.target.value);
};
```

Quando o usuário digita, o evento `onChange` executa a função e atualiza o estado.

#### Função handleSubmit()

A função `handleSubmit()` é responsável por processar o envio do formulário.

Sua primeira instrução é:

```tsx
event.preventDefault();
```

Esse comando impede que o navegador execute o comportamento padrão do formulário, que normalmente provocaria uma navegação ou recarga da página.

Em seguida, o componente cria um `AbortController`:

```tsx
const controller = new AbortController();
const signal = controller.signal;
```

O `AbortController` permite cancelar uma requisição HTTP.

O código define um limite de cinco segundos:

```tsx
const timeoutId = setTimeout(
    () => controller.abort(),
    5000
);
```

Se a requisição ainda estiver pendente quando o tempo limite for atingido, o sinal poderá cancelar a chamada.

#### Comunicação com a API

A URL base do backend é obtida por:

```tsx
const backendUrl = process.env.REACT_APP_BACKEND_URL;
```

A chamada HTTP é:

```tsx
const response = await fetch(
    `${backendUrl}/create`,
    {
        method: 'POST',

        headers: {
            'Content-Type': 'application/json',
        },

        body: JSON.stringify({
            password
        }),

        signal: signal,
    }
);
```

A requisição utiliza:

| Propriedade | Valor | Finalidade |
|---|---|---|
| URL | `${backendUrl}/create` | Endpoint de criação. |
| `method` | `POST` | Método HTTP. |
| `Content-Type` | `application/json` | Informa que o corpo contém JSON. |
| `body` | `JSON.stringify({ password })` | Envia a palavra secreta. |
| `signal` | `controller.signal` | Permite cancelar a requisição. |

O método `JSON.stringify()` transforma o objeto JavaScript em uma string JSON.

Por exemplo:

```javascript
{
    password: "maçã"
}
```

É enviado como:

```json
{
    "password": "maçã"
}
```

#### Recebendo a resposta

Após a chamada:

```tsx
clearTimeout(timeoutId);

const data = await response.json();

setGameId(data.game_id);
```

O componente:

1. Cancela o temporizador se a requisição terminou antes do limite.
2. Converte a resposta JSON em um objeto JavaScript.
3. Recupera a propriedade `game_id`.
4. Atualiza o estado do identificador.

O retorno esperado do backend é:

```json
{
    "game_id": "aB12cD34"
}
```

#### Tratamento de erros

O código utiliza `try/catch`:

```tsx
catch (error) {
    if (error instanceof Error) {
        console.error(
            'Error creating game:',
            error.message
        );

        if (error.name === 'AbortError') {
            console.error(
                'Fetch aborted due to timeout'
            );
        }
    } else {
        console.error(
            'An unexpected error occurred'
        );
    }
}
```

O tratamento identifica erros de execução e registra mensagens no console.

Se a requisição for cancelada pelo `AbortController`, o erro poderá possuir o nome `AbortError`.

**Limitação atual:** o componente não apresenta uma mensagem de erro visível ao usuário quando a criação falha. Também não verifica explicitamente `response.ok` antes de interpretar o corpo da resposta como uma criação bem-sucedida.

#### Renderização da interface

O formulário é:

```tsx
return (
    <div>
        <h1>Create a New Game</h1>

        <form onSubmit={handleSubmit}>
            <label>
                Password:

                <input
                    name="passcode"
                    type="text"
                    value={password}
                    onChange={handlePasswordChange}
                />
            </label>

            <button type="submit">
                Create Game
            </button>
        </form>

        {gameId && <p>Game ID: {gameId}</p>}
    </div>
);
```

O trecho:

```tsx
{gameId && <p>Game ID: {gameId}</p>}
```

utiliza renderização condicional.

Enquanto `gameId` estiver vazio, o identificador não será apresentado.

Quando o backend devolver um identificador e o estado for atualizado, o React renderizará o parágrafo.

#### Fluxo funcional do Maker

```mermaid
flowchart TD
    A["Usuário abre /maker"] --> B["Maker é renderizado"]
    B --> C["Usuário digita a palavra"]
    C --> D["handlePasswordChange"]
    D --> E["Estado password atualizado"]
    E --> F["Usuário envia o formulário"]
    F --> G["handleSubmit"]
    G --> H["POST /create"]
    H --> I["Backend cria a partida"]
    I --> J["Resposta JSON com game_id"]
    J --> K["setGameId"]
    K --> L["Identificador exibido na tela"]
```

---

### 7.3. Breaker.tsx — Participação em partidas

O arquivo:

```text
src/components/Breaker.tsx
```

implementa a funcionalidade de participação em uma partida existente.

O usuário informa:

- O identificador da partida.
- O palpite que deseja enviar.

O componente envia essas informações para o endpoint:

```http
POST /guess/<game_id>
```

#### Importações

```tsx
import React, {
    useState,
    ChangeEvent,
    FormEvent
} from 'react';
```

O componente utiliza `useState()` para controlar os campos do formulário e as mensagens apresentadas ao usuário.

#### Estados do componente

São definidos quatro estados:

```tsx
const [gameId, setGameId] = useState<string>('');
const [guess, setGuess] = useState<string>('');
const [result, setResult] = useState<string>('');
const [error, setError] = useState<string>('');
```

| Estado | Finalidade |
|---|---|
| `gameId` | Identificador da partida informada pelo jogador. |
| `guess` | Palavra digitada como palpite. |
| `result` | Resultado retornado pelo backend. |
| `error` | Mensagem de erro apresentada na interface. |

#### Campos controlados

O campo do identificador utiliza:

```tsx
<input
    type="text"
    value={gameId}
    onChange={handleGameIdChange}
/>
```

O campo do palpite utiliza:

```tsx
<input
    type="text"
    value={guess}
    onChange={handleGuessChange}
/>
```

As funções responsáveis pela atualização são:

```tsx
const handleGameIdChange = (
    event: ChangeEvent<HTMLInputElement>
) => {
    setGameId(event.target.value);
};
```

```tsx
const handleGuessChange = (
    event: ChangeEvent<HTMLInputElement>
) => {
    setGuess(event.target.value);
};
```

Assim, os valores dos campos permanecem sincronizados com os estados do React.

#### Função handleSubmit()

A função responsável pelo envio do palpite é:

```tsx
const handleSubmit = async (
    event: FormEvent<HTMLFormElement>
) => {
    event.preventDefault();

    try {
        const backendUrl =
            process.env.REACT_APP_BACKEND_URL;

        const response = await fetch(
            `${backendUrl}/guess/${gameId}`,
            {
                method: 'POST',

                headers: {
                    'Content-Type': 'application/json',
                },

                body: JSON.stringify({
                    guess
                }),
            }
        );

        if (response.status === 404) {
            throw new Error('Game not found');
        }

        const data = await response.json();

        setResult(`Result: ${data.result}`);
        setError('');

    } catch (error) {
        console.error(
            'Error submitting guess:',
            error
        );

        setError('Game not found');
    }
};
```

A função realiza as seguintes operações:

1. Impede o comportamento padrão do formulário.
2. Obtém a URL base do backend.
3. Constrói a URL com o identificador da partida.
4. Envia uma requisição POST.
5. Verifica se a resposta possui status 404.
6. Converte a resposta JSON.
7. Atualiza o estado do resultado.
8. Limpa a mensagem de erro quando a chamada é processada com sucesso.

#### Estrutura da requisição

A chamada é:

```tsx
fetch(`${backendUrl}/guess/${gameId}`, {
    method: 'POST',

    headers: {
        'Content-Type': 'application/json',
    },

    body: JSON.stringify({
        guess
    }),
});
```

Exemplo de URL:

```text
/guess/aB12cD34
```

Exemplo de corpo JSON:

```json
{
    "guess": "maçã"
}
```

O identificador é enviado no caminho da URL, enquanto o palpite é enviado no corpo da requisição.

#### Tratamento de respostas

O backend pode devolver uma resposta de sucesso com diferentes resultados.

Palpite correto:

```json
{
    "result": "Correct"
}
```

Palpite incorreto:

```json
{
    "result": "Incorrect. Guess is too short"
}
```

A resposta incorreta não significa necessariamente uma falha HTTP.

No backend atual, uma tentativa incorreta é representada por uma resposta JSON com HTTP 200.

O componente interpreta o conteúdo retornado:

```tsx
setResult(`Result: ${data.result}`);
```

Quando ocorre uma resposta HTTP 404, o componente lança uma exceção:

```tsx
if (response.status === 404) {
    throw new Error('Game not found');
}
```

A exceção é capturada pelo `catch`, que atualiza o estado:

```tsx
setError('Game not found');
```

#### Renderização condicional

O componente apresenta as mensagens por meio de expressões condicionais:

```tsx
{error && (
    <p className="error">
        {error}
    </p>
)}
```

A mensagem de erro só aparece quando `error` possui um valor.

O resultado é apresentado por:

```tsx
{result && (
    <p
        className={
            result.startsWith('Result: Incorrect')
                ? 'incorrect'
                : ''
        }
    >
        {result}
    </p>
)}
```

Se o texto começar com `Result: Incorrect`, a classe CSS `incorrect` será aplicada.

Isso permite diferenciar visualmente os resultados de palpites incorretos.

**Limitação atual:** o bloco `catch` transforma qualquer erro capturado em `Game not found`. Isso inclui problemas de rede e outros erros que não necessariamente significam que a partida inexiste. Além disso, o componente não limpa explicitamente o resultado anterior antes de uma nova tentativa.

#### Fluxo funcional do Breaker

```mermaid
flowchart TD
    A["Usuário abre /breaker"] --> B["Breaker é renderizado"]
    B --> C["Informa game_id"]
    C --> D["Informa palpite"]
    D --> E["Usuário envia formulário"]
    E --> F["handleSubmit"]
    F --> G["POST /guess/game_id"]
    G --> H["Backend consulta a partida"]
    H --> I["Avalia o palpite"]
    I --> J["Retorna JSON"]
    J --> K{"HTTP 404?"}
    K -->|Sim| L["Mensagem de erro"]
    K -->|Não| M["Atualiza result"]
    M --> N["Exibe resultado"]
```

---

## 8. Gerenciamento de estado no React

O frontend utiliza o hook `useState()` para gerenciar informações internas dos componentes.

Um estado representa um dado que pode mudar durante a utilização da aplicação.

Quando o estado é atualizado, o React realiza uma nova renderização do componente para refletir o valor atualizado na interface.

### 8.1. Sintaxe do useState()

```tsx
const [valor, setValor] = useState<string>('');
```

Essa instrução possui três elementos:

- `valor`: variável que contém o estado atual.
- `setValor`: função responsável por atualizar o estado.
- `useState<string>('')`: inicializa o estado com uma string vazia.

### 8.2. Estados utilizados no Guess Game

| Componente | Estado | Tipo | Inicialização |
|---|---|---|---|
| Maker | `password` | `string` | `''` |
| Maker | `gameId` | `string` | `''` |
| Breaker | `gameId` | `string` | `''` |
| Breaker | `guess` | `string` | `''` |
| Breaker | `result` | `string` | `''` |
| Breaker | `error` | `string` | `''` |

Os estados são locais aos componentes.

O projeto não implementa atualmente um estado global compartilhado entre `Home`, `Maker` e `Breaker`.

Por exemplo, o identificador criado em `Maker` é exibido na própria tela, mas não é armazenado automaticamente para preenchimento do formulário `Breaker`.

O jogador precisa informar o identificador na tela de participação.

---

## 9. Comunicação com a API Flask

A comunicação entre o frontend e o backend ocorre por meio da API Fetch do navegador.

O projeto não utiliza Axios nem uma biblioteca de gerenciamento de requisições.

As chamadas estão declaradas diretamente em:

```text
src/components/Maker.tsx
src/components/Breaker.tsx
```

### 9.1. Endpoint de criação

O componente `Maker` utiliza:

```http
POST /create
```

Corpo:

```json
{
    "password": "maçã"
}
```

Resposta esperada:

```json
{
    "game_id": "aB12cD34"
}
```

### 9.2. Endpoint de palpites

O componente `Breaker` utiliza:

```http
POST /guess/aB12cD34
```

Corpo:

```json
{
    "guess": "maçã"
}
```

Resposta para palpite correto:

```json
{
    "result": "Correct"
}
```

Resposta para palpite incorreto:

```json
{
    "result": "Incorrect. Guess is too long"
}
```

Resposta para partida não encontrada:

```json
{
    "error": "Game not found"
}
```

O endpoint de saúde `/health` é utilizado pelo Nginx e pelo Docker para verificar a disponibilidade do backend, mas não é chamado pelos componentes React.

### 9.3. Tabela de integração

| Componente | Método | Endpoint | Dados enviados | Dados utilizados |
|---|---|---|---|---|
| Maker | POST | `/create` | `password` | `game_id` |
| Breaker | POST | `/guess/<game_id>` | `guess` | `result` ou `error` |

A descrição detalhada dos contratos HTTP está em [Endpoints da API](../api/endpoints.md).

---

## 10. Configuração da URL do backend

Os componentes `Maker` e `Breaker` utilizam a variável:

```text
REACT_APP_BACKEND_URL
```

No código:

```tsx
const backendUrl = process.env.REACT_APP_BACKEND_URL;
```

Essa variável define a URL base utilizada para construir as chamadas HTTP.

### 10.1. Configuração no Dockerfile

O arquivo `frontend/Dockerfile` declara:

```dockerfile
ARG REACT_APP_BACKEND_URL=""

ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}
```

O `ARG` recebe um valor durante a construção da imagem.

O `ENV` disponibiliza o valor como variável de ambiente durante o processo de build.

O Create React App incorpora as variáveis `REACT_APP_*` no bundle durante a compilação.

Por isso, a variável não funciona como uma configuração dinâmica que o Nginx pode alterar depois que os arquivos JavaScript já foram compilados.

### 10.2. Configuração no Docker Compose

No serviço `frontend`, o `docker-compose.yml` utiliza:

```yaml
build:
  context: ./frontend
  dockerfile: Dockerfile
  args:
    REACT_APP_BACKEND_URL: ""
```

O valor é uma string vazia.

Na imagem pública usada no Kubernetes, o build também utiliza o valor padrão
vazio do Dockerfile; o chart não recompila o React.

Com isso, a expressão:

```tsx
`${backendUrl}/create`
```

resulta em:

```text
/create
```

E:

```tsx
`${backendUrl}/guess/${gameId}`
```

resulta em:

```text
/guess/aB12cD34
```

Esses caminhos são relativos à origem atual do navegador.

### 10.3. Por que utilizar caminhos relativos?

A aplicação é disponibilizada pelo Nginx e utiliza o mesmo host para servir o frontend e encaminhar as requisições da API.

O navegador acessa:

```text
http://localhost:8080
```

Quando o React executa:

```javascript
fetch('/create');
```

A requisição é enviada para:

```text
http://localhost:8080/create
```

O Nginx identifica o caminho e encaminha a chamada ao backend Flask.

O frontend não precisa conhecer o endereço interno:

```text
http://backend:5000
```

Esse endereço é utilizado na comunicação entre containers Docker, não pelo navegador do usuário.

---

## 11. Estilização da aplicação

A aplicação utiliza CSS tradicional, separado em dois arquivos principais:

```text
src/index.css
src/App.css
```

### 11.1. index.css

O arquivo `index.css` é importado no ponto de entrada:

```javascript
import './index.css';
```

Ele define estilos globais, como:

- Margens do documento.
- Família tipográfica.
- Suavização de fontes.
- Fonte utilizada em elementos `code`.

Exemplo:

```css
body {
    margin: 0;

    font-family:
        -apple-system,
        BlinkMacSystemFont,
        'Segoe UI',
        'Roboto',
        sans-serif;
}
```

### 11.2. App.css

O arquivo `App.css` é importado pelo componente principal:

```tsx
import './App.css';
```

Ele define os estilos gerais da interface.

Entre os seletores utilizados estão:

| Seletor | Finalidade |
|---|---|
| `body` | Define fonte e fundo da página. |
| `nav` | Estiliza o menu principal. |
| `nav ul` | Remove os marcadores da lista de navegação. |
| `nav ul li` | Organiza os itens do menu. |
| `nav ul li a` | Define a aparência dos links. |
| `div` | Aplica espaçamento aos elementos `div`. |
| `form` | Define fundo, espaçamento, bordas e sombra dos formulários. |
| `input[type="text"]` | Estiliza os campos de texto. |
| `button` | Define a aparência dos botões. |
| `.incorrect` | Diferencia visualmente palpites incorretos. |
| `.error` | Estiliza mensagens de erro. |
| `p` | Define a apresentação dos parágrafos. |

### 11.3. Classes condicionais

O componente `Breaker` utiliza classes CSS de acordo com o resultado recebido.

Exemplo:

```tsx
<p
    className={
        result.startsWith('Result: Incorrect')
            ? 'incorrect'
            : ''
    }
>
    {result}
</p>
```

O resultado incorreto recebe a classe `incorrect`.

A mensagem de erro utiliza:

```tsx
<p className="error">
    {error}
</p>
```

Essas classes são declaradas em `App.css`.

**Observação:** o arquivo CSS utiliza seletores globais, inclusive para elementos `div` e `p`. Isso significa que as regras podem afetar diferentes partes da interface. Uma melhoria futura seria adotar classes mais específicas para cada área ou componente.

---

## 12. Build e publicação com Docker

O frontend é construído e executado por meio de uma imagem Docker com dois estágios.

Essa estratégia é chamada de *multi-stage build*.

O primeiro estágio utiliza Node.js para compilar o projeto React.

O segundo utiliza Nginx para servir os arquivos gerados.

### 12.1. Estágio de construção — Node.js

O Dockerfile começa com:

```dockerfile
FROM node:18.17.0-alpine AS builder
```

Esse estágio utiliza Node.js 18.17.0 sobre Alpine Linux.

O diretório de trabalho é:

```dockerfile
WORKDIR /app
```

Em seguida, são copiados os arquivos de dependências:

```dockerfile
COPY package.json package-lock.json ./
```

As dependências são instaladas com:

```dockerfile
RUN npm ci
```

O código-fonte é copiado:

```dockerfile
COPY . .
```

E a aplicação é compilada:

```dockerfile
RUN npm run build
```

O resultado é armazenado no diretório:

```text
/app/build
```

Esse diretório contém os arquivos estáticos necessários para executar a aplicação no navegador.

### 12.2. Estágio de publicação — Nginx

O segundo estágio utiliza:

```dockerfile
FROM nginx:1.28-alpine
```

O diretório padrão do Nginx é limpo:

```dockerfile
RUN rm -rf /usr/share/nginx/html/*
```

Em seguida, os arquivos compilados são copiados:

```dockerfile
COPY --from=builder /app/build /usr/share/nginx/html
```

A configuração personalizada é instalada:

```dockerfile
COPY default.conf /etc/nginx/conf.d/default.conf
```

O Nginx é iniciado em primeiro plano:

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

### 12.3. Por que utilizar dois estágios?

O navegador não precisa executar Node.js para utilizar a aplicação compilada.

Depois da construção, os arquivos HTML, CSS e JavaScript são estáticos.

Por isso, o estágio final utiliza apenas Nginx para disponibilizar esses arquivos.

As vantagens incluem:

- Imagem final mais enxuta.
- Separação entre construção e execução.
- Menor quantidade de dependências no container final.
- Publicação dos arquivos otimizados.
- Separação das responsabilidades de build e servidor web.

---

## 13. Integração entre React, Nginx e Flask

O Nginx desempenha duas funções principais no serviço frontend:

1. Disponibilizar os arquivos estáticos da aplicação React.
2. Encaminhar as requisições da API para o backend Flask.

No Compose, o navegador acessa a porta publicada do frontend, 8080 por
padrão. No Kubernetes, a porta local 8080 é aberta pelo port-forward
documentado no [guia Kubernetes](../kubernetes/kubernetes.md).

O Nginx recebe as requisições na porta 80 dentro do container.

### 13.1. Endereços utilizados

| Componente | Endereço |
|---|---|
| Navegador | `http://localhost:8080` |
| Nginx dentro do container | Porta `80` |
| Backend na rede Compose ou no namespace Kubernetes | `http://backend:5000` |
| Endpoint de criação | `/create` |
| Endpoint de palpites | `/guess/<game_id>` |
| Endpoint de saúde | `/health` |

### 13.2. Fluxo da interface

Quando o usuário acessa:

```text
http://localhost:8080
```

O Nginx disponibiliza o `index.html` e os arquivos compilados do React.

O navegador executa o JavaScript e inicializa a aplicação.

### 13.3. Fluxo da API

Quando o componente `Maker` executa:

```javascript
fetch('/create', {
    method: 'POST'
});
```

A requisição chega ao Nginx.

A configuração do Compose identifica o caminho `/create` e encaminha a
chamada ao upstream `flask_backend`.

O upstream utiliza:

```nginx
server backend:5000 resolve;
```

Assim, o Nginx encontra o serviço backend pela resolução DNS interna do Docker.
No Kubernetes, o ConfigMap do chart usa `proxy_pass http://backend:5000`
diretamente, resolvendo o Service pelo DNS do cluster; não usa o upstream
`flask_backend` nem o resolvedor `127.0.0.11` do Compose.

### 13.4. Configuração das rotas no Nginx

Na configuração Compose, o arquivo `frontend/default.conf` possui as regras
abaixo. No Kubernetes, as mesmas rotas são encaminhadas ao Service
`backend:5000` pela configuração montada a partir do ConfigMap.

```nginx
location = /create {
    proxy_pass http://flask_backend;
}
```

Encaminha a criação de partidas.

```nginx
location /guess/ {
    proxy_pass http://flask_backend;
}
```

Encaminha as tentativas de adivinhação.

```nginx
location = /health {
    proxy_pass http://flask_backend;
}
```

Encaminha as verificações de saúde.

A configuração também possui:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Essa regra permite que caminhos da aplicação React sejam atendidos pelo documento principal.

Por exemplo, quando o navegador acessa:

```text
http://localhost:8080/maker
```

O Nginx pode entregar `index.html`, e o React Router identifica a rota `/maker`.

### 13.5. Fluxo completo

```mermaid
sequenceDiagram
    participant U as Usuário
    participant R as React
    participant N as Nginx
    participant F as Flask
    participant D as Repositório

    U->>N: GET /maker
    N-->>U: index.html e arquivos estáticos
    U->>R: Renderiza Maker
    U->>R: Informa senha e envia formulário
    R->>N: POST /create
    N->>F: Encaminha POST /create
    F->>D: store(game_id, data)
    D-->>F: Operação de armazenamento
    F-->>N: JSON com game_id
    N-->>R: Resposta HTTP
    R-->>U: Exibe identificador
```

O Nginx não executa as regras do jogo. Ele apenas disponibiliza o frontend e encaminha as requisições.

O processamento da partida e a avaliação dos palpites são responsabilidades do backend Flask.

---

## 14. Testes do frontend

O projeto utiliza duas estratégias principais de testes:

- Testes de componentes com Jest e React Testing Library.
- Testes de ponta a ponta com Cypress.

### 14.1. Testes com Jest

Os testes unitários e de componentes estão junto ao código-fonte.

Arquivos identificados:

```text
src/App.test.tsx
src/components/Breaker.test.tsx
```

O arquivo `App.test.tsx` verifica a renderização dos links de navegação:

- Home.
- Maker.
- Breaker.

O arquivo `Breaker.test.tsx` verifica:

- Renderização do componente.
- Envio de um palpite com resposta correta.
- Tratamento de resposta HTTP 404.

### 14.2. React Testing Library

A biblioteca permite renderizar componentes e interagir com eles em ambiente de teste.

Exemplo:

```tsx
import {
    render,
    screen
} from '@testing-library/react';

import App from './App';

test('renders home link', () => {
    render(<App />);

    const homeLink = screen.getByText(/Home/i);

    expect(homeLink).toBeInTheDocument();
});
```

O teste:

1. Renderiza o componente `App`.
2. Procura o texto `Home`.
3. Verifica se o elemento está presente na interface.

### 14.3. Simulação de requisições com jest-fetch-mock

O arquivo:

```text
src/setupTests.ts
```

configura o mock da API Fetch.

Trecho:

```typescript
import '@testing-library/jest-dom';
import fetchMock from 'jest-fetch-mock';

fetchMock.enableMocks();

global.fetch = require('jest-fetch-mock');
```

Isso permite simular respostas HTTP sem precisar de um backend Flask em execução.

Exemplo:

```tsx
fetch.mockResponseOnce(
    JSON.stringify({
        result: 'Correct'
    })
);
```

O teste pode então verificar o resultado apresentado pelo componente.

### 14.4. Testes com Cypress

O Cypress executa testes que simulam a navegação e as interações de um usuário real.

O teste principal está em:

```text
cypress/e2e/fulltest.cy.ts
```

O fluxo testado inclui:

1. Abrir a página inicial.
2. Acessar a tela Maker.
3. Informar uma palavra aleatória.
4. Criar uma partida.
5. Capturar o identificador retornado.
6. Navegar até Breaker.
7. Informar o identificador.
8. Enviar o palpite correto.
9. Enviar uma tentativa com tamanho inválido.
10. Verificar as mensagens apresentadas.

Esse teste percorre o fluxo de criação e participação em uma partida, integrando frontend e backend.

**Importante:** os testes Cypress pressupõem que a aplicação e a API estejam acessíveis no ambiente configurado para execução.

---

## 15. Executando o frontend localmente

Para executar o frontend sem Docker, é necessário possuir Node.js e npm instalados.

Entre no diretório:

```bash
cd frontend
```

Instale as dependências:

```bash
npm install
```

Inicie o servidor de desenvolvimento:

```bash
npm start
```

O Create React App disponibiliza a aplicação no endereço padrão:

```text
http://localhost:3000
```

Nesse modo, é importante configurar corretamente `REACT_APP_BACKEND_URL` para que as chamadas `fetch()` encontrem o backend.

Se a variável estiver vazia, as chamadas serão relativas à origem do servidor de desenvolvimento. Nesse cenário, é necessário que exista um proxy ou outra configuração capaz de encaminhar `/create` e `/guess/...` ao Flask.

### 15.1. Compilando para produção

Para gerar os arquivos estáticos:

```bash
npm run build
```

Os arquivos compilados serão gerados em:

```text
frontend/build/
```

Esse diretório é utilizado pelo segundo estágio do Dockerfile.

### 15.2. Executando com Docker Compose

A partir da raiz do projeto:

```bash
docker compose up -d --build
```

O serviço frontend será construído e executado com Nginx.

A aplicação ficará disponível em:

```text
http://localhost:8080
```

Para acompanhar os logs:

```bash
docker compose logs -f frontend
```

Para verificar o estado dos containers:

```bash
docker compose ps
```

Para interromper os serviços:

```bash
docker compose down
```

---

## 16. Limitações e oportunidades de melhoria

A arquitetura atual atende às funcionalidades principais do jogo, mas existem pontos que podem ser aprimorados.

| Área | Situação atual | Possível melhoria |
|---|---|---|
| Organização da API | `fetch()` está diretamente nos componentes. | Criar um módulo de serviços HTTP. |
| Tratamento de erros | `Maker` registra erros no console, sem mensagem visual. | Exibir mensagens de erro ao usuário. |
| Tratamento de erros | `Breaker` converte qualquer erro em `Game not found`. | Diferenciar erro HTTP 404, falha de rede e erro interno. |
| Respostas HTTP | `Maker` não verifica `response.ok`. | Validar o status antes de interpretar a resposta como sucesso. |
| Estado da aplicação | Os estados são locais aos componentes. | Avaliar compartilhamento de estado se novas funcionalidades exigirem. |
| Validação de formulário | Não existe validação explícita dos campos. | Validar valores antes de enviar à API. |
| Experiência do usuário | Não há estado visual de carregamento. | Desabilitar o botão e apresentar indicador durante a requisição. |
| Estilos | Existem seletores CSS globais. | Utilizar classes mais específicas ou CSS Modules. |
| Testes | O componente Maker não possui um arquivo de teste próprio. | Adicionar testes de criação, timeout e falhas HTTP. |
| Navegação | Não existe rota personalizada para caminhos desconhecidos. | Criar uma página 404. |
| Segurança | O campo da palavra secreta utiliza `type="text"`. | Avaliar `type="password"` para ocultar a palavra digitada. |

### 16.1. Centralização das chamadas HTTP

Atualmente, `Maker` e `Breaker` constroem suas requisições diretamente.

Uma possível evolução seria criar:

```text
src/
│
├── components/
│   ├── Home.tsx
│   ├── Maker.tsx
│   └── Breaker.tsx
│
└── services/
    └── gameApi.ts
```

O arquivo `gameApi.ts` poderia concentrar as chamadas:

```typescript
export async function createGame(password: string) {
    const response = await fetch('/create', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ password })
    });

    if (!response.ok) {
        throw new Error('Não foi possível criar a partida');
    }

    return response.json();
}
```

Esse código é um exemplo de melhoria arquitetural. O módulo `services/gameApi.ts` não existe na versão atual.

As vantagens dessa separação seriam:

- Evitar duplicação de configuração HTTP.
- Centralizar o tratamento de erros.
- Facilitar testes.
- Simplificar os componentes.
- Facilitar futuras alterações na API.

---

## 17. Documentação relacionada

Para compreender melhor os elementos que compõem o frontend, consulte:

- [Componentes React](componentes.md)
- [Navegação do Frontend](navegacao.md)
- [React](react.md)
- [TypeScript](typescript.md)
- [JavaScript](javascript.md)
- [HTML](html.md)
- [CSS](css.md)
- [Endpoints da API](../api/endpoints.md)
- [Nginx do Frontend](../nginx/frontend-nginx.md)
- [Testes com Jest](../testes/jest.md)
- [Testes E2E com Cypress](../testes/cypress.md)

---

## 18. Considerações finais

O frontend do Guess Game utiliza React e TypeScript para construir uma interface organizada em componentes.

O arquivo `index.js` inicializa a aplicação, enquanto `App.tsx` organiza a navegação por meio do React Router.

O componente `Home` apresenta os atalhos de navegação, `Maker` permite criar partidas e `Breaker` permite enviar palpites.

A comunicação com o backend é realizada por requisições HTTP utilizando `fetch()`, com respostas JSON processadas pelos próprios componentes.

Na implantação com Docker, o React é compilado em um estágio Node.js e os arquivos gerados são disponibilizados pelo Nginx. O mesmo Nginx encaminha as chamadas da API para o backend Flask.

Essa organização separa a interface, a navegação, o processamento do backend e a infraestrutura de publicação, permitindo compreender o caminho completo de uma interação do usuário até o processamento da partida.