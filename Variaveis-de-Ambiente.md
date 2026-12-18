# Variáveis de ambiente

Cada forma de rodar usa um `.env` próprio, com modelo em `.env.example`: na raiz (só Docker), em `backend-caj` e em `front-end`. Nenhum `.env` vai para o Git.

## Back-end

| Variável | Obrigatória | Para que serve |
| --- | --- | --- |
| `DATABASE_URL` | Sim | Conexão com o PostgreSQL dos usuários. No Docker, o `docker-compose.yml` já monta |
| `JWT_SECRET` | Sim | Assina os tokens de login. Mínimo de 32 caracteres |
| `ENCRYPTION_KEY` | Sim, para usar a IA | Cifra a chave do Gemini de cada usuário. 64 caracteres hexadecimais |
| `JWT_EXPIRES_IN` | Não | Duração do login. Padrão: `8h` |
| `CORS_ORIGINS` | Não | Sites que podem chamar a API, separados por vírgula e sem barra no fim |
| `GEMINI_MODEL` | Não | Modelo principal. Padrão: `gemini-3.8-flash` |
| `GEMINI_MODEL_RESERVA` | Não | Modelo usado se o principal falhar. Padrão: `gemini-3.5-flash-lite` |
| `PORT` | Não | Porta da API. Padrão: `3000` |
| `DATABASE_SSL` | Não | `true` ou `false`. Vazio desliga o SSL só para banco local |
| `TRUST_PROXY` | Não | Quantos proxies há na frente da API. Padrão: 1 na Vercel, 0 fora dela |

## Só no Docker (`.env` da raiz)

| Variável | Para que serve |
| --- | --- |
| `POSTGRES_PASSWORD` | Senha do banco, só com letras e números. Vale na primeira vez que o banco sobe; trocar depois não muda a senha |
| `ENDERECO` | `127.0.0.1` abre só neste computador; `0.0.0.0` abre para a rede |
| `PORTA` | Porta do site. Padrão: `8080` |

## Front-end

| Variável | Para que serve |
| --- | --- |
| `VITE_API_URL` | Endereço da API. Vazio usa a de produção. É gravado no build: depois de mudar, gere o build de novo |

## Como gerar os segredos

```bash
# JWT_SECRET
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
# ENCRYPTION_KEY
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# POSTGRES_PASSWORD
node -e "console.log(require('crypto').randomBytes(24).toString('hex'))"
```

> **Não troque a `ENCRYPTION_KEY` sem necessidade.** As chaves do Gemini já salvas deixam de ser lidas, e cada usuário precisa cadastrar a sua de novo. Trocar o `JWT_SECRET` só obriga todos a entrar outra vez.
