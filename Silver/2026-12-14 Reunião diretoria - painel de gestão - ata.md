---
created: 2026-12-14
status: rascunho
tags:
  - ata
source:
  - "[[2026-12-14 Reunião diretoria - painel de gestão]]"
---
# Ata: painel de gestão Golden Labs, definições e escopo

**Data:** 14/12/2026, 10h00 às 10h16 · Microsoft Teams
**Participantes:** Henrique Vasconcelos (CEO) · Patrícia Lemos (CFO) · Mariana Rocha (desenvolvedora de BI)
**Objetivo:** fechar o que cada número significa antes de construir o painel.

> **O problema, em uma frase:** na mesma reunião, o CEO levou 60 mil atendimentos no ano, a CFO levou 250 mil (eram exames, rotulados como "atendimentos") e o comercial levou um terceiro número.

---

## 1. Definições aprovadas

| Termo | Definição | Por que importa | Fonte |
|---|---|---|---|
| **Atendimento** | Uma visita = um ID de atendimento distinto | Contar linhas dá o número de exames | 00:01:19, 00:01:31 |
| **Exames Realizados** | Soma da quantidade, sem as taxas; quantidade zero é exame cancelado | Taxa e cancelado também aparecem como linha | 00:01:52 |
| **Taxas** | Coleta domiciliar (R$ 60 por visita) e urgência (R$ 40): entram no valor faturado, não contam como exame | Evita inflar exames ou perder receita | 00:02:05, 00:02:12 |
| **Faturamento Faturado** | Valor cobrado, pela data do atendimento | É a visão do CEO | 00:02:56, 00:03:15 |
| **Faturamento Recebido** | Mesmo valor, pela data do atendimento + prazo de pagamento do convênio, em dias (SUS: 120) | É previsão pelo contrato, não baixa real | 00:02:56, 00:03:15 |
| **"Faturamento" sozinho** | Não existe: perguntar qual; no painel, sempre Faturado ou Recebido | O CEO queria assumir o faturado; prevaleceu a posição da CFO | 00:03:36, 00:03:48 |
| **Origem do valor** | Sempre o valor do atendimento, nunca o preço particular do catálogo | O catálogo infla uns 40%: é a tabela particular de 2026, após reajuste de 6% | 00:04:08, 00:04:24 |
| **Ticket Médio** | Faturamento Faturado ÷ Atendimentos | É por visita, não por exame; cerca de R$ 80, segundo o CEO | 00:04:42, 00:04:47 |
| **Crescimento total** | Crescimento da empresa inteira, incluindo o Recreio | Mostrado junto com o de mesmas unidades | 00:05:17, 00:05:34 |
| **Crescimento mesmas unidades** | Só unidades com os dois períodos completos | O Recreio abriu em março de 2026 e faria tudo parecer crescimento | 00:05:17, 00:05:34 |
| **Unidade nova** | Mostra o próprio Faturamento Faturado, sem % de crescimento | Contra zero, o crescimento seria infinito | 00:05:40 |
| **Preço × volume** | Crescimento do Faturamento Faturado ao lado do de atendimentos e exames, nas mesmas unidades | A diferença é preço e mix | 00:05:56, 00:06:09 |
| **Mês aberto** | Comparar até o mesmo dia do mês anterior e do ano anterior (1–10 contra 1–10) | Dezembro parecia 65% abaixo de novembro | 00:06:27, 00:06:42 |
| **Meta** | Por mês e unidade: atendimentos (visitas) e Faturamento Faturado | Não responde a filtro de dia, convênio ou exame | 00:07:00, 00:07:06, 00:07:17, 00:07:25 |
| **Meta do mês aberto** | Proporcional aos dias úteis decorridos; mês fechado usa a meta cheia | O Méier parecia ter só 30% da meta de dezembro | 00:07:48, 00:08:02 |
| **Unidade** | Onde o atendimento aconteceu, nunca a lotação da recepcionista | As volantes são lotadas no Centro | 00:08:23, 00:08:37 |
| **Pacientes Cadastrados** | A base inteira | "Quantos pacientes?" tem três respostas | 00:08:47, 00:09:01 |
| **Pacientes Atendidos** | Vieram pelo menos uma vez no período | Idem | 00:08:47, 00:09:01 |
| **Pacientes Novos** | Data de cadastro no período **e** pelo menos um atendimento no mesmo período | "Primeiro atendimento nos dados" criaria um pico falso em janeiro de 2025 | 00:09:31, 00:09:41 |
| **Faixa etária** | 0–17, 18–39, 40–59 e 60+, pela idade na data do atendimento | A idade de hoje inflaria o 60+ do passado | 00:09:54, 00:09:58, 00:10:08 |
| **Localização** | Sempre cidade e depois bairro | Há "Centro" no Rio, em Niterói e em Nova Iguaçu | 00:10:15 |
| **Privacidade (LGPD)** | Nenhum paciente individual; só agregados com mínimo de 10 pacientes por grupo | Vale para o painel e para consultas com IA | 00:10:24, 00:10:35, 00:10:46 |
| **Laudo no prazo** | Dias úteis da data do atendimento até a liberação ≤ prazo do exame | Prazo 3 e saiu em 3: está no prazo | 00:11:06 |
| **Dia útil (laudo)** | Segunda a sexta, exceto feriados nacionais, estaduais, municipais do Rio e pontos facultativos | Sábado abre só para coleta e não conta | 00:11:17, 00:11:31 |
| **% de laudos no prazo** | Só laudos liberados; taxas e cancelados não entram | Pendente não é atrasado | 00:11:43, 00:11:52 |
| **Laudos Pendentes** | Sem data de liberação; contagem separada | Para ninguém esquecer deles | 00:11:43, 00:11:52 |
| **Interno × Apoio** | Laudos separados por quem realiza o exame | O atraso do apoio é do parceiro | 00:11:56, 00:12:08 |
| **Status do convênio** | Só para listar contratos vigentes, nunca para filtrar histórico | A Sol Nascente encerrou em junho de 2025, mas faturou até lá | 00:12:22, 00:12:30 |

