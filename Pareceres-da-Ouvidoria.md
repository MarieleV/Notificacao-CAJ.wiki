# Pareceres da Ouvidoria

Como o sistema escolhe o texto do parecer. Para o passo a passo da tela, veja [Ouvidoria e Recursos](https://github.com/MarieleV/Notificacao-CAJ/wiki/Ouvidoria-e-Recursos).

## Como o parecer é montado

`handleGenerateParecer` escolhe o template pela combinação **é recurso? × tipo de caso × decisão**, preenche as variáveis e substitui campos vazios por marcadores como `[DATA GERAÇÃO AI]`, para o operador completar. Nos casos com botões de decisão (leitura, serviço e corte), a decisão começa vazia e o operador precisa escolhê-la. Nos demais casos ela assume “deferir” automaticamente; para o guia Sansys vale `resultado`, que trata hidrômetro, by-pass e clandestina como indeferimento e a prorrogação à parte (PA-32 e PA-33). Em deferimento parcial, o texto termina com o lembrete em vermelho `<adicionar fato novo ao processo>`.

Trechos que exigem julgamento humano são marcados com `[EDIÇÃO PECULIAR]` ou com texto entre colchetes e devem ser revisados antes da assinatura.

## Tipos de caso

| Tipo | Dispositivo (Res. ARIS 019/2019, Art. 144) | Observações |
| --- | --- | --- |
| `leitura` | inciso XII | Impedimento de acesso para leitura; informa meses sem acesso |
| `servico` | inciso XII | Impedimento voluntário ou involuntário para execução de serviços |
| `corte_cavalete` | inciso X (cavalete) ou XXII (ramal) | Violação de corte; pergunta se houve multa |
| `hd` | inciso VI | Danificação do hidrômetro |
| `bypass` | inciso V | Derivação antes do hidrômetro |
| `clandestina` | inciso VII | Ligação clandestina |
| `la_padronizada` | – | Cliente padronizou e pede cancelamento das multas |
| `la_cadastral` | – | Cliente atualizou o cadastro e pede cancelamento da multa |
| `prorrogacao` | – | Cliente pede prazo para padronizar, antes da sanção |

As opções do campo **Qual foi o fato gerador?** dependem da resposta a **É recurso?**. Com **Sim**: leitura, serviço, corte, hd, by-pass e clandestina. Com **Não**: leitura, serviço, LA padronizada, LA cadastral e prorrogação. Violação de corte só existe para recurso, porque não há template para “Não é recurso”. Ao trocar a resposta, o tipo volta para leitura. Se a sessão tiver guardado “Não é recurso” com corte, a tela também volta para leitura.

## Template por situação

| Situação | Resultado |
| --- | --- |
| **Recurso**, leitura ou serviço, **deferir** por *LA padronizada* | Texto curto: exclusão das multas pela IN 83/2025 e fatura corrigida em anexo ou, se a fatura foi quitada, orientação para pedir a restituição |
| **Recurso**, leitura ou serviço, **deferir** por *fato novo* | Quatro variações (notificado ou multado; no serviço, voluntário ou involuntário). Inclui os dados da defesa prévia, se houver; quando multado e a fatura foi quitada, orienta a restituição por e-mail; encerra com as vantagens da caixa padrão |
| **Recurso**, leitura ou serviço, **parcial** | Exclui as multas pela IN 83/2025, trata a fatura (quitada: restituição; não quitada: corrigida; pendente: não cita fatura), prorroga a padronização por 60 dias úteis e lista os passos para padronizar |
| **Recurso**, leitura ou serviço, **indeferir** | Ratifica a decisão. Compara o pedido de revisão com o prazo de 30 dias úteis da IN 83/2025, com as datas calculadas; só diz “fora do prazo” quando as datas confirmam (PA-34) |
| **Recurso**, corte, **deferir** | Dois formatos: “DEFERIR a manifestação” (apenas notificado) ou “RETIFICAR... RETIRANDO a(s) penalidade(s)” (multado). Texto no singular ou plural conforme haja padronização; cita o inciso X ou XXII. Multado: fatura corrigida ou, se quitada, orientação para pedir a restituição |
| **Recurso**, corte, **parcial** | Confirma a violação do corte (com imagens), retira só a multa de não padronização (multado: fatura corrigida; se quitada, restituição dessa multa; se pendente, não cita fatura) e prorroga o prazo por 60 dias úteis |
| **Recurso**, corte, **indeferir** | Ratifica a decisão anterior e mantém a sanção; orienta parcelamento por e-mail |
| **Recurso**, hd, by-pass ou clandestina | Texto único de manutenção das penalidades, com campos de veredicto a completar |
| **Não é recurso**, leitura ou serviço | Parecer à Ouvidoria em cinco partes (I – Dos Fatos a V – Conclusão), com versão de revisão (deferir ou parcial) e de ratificação (indeferir) |
| **Não é recurso**, LA padronizada, LA cadastral ou prorrogação | Textos curtos (cancelamento de multa ou nova prorrogação de 60 dias úteis, contados da data da decisão) |

Se houve defesa prévia (exceto em LA padronizada, LA cadastral e prorrogação, que não a citam), a tela pede data e protocolo da defesa e do indeferimento, e o texto inclui o parágrafo padrão com a citação do Art. 144.
