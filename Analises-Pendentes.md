# Análises Pendentes

Cruza relatórios do Sansys para mostrar quais análises estão vencidas e quais clientes já padronizaram a ligação.

## Passo a passo

1. **Extraia os relatórios do Sansys** em `.xlsx`, `.xls` ou `.csv`:

   | Relatório | Obrigatório? | Para que serve |
   | --- | --- | --- |
   | OP00002 | Sim | Lista das análises em aberto |
   | 989 - Status Cliente | Não | Padronizações em andamento |
   | 344v3setor - Encerrado/Executado | Não | Padronizações executadas |

2. **Anexe cada arquivo** no campo correspondente e mande processar.
3. **Filtre** por código, responsável, situação, status do cliente ou situação da OS. Clique no título de uma coluna para ordenar.
4. **Leve os casos para outra tela** com o botão **Puxar filtrados** de lá. A lista vai com os mesmos filtros e a mesma ordem.

Sem os dois relatórios opcionais, o sistema não consegue dizer quem já padronizou.

## O que cada situação significa

- **No Prazo:** ainda não passou do prazo do código.
- **Vencida:** passou do prazo. A coluna **Atraso** mostra quantos dias.
- **Data inválida:** a data de abertura não está em `DD/MM/AAAA`. O prazo não foi calculado; corrija a planilha e processe de novo.

Os prazos por código e a regra de padronizada estão em [Prazos e regras](https://github.com/MarieleV/Notificacao-CAJ/wiki/Prazos-e-Regras).

## Bom saber

- Só aparecem os códigos 426, 427, 1010, 3769, 20000, 20001, 20002 e 20003.
- A tabela fica no navegador por até 7 dias. Para atualizar, anexe planilhas novas.
