# Relatório

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `5e471f9`. Não edite à mão: gere de novo.

**Situação:** as cinco páginas aprovadas estão montadas.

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

### Financeiro

**Para quem:** CFO (só diretoria)

**Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | Quanto faturamos, quanto entra e quando? | Título e avisos de leitura |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 4 indicadores | Faturamento Faturado, Faturamento Recebido, % SUS no Faturado, Taxas no Faturado | O valor do período. O Faturado traz as variações, e as Taxas trazem o % do Faturado |
| Cartão | Recebido Previsto (ignora Ano e Mês) | O que ainda vai entrar dos atendimentos já feitos |
| Linha | Faturamento Faturado x Recebido por mês | Uma linha para cada medida |
| Coluna | Faturamento Recebido Previsto por mês | Os meses depois da última data com dados |
| Tabela | Faturamento Faturado e Recebido por convênio | Prazo de pagamento, status, Faturado e Recebido |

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
| Caixa de texto | Quais unidades batem a meta e quais crescem? | Título e avisos de leitura |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 6 indicadores | % Meta Faturamento Faturado, % Meta Atendimentos, % Cresc. Mesmas Unidades (Faturado, Atend. e Exames), % Crescimento Total: Faturado | Os % da meta trazem o realizado e a meta do período. Os de mesmas unidades trazem o valor atual e o do ano anterior |
| Coluna | % da meta de Faturamento Faturado por unidade | Da maior para a menor. Ao passar o mouse: realizado, meta do período e meta cheia |
| Coluna | % da meta de Atendimentos por unidade | Da maior para a menor. Ao passar o mouse: realizado, meta do período e meta cheia |
| Tabela | Realizado, meta e crescimento mesmas unidades por unidade | Situação, Faturado, Atendimentos, Exames, metas do período, % da meta e % de crescimento |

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
| Caixa de texto | Quem atendemos e de onde vêm os novos? | Título e avisos de leitura |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 3 indicadores | Pacientes Cadastrados, Pacientes Atendidos, Pacientes Novos | Atendidos e Novos trazem as variações contra o mês e o ano anteriores |
| Linha | Pacientes Atendidos e Novos por mês | Uma linha para cada medida |
| Linha | Pacientes Cadastrados por mês (acumulado) | O tamanho da base no fim de cada mês |
| Coluna | Pacientes Atendidos por faixa etária | Pela idade na data do atendimento |
| Linha | Pacientes Atendidos por mês e faixa etária | Uma linha por faixa |
| Matriz | Pacientes Atendidos e Novos por cidade e bairro | Cidade e, dentro dela, bairro, com barras |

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
| Caixa de texto | Os laudos saem no prazo? Onde atrasam? | Título e avisos de leitura |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão com 3 indicadores | % Laudos no Prazo, Laudos Liberados, Laudos Liberados no Prazo | O resultado do período |
| Cartão | Laudos Pendentes (fora do %) | Contados à parte |
| Linha | % Laudos no Prazo por mês: Interno x Apoio | Uma linha para cada tipo de realização |
| Coluna | % Laudos no Prazo: Interno x Apoio | O resultado do período |
| Coluna | Laudos Pendentes por mês do atendimento | De quando são os pendentes |
| Tabela | Prazo e pendências por setor | % no prazo com barra, liberados, liberados no prazo e pendentes, do menor % para o maior |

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
