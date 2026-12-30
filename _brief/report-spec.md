# Plano da página Visão Geral

## Identidade
- **Relatório:** Golden_labs, página "Visão Geral" (a página vazia "Início" é renomeada)
- **Modelo:** Golden_labs.SemanticModel, com 14 medidas novas de variação (M35 a M48)
- **Público:** Henrique Vasconcelos (CEO), que abre a página na segunda de manhã
- **Objetivo:** saber em segundos se o laboratório está no ritmo da meta, do mês anterior e do ano anterior
- **Entrega:** PBIP local, sem publicação

## Histórico
- **Versão 1:** 15 visuais, com matriz de comparação. Recuperável pelo commit `8323e5b`.
- **Versão 2 (atual), aprovada em 30/12/2026:** variações dentro dos cartões, filtros de ano e mês, e um ano por linha nos gráficos.

## Decisões e limites
- **Medidas:** só as do catálogo.
- **Aparência:** tema Golden Labs. Nenhuma cor definida visual por visual. Linha tem eixo e não tem rótulo.
- **Filtros:** Ano, Mês, Unidade e Convênio, todos com a opção "Todos". Abre em 2026, com todos os meses.
- **Gráficos:** respeitam todos os filtros, como pede a ata. Com um único mês, mostram um ponto por ano.
- **Variação contra o mês anterior:** exige um único ano e um único mês.
- **Variação contra o ano anterior:** fica vazia quando o período inclui 2025, porque não há dados de 2024.

## Layout (1920 x 1080, margem 32, espaço 24)

| Faixa | Posição (x, y, largura, altura) | Conteúdo |
|---|---|---|
| Título e avisos | 32, 32, 668, 112 | Pergunta da página e avisos |
| Data | 724, 32, 276, 112 | Última Data com Dados |
| Filtros | 1024, 32, 864, 112 | Ano, Mês, Unidade, Convênio |
| Indicadores | 32, 168, 1856, 200 | Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos e Novos, com variação contra mês e ano |
| Metas e crescimento | 32, 392, 1856, 184 | Os dois % da meta com variação, e os dois crescimentos de mesmas unidades |
| Gráficos | 32 e 972, 600, 916, 448 | Faturamento Faturado e Atendimentos por mês, uma linha por ano |

## Fora desta página
- Cores de bom, atenção e ruim: a ata não define a partir de que % a meta é boa ou ruim.
- Detalhe por unidade: fica em Unidades e Metas.

## Riscos
- As metas ficam vazias com filtro de convênio. O aviso está no cabeçalho.
- Dezembro/2026 vai só até o dia 10 e aparece como queda nos gráficos.
- Com unidade, convênio e mês filtrados juntos, pode haver menos de 10 pacientes. As medidas de pacientes ficam vazias, as demais não.

## Revisão de 30/12/2026 (skill visuais-power-bi)

Vale sobre o que está acima quando houver diferença. Branch `teste/paginas-skill`.

- **Título:** a pergunta deu lugar à conclusão, numa medida que muda com os filtros.
- **Cor:** cinza como base e laranja só no item citado no título.
- **Medidas novas:** aprovadas no catálogo, de M49 a M81.
- **Ano anterior nos gráficos:** é o total da empresa, com o Recreio, e o mês aberto vai até o mesmo dia.
- **Página nova:** "Visão Geral (skill)", ao lado da original, para comparação. Uma das duas sai antes da publicação.
- **Conteúdo:** quatro cartões com % da meta e variações, duas linhas contra a meta, o ano anterior ou ambos (escolha por botões) e a falta para a meta por unidade em R$.
- **Tema:** linhas retas e nome ao lado de cada linha, em todas as páginas.