## 2. Decisões

| Página | Para quem | O que mostra | Fonte |
|---|---|---|---|
| **Visão Geral** | CEO | Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos, Pacientes Novos e % da meta, contra mês e ano anteriores; tendência mensal | 00:12:40, 00:12:58 |
| **Financeiro** | Só diretoria | Faturado × Recebido por mês, convênios com prazo de pagamento, participação do SUS, taxas e recebido previsto dos próximos meses | 00:13:02, 00:13:13, 00:14:04 |
| **Unidades e Metas** | Diretoria e gerentes | Faturamento Faturado e atendimentos contra a meta, crescimento mesmas unidades, Recreio como unidade nova | 00:13:23, 00:13:57 |
| **Pacientes** | Diretoria e gerentes | Cadastrados, atendidos e novos por mês, faixa etária, mapa por cidade e bairro | 00:13:33, 00:13:57 |
| **Laudos** | Diretoria e gerentes | % no prazo por setor, interno × apoio, pendentes | 00:13:42, 00:13:57 |

- **Filtros:** período, unidade e convênio em todas as páginas. Fonte: 00:13:51
- **Acesso:** a primeira versão sai só para a diretoria. Por enquanto, não há restrição por unidade. Fontes: 00:13:57, 00:14:06

## 3. Fora do escopo

- **Assistente no WhatsApp** (Henrique): fase 2; precisa das definições escritas no modelo. Fontes: 00:14:29, 00:14:47
- **Glosa, atraso de operadora e baixa real** (Patrícia): outra conversa; precisa dos dados de contas a receber. Fonte: 00:03:15
- **Acesso dos gerentes** (Mariana): segunda entrega; precisa da definição de acesso. Fonte: 00:14:06

## 4. Critério de aceite e próximos passos

- [ ] **Aceite:** Faturamento Faturado de 2025 = **R$ 4.237.874,85**. Fontes: 00:15:10, 00:15:21
- [ ] Conferir à mão uma amostra do % de laudos no prazo · Mariana · antes de mostrar. Fonte: 00:15:21
- [ ] Enviar o resumo das definições · Mariana · 14/12/2026, à tarde. Fonte: 00:14:57
- [ ] Primeira versão do modelo e das páginas · Mariana · quarta, 16/12/2026, à noite. Fonte: 00:14:57
- [ ] Ajustes · Mariana, Henrique e Patrícia · antes do Natal. Fonte: 00:14:57
- [ ] Validação com o fechamento de dezembro · Mariana, Henrique e Patrícia · janeiro de 2027. Fonte: 00:14:57
- [ ] Painel pronto para a reunião do conselho · 12/01/2027. Fonte: 00:14:51

## 5. Em aberto

- **Sábado na meta proporcional:** a exclusão do sábado foi dita "para laudo" (00:11:17), e a BI disse que a definição seria a mesma (00:08:08). Vale para a meta, já que há coleta no sábado? · Patrícia
- **% da meta na Visão Geral:** Faturamento Faturado, atendimentos ou os dois? (00:12:40) · Henrique
- **Início da contagem do laudo:** o dia do atendimento é o dia 0 ou o dia 1? E quando a coleta é no sábado? (00:11:06) · Henrique
- **Grupos com menos de 10 pacientes:** ocultar ou juntar em "Outros"? (00:10:35) · Patrícia
- **Conferir:** a transcrição diz "nove gerentes" (00:13:57), mas o cadastro tem 10 unidades com meta, incluindo a Coleta Domiciliar. Quem responde por ela? · Henrique

## 6. O que muda em relação ao que já existia

Primeira ata do projeto. As regras do `CLAUDE.md` já vieram desta reunião, e não há conflito direto. Uma diferença: lá, "sábado não é dia útil" vale para tudo, inclusive a meta, o que depende do primeiro item em aberto.
