# CLAUDE.md

Este arquivo orienta o Claude Code (claude.ai/code) neste repositório. Leia-o inteiro antes de qualquer tarefa. É a única fonte das regras: o `AGENTS.md` só aponta para cá, para as ferramentas que procuram esse nome (GitHub Copilot, Codex e outras).

## O negócio

O **Golden Labs** é um laboratório de análises clínicas (fictício) do Rio de Janeiro: 9 unidades (Centro, Copacabana, Botafogo, Tijuca, Barra da Tijuca, Méier, Campo Grande, Niterói - Icaraí e **Recreio**, inaugurada em 02/03/2026) mais a **Coleta Domiciliar**, cerca de 60 mil atendimentos por ano, pacientes particulares e de 16 convênios, incluindo o SUS.

**O projeto:** um painel de gestão único em Power BI, para que a diretoria pare de discutir qual planilha está certa.
**Quem pediu:** Henrique Vasconcelos (CEO) e Patrícia Lemos (CFO). **Quem constrói:** Mariana Rocha (BI), com você.
**Fonte das regras:** a reunião de 14/12/2026. A ata em `Silver/` é a versão aprovada; a transcrição em `Bronze/` serve só para tirar dúvida sobre a ata. Se este arquivo e um pedido entrarem em conflito, **pare e pergunte**.

## Regras de ouro

1. **A regra de negócio manda, não o nome da coluna.** Antes de criar qualquer medida, encontre a definição abaixo.
2. **Termo sem definição ou sem qualificador: pergunte.** "Faturamento" sozinho não existe neste projeto. Nunca escolha um conceito por conta própria.
3. **LGPD:** só dado agregado, com no mínimo 10 pacientes por grupo. Nunca liste paciente por linha, nem no relatório, nem nas consultas DAX que você rodar pelo MCP. Para conferir número, use totais.
4. **Nada é "pronto" sem conferência.** Toda etapa termina com um humano conferindo (diff no Git ou número contra a referência).

## Definições aprovadas

| Termo | Regra | Nos dados |
|---|---|---|
| **Atendimento** | Uma visita | `DISTINCTCOUNT(f_atendimento[ID Atendimento])`. Nunca `COUNTROWS`: cada linha é um item |
| **Exames Realizados** | Soma da quantidade, sem as taxas. Quantidade 0 = cancelado | `SUM([Qtde Item])` excluindo `d_procedimento[Setor] = "Atendimento"` |
| **Faturamento Faturado** | Valor cobrado, pela data do atendimento | `SUM(f_atendimento[Valor])` pela data do atendimento. As taxas entram |
| **Faturamento Recebido** | Valor cobrado, pela data do atendimento + prazo de pagamento do convênio | `d_convenio[Prazo de Pagamento (dias)]`. É previsão pelo contrato, não baixa real |
| **Valor** | Sempre o valor cobrado no atendimento | **Nunca** `d_procedimento[Preço Particular (R$)]` × quantidade (+40%) |
| **Ticket Médio** | Faturamento Faturado ÷ Atendimentos | Por visita, não por exame |
| **Crescimento** | Mesmas unidades: só unidades com os dois períodos completos | Recreio fora do comparativo, mostrado como unidade nova. Faturamento ao lado de volume (reajuste de 6% em jan/2026) |
| **Mês aberto** | Comparado até o mesmo dia do mês anterior (e do ano anterior) | Os dados vão até 10/12/2026 |
| **Meta** | Grão mês × unidade. Meta de atendimentos = visitas. Meta de faturamento = faturado | `f_meta` não responde a dia, convênio ou exame. Mês aberto: meta proporcional aos dias úteis decorridos |
| **Unidade** | Onde o atendimento aconteceu | `f_atendimento[ID Unidade]`. A unidade da recepcionista é lotação (volantes no Centro) |
| **Pacientes** | Três conceitos: cadastrados, atendidos, novos | Se o pedido disser só "pacientes", pergunte qual |
| **Paciente Novo** | Data de cadastro no período **e** pelo menos um atendimento no período | Nunca "primeiro atendimento": a base começa em jan/2025 |
| **Faixa Etária** | Idade na data do atendimento: 0-17, 18-39, 40-59, 60+ | Nunca a idade de hoje |
| **Localização** | Sempre Cidade → Bairro | "Centro" existe em 3 cidades |
| **Laudo no Prazo** | Dias úteis entre atendimento e liberação ≤ prazo do exame | Dia útil = seg a sex, fora de `feriados_rj.csv`. Sábado não conta. Pendentes (liberação em branco) fora do %, mas mostrados à parte. Taxas e cancelados não têm laudo. Separar Interno x Apoio |
| **Status do convênio** | Serve para a lista de contratos vigentes | Nunca filtre o histórico por `Status = "Ativo"` (Sol Nascente teve faturamento em 2025) |

### Detalhes complementares

Não alteram as definições acima; em caso de dúvida, a tabela prevalece.

- **Taxas:** IDs 101 (coleta domiciliar, R$ 60) e 102 (urgência, R$ 40) de `d_procedimento`.
- **Prazo do SUS:** 120 dias.
- **Preço Particular:** é a tabela particular de 2026, já com o reajuste de 6%.
- **Crescimento total da empresa:** a reunião aprovou mostrá-lo ao lado do crescimento mesmas unidades, sempre com esse nome. "Crescimento" sem qualificador é o de mesmas unidades.
- **Meses fechados:** comparam com a meta cheia.
- **Feriados:** `feriados_rj` inclui os pontos facultativos, e todos contam como dia não útil.
- **Coleta Domiciliar** (ID 10) é uma unidade própria.
- **`Data de Cadastro`** vem como `yyyyMMdd` no CSV.

