---
name: visuais-power-bi
description: 'Padrão da agência para criar e revisar visuais, páginas e relatórios no Power BI com narrativa de dados: pergunta antes do gráfico, escolha do visual, limpeza, destaque por cor, título com conclusão, modelos de página (vendas, produção, qualidade) e checklist de entrega. Use sempre que pedirem dashboard, painel, relatório, gráfico, cartão de KPI, mockup ou "melhorar o visual" no Power BI, mesmo sem citar storytelling.'
---

# Visuais no Power BI

Regras da agência, escritas com nossas palavras. A base conceitual é
*Storytelling com Dados* (Cole Nussbaumer Knaflic); os ajustes para painel e
para o Power BI são nossos.

Para construir arquivos PBIR/PBIP, use junto as skills `powerbi-report-design`
e `powerbi-report-authoring`. Em conflito de estilo, vale esta.

## 1. Antes de abrir o Power BI

Responda e mostre ao usuário. Se faltar resposta, pergunte.

1. **Quem** vai ler (um papel específico: dono, gerente de produção, vendedor).
2. **O que** essa pessoa precisa decidir ou fazer depois de olhar.
3. **Como** vai consumir: reunião ao vivo, sozinha no computador, TV, celular.
4. **Frase central:** uma frase completa com o ponto e o que está em jogo.
5. **Rascunho** da página em texto ou papel, com a ordem de leitura.

Antes de contar qualquer número, olhe os dados e confira as regras do
negócio (região atendida, segmentos excluídos, linhas vazias, datas
faltando). Um total que ignora essas regras leva à ação errada.

Livro e painel não são a mesma coisa. O livro trata de explicar uma conclusão
já encontrada; um painel também serve para acompanhar. Então:

- **Painel de acompanhamento:** cada visual responde a uma pergunta fixa e
  destaca o que saiu do normal.
- **Página de análise ou apresentação:** conta uma conclusão e pede uma ação.

Não misture os dois na mesma página.

## Planejar com referências

Depois das respostas acima e antes do rascunho, leia
`references/referencias.md` (Mobbin, galerias, guia de KPI e livros).

