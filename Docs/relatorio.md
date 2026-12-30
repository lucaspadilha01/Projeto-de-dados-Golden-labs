# Relatório

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `91dd0a1` com as mudanças da branch `teste/paginas-skill`. Não edite à mão: gere de novo.

**Situação:** as cinco páginas aprovadas estão montadas. A Visão Geral tem duas versões, para escolha.

O tema Golden Labs já está registrado: cores, fontes e bordas vêm dele, e não de cada visual.

## Páginas que existem

### Visão Geral

**Para quem:** CEO

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | O laboratório está no ritmo da meta e do ano passado? | Título e avisos de leitura |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 5 indicadores | Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos, Pacientes Novos | O valor do período e a variação contra o mês e o ano anteriores |
| Cartão com 4 indicadores | % Meta Faturamento Faturado, % Meta Atendimentos, % Cresc. Mesmas Unidades: Faturado e Atendimentos | Os dois % da meta (M17 e M18), com variação, e os dois crescimentos (M26 e M29) |
| Linha | Faturamento Faturado por mês | Uma linha por ano |
| Linha | Atendimentos por mês | Uma linha por ano |

**Como a página se comporta:**

- Todos os visuais respeitam os quatro filtros. Com um único mês, os gráficos mostram um ponto por ano.
- "vs mês anterior" exige um único ano e um único mês. Fora disso, aparece "--".
- "vs ano anterior" aparece como "--" quando o período inclui 2025, porque não há dados de 2024.
- O ano inicial é fixo: em 2027, é preciso trocar a seleção e salvar.

**Falta:** nada do que o catálogo prevê para esta página.

### Visão Geral (skill)

**Para quem:** CEO. É a proposta que substitui a Visão Geral; uma das duas sai antes da publicação.

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | Título Visão Geral (M50) | A conclusão da página, que muda com os filtros, e os avisos |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 4 indicadores | Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos | % da meta, variação contra o mês e o ano anteriores e Pacientes Novos |
| Botões | Comparar os gráficos com | Meta, Ano anterior ou Ambos. Só mudam os dois gráficos de linha. Abre em Meta |
| Linha | Título Faturamento Faturado por Mês (M53) | Faturado contra a meta do período, o ano anterior (total) ou os dois |
| Linha | Título Atendimentos por Mês (M54) | Atendimentos contra a meta do período, o ano anterior (total) ou os dois |
| Barra | Título Falta para a Meta (M51) | Quanto falta em R$ por unidade, com a maior falta em laranja |

### Financeiro

**Para quem:** CFO (só diretoria)

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | Título Financeiro (M56) | A conclusão da página, que muda com os filtros, e os avisos |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 4 indicadores | Faturamento Faturado, Faturamento Recebido, Taxas no Faturado, % SUS no Faturado | O Faturado traz a variação contra o mês anterior e os crescimentos de mesmas unidades e total. As Taxas trazem o % do Faturado |
| Cartão | Recebido Previsto (ignora Ano e Mês) | O que ainda vai entrar dos atendimentos já feitos |
| Linha | Título Faturado x Recebido (M57) | Faturado e Recebido por mês |
| Coluna | Título Recebido Previsto (M58) | Os meses depois da última data com dados |
| Tabela | Título Convênios (M59) | Prazo, status, Faturado (com barra) e Recebido por convênio |

**Como a página se comporta:**

- O Recebido Previsto (cartão e gráfico) ignora Ano e Mês, mas responde a Unidade e Convênio.
- O Faturamento Recebido já inclui os dias futuros do período. Não some com o Recebido Previsto.
- O % SUS ignora o filtro de convênio.
- A tabela mostra o status do convênio, mas não filtra por ele.
- O Recebido de janeiro a abril de 2025 pode estar incompleto, porque não há atendimentos de 2024.

**Falta:** nada do que o catálogo prevê para esta página.

### Unidades e Metas

