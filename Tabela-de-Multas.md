# Tabela de Multas

Compara, mês a mês, o valor correto com o valor cobrado de água e de esgoto, e gera os laudos de apuração.

## Passo a passo

1. **Escolha o período** no bloco de água ou no de esgoto. O sistema cria uma linha por mês. Para um mês fora do período, use **Adicionar mês avulso**.
2. **Preencha cada linha:** consumo regular e irregular, valor e serviço corretos, valor e serviço cobrados (colunas **Valor Errado** e **Serviço Errado**). Os valores corretos são calculados fora do sistema.
3. **Confira os totais:** volume recuperado, valor correto, valor cobrado e diferença.
4. **Informe os dados do laudo:** nº do AI, data da retirada da irregularidade, maior consumo após a regularização e mês de referência.
5. Clique em **Gerar** no laudo de água, no de esgoto ou nos dois. Revise e clique em **Copiar**.

## Como as contas são feitas

| Resultado | Conta |
| --- | --- |
| Total correto | valor correto + serviço correto |
| Total cobrado | valor cobrado + serviço cobrado |
| Diferença | total correto − total cobrado |
| Volume recuperado | consumo regular − consumo irregular |

Diferença **positiva** é valor a cobrar do cliente. Diferença **negativa** é valor cobrado a mais.

> Quando o cliente pagou a mais, as frases do laudo e do resumo ainda não são adequadas. Ajuste o texto à mão. O assunto está em [Pendências](https://github.com/MarieleV/Notificacao-CAJ/wiki/Pendencias) (PA-73).

## Bom saber

- **Enter** passa para a célula de baixo. Arraste o quadradinho azul para repetir um valor em várias linhas, como no Excel.
- Nos campos em R$, a digitação começa pelos centavos: digitar `1360` dá `13,60`. Um valor **colado** é lido inteiro: `1360` vira `1.360,00`.
- O laudo só é gerado quando todos os meses são válidos e não se repetem.
- O laudo identifica o caso só pelo nº do AI.
