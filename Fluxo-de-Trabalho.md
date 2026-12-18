# Fluxo de trabalho

## Branches

| Branch | Para que serve | Como recebe mudanças |
| --- | --- | --- |
| `main` | Produção | Só por pull request no GitHub |
| `develop` | Próxima versão | Merge das branches de trabalho |
| `fix/...`, `feature/...`, `docs/...` | Trabalho comum | Saem da `develop` e voltam para ela |
| `hotfix/...` | Correção que precisa ir logo para produção | Saem da `main` e voltam para a `main` **e** para a `develop` |

No GitHub, `main` e `develop` são protegidas contra exclusão e push forçado.

## Fazer um hotfix

```bash
git fetch origin
git switch -c hotfix/nome-da-correcao origin/main
# faça as mudanças
git add <arquivos>
git commit -m "fix(ouvidoria): descreve a correcao (PA-XX)"
git push -u origin hotfix/nome-da-correcao
```

Abra o pull request para a `main`. Depois, leve a correção para a `develop`:

```bash
git switch develop
git merge hotfix/nome-da-correcao
git push origin develop
```

## Mensagens de commit

Em português, no formato `tipo(área): o que mudou`, por exemplo `fix(multas): ...` ou `docs: ...`. Se a mudança resolve um item da lista de pendências, cite o código `PA-XX` no fim.

## Antes de abrir o pull request

- [ ] `npm run build` no `front-end` termina sem erros.
- [ ] A tela alterada foi conferida no navegador, com dados fictícios.
- [ ] Se mudou texto de documento, o Word **e** o PDF foram conferidos.
- [ ] Nenhum `.env`, senha ou dado de cliente entrou no commit.
- [ ] A `documentacao-tecnica.md` e esta wiki foram atualizadas, se a mudança afeta o que elas dizem.

O projeto ainda não tem testes automatizados nem ESLint, e o build não confere tipos. Por isso a conferência manual importa.

## Listas que precisam ficar iguais

| O quê | Onde |
| --- | --- |
| Marcadores em vermelho (`RED_MARKERS`) | `documentService.js` e `useProcessoOuvidoria.tsx` |
| Campos pendentes da defesa (`PENDENCIAS_REGEX`) | `documentService.js` e `utils/pendenciasDefesa.ts` |

## Manutenção periódica

| Quando | O quê |
| --- | --- |
| Todo ano, até dezembro | Incluir os feriados e as emendas do ano seguinte em `front-end/src/utils/dates.ts`. A lista atual vai até 31/12/2027 |
| De tempos em tempos | Ver se há versão nova do `xlsx` em cdn.sheetjs.com. O Dependabot não acompanha esse pacote |
| De tempos em tempos | Rodar `npm audit` em `backend-caj` e `front-end`. Não use `npm audit fix --force` |
| Quando mudar a equipe | Atualizar `backend-caj/src/data/funcionarios.js` |
| Quando o Google aposentar um modelo | Trocar `GEMINI_MODEL` ou `GEMINI_MODEL_RESERVA` |

O Dependabot abre pull requests para a `main`. Não faça o merge direto: repita a atualização numa branch saída da `develop` e feche o pull request.