No Mobbin, faça uma ou duas buscas pelo tipo de tela ("sales pipeline
dashboard with KPI cards", "operations dashboard"). Aproveite hierarquia,
posição dos cartões, comparação e estados vazios. Telas de produto costumam
usar rosca, muitas cores e número sem comparação: não copie isso. Cite o link
de cada tela usada.

## 2. Escolher o visual

| Situação | Use | No Power BI |
|---|---|---|
| Um ou dois números | o número grande com uma frase de contexto | Cartão |
| Comparar categorias | barras horizontais, ordenadas | Gráfico de barras clusterizado |
| Evolução no tempo | linha, com intervalos iguais | Gráfico de linhas |
| Antes e depois por categoria | inclinação (dois pontos ligados) | Linhas com dois períodos no eixo |
| Entradas e saídas até um total | cascata | Gráfico de cascata |
| Partes de um todo | barras ordenadas ou 100% empilhadas | Barras 100% empilhadas |
| Procurar valor exato | tabela leve | Tabela ou Matriz |
| Padrão em muitos cruzamentos | mapa de calor de uma cor só | Matriz com formatação condicional |
| Relação entre duas medidas | dispersão com linha de média | Gráfico de dispersão |
| Muitas séries emaranhadas | uma destacada, ou vários gráficos pequenos | Múltiplos pequenos |

**Evitar:** pizza, rosca, 3D, eixo Y secundário, velocímetro, área
empilhada com muitas séries. Barra sempre começa em zero. Linha pode não
começar em zero, mas avise no rótulo do eixo.

Sem certeza, o melhor gráfico é o que a pessoa lê mais rápido.

## 3. Limpar

Cada elemento precisa informar algo. Ao formatar, desligue ou suavize:

- borda, sombra e fundo do visual quando o espaço em branco já separa;
- linhas de grade (remover, ou cinza bem claro);
- título de eixo redundante e casas decimais sem uso;
- legenda distante: prefira rótulo direto na série;
- eixo **ou** rótulos de dados, nunca os dois dizendo o mesmo;
- rótulos em todos os pontos: rotule o último e o que importa;
- texto inclinado ou centralizado: alinhe à esquerda, na horizontal;
- ícones e imagens decorativas.

Mantenha margem, alinhamento em grade e espaço vazio. Espaço sobrando não é
motivo para mais um gráfico.

## 4. Chamar a atenção

Comece com tudo em cinza e acenda só o que importa (em torno de 10% da página).

| Papel | Cor (padrão "executivo claro") |
|---|---|
| Fundo da página | `#F5F6F8` |
| Cartão | `#FFFFFF` |
| Texto principal | `#1F2933` |
| Texto secundário, eixos | `#6B7280` |
| Dados de contexto | `#BFC5CD` |
| Destaque / positivo | `#2563EB` |
| Atenção / negativo | `#D9730D` |

- A mesma cor significa a mesma coisa em todas as páginas.
- Não dependa só da cor: some sinal (+/-), seta, negrito ou texto.
- Evite o par vermelho e verde.
- Com marca do cliente, use uma ou duas cores dela como destaque e o resto
  neutro. Se a cor da marca não tiver contraste, use outra que combine.
- O mais importante vai no alto à esquerda. Tamanho indica importância:
  itens de mesmo peso têm o mesmo tamanho.

**No Power BI:** destaque uma barra com uma medida que devolve a cor, ligada em
*Cores > fx > Valor do campo*. Meta entra como linha constante ou série cinza.

```dax
Cor Barra =
IF ( [Vendas] < [Meta], "#D9730D", "#BFC5CD" )
```

## 5. Texto

- **Título diz a conclusão**, não o assunto. Como o dado atualiza, o título que
  afirma algo precisa ser uma medida (título do visual > fx). Título fixo com
  conclusão fica errado no mês seguinte.

```dax
Título Vendas =
VAR Dif = DIVIDE ( [Vendas] - [Meta], [Meta] )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Dif ), "Vendas sem meta cadastrada",
        Dif >= 0, "Vendas " & FORMAT ( Dif, "0%" ) & " acima da meta",
        "Vendas " & FORMAT ( ABS ( Dif ), "0%" ) & " abaixo da meta"
    )
```

- Todo número vem com comparação: meta, período anterior ou média.
- Palavras simples, siglas explicadas, unidade visível.
- Anote no gráfico o que explica um pico ou queda (parada, feriado, campanha).
- Mostre fonte e data da última atualização.
- Não esconda o dado que contradiz a mensagem.

## 6. Modelos de página

Ponto de partida, 16:9, até 4 cartões no topo. São sugestões: confirme as
métricas com o cliente e com os dados que existem.

| Página | Pergunta | Cartões | Meio | Base |
|---|---|---|---|---|
| Vendas | Vamos bater a meta? | faturamento vs meta, pedidos, ticket médio, taxa de fechamento | linha mensal vs meta | barras por vendedor ou produto |
| Produção | O plano está sendo cumprido? | produzido vs plano, atraso, horas paradas, refugo | produção diária vs plano | barras de motivos de parada |
| Qualidade | Onde estamos perdendo? | índice de não conformidade, retrabalho, reclamações, custo da falha | evolução mensal | barras de defeitos, do maior ao menor |

Filtros: poucos, no mesmo lugar em todas as páginas.

## 7. Contar a história

Quando a entrega for para apresentar:

- começo (situação), meio (o que os dados mostram), fim (o que fazer);
- **teste horizontal:** lendo só os títulos, a história fica clara;
- **teste vertical:** tudo na página apoia o título dela;
- termine com a decisão pedida.

## 8. Checklist antes de entregar

- [ ] Sei dizer quem lê e o que decide.
- [ ] Ao olhar de relance, o olho vai primeiro ao ponto certo.
- [ ] Cada gráfico tem título, unidade e comparação.
- [ ] Barras começam em zero e estão ordenadas.
- [ ] Sem pizza, 3D ou eixo duplo.
- [ ] Cinza como base, destaque com sentido único.
- [ ] Legível em tons de cinza e para daltônicos.
- [ ] Testei os filtros: título e cores continuam corretos.
- [ ] Uma pessoa de fora explicou a página sem ajuda.

Ao revisar um visual existente, responda com: o que atrapalha, o que mudar e
o passo no Power BI, do maior para o menor impacto.

## 9. Exemplos aprovados

Quando o usuário aprovar um visual, registre aqui o antes, o depois e o
motivo em poucas linhas. Sem dados reais de cliente.

| Antes | Depois | Motivo |
|---|---|---|
| Colunas com o % da meta por unidade, todas quase da mesma altura | Barras com quanto falta em R$, a maior em laranja | O % parecido escondia onde faltava mais dinheiro |
| Título em pergunta ou só com o assunto | Título por medida, com a conclusão | Quem lê recebe a resposta, e ela muda com os filtros |
| Tabela por setor com % e volumes | Dois rankings lado a lado, cada um com um destaque | Duas perguntas diferentes, cada uma na sua ordem |
| Várias linhas sobrepostas por categoria | Colunas por categoria no período | As linhas juntas não mostravam diferença |
| Linha só contra a meta | Botões Meta, Ano anterior ou Ambos | A pessoa escolhe a comparação sem duplicar gráficos |
