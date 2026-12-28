# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projeto

Painel de gestão em Power BI para o **Golden Labs**, laboratório de análises clínicas fictício do Rio de Janeiro. O projeto é um **PBIP** (Power BI Project) versionado em Git: não há build, lint nem testes automatizados. O "build" é abrir `Golden_labs.pbip` no Power BI Desktop e atualizar os dados.

As regras de negócio vêm da reunião de diretoria em `Bronze/2026-12-14 Reunião diretoria - painel de gestão.md`. Essa transcrição é a fonte de verdade das definições abaixo: em caso de dúvida, consulte-a.

## Arquitetura

- `02.Dataset/*.csv` — fonte de dados (UTF-8 com BOM, separador `,`, decimais com vírgula entre aspas, ex. `"8,92"`). Dados de jan/2025 até **10/12/2026**.
- `Golden_labs.SemanticModel/definition/` — modelo semântico em **TMDL**, um arquivo por tabela em `tables/`. Cada tabela tem uma partição M que lê o CSV via `Csv.Document(File.Contents(Pasta_Dataset & "<arquivo>.csv"))` e tipa as colunas com cultura `pt-BR`.
- `expressions.tmdl` — parâmetro `Pasta_Dataset` com o **caminho absoluto** local da pasta `02.Dataset\`. Em outra máquina, ajuste esse parâmetro.
- `relationships.tmdl` — esquema estrela: `f_atendimento` → `d_paciente`, `d_unidade`, `d_recepcionista`, `d_convenio`, `d_procedimento`; `f_meta` → `d_unidade`. `feriados_rj` está isolada e ainda não há tabela calendário nem medidas.
- `Golden_labs.Report/` — relatório em formato **PBIR** (JSON), ligado ao modelo por `definition.pbir` (`byPath: ../Golden_labs.SemanticModel`). Um `visual.json` por visual em `definition/pages/<id>/visuals/<id>/`.
- `.pbi/` contém cache/configurações locais e fica fora do Git (ver `.gitignore`); não versionar `*.pbix` nem `*.abf`.

Convenções: tabelas fato com prefixo `f_`, dimensões com `d_`; nomes de colunas e medidas em português, com espaços e acentos (ex. `'ID Convênio'`). Ao editar TMDL, mantenha a indentação por tabs e não reaproveite `lineageTag` — gere um GUID novo para objetos novos. Ao adicionar tabela, inclua o `ref table` em `model.tmdl` e o nome em `PBI_QueryOrder`.

Edições nos arquivos só aparecem no Power BI Desktop após fechar e reabrir o projeto.

## Regras de negócio (aprovadas pela diretoria)

**Granularidade de `f_atendimento`:** cada linha é um item (exame ou taxa); as linhas de uma visita repetem o `ID Atendimento`.

- **Atendimentos** = `DISTINCTCOUNT('ID Atendimento')` (visitas), nunca contagem de linhas.
- **Exames realizados** = soma de `Qtde Item`, **excluindo** o setor `Atendimento` de `d_procedimento` (taxa de coleta domiciliar R$ 60 e taxa de urgência R$ 40, IDs 101 e 102). `Qtde Item = 0` é exame cancelado (sai naturalmente da soma).
- **Faturamento Faturado** = soma de `Valor` (inclui taxas), pela data do atendimento. Nunca usar `Preço Particular (R$)` do catálogo — é só tabela particular de 2026 (houve reajuste de 6% em jan/2026).
- **Faturamento Recebido** = mesmo `Valor`, pela data do atendimento + `Prazo de Pagamento (dias)` do convênio (SUS = 120). É previsão, não baixa real.
- "Faturamento" sem qualificador: **perguntar qual** (faturado ou recebido). No painel, nunca escrever "Faturamento" sozinho.
- **Ticket Médio** = Faturamento Faturado ÷ Atendimentos (≈ R$ 80).
- **Mês aberto** (dezembro/2026): comparações com mês anterior e ano anterior usam o **mesmo intervalo de dias** (1–10 vs 1–10).
- **Crescimento**: mostrar o total da empresa e o **crescimento mesmas unidades** (só unidades com os dois períodos completos). Recreio (inaugurado 02/03/2026) aparece como unidade nova, sem % de crescimento. Mostrar crescimento de faturamento ao lado do de atendimentos e exames (preço vs. volume).
- **Unidade** é sempre a do atendimento (`f_atendimento[ID Unidade]`), nunca a lotação da recepcionista (há volantes lotadas no Centro). "Coleta Domiciliar" (ID 10) é uma unidade própria.
- **Metas** (`f_meta`): só por mês × unidade. Meta de atendimentos = visitas; meta de faturamento = faturado. A meta não responde a filtros de dia, convênio ou exame. No mês aberto, comparar com a meta **proporcional aos dias úteis** decorridos; meses fechados usam a meta cheia.
- **Dia útil**: segunda a sexta, excluindo todos os feriados de `feriados_rj` (inclui pontos facultativos). Sábado não é dia útil.
- **Pacientes**: cadastrados (base toda), atendidos (≥ 1 atendimento no período) e **novos** = `Data de Cadastro` no período **e** ≥ 1 atendimento no mesmo período (não usar "primeiro atendimento nos dados"). `Data de Cadastro` vem como `yyyyMMdd` no CSV.
- **Faixa etária** pela idade **na data do atendimento**: 0–17, 18–39, 40–59, 60+.
- **Geografia**: sempre Cidade → Bairro (há "Centro" em várias cidades).
- **Laudo no prazo**: de data do atendimento até `Data/Hora Liberação`, em dias úteis, comparado com `Prazo (dias úteis)`. Considera só laudos liberados; pendentes (liberação em branco) ficam fora do % e aparecem como contagem separada. Taxas e cancelados não entram. Separar por `Realização` (Interno vs Apoio).
- **Convênios**: `Status` serve só para listar contratos vigentes, nunca para filtrar histórico (ex. Sol Nascente, encerrado em jun/2025).

**LGPD (inegociável):** nada de paciente individual no painel nem em respostas de consultas — sem listas, sem "top N pacientes", só agregados com mínimo de 10 pacientes por grupo.

**Validação:** Faturamento Faturado de 2025 deve dar exatamente **R$ 4.237.874,85**.

## Escopo do painel (v1)

Cinco páginas, com filtros de período, unidade e convênio em todas: **Visão Geral** (KPIs vs. mês anterior e ano anterior + tendência), **Financeiro** (faturado vs. recebido, incluindo recebíveis futuros, por convênio, participação do SUS e taxas — só diretoria), **Unidades e Metas**, **Pacientes** e **Laudos**. Assistente via WhatsApp é fase 2.
