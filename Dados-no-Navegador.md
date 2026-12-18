# Dados no navegador

O que cada tela guarda, onde e por quanto tempo.

## `useSessionStorage`

Hook genérico que se comporta como `useState`, mas lê o valor inicial do `sessionStorage` e grava a cada mudança (em JSON). Se a chave mudar, relê o valor salvo na nova chave, e cada valor é gravado sempre na chave a que pertence. Falhas de leitura geram um aviso no console; falhas de gravação (em geral, espaço cheio) também aparecem na tela (seção [Validade, limpeza e falhas ao salvar](#validade-limpeza-e-falhas-ao-salvar-utilsdadoslocaists)). Cada tela usa um prefixo de chave próprio.

## O que cada tela guarda e onde

| Tela | Armazenamento | Conteúdo | Não persiste |
| --- | --- | --- | --- |
| Redator | `sessionStorage` (`redator_*`) | Etapa, texto gerado, códigos, variante marcada e variante usada na última geração, dados do formulário, lote de casos (`excelDataResp`) | Estados visuais (menus abertos, carregando) |
| Redator | IndexedDB (`baseCliente`) | Base de dados de clientes carregada da planilha | – |
| Retorno de Defesa | `sessionStorage` (`defesa_*`) | Etapa, código, nº da defesa, motivo, meses sem acesso, texto gerado, dados usados na última geração (`defesa_emitido`), parâmetros da calculadora de prazos; filtro de matrícula (lote de casos, caso aberto, origem, responsável, matrícula e dados do cliente) | Modo preview/edição; se o texto já foi baixado ou copiado |
| Tabela de Multas | `sessionStorage` (`calc_*`) | Linhas de água e esgoto, períodos, nº do AI, data da retirada, consumo base e referência, textos dos laudos (também o editado) e laudos como foram gerados; filtro de matrícula (mesmos campos da Defesa) | Estados visuais (botão “Copiado”) |
| Ouvidoria | `sessionStorage` (`ouv_*`, mais de 40 chaves) | Fluxo, campos do processo, variáveis dos templates, opções da guia Sansys, calculadora de prazos | Etapa e **texto gerado** |
| Análises Pendentes | `localStorage` (`@ControleAnalises:state`) | Nomes dos arquivos, resultados processados, filtros e ordenação | Planilhas brutas (só em memória); lista filtrada (recalculada a partir dos resultados e dos filtros) |
| Sessão (todas as telas) | `localStorage` (`caj_auth_token`, `caj_auth_user`) | Token JWT e dados públicos do usuário logado (id, login, nome, perfil) | – |

Consequências práticas: ao recarregar a página, o Controle de Análises mantém a tabela de resultados, mas exige novo upload das planilhas para reprocessar; a Ouvidoria mantém os campos preenchidos, mas o texto gerado se perde.

Todas as telas têm um botão **Limpar** com confirmação. No Redator, ele limpa o formulário e preserva as planilhas carregadas; no Controle de Análises, remove também a chave do `localStorage`.

## Validade, limpeza e falhas ao salvar (`utils/dadosLocais.ts`)

O estado do Controle de Análises e a base de clientes têm dados pessoais (nomes, endereços, matrículas). Por isso:

- **Validade de 7 dias.** Os dois são gravados com a data da gravação (`salvoEm`). Ao ler, o que tiver mais de 7 dias sem atualização (`VALIDADE_DADOS_LOCAIS_MS`) é apagado e tratado como inexistente: `lerEstadoSalvoControle` (`controleAnalises.ts`) para o Controle e `kvGet` (`kvStorage.ts`) para a base de clientes. Dados gravados antes dessa regra, sem data, também são descartados.
- **Sair apaga tudo.** O botão **Sair** (`logout` do `AuthContext`) apaga o estado do Controle de Análises, todo o `sessionStorage` (formulários e lotes das telas) e o IndexedDB (`kvClear`), encerra a sessão e recarrega a página, o que zera também o que estava só na memória. Quando o token apenas vence (8h), nada é apagado: o sistema só pede login de novo.
- **Falha ao salvar.** Se o navegador recusar uma gravação (`sessionStorage`, `localStorage` ou IndexedDB), `avisarFalhaAoSalvar` registra no console e dispara o evento `caj:falha-ao-salvar`. O `Layout` mostra então uma faixa vermelha no topo dizendo o que não foi salvo e sugerindo usar “Limpar tela” nas telas que não estão em uso. Depois de fechada, a faixa só volta após recarregar a página. O limite do `sessionStorage` e do `localStorage` é de cerca de 5 MB por site.