## O painel

| Página | Para quem | Conteúdo |
|---|---|---|
| Visão Geral | CEO | Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos e Novos, % da meta; vs mês e ano anterior; tendência mês a mês |
| Financeiro | CFO (só diretoria) | Faturado x Recebido, por convênio e prazo, SUS, taxas, recebíveis futuros |
| Unidades e Metas | Diretoria e gerentes | Realizado x meta, crescimento mesmas unidades |
| Pacientes | Diretoria e marketing | Cadastrados, atendidos, novos, faixa etária, Cidade → Bairro |
| Laudos | Diretoria e operação | % no prazo por setor, Interno x Apoio, pendentes |

Filtros em todas as páginas: período, unidade e convênio. Em todo título, o faturamento aparece com o qualificador (Faturado ou Recebido).

**Fora do escopo:** bot de WhatsApp (fase 2) e acesso por unidade para os gerentes. Se alguém pedir, registre e não construa.

## Critério de aceite

- Faturamento Faturado de 2025 = **R$ 4.237.874,85** (fechamento contábil da CFO). Se não bater, o modelo está errado.
- % de laudos no prazo conferido à mão numa amostra.

## Arquitetura

O projeto é um **PBIP** (Power BI Project) versionado em Git: não há build, lint nem testes automatizados. O "build" é abrir `Golden_labs.pbip` no Power BI Desktop e atualizar os dados.

- `02.Dataset/*.csv` — fonte de dados (UTF-8 com BOM, separador `,`, decimais com vírgula entre aspas, ex. `"8,92"`).
- `Golden_labs.SemanticModel/definition/` — modelo semântico em **TMDL**, um arquivo por tabela em `tables/`. Cada tabela tem uma partição M que lê o CSV via `Csv.Document(File.Contents(Pasta_Dataset & "<arquivo>.csv"))` e tipa as colunas com cultura `pt-BR`.
- `expressions.tmdl` — parâmetro `Pasta_Dataset` com o **caminho absoluto** local da pasta `02.Dataset\`. Em outra máquina, ajuste esse parâmetro.
- `relationships.tmdl` — esquema estrela: `f_atendimento` → `d_paciente`, `d_unidade`, `d_recepcionista`, `d_convenio`, `d_procedimento`; `f_meta` → `d_unidade`. `Calendário` (tabela de datas, 2025 a 2027) filtra `f_atendimento[Data Atendimento]` (ativo), `f_atendimento[Data Liberação]` (inativo, só com `USERELATIONSHIP`) e `f_meta[Mês]`. `Comparar Gráficos` é uma tabela sem relacionamento, só com as opções dos botões da Visão Geral (Meta, Ano anterior, Ambos). `feriados_rj` é uma consulta não carregada em `expressions.tmdl`, que só alimenta a `Calendário`.
- **Medidas:** as 81 medidas ficam em `_Medidas` (24 delas são títulos, avisos e cores de visual, na pasta `Títulos e Cores`), as 4 colunas calculadas em `f_atendimento` e as comparações com mês e ano anterior no grupo de cálculo `Comparação de Período`. A fonte da verdade é `Silver/catalogo-de-medidas.csv`: mude o catálogo antes do modelo. O modelo não soma colunas sozinho (`discourageImplicitMeasures`): use sempre as medidas.
- `Golden_labs.Report/` — relatório em formato **PBIR** (JSON), ligado ao modelo por `definition.pbir` (`byPath: ../Golden_labs.SemanticModel`). Um `visual.json` por visual em `definition/pages/<id>/visuals/<id>/`.
- `.pbi/` contém cache/configurações locais e fica fora do Git (ver `.gitignore`); não versionar `*.pbix` nem `*.abf`.

Convenções: tabelas fato com prefixo `f_`, dimensões com `d_`; nomes de colunas e medidas em português, com espaços e acentos (ex. `'ID Convênio'`). Ao editar TMDL, mantenha a indentação por tabs e não reaproveite `lineageTag` — gere um GUID novo para objetos novos. Ao adicionar tabela, inclua o `ref table` em `model.tmdl` e o nome em `PBI_QueryOrder`.

Edições nos arquivos só aparecem no Power BI Desktop após fechar e reabrir o projeto.

## Onde está cada coisa

| Pasta | O que tem |
|---|---|
| `02.Dataset/` | Dados extraídos em 11/12/2026, período 02/01/2025 a 10/12/2026 |
| `Bronze/` | Transcrições cruas das reuniões (bronze) |
| `Silver/` | Ata aprovada, bus matrix, catálogo de medidas (`.csv` é a fonte; `.xlsx` é só para leitura) e, em `auditoria/`, os relatórios de auditoria |
| `.claude/skills/` | Como fazer: `transcricao-para-ata`, `modelagem-de-dados`, `tabela-calendario`, `bus-matrix`, `medidas-dax`, `tema-relatorio`, `auditoria-modelo`, `documentacao-modelo`, `visuais-power-bi` |
