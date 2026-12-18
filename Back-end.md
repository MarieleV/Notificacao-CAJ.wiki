# Back-end

API em Node.js, na pasta `backend-caj`. A lista de rotas com entradas e saídas está em [API](https://github.com/MarieleV/Notificacao-CAJ/wiki/API).

## Entrada e rotas

`src/index.js` carrega o `.env` (`dotenv`), cria o app Express, ativa o CORS só para as origens permitidas (`CORS_ORIGINS`, URLs separadas por vírgula; se vazia, o front-end publicado `https://notificacao-caj-7ncb.vercel.app` e o ambiente local `http://localhost:5173`), habilita JSON no corpo e monta as rotas sob `/api`. O servidor só escuta uma porta (padrão 3000) quando o arquivo é executado diretamente; na Vercel o app é exportado como função.

Só `POST /api/auth/login` é pública. As demais rotas passam por `requireAuth`, e as de usuários também por `requireAdmin` (seção [Autenticação e usuários](#autentica%C3%A7%C3%A3o-e-usu%C3%A1rios)).

| Método e rota | Controller | Usada por |
| --- | --- | --- |
| `POST /api/auth/login` | `authController.login` | Tela de login (pública) |
| `GET /api/auth/me` | `authController.me` | Dados do usuário do token |
| `PUT /api/auth/senha` | `authController.trocarSenha` | Troca da própria senha (barra lateral) |
| `GET /api/funcionarios` | `funcionarioController.list` | Buscas de funcionário do Redator e da Ouvidoria (usuário logado) |
| `GET`, `PUT`, `DELETE /api/auth/gemini` | `authController.geminiStatus`, `salvarGemini` e `removerGemini` | Situação, cadastro e remoção da própria chave do Gemini (barra lateral) |
| `GET`, `POST /api/usuarios` | `userController.list` e `create` | Gestão de Usuários (admin) |
| `PUT`, `DELETE /api/usuarios/:id` | `userController.update` e `remove` | Gestão de Usuários (admin) |
| `PUT /api/usuarios/:id/senha` | `userController.resetSenha` | Gestão de Usuários (admin) |
| `POST /api/gerar` | `aiController.generateNotification` | Redator de Notificação |
| `POST /api/exportar_word` | `exportInfracaoWord` | Redator de Notificação |
| `POST /api/exportar_pdf` | `exportInfracaoPdf` | Redator de Notificação |
| `POST /api/exportar_parecer_word` | `exportParecerWord` | Ouvidoria e Retorno de Defesa |
| `POST /api/exportar_parecer_pdf` | `exportParecerPdf` | Ouvidoria e Retorno de Defesa |

## Controllers

Os controllers só validam a entrada e traduzem o resultado em resposta HTTP. Erros saem como `{ detail: mensagem }` com status 400 (entrada inválida) ou 500 (falha interna).

- `generateNotification`: exige `textos_base` (lista). Repassa `dataConstatacao`, `protocolo`, `funcionario` e `equipe` ao serviço de IA.
- Exportação de parecer: exige `texto_final`; usa `tipoCaso` apenas no nome do arquivo do cabeçalho `Content-Disposition`. Os demais campos enviados pelas telas (`protocolo`, `numeroProcesso`, `decisao` etc.) são ignorados. Por isso as telas de Ouvidoria e de Defesa podem enviar payloads diferentes para as mesmas rotas.
- Exportação de Auto de Infração: exige `texto_final` e repassa o corpo inteiro ao serviço.

## Serviço de IA (`aiService.js`)

Usa o modelo definido em `GEMINI_MODEL` (padrão **gemini-3.8-flash**; o `gemini-2.5-flash` deixou de aceitar chaves novas em novembro/2026) com a chave do **próprio usuário logado**. O `aiController` lê a chave cifrada do banco (`userService.getGeminiKey`) e a decifra só no servidor; o navegador não envia a chave na geração. Sem chave cadastrada, a geração responde 400 com “Cadastre sua chave do Gemini em “Minha chave do Gemini”, no rodapé da barra lateral.”. Os casos que não usam IA funcionam mesmo sem a chave: só o código 20012 e só o código 20013.

**Notificação para Atualização Cadastral (20013).** O modelo do 20013 é uma carta, sem fato gerador nem penalidade, e por isso nunca vai para a IA (`ehTextoLivre`). Sozinho, sai a carta exata do modelo, um parágrafo por linha, seguida de uma linha em branco e das linhas Data da constatação, Protocolo, Funcionário e Equipe. Junto com outros códigos, a IA consolida só as outras infrações, e a carta vem depois delas, inteira, separada por uma linha em branco (PA-18).

O prompt instrui o modelo a agir como assistente jurídico e a **consolidar** as infrações selecionadas num formato obrigatório, sem saudações:

1. Descrição do fato gerador
2. Dispositivo legal infringido
3. Data da constatação, Protocolo, Funcionário e Equipe (preenchidos pelo código com os metadados, ou “Não informada/o”)
4. Penalidade prevista

Quando há mais de uma infração, o modelo deve somar as informações nos campos 1, 2 e 4 de forma coesa. A resposta é devolvida como texto simples (`texto_gerado`).

**Modelo reserva e novas tentativas (`gerarComModelos`).** Desde novembro/2026 o `gemini-3.8-flash` devolve 503 (“high demand”) com frequência para chaves gratuitas, que o Google deixa por último quando falta capacidade; a cota gratuita dele também é pequena (cerca de 20 pedidos por dia por chave, segundo relatos de desenvolvedores). Por isso o serviço tenta os modelos em ordem:

1. o principal (`GEMINI_MODEL`, padrão `gemini-3.8-flash`): em 500 ou 503, espera 1,5 s e tenta mais uma vez; em 429 (cota esgotada), passa direto ao reserva;
2. o reserva (`GEMINI_MODEL_RESERVA`, padrão `gemini-3.5-flash-lite`), com a mesma regra.

Se todos falharem, a API responde 429 (“A cota gratuita da sua chave do Gemini acabou por hoje...”) ou 503 (“O Gemini está sobrecarregado no momento...”). Outros erros, como chave inválida ou modelo inexistente, são devolvidos na hora, sem repetir.

## Serviço de documentos (`documentService.js`)

Desenha os arquivos do zero, sem templates do Word. Há dois tipos de documento.

**Parecer (Ouvidoria e Defesa)** – `buildParecerWord` e `buildParecerPdf`. Documento simples: o `texto_final` linha a linha, A4, margem de cerca de 2 cm, fonte 11 pt (Arial no Word, Helvetica no PDF), texto justificado.

**Auto de Infração** – `buildInfracaoWord` e `buildInfracaoPdf`. Documento estruturado em quadros:

1. Cabeçalho com logo, “COMPANHIA ÁGUAS DE JOINVILLE”, “AUTO DE INFRAÇÃO - CFC” e data e hora de geração (fuso America/Sao\_Paulo).
2. Quadro de dados do cliente: matrícula, categoria, nº do hidrômetro, cliente, endereço, bairro, localização e CEP.
3. Texto da infração (o `texto_final` revisado), o parágrafo de **Defesa** (prazo de 15 dias úteis, contraditório e ampla defesa) e os **canais de atendimento** (textos fixos no código).
   - Só quando a penalidade é **Multa + Padronização** (campo `padronizacao: true` no corpo da requisição): bloco **Informações para padronização da ligação de água**, como última parte do quadro principal, colado aos canais de atendimento (no Word, uma linha a mais da mesma tabela; um quadro separado empurrava o Word para 2 páginas), com os passos a) a d) (solicitar o deslocamento do cavalete/ramal, adquirir a caixa padrão CAJ, instalar e pedir vistoria, deslocamento pela CAJ após a aprovação) e o aviso **Importante** de não deslocar o cavalete por conta própria. O texto fica nas constantes `PADRONIZACAO_TITULO` e `PADRONIZACAO_ITENS`, as mesmas no Word e no PDF. Com **Apenas Multa**, ou sem o campo, o documento sai sem esse quadro.
4. Quadro do destinatário.
5. **Aviso de Recebimento (AR)** com tentativas, nome legível, documento e data de recebimento.

Campos de cliente não informados saem como marcadores (`{NOME_CLIENTE_MORADOR}`, `{AUTO_INFRACAO}` etc.). No PDF, o objetivo é que o documento e o AR caibam numa folha só: o texto das infrações começa em 9 pt e, se não couber, a fonte é reduzida até 7,5 pt (o `buildInfracaoPdf` monta rascunhos descartáveis e fica com a maior fonte que cabe). Se nem assim couber, o quadro principal continua na página seguinte, com borda em cada página, e os blocos de Defesa, Canais e padronização, o Destinatário e o AR nunca são cortados: se não couberem no resto da página, passam inteiros para a próxima (PA-20).

No Word, o mesmo objetivo de caber numa folha é buscado de outro jeito, porque o Word não permite medir o texto antes de montar o arquivo. O documento é compacto (margens de 1,27 cm em cima e embaixo, logo de 72 px e linhas finas de 4 pt entre os quadros), e a fonte **só do texto da notificação** é escolhida pelo tamanho do texto (`tamanhoFonteInfracaoWord`): 10 pt, 9 pt, 8 pt ou 7,5 pt, conforme um “peso” que soma os caracteres, 60 por parágrafo e 850 quando há o bloco de padronização. As faixas (`FAIXAS_FONTE_WORD`) foram calibradas em dezembro/2026 contando as páginas no próprio Word: sem padronização, cabem numa página textos de até cerca de 3.600 de peso; com padronização, até cerca de 2.400 (umas três vezes uma notificação comum de um código). Acima disso, o Destinatário e o AR passam **inteiros** para a página 2, porque os parágrafos dos dois quadros ficam presos ao seguinte (`keepNext`). Se a calibração ficar defasada (outra versão do Word, textos muito diferentes), os valores a ajustar são `FAIXAS_FONTE_WORD` e `PESO_PADRONIZACAO`.

**Regras de formatação do texto** (compartilhadas por Word e PDF):

- `**texto**` vira negrito.
- Apenas no parecer, ficam inteiras em negrito (função `isFullBoldLine`) as linhas que começam com:
  - um número de dois dígitos seguido de ponto (`01.`, `02.`, `04.` etc.), `OBJETO:` ou `DECISÃO:`;
  - um numeral romano de `I` a `XXXIX` seguido do travessão “–” (`IV – DA DECISÃO ADMINISTRATIVA`);
  - um numeral romano seguido de hífen comum, só quando o resto da linha está todo em maiúsculas (`VI - CONCLUSÃO`). Assim os incisos citados da resolução, que usam hífen e texto normal (`V - Derivação do ramal predial antes do hidrômetro`), não ficam em negrito.
- `[EDIÇÃO PECULIAR]` e `<adicionar fato novo ao processo>` são marcadores de revisão e saem em vermelho (`#FF0000`) no Word, no PDF e na pré-visualização da Ouvidoria. A lista fica em `RED_MARKERS`, repetida no `documentService.js` e no `useProcessoOuvidoria`; as duas precisam ser mantidas iguais.
- Na resposta de defesa, os campos ainda não preenchidos (`R$ XXX,XX`, `XX/XX/XXXX`, `$$$$$$$$$$$`, “indeferida/deferida parcialmente” etc.) também saem em vermelho. Isso só acontece quando a requisição traz `marcar_pendencias: true`, enviado pelo Retorno de Defesa; os pareceres da Ouvidoria não mudam. A regra fica em `PENDENCIAS_REGEX`, repetida no `documentService.js` e em `utils/pendenciasDefesa.ts` (front-end); as duas precisam ser mantidas iguais. No PDF, o parágrafo com campo pendente sai alinhado à esquerda, porque justificado em várias cores fica com espaços desiguais; preenchido, volta a ser justificado.
- No PDF do parecer, o espaço entre um trecho em negrito e o seguinte fica no fim do trecho anterior (`moverEspacoInicial`), porque o PDFKit apara os espaços das pontas ao justificar (PA-67).
- O logo é lido de `public/logo-docx-vale.jpg`; se o arquivo não for encontrado, o documento é gerado sem ele. Na Vercel, a pasta `public` entra no pacote da função pelo `includeFiles` do `vercel.json` (PA-16).

## Utilitário de criptografia (`crypto.js`)

| Função | O que faz |
| --- | --- |
| `cifrar` / `decifrar` | Cifram e decifram texto com AES-256-GCM usando a `ENCRYPTION_KEY` (64 caracteres hexadecimais). O resultado tem o formato `v1:<iv>:<tag>:<conteúdo>`; um valor alterado ou uma chave mestra diferente faz `decifrar` falhar. Sem `ENCRYPTION_KEY` válida, as duas funções lançam erro |

## Autenticação e usuários

- **Banco.** `db/pool.js` abre um pool de conexões (`pg`, no máximo 3) com o Postgres indicado em `DATABASE_URL`, com SSL fora do ambiente local. Para a Vercel, recomenda-se o *Transaction pooler* do Supabase (porta 6543). `db/schema.sql` cria a tabela `usuarios` (`id`, `usuario` único, `nome`, `senha_hash`, `perfil` `admin` ou `usuario`, `ativo`, `criado_em`, `atualizado_em`) e ativa o RLS sem políticas, o que bloqueia o acesso pela API pública do Supabase.
- **Login (`authService`).** Compara a senha com o hash (bcrypt). Quando o usuário não existe, compara com um hash fictício, para que o tempo de resposta não revele quais logins existem. Usuários inativos não entram. A rota tem limite de 10 tentativas erradas por IP + usuário a cada 15 minutos, e as rotas logadas, de 300 requisições a cada 5 minutos por sessão (seção [Segurança e privacidade](https://github.com/MarieleV/Notificacao-CAJ/wiki/Seguranca)). O token é um JWT (HS256) assinado com `JWT_SECRET` (mínimo de 32 caracteres; sem ele, ninguém autentica) e vale por `JWT_EXPIRES_IN` (padrão `8h`).
- **`requireAuth`.** Exige `Authorization: Bearer <token>`, valida o token e consulta o usuário no banco a cada requisição. Assim, desativar um usuário ou mudar o perfil vale na hora. Responde 401 com `detail` (“Token de acesso ausente.”, “Sessão expirada...”, “Token inválido.”, “Usuário inativo ou inexistente.”).
- **`requireAdmin`.** Responde 403 para quem não tem perfil `admin`.
- **Regras de usuários (`userService`).** Login de 3 a 50 caracteres (letras minúsculas, números, ponto, hífen ou sublinhado), guardado em minúsculas; nome de 2 a 120 caracteres; senha de no mínimo 8 caracteres. Login repetido devolve 409. O admin não pode rebaixar, desativar nem excluir a própria conta. A troca da própria senha exige a senha atual.
- **Chave do Gemini por usuário.** Fica na coluna `gemini_api_key_enc`, cifrada com AES-256-GCM (`utils/crypto.js`) pela chave mestra `ENCRYPTION_KEY` (64 caracteres hexadecimais) do servidor. O formato é `v1:<iv>:<tag>:<conteúdo>`, e o GCM detecta qualquer alteração do valor. A API só informa se a chave existe e os 4 últimos caracteres; nunca devolve a chave. Ao salvar, exige de 20 a 200 caracteres, sem espaços. Se a `ENCRYPTION_KEY` for trocada, as chaves salvas deixam de ser lidas: a tela mostra “Não cadastrada” e o usuário precisa cadastrar de novo.
- **Primeiro administrador.** `npm run criar-admin -- <usuario> "<Nome>" "<senha>"` executa o `schema.sql` e cria o admin. Se o login já existir, ele é promovido a admin, reativado e recebe a nova senha.

## Deploy

O `vercel.json` usa `@vercel/node` com `src/index.js` como entrada, roteia todas as requisições para ele e inclui a pasta `public` no pacote. O CORS é aplicado só pelo Express. O back-end lê as variáveis `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `ENCRYPTION_KEY`, `GEMINI_MODEL` e `GEMINI_MODEL_RESERVA` (opcionais), `CORS_ORIGINS`, `PORT`, `DATABASE_SSL` e `TRUST_PROXY` (modelo em `.env.example`). As duas últimas são opcionais e não precisam ser cadastradas na Vercel: sem elas, o SSL só fica desligado para o banco local e a API confia em 1 proxy na Vercel e em nenhum fora dela (`config/proxy.js`). Na Vercel, elas são cadastradas em *Settings → Environment Variables*. O `.env` local está no `.gitignore`.