**Para quem:** Diretoria. Os gerentes entram na segunda entrega

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | Título Unidades e Metas (M60) | A conclusão da página, que muda com os filtros, e os avisos |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 4 indicadores | % Meta Faturamento Faturado, % Meta Atendimentos, % Crescimento Mesmas Unidades: Faturado, % Crescimento Total: Faturado | Os % da meta trazem o realizado, a meta e a falta. O crescimento traz atendimentos e exames ao lado |
| Barra | Título Falta para a Meta (M51) | Quanto falta em R$ por unidade, com a maior falta em laranja. Ao passar o mouse: % da meta, realizado e meta |
| Coluna | Título Crescimento por Unidade (M61) | Crescimento de Faturamento Faturado ao lado do de Atendimentos, nas mesmas unidades |
| Tabela | Realizado e meta por unidade | Situação, Faturado, Atendimentos, metas, % da meta, Exames Realizados e o crescimento deles |

**Como a página se comporta:**

- As metas ficam vazias com filtro de convênio.
- A meta do período é a cheia nos meses fechados e a proporcional aos dias úteis no mês aberto.
- A unidade nova aparece com a situação "Unidade nova" e sem % de crescimento.
- O crescimento fica vazio quando o período inclui 2025, porque não há dados de 2024.

**Falta:** nada do que o catálogo prevê para esta página.

### Pacientes

**Para quem:** Diretoria e marketing

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | Título Pacientes (M62) | A conclusão da página, que muda com os filtros, e os avisos |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 3 indicadores | Pacientes Atendidos, Pacientes Novos, Pacientes Cadastrados (acumulado) | Atendidos e Novos trazem as variações contra o mês e o ano anteriores |
| Linha | Título Pacientes por Mês (M63) | Atendidos e Novos por mês |
| Coluna | Título Faixa Etária (M64) | Atendidos pela idade na data do atendimento, com a maior faixa em laranja |
| Linha | Pacientes Cadastrados por mês | O tamanho da base no fim de cada mês |
| Matriz | Título Bairros (M66) | Novos e Atendidos por cidade e bairro, com barras, do bairro com mais novos para o com menos |

**Como a página se comporta:**

- Pacientes Cadastrados é a base acumulada até o fim do período e não responde a unidade nem a convênio.
- Grupos com menos de 10 pacientes ficam vazios.
- Não some os meses nem as faixas: a mesma pessoa pode ser atendida em vários meses e mudar de faixa no ano.
- A ata pede um mapa por cidade e bairro. A página usa barras, por decisão do projeto em 30/12/2026. Falta a confirmação da diretoria.

**Falta:** nada do que o catálogo prevê para esta página.

### Laudos

**Para quem:** Diretoria e operação

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | Título Laudos (M69) | A conclusão da página, que muda com os filtros, e os avisos |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 3 indicadores | % Laudos no Prazo, Laudos Liberados, Laudos Pendentes (fora do %) | O % traz Interno e Apoio separados. Liberados traz quantos saíram no prazo |
| Linha | Título Laudos por Mês (M70) | % no prazo, Interno e Apoio. O eixo não começa em zero |
| Coluna | Título Pendentes por Mês (M73) | De quando são os pendentes |
| Barra | Título Setores (M71) | % no prazo por setor, do menor para o maior. Ao passar o mouse: liberados, no prazo, Interno e Apoio |
| Barra | Título Pendentes por Setor (M74) | Pendentes por setor, do maior para o menor |

**Como a página se comporta:**

- Liberados contam pela data de liberação. Pendentes contam pela data do atendimento.
- Pendente não é atrasado: o painel não diz se o prazo dele já venceu.
- Taxas e exames cancelados não têm laudo e ficam fora.
- Grupos com menos de 10 pacientes ficam vazios. Por isso, a soma dos setores pode ser menor que o total.
- Setores com poucos laudos variam muito de um mês para o outro.

**Falta:** nada do que o catálogo prevê para esta página.

## Cuidados ao montar as páginas

- **Privacidade:** no mínimo 10 pacientes por grupo. Só as medidas de pacientes e de laudos escondem grupos menores. Bairro cruzado com unidade gera grupos com menos de 10, inclusive quando a unidade vem do filtro da página.
- **Meta:** fica vazia com filtro de convênio, exame, paciente, recepcionista ou dia. Avise no visual.
- **Pacientes Cadastrados:** não responde aos filtros de unidade e convênio. Avise no visual.
- **Títulos:** sempre "Faturamento Faturado" ou "Faturamento Recebido", nunca só "Faturamento".
