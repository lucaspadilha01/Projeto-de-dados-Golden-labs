---
created: 2026-12-30
tags:
  - auditoria
---
# Auditoria do modelo e do relatório: 30/12/2026

**Resultado:** 0 erros, 4 avisos e 6 infos. Os números de referência conferem.

**Ainda não está pronto para publicar.** Nenhuma regra de erro foi violada, mas o relatório só tem a página "Início", vazia, e a info X01 (LGPD) precisa de decisão antes de montar visuais com bairro.

**O que foi auditado:** branch `auditoria`, commit `3b361de`, com o Power BI Desktop fechado. As regras são as da skill `auditoria-modelo`. Nada foi corrigido.

## Achados

| ID | Severidade | Objeto | Arquivo | O que está errado | Correção sugerida | Quem corrige |
|---|---|---|---|---|---|---|
| COL01 | Aviso | 13 colunas `ID ...`: 6 em `f_atendimento` (Atendimento, Paciente, Unidade, Recepcionista, Convênio, Procedimento), 2 em `d_recepcionista` (Recepcionista, Unidade) e 1 em cada uma de `d_paciente`, `d_unidade`, `d_convenio`, `d_procedimento` e `f_meta` | `tables/` das 7 tabelas | Estão visíveis no painel de campos. Com `ID Paciente` à mostra, é fácil montar uma lista de pacientes sem querer | Ocultar as 13 (`isHidden`) | `modelagem-de-dados` |
| COL02 | Aviso | `d_procedimento[Preço Particular (R$)]` | `tables/d_procedimento.tmdl` | Está com `summarizeBy: sum`, e preço de tabela não se soma. O efeito é pequeno hoje, porque a soma automática está desligada no modelo | Mudar para `summarizeBy: none` | `modelagem-de-dados` |
| COL05 | Aviso | `d_paciente` | `tables/d_paciente.tmdl` | Falta a hierarquia `Cidade > Bairro`. "Centro" existe em 3 cidades, e usar só o bairro soma as três | Criar a hierarquia `Cidade > Bairro` | `modelagem-de-dados` |
| REL05 | Aviso | Página "Início" | `pages/804a9bc66759898b9d3a/page.json` | Não tem os filtros de período, unidade e convênio. A página está vazia | Incluir os três filtros ao montar cada página | relatório |
| X01 | Info (fora das regras) | Medidas sem o corte de 10 pacientes, como `Atendimentos` e `Faturamento Faturado` | `tables/_Medidas.tmdl` | A ata pede no mínimo 10 pacientes por grupo, mas só Pacientes Atendidos, Cadastrados e Novos ocultam grupos menores. Ao cruzar Cidade > Bairro com unidade, 68 de 520 grupos têm menos de 10 pacientes, e as outras medidas mostram o valor deles | Decidir entre aplicar o corte também nas outras medidas ou não oferecer esse cruzamento nas páginas | decisão da diretoria → `bus-matrix` → `medidas-dax` |
| X02 | Info (fora das regras) | `d_paciente[Data de Nascimento]` | `tables/d_paciente.tmdl` | Dado pessoal visível no painel de campos. As páginas usam `Faixa Etária`, não a data | Ocultar | `modelagem-de-dados` |
| X03 | Info (fora das regras) | `CLAUDE.md` e skill `medidas-dax` | `CLAUDE.md`, `.claude/skills/medidas-dax/SKILL.md` | Desatualizados. O `CLAUDE.md` diz que não há medidas e que `Silver/` não existe. A skill lista como pendentes 5 medidas já aprovadas e cita o arquivo `Golden_labs_gabarito` | Atualizar os textos | pessoa responsável pelo projeto |
| X04 | Info (fora das regras) | Público das páginas Pacientes e Laudos | `CLAUDE.md` | A ata diz "diretoria e gerentes" para as duas. O `CLAUDE.md` diz "diretoria e marketing" (Pacientes) e "diretoria e operação" (Laudos) | Confirmar qual vale e alinhar os documentos | pessoa responsável pelo projeto |
| X05 | Info (fora das regras) | Página Financeiro | – | É só para a diretoria, e o modelo não tem nenhuma regra de acesso. Não é problema na primeira versão, que sai só para a diretoria | Definir o acesso antes de abrir o painel aos gerentes | segunda entrega |
| X06 | Info (fora das regras) | `editorSettings.json` | `Golden_labs.SemanticModel/.pbi/editorSettings.json` | Está versionado, mas o `CLAUDE.md` diz que `.pbi/` fica fora do Git | Tirar do Git ou ajustar o texto do `CLAUDE.md` | pessoa responsável pelo projeto |

