# Front-end

SPA em React e TypeScript, na pasta `front-end`.

## Camada de serviços do front-end (`src/services`)

### `auth.ts`, `http.ts` e `usuarios.ts`

- `auth.ts` define `API_BASE_URL` (`VITE_API_URL` ou, na falta dela, `https://notificacao-caj.vercel.app/api`) e cuida da sessão: `loginApi` chama `/auth/login` e grava o token e o usuário no `localStorage`; `getToken` descarta o token vencido (lê o `exp` do JWT, sem validar a assinatura, que é papel do back-end); `clearSession` apaga a sessão e dispara o evento `caj:auth-logout`.
- `http.ts` tem `apiFetch` (prefixa a URL, envia `Authorization: Bearer` e encerra a sessão se a API responder 401) e `throwApiError` (lança o `detail` devolvido pela API).
- `usuarios.ts` chama as rotas de gestão de usuários (`listarUsuarios`, `criarUsuario`, `atualizarUsuario`, `redefinirSenhaUsuario`, `excluirUsuario`), a troca da própria senha (`trocarMinhaSenha`) e a chave do Gemini do usuário (`obterStatusChaveGemini`, `salvarChaveGemini`, `removerChaveGemini`). Salvar ou remover a chave dispara o evento `caj:gemini-chave-alterada`.

### `api.ts`

Concentra as chamadas à API. As requisições passam por `apiFetch` (`http.ts`), que usa a URL base de `auth.ts` (`VITE_API_URL` ou, na falta dela, `https://notificacao-caj.vercel.app/api`), envia o token JWT e encerra a sessão quando a API responde 401.

| Função | Rota | Retorno |
| --- | --- | --- |
| `gerarNotificacaoApi` | `/gerar` | JSON com `texto_gerado` |
| `exportarWordApi` / `exportarPdfApi` | `/exportar_word` e `/exportar_pdf` | `Blob` |
| `exportarParecerWord` / `exportarParecerPDF` | `/exportar_parecer_word` e `/exportar_parecer_pdf` | `Blob` (Ouvidoria e Retorno de Defesa) |

Os tipos `GerarNotificacaoPayload`, `ExportarDocumentoPayload` e `ExportarParecerPayload` descrevem os corpos enviados. No `ExportarParecerPayload` só `texto_final` é obrigatório; a Ouvidoria envia também `numeroProcesso`, `tipoCaso` e `decisao`, e o Retorno de Defesa, `protocolo`, `autoInfracao`, `matricula` e `marcar_pendencias`. Em caso de erro HTTP, todas as funções chamam `throwApiError` (`http.ts`), que lança o `detail` devolvido pela API. Se a resposta não trouxer `detail`, usa uma mensagem padrão. Assim, uma chave do Gemini inválida aparece ao usuário com a mensagem real, e não como erro de comunicação. As telas incluem essa mensagem nos alertas de falha de download.

### `notificacoes.ts`

