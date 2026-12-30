# Relatório

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `864192e`. Não edite à mão: gere de novo.

**Situação:** o relatório tem uma página só, vazia. As cinco páginas aprovadas ainda não foram montadas.

O tema Golden Labs já está registrado: cores, fontes e bordas vêm dele, e não de cada visual.

## Páginas que existem

### Início

- **Para quem:** não está prevista na tabela de páginas do `CLAUDE.md`
- **Filtros:** nenhum
- **Visuais:** nenhum

## Páginas previstas que faltam

Todas devem ter filtros de período, unidade e convênio, e a medida Última Data com Dados no cabeçalho. O público vem do `CLAUDE.md`, e as medidas, do catálogo.

### Visão Geral

**Para quem:** CEO

| Falta | Pergunta que responde |
|---|---|
| Atendimentos (M01) | Quantas visitas o laboratório recebeu? |
| Faturamento Faturado (M03) | Quanto o laboratório faturou? |
| Pacientes Atendidos (M05) | Quantas pessoas diferentes foram atendidas? |
| Pacientes Novos (M07) | Quantos pacientes novos conquistamos? |
| Ticket Médio (M14) | Quanto vale uma visita? |
| % Meta Faturamento (M17) | Quem está batendo a meta? |
| % Meta Atendimentos (M18) | Quem está batendo a meta? |
| % Crescimento Mesmas Unidades Faturamento Faturado (M26) | Quanto as unidades antigas cresceram? |
| % Crescimento Mesmas Unidades Atendimentos (M29) | Quanto do crescimento é volume, e não preço? |
| Mês Anterior (T01) | Quanto foi no mês passado, até este mesmo dia? |
| % vs Mês Anterior (T02) | Estamos melhor ou pior que no mês passado? |
| Ano Anterior (T03) | Quanto foi no mesmo período do ano passado? |
| % vs Ano Anterior (total) (T04) | Estamos melhor ou pior que no ano passado? |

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
