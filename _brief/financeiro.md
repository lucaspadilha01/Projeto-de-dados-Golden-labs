# Plano da página Financeiro

Aprovado em 30/12/2026.

- **Público:** Patrícia Lemos (CFO). Página só para a diretoria.
- **Pergunta:** quanto faturamos, quanto entra e quando?
- **Medidas:** só as do catálogo (M03, M04, M13, M20, M21, M22, M23, M35 e M42).
- **Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

## Decisões
- **Recebido Previsto ignora Ano e Mês**, no indicador e no gráfico, e o título diz isso. Com o filtro em 2026, o que entra em 2027 sumiria. Unidade e Convênio continuam valendo.
- **A tabela mostra o status do convênio, mas não filtra por ele:** o Sol Nascente (inativo) aparece em 2025.

## Layout (1920 x 1080, margem 32, espaço 24)

| Faixa | Posição (x, y, largura, altura) | Conteúdo |
|---|---|---|
| Cabeçalho | y 32, altura 112 | Título e avisos, Última Data com Dados, quatro filtros |
| Indicadores | 32, 168, 1380, 200 | Faturado com variações, Recebido, % SUS, Taxas com o % do Faturado |
| Previsto | 1436, 168, 452, 200 | Recebido Previsto |
| Faturado x Recebido | 32, 392, 916, 316 | Linhas por mês |
| Previsto por mês | 32, 732, 916, 316 | Colunas por mês |
| Convênios | 972, 392, 916, 656 | Prazo, status, Faturado e Recebido por convênio |

## Riscos
- Recebido é previsão pelo contrato: não considera glosa nem atraso.
- De janeiro a abril de 2025 o Recebido pode estar incompleto, porque não há atendimentos de 2024.
- A restrição à diretoria depende do acesso na publicação: a página em si não bloqueia ninguém.

## Revisão de 30/12/2026 (skill visuais-power-bi)

Vale sobre o que está acima quando houver diferença. Branch `teste/paginas-skill`.

- **Título:** a pergunta deu lugar à conclusão, numa medida que muda com os filtros.
- **Cor:** cinza como base e laranja só no item citado no título.
- **Medidas novas:** aprovadas no catálogo, de M49 a M81.
- **Tabela de convênios:** barras no Faturado.
- **Cartões:** entrou o crescimento de mesmas unidades ao lado do total.
