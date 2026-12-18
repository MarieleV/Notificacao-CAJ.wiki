# Pendências

Itens abertos da dívida técnica. Os códigos `PA-XX` identificam cada item na documentação, no código e nos commits. Os já resolvidos estão no [Histórico de correções](https://github.com/MarieleV/Notificacao-CAJ/wiki/Historico-de-Correcoes).

## Prioridade alta (podem gerar documento ou cálculo errado, ou expor o sistema)

| ID | Onde | Problema | Sugestão |
| --- | --- | --- | --- |
| PA-10 | `defesas.ts` | Os textos novos de defesa (20402 HD, 20011, 20012 e 20013) ainda não foram revisados pela CAJ | CAJ revisar os textos (seção [Itens resolvidos em parte](#itens-resolvidos-em-parte)) |

## Prioridade média

| ID | Onde | Problema | Sugestão |
| --- | --- | --- | --- |
| PA-49 | `useProcessoOuvidoria` | Violação de corte, indeferir, apenas notificado: o texto diz “MANTENDO a sanção aplicada”, mas não houve multa | CAJ confirmar o texto |
| PA-68 | `defesas.ts` | O 20401 (desperdício de água no racionamento) cita o inciso XIII com o trecho “quando estas possam afetar a eficiência dos serviços”, igual ao do inciso I (20400) | Conferir com o texto oficial da Resolução se o trecho pertence ao inciso XIII |
| PA-73 | `useCalculadoraMulta`, `CalculadoraMulta` | Quando o cliente pagou a mais, o laudo diz “Valor a ser lançado: -R$ 200,00” e o resumo da tela diz “foi cobrado apenas” um valor maior que o correto | CAJ informar a frase do laudo; o resumo da tela já pode ser corrigido |
| PA-81 | `useCalculadoraMulta` | O laudo só identifica o caso pelo nº do AI | CAJ informar se deve trazer matrícula e nome do cliente |
| PA-82 | `notificacoes.ts`, `defesas.ts` | O 20418 (violação do lacre da porta caixa ou cubículo de proteção do hidrômetro) cita o inciso XIV nas notificações e o XV no texto de defesa. Em 17/12/2026 as notificações tinham passado para o XV e voltaram para o XIV, a pedido da CAJ | CAJ confirmar se o texto de defesa também deve citar o XIV |

## Prioridade baixa (manutenção)

Nenhum item aberto.

## Itens resolvidos em parte

Continuam abertos na seção [Prioridade alta](#prioridade-alta-podem-gerar-documento-ou-c%C3%A1lculo-errado-ou-expor-o-sistema) pelo que falta.

| ID | O que já foi feito | O que falta |
| --- | --- | --- |
| PA-10 | A categoria “Acesso” passou a ser `acesso`. A CAJ confirmou que o valor da multa de padronização e o inciso do modelo `Prazo` (marcador `$$$$$$$$$$$`) são preenchidos pelo funcionário que faz o cálculo; por isso o 20400 deixou de trazer R$ 480,40 fixo e passou a usar `R$ XXX,XX`, como os demais templates. O valor do 20419 é outra multa (recusa de atualização cadastral), não a de padronização; desde 17/12/2026 é R$ 501,28 (PA-65). As bibliotecas foram unificadas: `INFRACTION_CODES` é a fonte única de códigos, títulos e categorias, e o Retorno de Defesa passou a ter os mesmos 24 códigos do Redigir Notificação (antes 20), com textos novos para 20402 HD, 20011, 20012 e 20013 e o 20402 separado do 20402 HD (seção [defesas.ts](https://github.com/MarieleV/Notificacao-CAJ/wiki/Front-end#defesasts)). O 20419 ganhou o marcador do motivo, que antes era ignorado nesse código. As notificações do 20418 citam o inciso XIV: a troca para o XV feita em 17/12/2026 foi desfeita no mesmo dia, a pedido da CAJ (PA-82) | A CAJ revisar os textos novos de defesa |

## Evolução planejada

O sistema já roda com Docker. Está planejada a mudança da hospedagem para um servidor interno da CAJ.
