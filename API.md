# API

Endereço de produção: `https://notificacao-caj.vercel.app/api`. Todas as rotas abaixo ficam sob `/api`.

## Regras gerais

- Só `POST /auth/login` e `GET /saude` dispensam login. As demais exigem o cabeçalho `Authorization: Bearer <token>`.
- Entrada e saída em JSON, menos as rotas de exportação, que devolvem o arquivo.
- Os erros tratados pela API vêm como `{ "detail": "mensagem" }`.

| Status | Significado |
| --- | --- |
| 400 | Dado faltando ou inválido |
| 401 | Login errado, sem token, token vencido ou usuário inativo |
| 403 | A rota é só para administradores |
| 409 | Login já existe |
| 429 | Limite de requisições ou cota do Gemini esgotada |
| 500 | Falha interna |
| 503 | Gemini sobrecarregado |

Os limites são de 10 logins errados a cada 15 minutos, por IP e usuário, e de 300 requisições a cada 5 minutos, por sessão.

## Sessão e conta

| Rota | Acesso | Entrada e saída |
| --- | --- | --- |
| `POST /auth/login` | Público | `{ usuario, senha }` → `{ token, usuario }` |
| `GET /auth/me` | Logado | Dados do usuário do token |
| `PUT /auth/senha` | Logado | `{ senhaAtual, novaSenha }` |
| `GET /auth/gemini` | Logado | → `{ configurada, final }`, só com os 4 últimos caracteres |
| `PUT /auth/gemini` | Logado | `{ chave }` |
| `DELETE /auth/gemini` | Logado | Remove a própria chave |

## Usuários

| Rota | Acesso | Entrada |
| --- | --- | --- |
| `GET /usuarios` | Admin | – |
| `POST /usuarios` | Admin | `{ usuario, nome, senha, perfil }` |
| `PUT /usuarios/:id` | Admin | `{ nome?, perfil?, ativo? }` |
| `PUT /usuarios/:id/senha` | Admin | `{ senha }` |
| `DELETE /usuarios/:id` | Admin | – |

`perfil` aceita `admin` ou `usuario`.

## Documentos e consultas

| Rota | Entrada principal | Usada por |
| --- | --- | --- |
| `POST /gerar` | `textos_base` (lista), `dataConstatacao`, `protocolo`, `funcionario`, `equipe` → `{ texto_gerado }` | Redigir Notificação |
| `POST /exportar_word` e `/exportar_pdf` | `texto_final`, dados do cliente, `padronizacao` | Redigir Notificação |
| `POST /exportar_parecer_word` e `/exportar_parecer_pdf` | `texto_final`; opcionais `tipoCaso` e `marcar_pendencias` | Ouvidoria e Retorno de Defesa |
| `GET /funcionarios` | – | Buscas de funcionário |
| `GET /saude` | – | Docker, para saber se a API está no ar |

## Exemplo

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"usuario":"admin","senha":"SenhaForte123"}'
```

O funcionamento interno das rotas está em [Back-end](https://github.com/MarieleV/Notificacao-CAJ/wiki/Back-end).
