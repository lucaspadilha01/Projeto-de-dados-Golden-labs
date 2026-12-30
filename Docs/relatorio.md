# Relatório

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `64c08b4`. Não edite à mão: gere de novo.

**Situação:** a página Visão Geral está montada. Faltam as outras quatro páginas aprovadas.

O tema Golden Labs já está registrado: cores, fontes e bordas vêm dele, e não de cada visual.

## Páginas que existem

### Visão Geral

**Para quem:** CEO

**Filtros:** Período (mês, abre em Dez/2026), Unidade e Convênio.

| Visual | Título ou rótulo | O que mostra |
|---|---|---|
| Caixa de texto | O laboratório está no ritmo da meta e do ano passado? | Título e avisos de leitura |
| Cartão | Última Data com Dados | Até que dia vão os dados |
| Cartão | Faturamento Faturado | Faturamento Faturado no período |
| Cartão | Atendimentos | Atendimentos no período |
| Cartão | Ticket Médio | Ticket Médio no período |
| Cartão | Pacientes Atendidos | Pacientes Atendidos no período |
| Cartão | Pacientes Novos | Pacientes Novos no período |
| Matriz | Comparação com o mês e o ano anteriores | Os cinco indicadores acima e os dois % da meta, com Mês Anterior, % vs Mês Anterior, Ano Anterior e % vs Ano Anterior (total) |
| Cartão duplo | % Meta Faturamento Faturado, % Meta Atendimentos | % Meta Faturamento (M17) e % Meta Atendimentos (M18) |
| Cartão duplo | % Cresc. Mesmas Unidades: Faturado, % Cresc. Mesmas Unidades: Atendimentos | Os dois crescimentos de mesmas unidades (M26 e M29) |
| Linha | Faturamento Faturado por mês | Faturamento Faturado por mês |
| Linha | Atendimentos por mês | Atendimentos por mês |

**Como a página se comporta:**

- O filtro de período não afeta as duas linhas, que mostram sempre todos os meses.
- Clicar na matriz não filtra os outros visuais. Sem isso, os cartões mostrariam o valor do mês anterior sem aviso.
- O período inicial é fixo: no mês seguinte, é preciso trocar a seleção e salvar.

**Falta:** nada do que o catálogo prevê para esta página.

## Páginas previstas que faltam

Todas devem ter filtros de período, unidade e convênio, e a medida Última Data com Dados no cabeçalho. O público vem do `CLAUDE.md`, e as medidas, do catálogo.

### Financeiro

**Para quem:** CFO (só diretoria)

| Falta | Pergunta que responde |
|---|---|
| Faturamento Faturado (M03) | Quanto o laboratório faturou? |
| Faturamento Recebido (M04) | Quanto entra no caixa em cada mês? |
| Taxas no Faturamento Faturado (M20) | Quanto vem de taxas? |
| % Taxas no Faturamento Faturado (M21) | Quanto as taxas pesam no que faturamos? |
| % SUS no Faturamento Faturado (M22) | Quanto dependemos do SUS? |
| Faturamento Recebido Previsto (M23) | Quanto entra em janeiro e fevereiro do que já foi atendido? |

### Unidades e Metas

**Para quem:** Diretoria e gerentes

| Falta | Pergunta que responde |
|---|---|
| Atendimentos (M01) | Quantas visitas o laboratório recebeu? |
| Exames Realizados (M02) | Quantos exames foram feitos? |
| Faturamento Faturado (M03) | Quanto o laboratório faturou? |
| Meta Faturamento (M08) | Qual é a meta do mês? |
| Meta Atendimentos (M09) | Qual é a meta do mês? |
| Meta Faturamento Proporcional (M15) | Quanto da meta já deveria ter sido atingido até hoje? |
| Meta Atendimentos Proporcional (M16) | Quanto da meta já deveria ter sido atingido até hoje? |
| % Meta Faturamento (M17) | Quem está batendo a meta? |
| % Meta Atendimentos (M18) | Quem está batendo a meta? |
| Faturamento Faturado Mesmas Unidades (M24) | Quanto faturaram as unidades que já existiam no ano passado? |
| Faturamento Faturado Mesmas Unidades Ano Anterior (M25) | Quanto faturaram as mesmas unidades um ano antes? |
| % Crescimento Mesmas Unidades Faturamento Faturado (M26) | Quanto as unidades antigas cresceram? |
| Atendimentos Mesmas Unidades (M27) | Quantas visitas receberam as unidades que já existiam no ano passado? |
| Atendimentos Mesmas Unidades Ano Anterior (M28) | Quantas visitas receberam as mesmas unidades um ano antes? |
| % Crescimento Mesmas Unidades Atendimentos (M29) | Quanto do crescimento é volume, e não preço? |
| Exames Realizados Mesmas Unidades (M30) | Quantos exames fizeram as unidades que já existiam no ano passado? |
| Exames Realizados Mesmas Unidades Ano Anterior (M31) | Quantos exames fizeram as mesmas unidades um ano antes? |
| % Crescimento Mesmas Unidades Exames Realizados (M32) | Quanto do crescimento é volume, e não preço? |
| Situação da Unidade (M33) | Quais unidades ainda não dá para comparar? |
| % Crescimento Total Faturamento Faturado (M34) | Quanto a empresa cresceu no total? |

### Pacientes

**Para quem:** Diretoria e marketing

| Falta | Pergunta que responde |
|---|---|
| Idade no Atendimento (C01) | Que idade o paciente tinha na visita? |
| Faixa Etária (C02) | Qual o perfil de idade dos pacientes? Como evolui o 60+? |
| Pacientes Atendidos (M05) | Quantas pessoas diferentes foram atendidas? |
| Pacientes Cadastrados (M06) | Qual o tamanho da nossa base? |
| Pacientes Novos (M07) | Quantos pacientes novos conquistamos? |

### Laudos

**Para quem:** Diretoria e operação

| Falta | Pergunta que responde |
|---|---|
| Dias Úteis até a Liberação (C03) | Quanto tempo leva para o laudo sair? |
| Laudo no Prazo (C04) | Este laudo saiu no prazo? |
| Laudos Liberados (M10) | Quantos laudos foram liberados? |
| Laudos Liberados no Prazo (M11) | Quantos laudos saíram no prazo? |
| Laudos Pendentes (M12) | Quantos laudos ainda faltam sair? |
| % Laudos no Prazo (M19) | Estamos entregando os laudos no prazo? |

## Cuidados ao montar as páginas

- **Privacidade:** no mínimo 10 pacientes por grupo. Só as três medidas de pacientes escondem grupos menores. Bairro cruzado com unidade gera grupos com menos de 10, inclusive quando a unidade vem do filtro da página.
- **Meta:** fica vazia com filtro de convênio, exame, paciente, recepcionista ou dia. Avise no visual.
- **Pacientes Cadastrados:** não responde aos filtros de unidade e convênio. Avise no visual.
- **Títulos:** sempre "Faturamento Faturado" ou "Faturamento Recebido", nunca só "Faturamento".