Biblioteca de **24 códigos de infração** (`INFRACTION_CODES`), cada um com `code`, `title`, `category`, `clauseMulta` e `clauseMultaCP`. É a **fonte única dos códigos** do sistema: o Retorno de Defesa usa os mesmos códigos, títulos e categorias (seção [defesas.ts](#defesasts)). O tipo `CodigoInfracao` lista os 24 códigos; para incluir um código, acrescente-o em `CodigoInfracao`, em `INFRACTION_CODES` e o texto da defesa em `TEXTOS_DEFESA` (`defesas.ts`). O build não confere tipos, então não avisa se o texto da defesa faltar.

- `clauseMulta`: descrição do fato, dispositivo legal (quase todos no Art. 144 da Resolução 019/2019) e penalidade de multa.
- `clauseMultaCP`: a mesma cláusula acrescida da **padronização obrigatória** da ligação em 90 dias úteis (Art. 144, § 3º), com a advertência de multa adicional por não padronização.
- Os códigos incluem `20400` a `20418`, uma variante `20402 HD`, os códigos de acesso `20011` (serviços) e `20012` (leitura, com o marcador `[INFORMAR MESES SEM ACESSO]`), `20013` (notificação de atualização cadastral) e `20419` (recusa de atualização cadastral).
- As cores das etiquetas de categoria ficam em `categorias.ts` (seção [categorias.ts](#categoriasts)).

### `defesas.ts`

Guarda só o **texto da defesa de cada código** (`TEXTOS_DEFESA`, indexado por `CodigoInfracao`). A lista exibida na tela (`DEFESAS_TEMPLATES`) é montada a partir de `INFRACTION_CODES`: os **mesmos 24 códigos do Redigir Notificação**, na mesma ordem, com os mesmos títulos e categorias, mais o modelo genérico `Prazo` (prorrogação da padronização) no fim, que não é um código de infração. O 20402 (lacre do cavalete) e o 20402 HD (lacre do hidrômetro) têm textos separados. Os textos dos códigos 20402 HD, 20011, 20012 e 20013, incluídos em novembro/2026, seguem o padrão dos demais e devem ser revisados pela CAJ. A exportação do parecer usa as funções de `api.ts` (seção [api.ts](#apits)).

Cada template começa por `Defesa A.I. nº {DEFESA_AI}`, cita o dispositivo aplicável, traz o marcador `[descrever aqui o fundamento específico para a decisão]` e lista as penalidades mantidas com valores `R$ XXX,XX` a preencher. A hook substitui `{DEFESA_AI}` e o fundamento; o restante é revisado pelo operador. Os valores das multas, inclusive a de padronização, e o inciso do modelo `Prazo` (marcador `$$$$$$$$$$$`) são preenchidos pelo funcionário que faz o cálculo. O 20419 traz o valor da multa por recusa de atualização cadastral, R$ 501,28 (PA-65).

### `categorias.ts`

`CATEGORY_COLORS` associa cada categoria a uma cor de etiqueta: fraude (vermelho), infraestrutura (laranja), uso (verde), acesso (azul) e cadastral (roxo). É usado pelas listas de códigos do Redator de Notificação e do Retorno de Defesa.

### `ouvidoria.ts`

Só tipos que regem o fluxo da Ouvidoria:

- `DecisaoType`: `deferir`, `indeferir`, `parcial` ou `null`.
- `TipoCasoType`: `leitura`, `servico`, `corte_cavalete`, `hd`, `bypass`, `clandestina`, `la_padronizada`, `la_cadastral`, `prorrogacao`.
- `DefesaType`: `com_defesa` ou `sem_defesa`.

## Utilitários do front-end (`src/utils`)

### `dates.ts`

- **Rótulos:** `MONTHS_SHORT` e `WEEKDAYS_SHORT`, usados pelos seletores de data.
- **Dias úteis:** `isNonBusinessDay`, `addBusinessDays` e `businessDaysBetween` descartam sábados, domingos e as datas de um `Set` com feriados e emendas, de 30/08/2025 a 31/12/2027. Fora desse período só se descontam fins de semana. **A lista precisa ser atualizada todo ano**, incluindo as datas do ano seguinte em `FERIADOS_E_FDS`.
- **Faixa da lista de feriados:** `FERIADOS_INICIO` e `FERIADOS_FIM` são calculados a partir da própria lista. `foraDaFaixaDeFeriados(...datas)` indica se alguma data sai da faixa, e `avisoForaDaFaixaDeFeriados` dá o texto do aviso. Os avisos aparecem:
  - na **Calculadora de dias úteis** (Retorno de Defesa e Ouvidoria), quando a data inicial ou a final saem da faixa;
  - nas **Análises Pendentes**, quando há análise com prazo em dias úteis aberta fora da faixa;
  - numa faixa amarela no topo de todas as telas (`avisoFimDaListaDeFeriados`, no `Layout`), a partir de 120 dias antes do fim da lista e depois que ela acaba, porque os prazos de 60 dias úteis contam a partir de hoje.
- “Hoje” vem do relógio do computador do usuário.
- **Conversão:** `parseFullDate` (`DD/MM/AAAA`, validando o calendário), `formatFullDate`, `labelFullDate`, `parseMonthYear` (`MM/AAAA`), `formatMonthYear` e `labelMonth`.
- **Regras de negócio:** `calculateEndDate` (data inicial + N dias úteis), `get60BusinessDaysFromToday` (hoje + 60 dias úteis, usado nas prorrogações de padronização) e `getBusinessDaysDifference` (dias úteis entre duas datas, em qualquer ordem; devolve 0 se uma data for inválida, por isso quem chama deve validar a data antes com `parseFullDate`, como faz o Controle de Análises).

### `masks.ts`

`maskMonthYear` (digitação livre para `MM/AAAA`), `maskBRL` (`1360` vira `13,60`), `fmtBRL` (formato `R$` completo) e `formatName` (capitaliza nomes e mantém “da”, “de”, “do”, “das”, “dos” e “e” em minúsculo).

### `kvStorage.ts`

Camada assíncrona sobre IndexedDB (banco `redator-db`, loja `kv`) com `kvSet` e `kvGet`. A conexão é aberta na primeira operação e reaproveitada nas seguintes; se o navegador a fechar, se outra aba pedir uma versão nova do banco ou se a abertura falhar, a próxima operação abre outra. Cada valor é gravado com a data da gravação, e `kvGet` apaga e ignora o que tiver mais de 7 dias; `kvDelete` e `kvClear` apagam uma chave ou tudo (seção [Validade, limpeza e falhas ao salvar](https://github.com/MarieleV/Notificacao-CAJ/wiki/Dados-no-Navegador#validade-limpeza-e-falhas-ao-salvar-utilsdadoslocaists)). Hoje guarda apenas a base de clientes, gravada pelo Redator e lida também pelo filtro de matrícula de Retorno de Defesa e Tabela de Multas (`useFiltroMatriculaLote`).

### Lista de funcionários (`services/funcionarios.ts` e `useFuncionarios`)

A lista de 29 funcionários (`matricula` numérica e `nome`) fica no back-end, em `src/data/funcionarios.js`, e é entregue por `GET /api/funcionarios` só a usuários logados. No front-end, `listarFuncionarios` (`services/funcionarios.ts`) busca a lista uma vez por carregamento da página e a reaproveita; se a busca falhar, tenta de novo na próxima vez. O hook `useFuncionarios` entrega `funcionarios` e `erroFuncionarios` às buscas de funcionário do Redator e da Ouvidoria, que mostram a mensagem de erro no lugar da lista se ela não carregar. Para incluir ou remover alguém, edite `src/data/funcionarios.js` e publique o back-end.

### `controleAnalises.ts`

Regras do Controle de Análises compartilhadas entre a tela e as importações de casos:

- `AnaliseProcessada` (tipo de cada linha da tabela), `CONTROLE_ANALISES_KEY` (`@ControleAnalises:state`);
- `filtrarAnalises` e `ordenarAnalises`: os filtros e a ordenação da tabela (seção [Análises Pendentes](https://github.com/MarieleV/Notificacao-CAJ/wiki/Prazos-e-Regras#an%C3%A1lises-pendentes-controleanalises));
- `lerCasosDoControleAnalises`: lê o estado salvo, recalcula a lista filtrada e ordenada a partir de `resultados`, dos filtros e da ordenação salvos e a devolve. Se o filtro não deixar nenhum caso, devolve todos os resultados; se não houver nada salvo, devolve `null`.
- `CasoLote` e `importarCasosDoControleAnalises`: convertem os casos lidos em lote de trabalho (`Matrícula`, `Responsável`, `Código`, `Status`) e devolvem também a origem e a mensagem para a tela, ou o aviso quando não há dados. É a única conversão, usada pelo Redator e pelo filtro de matrícula em lote (Retorno de Defesa e Tabela de Multas).

### `baseCliente.ts`

Tudo o que é comum à Base de Dados do Cliente: a chave no IndexedDB (`BASE_CLIENTE_KEY`), o formato de cada linha gravada pelo Redator (`LinhaBaseCliente`), os dados do cliente exibidos e enviados nos documentos (`ClienteLocalizado` e `CLIENTE_VAZIO`) e a busca por matrícula (`buscarClienteNaBase`). É usado pelo Redator e pelo filtro de matrícula em lote.

## Navegação, layout e estilos

### Roteamento

`main.tsx` monta o React e importa `styles/index.css`; `App.tsx` envolve o `RouterProvider` com o `AuthProvider`. As rotas (`routes/routes.ts`) usam `createHashRouter`:

- `/login` é a única rota pública e fica fora do `Layout`;
- as demais ficam dentro de `ProtectedRoute`, que manda para `/login` quem não está autenticado (guardando a página de origem para voltar depois do login);
- `/usuarios` fica também dentro de `AdminRoute`, que manda para `/` quem não é administrador. O back-end repete essa checagem.

| Caminho | Tela | Acesso |
| --- | --- | --- |
| `/login` | `Login` | Público |
| `/` (index) | `RedatorNotificacao` | Logado |
| `/resposta-defesa` | `RespostaDefesa` | Logado |
| `/multas` | `CalculadoraMulta` | Logado |
| `/controle-analises` | `ControleAnalises` | Logado |
| `/ouvidoria` | `ProcessoOuvidoria` | Logado |
| `/usuarios` | `GerenciarUsuarios` | Administrador |
| `*` | `Pagina404` (precisa ser sempre a última rota) | Logado |

**Sessão (`contexts/AuthContext.tsx`).** Expõe `user`, `isAuthenticated`, `isAdmin`, `login` e `logout`. Encerra a sessão quando o token vence (com um temporizador), quando a API responde 401 (evento `caj:auth-logout`) e quando outra aba faz logout (evento `storage`). Só o `logout` (botão **Sair**) apaga também os dados de trabalho do navegador e recarrega a página (seção [Validade, limpeza e falhas ao salvar](https://github.com/MarieleV/Notificacao-CAJ/wiki/Dados-no-Navegador#validade-limpeza-e-falhas-ao-salvar-utilsdadoslocaists)).

### Layout (`components/Layout.tsx`)

Barra lateral escura e recolhível (largura de 16 rem para 5 rem, com transição), com logo, descrição do sistema e cinco itens de menu em **Módulos**. Para administradores, aparece também a seção **Administração**, com o item **Usuários** (subtítulo “Cadastro e Acessos”). O rodapé mostra o nome do usuário logado e o perfil (“Administrador” ou “Dep. Atendimento”), além de três botões: **Minha chave do Gemini** (abre o `ChaveGeminiModal`), **Alterar minha senha** (abre o `AlterarSenhaModal`) e **Sair**. O conteúdo da rota aparece no `<Outlet />`, com rolagem própria. Quando recolhida, os itens mostram só o ícone e o nome aparece como dica ao passar o mouse.

O título de cada tela (`PageHeader`) é igual ao rótulo do menu; a descrição abaixo do título explica o que a tela faz.

| Rótulo no menu e título da tela | Subtítulo no menu | Descrição na tela |
| --- | --- | --- |
| Redigir Notificação | Assistente de IA | Assistente de redação jurídica com inteligência artificial |
| Retorno de Defesa | Pareceres de Resposta | Respostas a defesas com base no código de infração |
| Tabela de Multas | Cálculo e Referência | Apuração do valor correto vs. cobrado |
| Análises Pendentes | Controle de Prazos | Gestão de prazos e priorização de serviços |
| Ouvidoria e Recursos | Análise de Processos | Pareceres de recursos e manifestações de ouvidoria |
| Usuários (só administradores) | Cadastro e Acessos | Cadastre quem pode acessar o sistema e defina os perfis de acesso. |

### Página 404

Ícone, texto explicativo e dois botões: **Voltar** (`navigate(-1)`) e **Ir para o início** (link para `/`). É filha do `Layout`, então a barra lateral continua visível para navegar; ocupa só a área de conteúdo (`min-h-full`), sem rolagem extra.

### Estilos

- `index.css` importa `tailwind.css` e `theme.css`.
- `tailwind.css` carrega o Tailwind 4 com `source(none)` e declara explicitamente os arquivos a varrer (`@source '../**/*.{js,ts,jsx,tsx}'`).
- `theme.css` define os **tokens visuais do Sistema CAJ** num bloco `@theme`, e as telas usam essas classes em vez de cores fixas:
  - `brand` (azul CAJ `#1a5fa8`, com `-hover`, `-soft`, `-subtle` e `-line`) para ações, foco e realces;
  - `navy` (marinho `#0a1f33`, com `-raised`, `-line`, `-text`, `-muted` e `-accent`) para a barra lateral;
  - `ink`, `ink-body` e `ink-muted` para títulos, corpo e texto auxiliar; `canvas` (`#f3f6f9`) para o fundo das páginas;
  - `success`, `warning` e `danger` (com `-soft` e `-line`) para estados e prazos;
  - escala `gray` recalibrada para um cinza-azulado.
- A fonte é a **IBM Plex Sans**, carregada do Google Fonts no `index.html`.
- As animações `fadeIn`, `slideUp` e `scaleIn` (classes `animate-*`) estão definidas em `theme.css`.
- Não há tema escuro: o sistema usa só o tema claro.

## Hooks (`src/hooks`)

Cada tela tem um hook que concentra estado, regras e ações. O componente da tela só lê o que o hook devolve.

### `useRedatorNotificacao`

- **Base de clientes.** A planilha é lida no navegador e cada linha é mapeada por nome de coluna (expressões regulares) para `matricula`, `morador`, `endereco`, `bairro`, `cep`, `localizacao`, `ativEconomica` e `numeroHidrometro`; linhas sem matrícula são descartadas. O resultado fica num cache de módulo e no IndexedDB. Ao abrir a tela, o hook restaura a base do IndexedDB (`baseHydrated` indica o fim da leitura).
- **Lote de casos.** Pode vir de uma planilha própria ou do botão **Importar do Controle de Análises**, que usa `importarCasosDoControleAnalises` (`utils/controleAnalises.ts`, seção [controleAnalises.ts](#controleanalisests)) para obter a mesma lista filtrada e ordenada da tela de análises (ou todos os resultados, se o filtro não deixar nenhum), já convertida em Matrícula, Responsável, Código e Status. As colunas de responsável e de matrícula são descobertas por nome. O usuário escolhe um responsável e navega pelos casos dele (`navegarCaso`, de forma circular); casos já exportados são marcados como processados.
- **Chave do Gemini.** Ao abrir a tela, consulta se o usuário tem chave cadastrada (`obterStatusChaveGemini`) e devolve `chaveGeminiCadastrada` (`true`, `false` ou `null` enquanto consulta). Volta a consultar quando a chave é salva ou removida (evento `caj:gemini-chave-alterada`). Também apaga a `redator_apiKey` que versões antigas guardavam no `sessionStorage`.
- **Validações antes de gerar.** Pelo menos um código; matrícula, data da constatação, protocolo, funcionário e equipe preenchidos (e meses sem acesso, se houver o código 20012); e a matrícula digitada precisa ter sido buscada na base.
- **Geração.** Para cada código escolhe `clauseMulta` ou `clauseMultaCP` conforme a variante, troca `[INFORMAR MESES SEM ACESSO]` por “N meses sem acesso” no 20012 e envia tudo à API. A chave do Gemini não vai na requisição: o servidor usa a do usuário logado.
- **Exportação.** Exige o nº do Auto de Infração, envia texto, dados do cliente e identificadores, baixa `Notificacao_<matrícula>.docx` ou `.pdf` e marca a matrícula como processada.

### `useRespostaDefesa`

- Aceita **um único código** por vez (selecionar outro substitui o anterior; selecionar o mesmo desmarca).
- Exige o nº da Defesa A.I. Ao gerar, substitui `{DEFESA_AI}` e, se informado, o marcador do fundamento do indeferimento. O texto continua com `R$ XXX,XX`, `XX/XX/XXXX` e a alternativa “indeferida/deferida parcialmente” para o operador resolver na revisão.
- O ponto final do motivo e dos meses sem acesso é retirado, porque o modelo já traz o ponto.
- O 20012 mostra o campo **Meses sem acesso para leitura** (opcional), que substitui `[INFORMAR MESES SEM ACESSO]`. Um número sai como “3 meses”; outro texto sai como foi digitado.
- Os campos por preencher aparecem em vermelho, e a tela lista o que falta (`listarPendencias`, em `utils/pendenciasDefesa.ts`). Copiar ou baixar com campo pendente pede confirmação, e o operador pode seguir, para completar no Word.
- Se os dados da tela passam a dar um texto diferente do gerado (código, nº da defesa, motivo ou matrícula), mostra o aviso “Texto desatualizado” (`isTextoDesatualizado`). O texto não é apagado.
- Ao trocar de caso no lote, apaga o nº da defesa, o motivo, os meses sem acesso e o texto do caso anterior, e mantém o código escolhido. Pede confirmação quando há dados preenchidos, a não ser que o texto já tenha sido baixado ou copiado.
- Contém a calculadora de dias úteis (prazo de 15 dias ou personalizado, a partir de uma data).
- Usa o filtro de matrícula em lote (`useFiltroMatriculaLote("defesa")`, seção [useFiltroMatriculaLote](#usefiltromatriculalote)).
- Exporta Word e PDF por `exportarParecerWord/PDF` (`services/api.ts`, as mesmas da Ouvidoria) com o nome `Resposta_Defesa_<matrícula>`, ou `Resposta_Defesa_<data>` (data local) quando não há matrícula informada. A matrícula é a de quando o texto foi gerado, e não a que estiver na tela.

### `useCalculadoraMulta`

- Mantém duas tabelas (água e esgoto) de `ManualRow`: mês, consumo regular, consumo irregular, valor correto, serviço correto, valor cobrado e serviço cobrado. Os valores corretos são calculados fora do sistema e digitados.
- `handleGeneratePeriod` cria uma linha por mês de um período (`MM/AAAA a MM/AAAA`), sem duplicar meses existentes, e ordena as linhas por mês (`ordenarPorMes`). `addRow`, `removeRow` e `changeRow` editam linhas, aplicando máscaras (moeda, mês/ano, números). `applyFillRange` replica um valor numa faixa de linhas (arrastar como no Excel).
- `calculateResults` calcula, por linha, total correto, total cobrado, diferença e o volume recuperado (consumo regular menos consumo irregular), e soma os totais, com valores arredondados para centavos (`centavos`). Consumo irregular maior que o regular mostra aviso na linha.
- `handleGenerateText` monta o laudo de água ou de esgoto com os dados complementares (nº do AI, data da retirada, maior consumo após a regularização e referência); campos vazios saem como marcadores entre colchetes. O período do laudo (“de ... até ...”) usa o primeiro e o último mês válidos, ordenados por data, independentemente da ordem das linhas na tabela.
- Os ids das linhas vêm de um contador do módulo. Como as linhas ficam no `sessionStorage`, `syncUid` ajusta o contador para começar depois do maior id salvo, evitando ids repetidos após recarregar a página.
- Consumos e valores colados são lidos por `lerNumero` (`utils/masks.ts`), que aceita vírgula ou ponto; ponto seguido de três dígitos é milhar. O que não dá para entender é recusado com aviso ao colar ou marcado em vermelho ao digitar. Nos campos em R$, a digitação continua preenchendo a partir dos centavos.
- O laudo só é gerado com todos os meses válidos e sem repetição (`errosDeMes`) e com os consumos legíveis. Se os dados da tela mudam depois de gerar, aparece “Laudo desatualizado”; o texto não é apagado. Se o laudo ainda tem marcador de dado complementar, a tela lista o que falta e copiar pede confirmação (`pendenciasDoLaudo`). Os laudos ficam no `sessionStorage`.
- Ao trocar de caso no lote, pede confirmação e apaga tabelas, dados complementares e laudos do caso anterior.
- Usa o filtro de matrícula em lote (`useFiltroMatriculaLote("calc")`, seção [useFiltroMatriculaLote](#usefiltromatriculalote)). O botão Limpar também limpa o filtro.

### `useControleAnalises`

- Recebe três planilhas: **OP00002** (obrigatória, as análises), **989 Cliente** (situação do serviço para o cliente) e **989 CAJ** (situação e códigos de encerramento da OS na CAJ). As colunas são localizadas por vários nomes possíveis.
- `processarDados` descarta serviços de códigos que a tela não acompanha e calcula, para cada análise, os dias desde a abertura (úteis ou corridos, conforme o código), atraso, situação (No Prazo, Vencida ou Data inválida) e se está **padronizada** (regras na seção [Análises Pendentes](https://github.com/MarieleV/Notificacao-CAJ/wiki/Prazos-e-Regras#an%C3%A1lises-pendentes-controleanalises)).
- Filtra por busca global, códigos (separados por vírgula), funcionário, situação, status do cliente e situação da OS (múltipla escolha), e ordena por qualquer coluna (`requestSort`).
- As regras de filtro e ordenação ficam em `utils/controleAnalises.ts` (seção [controleAnalises.ts](#controleanalisests)).
- Grava resultados, filtros e ordenação no `localStorage` quando algum deles muda. A lista filtrada não é gravada, porque pode ser recalculada.

### `useProcessoOuvidoria`

O maior hook do sistema. Concentra:

- os campos do processo e as variáveis dos templates;
- as **flags derivadas** do caso (`isLeitura`, `isServico`, `isCorte`, `isRecursoLSTC`, `isFatoNovo`, `isParcial`, `isIndeferir` etc.) e as flags de visibilidade (`showDataGeracaoAI`, `showMesesSemAcesso`, `showDataRecebimentoAR` etc.), que mostram na tela só os campos que o template escolhido usa; as seções 3 a 5 são numeradas dinamicamente;
- `isForaDoPrazo`: verdadeiro quando passam mais de 30 dias úteis entre a emissão da fatura e a manifestação (prazo de revisão da IN 83/2025);
- `handleTipoCasoChange` e `handleDecisaoChange`, que limpam as escolhas que deixam de fazer sentido;
- `handleGenerateParecer`, que escolhe e preenche o template (seção [Fluxo de decisão da Ouvidoria](https://github.com/MarieleV/Notificacao-CAJ/wiki/Pareceres-da-Ouvidoria));
- `getParte1Text` e `getParte2Text`, que montam os textos de tratativa no Sansys;
- pré-visualização com negrito (`**texto**`) e destaque vermelho dos marcadores `[EDIÇÃO PECULIAR]` e `<adicionar fato novo ao processo>` (mesma regra do Word e do PDF); ao copiar, os marcadores `**` são removidos;
- exportação Word e PDF com o nome `Parecer_<tipoCaso>_<processo ou matrícula>`;
- a calculadora de dias úteis, que fecha ao clicar fora.

### `useFiltroMatriculaLote`

Hook reutilizável que leva para Retorno de Defesa e Tabela de Multas o mesmo trabalho em lote do Redator. Recebe um prefixo (`defesa` ou `calc`), e cada tela guarda o próprio filtro no `sessionStorage`. A posição no lote vem do id do caso (`casoAtualId` e `posicaoNoLote`, em `utils/controleAnalises.ts`), porque a mesma matrícula pode aparecer mais de uma vez; o Redator usa a mesma função. A tela pode passar uma função chamada antes da troca, que limpa os próprios campos ou cancela a troca (usada pelo Retorno de Defesa e pela Tabela de Multas).

- **Importar do Controle de Análises:** usa `importarCasosDoControleAnalises` (seção [controleAnalises.ts](#controleanalisests)), a mesma função do Redator, que já devolve os casos em Matrícula, Responsável, Código e Status. Avisa por modal se não houver dados ou se a tabela estiver vazia.
- **Lote por responsável:** lista os responsáveis, seleciona o primeiro caso do escolhido e navega entre os casos dele (`navegarCaso`, anterior e próximo).
- **Busca do cliente:** procura a matrícula na base de clientes do IndexedDB, que só pode ser carregada no Redator. Se a base não foi carregada, o botão Buscar fica desabilitado e explica o motivo.
- `limparFiltro` zera lote, responsável, matrícula e dados do cliente.

## Componentes

### Compartilhados (`components/shared`)

| Componente | Função |
| --- | --- |
| `ui.tsx` | Kit de interface: `Button` (variantes e tamanhos), `Badge`, `Alert`, `PageHeader`, `FeedbackModal` (sucesso, aviso ou erro), `LoadingOverlay`, `EmptyState`, estilos de tabela (`table`) e classes de formulário (`inputClass`, `labelClass`, `hintClass` etc.) |
| `Modal` | Janela modal genérica com título e botão de fechar; reexporta as classes de formulário do `ui.tsx` |
| `DatePicker` | Seletor de data completa (`DD/MM/AAAA`) com calendário em popover |
| `MonthYearPicker` | Seletor de um mês/ano (`MM/AAAA`), em tamanho `sm` ou `md` |
| `MonthYearRangePicker` | Seletor de período; guarda `MM/AAAA a MM/AAAA` e exibe “Jan/2026 até Mar/2026” |
| `SectionBlock` | Cartão com cabeçalho numerado (ou com ícone), título, descrição e ação à direita |
| `CalculadoraDiasUteis` | Botão e popover da calculadora de dias úteis de Retorno de Defesa e Ouvidoria. Só apresenta: o cálculo continua nos hooks das telas |
| `FiltroMatriculaLote` | Interface do filtro de matrícula em lote (seção [useFiltroMatriculaLote](#usefiltromatriculalote)): importação, responsável, navegação entre casos, matrícula e Buscar |

Os três seletores de data fecham ao clicar fora e unificaram implementações que antes estavam duplicadas nas telas.

### Autenticação (`components/`)

- `ProtectedRoute` e `AdminRoute`: guardas de rota (seção [Roteamento](#roteamento)).
- `AlterarSenhaModal`: troca da própria senha (senha atual, nova senha com no mínimo 8 caracteres e confirmação).
- `ChaveGeminiModal`: “Minha chave do Gemini”. Mostra se a chave está cadastrada (com os 4 últimos caracteres), recebe uma nova chave (que substitui a atual) e permite removê-la. A chave não fica salva no navegador.

### Ouvidoria (`components/ouvidoria`)

`EditableCopyBlock` mostra um texto sugerido num campo editável com botões **Copiar** e **Desfazer Edição**. Enquanto o usuário não edita, o texto acompanha as mudanças do formulário; depois de editado, deixa de ser sobrescrito. É usado na guia Sansys.

### Definidos dentro das telas

- `ComponenteProtegido`: *error boundary* usado no Redator e no Controle de Análises; em caso de erro, mostra um aviso com botão para recarregar em vez de uma tela em branco.
- Cartões de indicador (KPI) na Calculadora e no Controle de Análises.
- Formulários da Gestão de Usuários (`UsuarioForm`, `RedefinirSenhaForm` e `ExcluirConfirmacao`), exibidos dentro do `Modal`.

## Telas (`src/pages`)

As telas de trabalho têm o mesmo esqueleto: cabeçalho (`PageHeader`) com título e botão **Limpar**, seguido de blocos numerados (`SectionBlock`) que o operador percorre de cima para baixo.

### Login (`Login`)

Cartão centralizado, fora da barra lateral, com logo, campos **Usuário** e **Senha** (com botão para mostrar a senha) e o botão **Entrar**. Mostra a mensagem de erro devolvida pela API. Depois do login, volta para a página que o usuário tentou abrir; quem já está logado é levado direto para ela.

### Redigir Notificação (`RedatorNotificacao`)

Se o usuário ainda não cadastrou a chave do Gemini, um aviso no topo indica onde cadastrar: **Minha chave do Gemini**, no ícone ✨ do rodapé da barra lateral. Sem chave, a geração com IA responde com essa mesma orientação; o código 20012 sozinho, que não usa IA, gera normalmente.

1. **Seleção de Códigos de Infração.** Lista suspensa com busca por código, título ou categoria, seleção múltipla, etiquetas coloridas por categoria e botão **Confirmar Seleção**. Os códigos escolhidos aparecem como etiquetas removíveis. Um seletor alterna entre **Apenas Multa** e **Multa + Padronização**.
2. **Dados da Notificação.** Dois cartões de carga: **Base de Dados do Cliente** (planilha para busca por matrícula) e **Análises Pendentes** (importa do Controle de Análises ou carrega uma planilha). Com um lote carregado, o operador escolhe o responsável e navega entre os casos dele (anterior e próximo, com contagem). Em seguida preenche: matrícula (botão **Buscar**, que preenche nome, endereço, bairro, CEP, localização, categoria e hidrômetro), data da constatação (máscara `DD/MM/AAAA`), protocolo, funcionário (lista pesquisavel, grava “Nome (Mat. N)”), equipe e, só para o código 20012, os meses sem acesso. O botão **Gerar** só libera com os campos obrigatórios preenchidos.
3. **Revisão e Edição do Texto.** O texto aparece formatado (negrito e marcadores em destaque); clicar nele abre o modo de edição, e sair do campo volta à pré-visualização. Há botões para alternar o modo e **Copiar Texto**.
4. **Exportação e Entrega.** Campo do nº do Auto de Infração e botões **PDF** e **Word**, desabilitados enquanto o número não for informado. Se o texto foi gerado com **Multa + Padronização**, o Word e o PDF levam o quadro **Informações para padronização da ligação de água** (seção [Serviço de documentos](https://github.com/MarieleV/Notificacao-CAJ/wiki/Back-end#servi%C3%A7o-de-documentos-documentservicejs)); com **Apenas Multa**, não. Vale a penalidade usada **na hora de gerar** o texto (`redator_varianteGerada`, no `sessionStorage`), e não a marcada no momento do download, para que trocar a opção depois de gerar não produza um documento com o texto de uma penalidade e o quadro da outra. Para mudar a penalidade, gere o texto de novo.

A tela é envolvida por um *error boundary* e usa um modal para avisos de upload e importação.

### Retorno de Defesa (`RespostaDefesa`)

O cabeçalho tem o botão da **Calculadora de Dias Úteis**, uma janela flutuante: data inicial, prazo (15 dias ou personalizado) e data final calculada, com botão de copiar.

1. **Seleção do Código de Infração:** escolhe-se uma infração (busca por código, título ou categoria).
2. **Dados da Notificação:** filtro de matrícula em lote (seção [useFiltroMatriculaLote](#usefiltromatriculalote)), nº da Defesa A.I. (obrigatório) e fundamento do indeferimento (opcional). No 20012, também os meses sem acesso (opcional).
3. **Revisão e Edição do Texto:** o operador completa os campos em vermelho (decisão, valores, datas, prazos) e ajusta o texto; um aviso lista o que falta. Se os dados da tela mudarem depois de gerar, aparece o aviso “Texto desatualizado”.
4. **Exportação e Entrega:** botões PDF e Word.

### Tabela de Multas (`CalculadoraMulta`)

Acima dos blocos numerados fica o **Filtro de Matrícula** (seção [useFiltroMatriculaLote](#usefiltromatriculalote)), para trabalhar os casos importados do Controle de Análises.

1. **Lançamento de Água** e 2. **Lançamento de Esgoto.** Cada bloco tem um seletor de período que gera uma linha por mês e uma tabela editável com consumo regular e irregular, valor e serviço corretos, valor e serviço cobrados e a diferença calculada por linha. A tabela permite adicionar e remover linhas, pular para a célula de baixo com **Enter** e **arrastar um valor** para replicá-lo em várias linhas, como no Excel. Cartões de indicador mostram o volume recuperado, o valor correto, o valor cobrado e a diferença a lançar (a cobrar do cliente ou cobrada a mais).
2. **Emissão de Laudos de Apuração.** O operador informa nº do AI (só números), data da retirada da irregularidade, maior consumo mês cheio após a regularização e o mês de referência. Os botões **Gerar** e **Copiar** produzem o laudo de água e o de esgoto; os textos continuam editáveis.

**Fórmulas usadas pela tela:** total correto = valor correto + serviço correto; total cobrado = valor cobrado + serviço cobrado; diferença = total correto − total cobrado (valor positivo: cobrar do cliente; negativo: devolver); volume recuperado = consumo regular − consumo irregular. Os valores corretos são calculados fora do sistema e digitados.

### Análises Pendentes (`ControleAnalises`)

Importa os relatórios, mostra os indicadores e a tabela com filtros. As regras de prazo e de padronização estão em [Prazos e regras](https://github.com/MarieleV/Notificacao-CAJ/wiki/Prazos-e-Regras#an%C3%A1lises-pendentes-controleanalises).

### Ouvidoria e Recursos (`ProcessoOuvidoria`)

O cabeçalho tem a Calculadora de Dias Úteis e o botão Limpar. A tela tem cinco blocos, com a numeração ajustada conforme o caso.

1. **Dados Globais da Manifestação:** morador (nome padronizado por `formatName`), matrícula, tipo de manifestação, nº do processo, nº do Auto de Infração, funcionário (busca por nome ou matrícula), data de emissão da fatura e data da manifestação. Com as duas datas, a tela avisa se o recurso está dentro ou fora do prazo de 30 dias úteis, ou se a manifestação é anterior à fatura.
2. **Tipo de Infração (Objeto):** alterna **Recurso** e **Não é recurso** e escolhe o enquadramento (leitura, serviço, corte, hidrômetro, by-pass, clandestina, LA padronizada, LA cadastral, prorrogação). Para serviço, escolhe-se impedimento voluntário ou involuntário; para corte, cavalete ou ramal. Com a origem **Ouvidoria CAJ** e **Recurso** marcado, os pareceres de leitura, serviço (voluntário e involuntário) e violação de corte usam o mesmo texto do Recurso; só o cabeçalho muda para “À Ouvidoria / Protocolo / Morador cadastrado / Matrícula”.
3. **Veredicto Final e Conclusão** (ou **Análise de Defesa**): botões **Deferir**, **Deferir Parcialmente** e **Indeferir**, com perguntas de apoio conforme a escolha (motivo do deferimento, fato novo, fatura quitada, houve defesa prévia, foi multado). Em LA padronizada, atualização cadastral e prorrogação, este bloco não aparece, porque os textos não citam defesa prévia.
4. **Variáveis e Datas da Irregularidade:** mostra apenas os campos que o template escolhido usa (datas de geração do AI, constatação, recebimento do AR, aplicação da sanção, decisão anterior; meses sem acesso; protocolo do serviço; recebedor; referência da fatura; dados da defesa prévia).
5. **Revisão e Exportação:** gera o parecer (campos obrigatórios: matrícula, nº do processo e, quando houver botões de decisão, a decisão e as perguntas de apoio; o que falta é listado abaixo do botão), mostra a pré-visualização editável e exporta em PDF ou Word.

O painel recolhível **Tratativas de Resposta – Guia Sansys** orienta o pós-decisão. O operador informa canal de resposta (e-mail, telefone ou ambos), contatos, se aplica a IN 83/2025, se a fatura foi alterada, se há restituição de multa e o tipo de indeferimento, e o painel mostra, em blocos editáveis e copiáveis (`EditableCopyBlock`): o texto de encerramento no Sansys (cód. 3773), a geração do cód. 426 (prorrogação de prazo, com o status da multa), a alteração de fatura (cód. 10024/10082, com vencimento da nova fatura 20 dias úteis após a decisão), o e-mail de resposta ao cliente e a abertura do cód. 1073 para contato ativo (cód. 1170). Há também lembretes de anexos (PDF do parecer em todos os casos; PDF da fatura corrigida nos retornos por telefone).

### Usuários (`GerenciarUsuarios`, só administradores)

Tabela com nome, login, perfil (etiqueta **Admin** ou **Usuário**) e status (**Ativo** ou **Inativo**), com botão para atualizar a lista e **Novo usuário**. Cada linha tem as ações **Editar** (nome e perfil), **Redefinir senha**, **Desativar/Reativar** e **Excluir**, que abrem formulários no `Modal`. As ações de desativar e excluir ficam bloqueadas na linha do próprio administrador. As regras de validação são as do back-end (seção [Autenticação e usuários](https://github.com/MarieleV/Notificacao-CAJ/wiki/Back-end#autentica%C3%A7%C3%A3o-e-usu%C3%A1rios)).
