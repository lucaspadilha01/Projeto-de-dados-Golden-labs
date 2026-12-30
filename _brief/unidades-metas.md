# Plano da página Unidades e Metas

Aprovado em 30/12/2026.

- **Público:** Diretoria. Os gerentes entram na segunda entrega.
- **Pergunta:** Quais unidades batem a meta e quais crescem?
- **Medidas:** só as do catálogo (M01, M02, M03, M08, M09, M13, M15 a M18 e M24 a M34).
- **Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

## Decisões e avisos
- As metas ficam vazias com filtro de convênio.
- A meta do período é a cheia nos meses fechados e a proporcional aos dias úteis no mês aberto.
- A unidade nova aparece com a situação "Unidade nova" e sem % de crescimento.
- O crescimento fica vazio quando o período inclui 2025, porque não há dados de 2024.

## Layout (1920 x 1080, margem 32, espaço 24)

O cabeçalho é igual ao da Visão Geral.

| Faixa | Posição (x, y, largura, altura) |
|---|---|
| Indicadores | 32, 168, 1856, 176 |
| Colunas | 32 e 972, 368, 916, 250 |
| Tabela por unidade | 32, 642, 1856, 406 |

## Revisão de 30/12/2026 (skill visuais-power-bi)

Vale sobre o que está acima quando houver diferença. Branch `teste/paginas-skill`.

- **Título:** a pergunta deu lugar à conclusão, numa medida que muda com os filtros.
- **Cor:** cinza como base e laranja só no item citado no título.
- **Medidas novas:** aprovadas no catálogo, de M49 a M81.
- **Falta para a meta em R$** no lugar das colunas de % por unidade, que ficavam quase iguais.
- **Crescimento por unidade:** Faturamento Faturado ao lado de Atendimentos.
- **Saiu:** o gráfico de % da meta de Atendimentos (continua na tabela).
- **Layout:** cartões 32, 168, 1856, 200; gráficos 32 e 972, 392, 916, 316; tabela 32, 732, 1856, 316.