## Decisões depois da auditoria

Tomadas pelo responsável pelo projeto em 30/12/2026.

| ID | Decisão |
|---|---|
| COL01, COL02, COL05, X02, X06 | Corrigidos na branch `auditoria` |
| X01 | As medidas ficam como estão, sem corte adicional |
| X03 | Textos atualizados na branch `auditoria` |
| X04 | Descartado |

## Conferência dos números

Recalculado direto dos CSVs, sem passar pelo Power BI, e comparado com as medidas consultadas pelo MCP em 29/12/2026. O modelo não mudou desde então.

| Conferência | Esperado | Nos CSVs | No modelo | Bate? |
|---|---|---|---|---|
| Faturamento Faturado, 2025 | R$ 4.237.874,85 | R$ 4.237.874,85 | R$ 4.237.874,85 | Sim |
| Faturamento Faturado, 2026 | – | R$ 4.779.301,63 | R$ 4.779.301,63 | Sim |
| Atendimentos, 2025 / 2026 | ~60 mil | 56.913 / 60.751 | 56.913 / 60.751 | Sim |
| Ticket Médio, 2025 | Na casa de R$ 80 | R$ 74,46 | R$ 74,46 | Sim |
| Laudos liberados no prazo, 2025 | – | 206.945 de 234.527 | 206.945 de 234.527 | Sim |
| % Laudos no Prazo, 2025 / 2026 | Entre 0% e 100% | 88,2% / 88,1% | 88,2% / 88,1% | Sim |
| Medidas com erro de avaliação | Nenhuma | – | Nenhuma das 34 | Sim |

O recálculo dos laudos reforça a medida, mas não substitui a amostra conferida à mão, que é critério de aceite.

## Passou

| Regra | O que foi verificado |
|---|---|
| MOD01 | Nenhuma tabela de data automática; opção desligada no modelo |
| MOD02 | `Calendário` marcada como tabela de datas, com `Data` como chave |
| MOD03, MOD04 | Os 9 relacionamentos são muitos-para-um e de direção única |
| MOD05 | Não há relação entre `d_recepcionista` e `d_unidade` |
| MOD06 | Só `_Medidas` e `Comparação de Período` não têm relacionamento, que são as exceções previstas |
| MOD07 | A `Calendário` se liga a `Data Atendimento`, `Data Liberação` e `f_meta[Mês]`, nunca a `Data/Hora` |
| MOD08 | A relação por `Data Liberação` existe e está inativa |
| COL03 | `Valor` é decimal fixo |
| COL04 | Colunas de ordenação ocultas; `Mês` e `Ano Mês` com ordenação definida |
| COL06 | As 4 colunas calculadas estão no catálogo (C01 a C04) |
| DAX01 | As 34 medidas estão em `_Medidas` |
| DAX02 | Todas com descrição, pasta e formato. **Exceção:** `Situação da Unidade` não tem formato porque devolve texto, como no catálogo |
| DAX03 | As 34 medidas têm o ID certo do catálogo. **Exceção:** os IDs T01 a T04 estão anotados no grupo de cálculo, e não em cada item |
| DAX04, DAX05 | Nenhuma medida pendente ou fora do catálogo; nome, pasta, formato e DAX iguais aos dele |
| DAX06, DAX07, DAX08 | Divisões com `DIVIDE`; sem `IFERROR` ou `ISERROR`; `FILTER` só sobre a coluna de datas |
| DAX09 | `Atendimentos` usa `DISTINCTCOUNT`. `COUNTROWS` só aparece em pacientes cadastrados, laudos e dias úteis |
| DAX10, DAX11, DAX12 | Nenhuma medida usa o preço particular, filtra o status do convênio ou se chama só "Faturamento" |
| REL07 | Tema Golden Labs registrado |

**Não se aplicam ainda:** REL01, REL02, REL03, REL04 e REL06, porque o relatório não tem nenhum visual. Precisam ser verificadas quando as páginas estiverem prontas.
