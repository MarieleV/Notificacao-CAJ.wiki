# Prazos e regras de negócio

Regras aplicadas pelo sistema. Mudanças aqui dependem de confirmação da CAJ.

## Prazos

Todos os prazos são em **dias úteis** (sem sábados, domingos, feriados e emendas cadastrados em `dates.ts`), exceto o dos códigos 20000 a 20003 nas Análises Pendentes, em dias corridos.

| Prazo | Valor | Onde aparece |
| --- | --- | --- |
| Defesa contra o Auto de Infração | 15 dias úteis | Texto fixo do Auto de Infração |
| Padronização após a infração | 90 dias úteis | Cláusulas “Multa + Padronização” (Art. 144, § 3º) |
| Atualização cadastral | 15 dias úteis | Código 20013 |
| Revisão da fatura pela IN 83/2025 | 30 dias úteis a partir da emissão da fatura | Aviso de prazo e texto de indeferimento da Ouvidoria |
| Prorrogação da padronização | 60 dias úteis a partir de hoje | Pareceres de deferimento parcial e prorrogação (`get60BusinessDaysFromToday`) |
| Vencimento da nova fatura | 20 dias úteis após a decisão | Guia Sansys |
| Análises (Controle) | Conforme o código: 426, 90; 427, 15; 1010 e 3769, 1 dia útil; 20000 a 20003, 15 dias **corridos** (seção [Análises Pendentes](#an%C3%A1lises-pendentes-controleanalises)) | Análises Pendentes |

Observações:

- Os textos dizem que a prorrogação conta “a partir da data desta decisão”, e o código conta 60 dias úteis a partir de **hoje**. A CAJ confirmou que as duas coisas estão certas: o parecer é gerado no dia da decisão, então a data da decisão é a data de hoje (PA-23).

## Análises Pendentes (`ControleAnalises`)

1. **Importação de Relatórios.** Três campos de upload (`.csv`, `.xlsx` ou `.xls`): Relatório **OP00002** (obrigatório), **989 Cliente** e **989 CAJ**. O botão de processamento só habilita com a OP00002 carregada.
2. **Indicadores e Monitoramento Detalhado.** Cartões com o total de análises, as padronizadas e as vencidas, mais um quarto indicador, e uma barra de proporção. A tabela lista todas as análises, da mais atrasada para a mais recente, com filtros (busca global, código, status do cliente, situação da OS, responsável, situação) e ordenação clicável nas colunas: data de abertura, código, matrícula, status do cliente, status da CAJ, situação da OS, padronizado, dias transcorridos, dias de atraso, situação e funcionário.

**Códigos acompanhados:** 426, 427, 1010, 3769, 20000, 20001, 20002 e 20003. Análises de outros códigos são ignoradas.

**Cálculo do atraso (desde dezembro/2026).** O prazo depende do código (`PRAZOS_SERVICO`, em `utils/controleAnalises.ts`):

| Código | Prazo | Contagem | Atraso |
| --- | --- | --- | --- |
| 426 | 90 | dias úteis | (decorridos − prazo) + 1 |
| 427 | 15 | dias úteis | (decorridos − prazo) + 1 |
| 1010 e 3769 | 1 | dias úteis | (decorridos − prazo) + 1 |
| 20000, 20001, 20002 e 20003 | 15 | dias corridos | decorridos − prazo |

A coluna **Decorridos** mostra os dias entre a abertura e hoje, com a unidade (“úteis” ou “corridos”); o dia da abertura é o dia 0. Passando do prazo, a situação é *Vencida*; caso contrário, *No Prazo*. O “+1” nos dias úteis é regra de negócio confirmada pela CAJ: com prazo de 15 dias úteis e 16 decorridos, o atraso é 2. Nos dias corridos não há “+1”: aberta em 01/12, o prazo vai até 16/12, e em 17/12 o atraso é 1 dia. Até dezembro/2026, os códigos 20000 a 20003 tinham prazo de 1 dia útil; de 14 a 16/12/2026, os 15 dias corridos foram aplicados por engano a todos os códigos. Os prazos dos resultados salvos no navegador são recalculados sempre que a tela, ou a importação de casos em outra tela, lê esses resultados.

**Data de abertura ilegível.** Se a data de abertura não puder ser lida no formato DD/MM/AAAA (vazia, número de série do Excel, formato americano etc.), o prazo não é calculado: a situação é *Data inválida*, os dias transcorridos aparecem como “—” e um aviso acima dos indicadores mostra quantas análises estão nessa condição. Elas têm filtro próprio na coluna Situação, ficam entre as vencidas e as no prazo na ordem inicial e vão para o fim ao ordenar pela data.

**Regra de “padronizada”.** Desde 03/11/2026, uma análise é marcada como padronizada quando **pelo menos uma** das condições é verdadeira:

1. o status do cliente (planilha 989) contém pendente, programado ou para reprogramar;
2. a OS está “encerrado - executado” na planilha da CAJ (344v3setor) **e** o código de encerramento está entre os 19 aprovados: 14201, 14203, 14211, 14213, 14231, 14233, 14254, 14261, 14271, 14601, 14603, 14604, 14605, 14631, 14633, 14654, 14901, 14903 e 14931.

Quando uma matrícula aparece em várias linhas, vale, na planilha do cliente, a primeira linha com um dos três status acima; na da CAJ, só contam as linhas com código aprovado, e a “encerrado - executado” tem preferência.
