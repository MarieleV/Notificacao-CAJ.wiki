# Sistema CAJ: Notificações e Multas

Sistema web da **Companhia Águas de Joinville (CAJ)** para os setores de Fiscalização, Atendimento, Notificação e Ouvidoria. Ele redige notificações, pareceres e laudos, controla prazos de análise e calcula diferenças de faturamento. As regras seguem a Resolução ARIS nº 019/2019 e a Instrução Normativa CAJ nº 83/2025.

**Site:** <https://notificacao-caj-7ncb.vercel.app> (acesso com usuário e senha) · **Licença:** BSD 3-Clause · **Situação:** em desenvolvimento

## Por onde começar

| Você quer... | Comece por |
| --- | --- |
| Usar o sistema pela primeira vez | [Primeiros passos](https://github.com/MarieleV/Notificacao-CAJ/wiki/Primeiros-Passos) |
| Resolver um problema no uso | [Perguntas frequentes](https://github.com/MarieleV/Notificacao-CAJ/wiki/Perguntas-Frequentes) |
| Conferir um prazo ou uma regra | [Prazos e regras](https://github.com/MarieleV/Notificacao-CAJ/wiki/Prazos-e-Regras) |
| Rodar o projeto no seu computador | [Instalação e execução](https://github.com/MarieleV/Notificacao-CAJ/wiki/Instalacao) |
| Alterar o código | [Arquitetura](https://github.com/MarieleV/Notificacao-CAJ/wiki/Arquitetura) e [Fluxo de trabalho](https://github.com/MarieleV/Notificacao-CAJ/wiki/Fluxo-de-Trabalho) |
| Saber o que falta fazer | [Pendências](https://github.com/MarieleV/Notificacao-CAJ/wiki/Pendencias) |

## O que cada tela faz

| Tela | Para que serve |
| --- | --- |
| [Redigir Notificação](https://github.com/MarieleV/Notificacao-CAJ/wiki/Redigir-Notificacao) | Monta o Auto de Infração com apoio de IA e baixa em Word ou PDF |
| [Retorno de Defesa](https://github.com/MarieleV/Notificacao-CAJ/wiki/Retorno-de-Defesa) | Responde à defesa prévia do cliente a partir de um modelo por código de infração |
| [Tabela de Multas](https://github.com/MarieleV/Notificacao-CAJ/wiki/Tabela-de-Multas) | Compara o valor correto com o cobrado, mês a mês, e gera os laudos de água e esgoto |
| [Análises Pendentes](https://github.com/MarieleV/Notificacao-CAJ/wiki/Analises-Pendentes) | Mostra quais análises estão vencidas e quais clientes já padronizaram |
| [Ouvidoria e Recursos](https://github.com/MarieleV/Notificacao-CAJ/wiki/Ouvidoria-e-Recursos) | Gera o parecer de recurso conforme a decisão e os textos para registrar no Sansys |
| [Usuários](https://github.com/MarieleV/Notificacao-CAJ/wiki/Usuarios) | Cadastro e permissões (só administradores) |

O caminho mais comum começa em **Análises Pendentes**: você filtra os casos, e as telas Redigir Notificação, Retorno de Defesa e Tabela de Multas importam essa lista para trabalhar caso a caso.

> Os textos gerados são minutas. Confira sempre os dados do cliente, as datas e os trechos em vermelho antes de assinar ou enviar.
