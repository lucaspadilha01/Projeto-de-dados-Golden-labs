# Plano da página Pacientes

Aprovado em 30/12/2026.

- **Público:** Diretoria e marketing.
- **Pergunta:** Quem atendemos e de onde vêm os novos?
- **Medidas:** só as do catálogo (C02 (com C01), M05, M06, M07, M13, M38, M39, M45 e M46).
- **Filtros:** Ano, Mês, Unidade e Convênio. Abre em 2026, com todos os meses.

## Decisões e avisos
- Pacientes Cadastrados é a base acumulada até o fim do período e não responde a unidade nem a convênio.
- Grupos com menos de 10 pacientes ficam vazios.
- Não some os meses nem as faixas: a mesma pessoa pode ser atendida em vários meses e mudar de faixa no ano.
- A ata pede um mapa por cidade e bairro. A página usa barras, por decisão do projeto em 30/12/2026. Falta a confirmação da diretoria.

## Layout (1920 x 1080, margem 32, espaço 24)

O cabeçalho é igual ao da Visão Geral.

| Faixa | Posição (x, y, largura, altura) |
|---|---|
| Indicadores | 32, 168, 1856, 200 |
| Atendidos e Novos, Cadastrados | 32 e 658, 392, 602, 316 |
| Faixa etária, no período e por mês | 32 e 658, 732, 602, 316 |
| Cidade e bairro | 1284, 392, 604, 656 |

## Revisão de 30/12/2026 (skill visuais-power-bi)

Vale sobre o que está acima quando houver diferença. Branch `teste/paginas-skill`.

- **Título:** a pergunta deu lugar à conclusão, numa medida que muda com os filtros.
- **Cor:** cinza como base e laranja só no item citado no título.
- **Medidas novas:** aprovadas no catálogo, de M49 a M81.
- **Bairros** ordenados por Pacientes Novos.
- **Saiu:** a linha de faixa etária por mês, com linhas sobrepostas.
- **Layout:** Atendidos e Novos 32, 392, 916, 316; faixa etária e Cadastrados 32 e 502, 732, 446, 316; bairros 972, 392, 916, 656.
