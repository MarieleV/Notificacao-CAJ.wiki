# Códigos de infração

Os 24 códigos usados em [Redigir Notificação](https://github.com/MarieleV/Notificacao-CAJ/wiki/Redigir-Notificacao) e [Retorno de Defesa](https://github.com/MarieleV/Notificacao-CAJ/wiki/Retorno-de-Defesa).

| Código | Infração | Categoria |
| --- | --- | --- |
| 20400 | Intervenção na rede e equipamentos água/esgoto da CIA | Infraestrutura |
| 20401 | Desperdício de água em períodos oficiais de racionamento | Uso |
| 20402 | Violação do lacre cavalete | Fraude |
| 20402 HD | Violação do lacre do hidrômetro | Fraude |
| 20403 | Violação do corte ramal | Fraude |
| 20404 | Ligação clandestina de água e esgoto | Fraude |
| 20405 | Inversão/Danificação ou Retirada do Hidrômetro | Fraude |
| 20406 | Intervenção no cavalete sem consentimento da CAJ | Infraestrutura |
| 20407 | Interligação ligação água com outra fonte alternativa | Infraestrutura |
| 20408 | Cessão de água entre imóveis | Uso |
| 20409 | Inst. de bombas ou dispositivos na rede e/ou ramal predial | Infraestrutura |
| 20410 | Impedimento voluntário de acesso à ligação de água e esgoto | Acesso |
| 20411 | Intervenção no ramal e/ou deslocamento s/consentimento | Infraestrutura |
| 20412 | Utilização indevida do hidrante instalado no imóvel | Uso |
| 20413 | Instalação de aparelhos supressores de ar | Infraestrutura |
| 20414 | Derivação não autorizada antes do hidrômetro (by-pass) | Fraude |
| 20415 | Ausência de caixa de proteção do cavalete e hidrômetro | Infraestrutura |
| 20416 | Violação do corte cavalete | Fraude |
| 20417 | Impedimento involuntário de acesso à ligação de água e esgoto | Acesso |
| 20418 | Violação do lacre da porta caixa ou cubículo de proteção do hidrômetro | Fraude |
| 20011 | Falta de acesso para execução de serviços | Acesso |
| 20012 | Falta de acesso para leitura | Acesso |
| 20013 | Notificação para Atualização Cadastral | Cadastral |
| 20419 | Recusa voluntária de atualização de dados cadastrais | Cadastral |

O Retorno de Defesa tem ainda o modelo `Prazo`, para prorrogação da padronização. Ele não é um código de infração.

## Como incluir um código

No front-end, em `src/services`:

1. `notificacoes.ts`: acrescente o código no tipo `CodigoInfracao` e em `INFRACTION_CODES`, com título, categoria e os textos `clauseMulta` e `clauseMultaCP`.
2. `defesas.ts`: acrescente o texto da defesa em `TEXTOS_DEFESA`.
3. Teste o código novo nas duas telas. O `npm run build` não confere tipos, então não avisa se o texto da defesa faltar.

Os textos precisam ser aprovados pela CAJ antes de ir para produção.
