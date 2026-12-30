# Plano da página Laudos

Aprovado em 30/12/2026.

- **Público:** Diretoria e operação.
- **Pergunta:** Os laudos saem no prazo? Onde atrasam?
- **Medidas:** só as do catálogo (M10, M11, M12, M13 e M19 (com C03 e C04)).
- **Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

## Decisões e avisos
- Liberados contam pela data de liberação. Pendentes contam pela data do atendimento.
- Pendente não é atrasado: o painel não diz se o prazo dele já venceu.
- Taxas e exames cancelados não têm laudo e ficam fora.
- Grupos com menos de 10 pacientes ficam vazios (decisão de 30/12/2026). Por isso, a soma dos setores pode ser menor que o total.
- Setores com poucos laudos variam muito de um mês para o outro.

## Layout (1920 x 1080, margem 32, espaço 24)

O cabeçalho é igual ao da Visão Geral.

| Faixa | Posição (x, y, largura, altura) |
|---|---|
| Indicadores e Pendentes | 32 e 1436, 168, 1380 e 452, 160 |
| Prazo por mês | 32, 352, 916, 336 |
| Interno x Apoio, Pendentes por mês | 32 e 502, 712, 446, 336 |
| Setores | 972, 352, 916, 696 |

## Revisão de 30/12/2026 (skill visuais-power-bi)

Vale sobre o que está acima quando houver diferença. Branch `teste/paginas-skill`.

- **Título:** a pergunta deu lugar à conclusão, numa medida que muda com os filtros.
- **Cor:** cinza como base e laranja só no item citado no título.
- **Medidas novas:** aprovadas no catálogo, de M49 a M81.
- **Interno e Apoio** foram para o cartão; saiu o gráfico de colunas.
- **Setores:** a tabela virou dois rankings, % no prazo e pendentes. Os liberados aparecem ao passar o mouse.
- **Layout:** cartões 32, 168, 1856, 200; linhas e pendentes por mês 32, 392 e 732, 916, 316; setores 972 e 1442, 392, 446, 656.
