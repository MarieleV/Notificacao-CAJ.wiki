# Instalação e execução

Há dois jeitos de rodar: com Docker, que sobe tudo de uma vez, ou com Node.js, melhor para quem vai mexer no código.

## Com Docker

Precisa só do Docker com Docker Compose. O banco de usuários já vem junto.

```bash
git clone https://github.com/MarieleV/Notificacao-CAJ.git
cd Notificacao-CAJ
cp .env.example .env
```

Preencha `POSTGRES_PASSWORD`, `JWT_SECRET` e `ENCRYPTION_KEY` no `.env` (veja [como gerar](https://github.com/MarieleV/Notificacao-CAJ/wiki/Variaveis-de-Ambiente#como-gerar-os-segredos)) e suba:

```bash
docker compose up -d --build
docker compose exec backend node scripts/criar-admin.js admin "Nome do Administrador" "SenhaForte123"
```

O segundo comando é só na primeira vez. Troque a senha do exemplo. O sistema abre em <http://localhost:8080>.

| Comando | Para quê |
| --- | --- |
| `docker compose ps` | Ver se os três contêineres estão *healthy* |
| `docker compose logs -f backend` | Acompanhar as mensagens da API |
| `docker compose up -d --build` | Aplicar mudanças no código |
| `docker compose down` | Parar tudo; os usuários continuam salvos |

> **Cuidado:** `docker compose down -v` apaga também o banco de usuários.

## Com Node.js

Precisa de Node.js, npm e um banco PostgreSQL. O projeto usa o Supabase; a conexão indicada é a *Transaction pooler*, porta 6543.

**1. Back-end**

```bash
cd backend-caj
npm install
cp .env.example .env
```

Preencha `DATABASE_URL`, `JWT_SECRET` e `ENCRYPTION_KEY` no `.env`. Depois:

```bash
npm run criar-admin -- admin "Nome do Administrador" "SenhaForte123"   # só na primeira vez
npm run dev
```

A API responde em `http://localhost:3000/api`.

**2. Front-end**, em outro terminal

```bash
cd front-end
npm install
```

Crie o arquivo `.env` com a linha abaixo. Sem ela, o front-end local chama a API **de produção**.

```env
VITE_API_URL=http://localhost:3000/api
```

```bash
npm run dev
```

O sistema abre em <http://localhost:5173>.

## Recuperar o acesso de administrador

Rode `criar-admin` com o login que já existe. Ele volta a ser administrador ativo e recebe a senha nova.

## Publicar na Vercel

São dois projetos, um para `front-end` e outro para `backend-caj`. No do back-end, cadastre em *Settings → Environment Variables*: `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN` e `ENCRYPTION_KEY`. Se o site ficar em outro endereço, cadastre também `CORS_ORIGINS`.

## Problemas comuns

| Sintoma | Causa provável |
| --- | --- |
| Ninguém consegue entrar | Falta `DATABASE_URL` ou `JWT_SECRET`, ou o segredo tem menos de 32 caracteres |
| Não dá para salvar a chave do Gemini | Falta `ENCRYPTION_KEY`, ou ela não tem 64 caracteres hexadecimais |
| O site abre, mas o navegador bloqueia as chamadas à API | O endereço do site não está em `CORS_ORIGINS` |
| Mudanças no back-end local não aparecem | O `VITE_API_URL` não foi definido |
| Os usuários da produção não existem no Docker | O banco do Docker é separado e começa vazio |
| Documento sai sem logo | Falta o arquivo `backend-caj/public/logo-docx-vale.jpg` |
