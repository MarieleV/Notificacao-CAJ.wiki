# Arquitetura

## Visão geral

O projeto é um monorepo com duas aplicações independentes, que podem ser publicadas separadamente.

- **Front-end** (`/front-end`): SPA em React + TypeScript. Concentra a interface, a leitura de planilhas, os cálculos do dia a dia e a montagem da maior parte dos textos.
- **Back-end** (`/backend-caj`): API REST em Node.js (Express 5, CommonJS), executada como função serverless na Vercel. Faz o que não convém fazer no navegador: autenticar usuários, chamar a IA e desenhar os arquivos Word e PDF. O único dado guardado no servidor é a tabela de usuários, num Postgres do Supabase.

```
Navegador (SPA React)  ──fetch / JSON + JWT──►  API Express (Vercel)  ──►  Google Gemini (gemini-3.8-flash)
  │ sessionStorage · localStorage · IndexedDB          │
  │ planilhas .xlsx lidas no próprio navegador          ├─ Postgres (Supabase): tabela usuarios
                                                        └─ docx e pdfkit ──► arquivo (Blob) ──► download
```

### Onde cada dado fica

No servidor fica só a tabela `usuarios` (login, nome, hash da senha, perfil, status e a chave do Gemini de cada usuário, cifrada). Todo o estado de trabalho fica no navegador:

| Armazenamento | Duração | O que guarda |
| --- | --- | --- |
| Memória (RAM) | Até recarregar a página | Planilhas brutas do Controle de Análises; textos temporários da calculadora |
| `sessionStorage` | Enquanto a aba estiver aberta | Formulários das telas, texto gerado, lotes de casos (Redator, Retorno de Defesa e Tabela de Multas) |
| `localStorage` | Até clicar em **Sair** ou 7 dias sem atualização | Estado do Controle de Análises (chave `@ControleAnalises:state`) |
| `localStorage` | Até o token vencer (8h) ou clicar em Sair | Token JWT e dados do usuário logado (`caj_auth_token` e `caj_auth_user`) |
| IndexedDB (`redator-db`) | Até clicar em **Sair** ou 7 dias sem atualização | Base de dados de clientes carregada no Redator |

A seção [Persistência de estado](https://github.com/MarieleV/Notificacao-CAJ/wiki/Dados-no-Navegador) detalha esse modelo e as regras de privacidade.

### Decisões de arquitetura

- **Roteamento por hash** (`createHashRouter`): as URLs têm a forma `/#/multas`, o que dispensa regras de reescrita no servidor de hospedagem.
- **Lógica separada da interface:** cada tela tem um hook dedicado em `hooks/` com estado, regras e ações; o arquivo da tela só renderiza.
- **Back-end sem estado de trabalho:** cada requisição traz tudo de que precisa (token JWT, texto final, dados do cliente). O banco é consultado só para autenticar, gerir usuários e ler a chave do Gemini do usuário logado.
- **Textos montados no front-end:** os pareceres da Ouvidoria e das defesas são templates em TypeScript; a IA só é usada na tela de notificações.

## Stack tecnológico

### Front-end

| Item | Uso |
| --- | --- |
| React 18, TypeScript, Vite 6 (6.4.6) | Base da SPA e build |
| React Router 7 | Roteamento (`createHashRouter`, `Outlet`, `NavLink`) |
| Tailwind CSS 4 (4.3.5, plugin do Vite) | Estilização por classes utilitárias |
| Lucide React | Ícones |
| `xlsx` (SheetJS) 0.20.3 | Leitura de planilhas no navegador. Instalado do site do SheetJS, não do npm (seção [Segurança e privacidade](https://github.com/MarieleV/Notificacao-CAJ/wiki/Seguranca)) |
| `fetch` nativo | Comunicação com a API |

### Back-end

| Item | Uso |
| --- | --- |
| Node.js + Express 5 + `cors` | Servidor HTTP e CORS |
| `@google/generative-ai` | SDK do Gemini |
| `docx` | Geração de arquivos Word |
| `pdfkit` | Geração de arquivos PDF |
| `pg` | Conexão com o Postgres (Supabase) |
| `jsonwebtoken` e `bcryptjs` | Tokens de acesso (JWT) e hash de senhas |
| `express-rate-limit` | Limites de requisições: tentativas de login por IP + usuário e rotas logadas por sessão |
| `dotenv` | Leitura do `.env` em execução local |
| `crypto` (nativo do Node.js) | Cifra AES-256-GCM da chave do Gemini de cada usuário |
| Vercel (`@vercel/node`, `vercel.json`) | Deploy serverless |

### Dependências

O `package.json` do front-end veio de um template do Figma Make. As bibliotecas do template que não eram usadas (Material UI, Emotion, Radix, `react-hook-form`, `date-fns`, `recharts`, `jspdf` etc.) foram removidas junto com a pasta `components/ui`, que era a única que as importava. As datas são tratadas por `utils/dates.ts`, escrito à mão, e os PDFs são gerados no back-end.

## Estrutura do repositório

```
Notificacao-CAJ
├─ docker-compose.yml · .env.example   sobe o sistema completo com Docker
├─ backend-caj
│  ├─ public/logo-docx-vale.jpg        logo usado nos documentos
│  ├─ scripts/criar-admin.js           cria a tabela de usuários e o primeiro admin
│  ├─ src
│  │  ├─ index.js                      entrada do Express
│  │  ├─ config/proxy.js               quantos proxies a API aceita como confiáveis
│  │  ├─ routes/indexRoutes.js         rotas /api/*
│  │  ├─ middlewares/authMiddleware.js requireAuth e requireAdmin
│  │  ├─ middlewares/limiteLogin.js    limite de tentativas de login (PA-28 e PA-31)
│  │  ├─ middlewares/limiteApi.js      limite geral das rotas logadas (PA-31)
│  │  ├─ controllers/                  ai, auth, document, funcionario, user
│  │  ├─ services/                     ai, auth, document, user
│  │  ├─ db/                           pool.js (conexão) e schema.sql (tabela usuarios)
│  │  ├─ data/funcionarios.js          lista de funcionários (entregue só a usuários logados)
│  │  └─ utils/                      crypto.js (cifra a chave do Gemini)
│  ├─ .env.example · vercel.json · package.json · Dockerfile · .dockerignore
└─ front-end
   ├─ index.html · vite.config.ts · package.json · .env.example · Dockerfile · .dockerignore · nginx.conf
   ├─ public/logo.resolucao.boa.(png|jpg)
   └─ src
      ├─ main.tsx · App.tsx
      ├─ routes/routes.ts
      ├─ contexts/AuthContext.tsx      sessão do usuário logado
      ├─ pages/                        5 telas de trabalho + Login, GerenciarUsuarios e Pagina404
      ├─ hooks/                        8 hooks (um por tela + useFiltroMatriculaLote, useFuncionarios e useSessionStorage)
      ├─ components/                   Layout, ProtectedRoute, AdminRoute, AlterarSenhaModal, ChaveGeminiModal, shared/, ouvidoria/
      ├─ services/                     api, auth, http, usuarios, funcionarios, notificacoes, defesas, categorias, ouvidoria
      ├─ utils/                        dates, masks, kvStorage, dadosLocais, controleAnalises, baseCliente
      └─ styles/                       index.css, tailwind.css, theme.css
```
