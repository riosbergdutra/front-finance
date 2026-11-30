# FinanceFlow — Frontend

Aplicação web do **FinanceFlow**, construída com Angular e TypeScript. Este repositório contém a interface utilizada para acessar os recursos da plataforma e se comunica com o backend por HTTP e WebSocket.

> Repositório do backend: [riosbergdutra/api-finance](https://github.com/riosbergdutra/api-finance)

## Visão geral

O frontend foi desenvolvido com foco em uma experiência web moderna, responsiva e organizada por funcionalidades.

Principais tecnologias e recursos da interface:

- Angular 21 e TypeScript.
- Angular Router e formulários reativos.
- Angular Material e Angular CDK.
- Gráficos com Chart.js e ng2-charts.
- Comunicação HTTP com a API.
- Comunicação em tempo real via WebSocket.
- Testes automatizados e2e com Playwright.
- Testes de unidade com o builder de testes do Angular/Vitest.
- Lint com Angular ESLint.

## Stack tecnológica

| Área | Tecnologias |
|---|---|
| Framework | Angular 21 |
| Linguagem | TypeScript 5.9 |
| Interface | Angular Material, Angular CDK |
| Gráficos | Chart.js, ng2-charts |
| Reatividade | RxJS |
| Testes unitários | Angular Unit Test Builder, Vitest |
| Testes e2e | Playwright |
| Qualidade | ESLint, angular-eslint |
| Build | Angular CLI / @angular/build |
| Gerenciador de pacotes | npm |

## Executar localmente

### Pré-requisitos

- Node.js em versão compatível com Angular 21.
- npm.
- Backend FinanceFlow disponível para os fluxos que dependem da API.

### 1. Clonar o projeto

```bash
git clone https://github.com/riosbergdutra/front-finance.git
cd front-finance
```

### 2. Instalar dependências

```bash
npm ci
```

### 3. Iniciar o servidor de desenvolvimento

```bash
npm start
```

Abra [http://localhost:4200](http://localhost:4200).

O servidor de desenvolvimento recarrega a aplicação quando os arquivos são alterados.

Por padrão, o ambiente de desenvolvimento aponta para:

- API: `http://localhost:8080`
- WebSocket: `ws://localhost:8080/ws/notifications`

Esses endereços podem ser ajustados no arquivo `src/app/environments/environment.ts`.

## Configuração de produção

O build de produção utiliza `src/app/environments/environment.prod.ts`. Essa configuração permite fornecer os endereços da API e do WebSocket em tempo de execução por meio de:

```javascript
window.__FINANCEFLOW_CONFIG__ = {
  apiUrl: 'https://api.seudominio.com',
  wsUrl: 'wss://api.seudominio.com/ws/notifications'
};
```

Esse objeto deve ser disponibilizado no navegador antes da inicialização da aplicação. Se os valores não forem informados, o frontend utiliza a própria origem para a API e deriva o endereço WebSocket correspondente.

Substitua os domínios de exemplo pelos endereços reais do seu ambiente. Configure também CORS, HTTPS, cookies e autenticação de forma compatível no backend.

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm start` | Inicia o servidor Angular local |
| `npm run build` | Gera o build padrão |
| `npm run build:prod` | Gera o build de produção |
| `npm test -- --watch=false` | Executa os testes unitários sem modo watch |
| `npm run test:coverage` | Executa testes com cobertura |
| `npm run e2e` | Executa os testes end-to-end com Playwright |
| `npm run e2e:ui` | Abre a interface de execução do Playwright |
| `npm run lint` | Executa o lint configurado no Angular |

### Build de produção

```bash
npm run build:prod
```

Os artefatos compilados são gerados no diretório `dist/`.

### Testes unitários

```bash
npm test -- --watch=false
```

### Testes end-to-end

```bash
npx playwright install
npm run e2e
```

O Playwright está configurado para executar os projetos Chromium Desktop e Mobile Chrome. A configuração inicia o servidor Angular automaticamente quando necessário.

### Lint

```bash
npm run lint
```

## Integração com o backend

O frontend e o backend são mantidos em repositórios independentes:

- Frontend: [front-finance](https://github.com/riosbergdutra/front-finance)
- Backend: [api-finance](https://github.com/riosbergdutra/api-finance)

O backend concentra autenticação, autorização, regras de negócio, persistência e integrações. O frontend consome os endpoints HTTP e o canal WebSocket disponibilizados pela API.

Para executar a aplicação completa localmente, inicie também os serviços necessários do backend seguindo as instruções do [README do backend](https://github.com/riosbergdutra/api-finance#readme).

## Organização do código

O código da aplicação está em `src/`. As funcionalidades de interface ficam organizadas em `src/app/`; ambientes e configurações de build ficam nos arquivos de configuração do Angular. Os testes e2e ficam em `e2e/`.

## Boas práticas

- Prefira `npm ci` para instalações reproduzíveis em CI.
- Não versione credenciais, tokens ou configurações privadas.
- Mantenha os endereços de API e WebSocket específicos por ambiente.
- Utilize HTTPS e WSS em produção.
- Execute build, testes e lint antes de publicar alterações.
- Mantenha frontend e backend compatíveis quanto a contratos, autenticação e CORS.

---

Desenvolvido como parte do **FinanceFlow**.
