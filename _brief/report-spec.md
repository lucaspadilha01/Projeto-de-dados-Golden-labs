# Plano da página Visão Geral

## Identidade
- **Relatório:** Golden_labs, página "Visão Geral" (a página vazia "Início" é renomeada)
- **Modelo:** Golden_labs.SemanticModel, sem nenhuma mudança
- **Público:** Henrique Vasconcelos (CEO), que abre a página na segunda de manhã
- **Objetivo:** saber em segundos se o laboratório está no ritmo da meta, do mês anterior e do ano anterior
- **Entrega:** PBIP local, sem publicação

## Decisões e limites
- **Escopo:** uma página. As outras quatro seguem o padrão depois de aprovado.
- **Medidas:** só as do catálogo.
- **Aparência:** tema Golden Labs já registrado. Nenhuma cor ou fonte definida visual por visual. Linha tem eixo e não tem rótulo.
- **Mês inicial:** Dez/2026. Mês Anterior só funciona com um único mês selecionado.
- **Tendências:** ignoram o filtro de período, para mostrar sempre todos os meses. Respondem a unidade e convênio.

## Conteúdo
1. **Cabeçalho:** título, avisos, Última Data com Dados e filtros de período, unidade e convênio
2. **Cartões:** Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos, Pacientes Novos
3. **Comparação:** matriz com as sete medidas do grupo Comparação de Período nas linhas, e Mês Anterior, % vs Mês Anterior, Ano Anterior e % vs Ano Anterior (total) nas colunas
4. **Meta:** % Meta Faturamento e % Meta Atendimentos
5. **Crescimento mesmas unidades:** Faturamento Faturado e Atendimentos
6. **Tendência mensal:** Faturamento Faturado e Atendimentos, lado a lado, para separar preço de volume

## Fora desta página
- Cores de bom, atenção e ruim: a ata não define a partir de que % a meta é boa ou ruim.
- Detalhe por unidade: fica em Unidades e Metas.

## Riscos
- As metas ficam vazias com filtro de convênio. O aviso está no cabeçalho.
- Dezembro/2026 vai só até o dia 10 e aparece como queda nas tendências. O aviso está no cabeçalho.
- Com unidade, convênio e mês filtrados juntos, pode haver menos de 10 pacientes. As medidas de pacientes ficam vazias, as demais não.

## Contrato de layout

```yaml
Design Brief:
  generated_by: powerbi-report-design
  contract_version: 1
  mode: greenfield
  design_identity:
    tone: "Clínico e sóbrio: petróleo sobre fundo azul muito claro, painéis brancos, Segoe UI, densidade média"
    signature: "Cada número do mês vem com a comparação logo abaixo, na mesma leitura de cima para baixo"
  archetype: Executive
  color_map:
    - { measure: "_Medidas[Faturamento Faturado]", color: "#0A7692", tint: "#E0F7FA" }
    - { measure: "_Medidas[Atendimentos]", color: "#0A7692", tint: "#E0F7FA" }
  pages:
    - name: "Visão Geral"
      role: landing
      archetype: Executive
      layout_variant: B
      variant_rationale: "Cinco indicadores de mesma importância pedidos na ata, sem um único dominante."
      page_background: "#F3F8FA"
      layout_contract:
        canvas: { width: 1920, height: 1080, margin: 32, gutter: 24, snap: 8 }
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 6, 3]
            asof: [6, 1, 8, 3]
            filters: [8, 1, 13, 3]
            kpis: [1, 3, 13, 5]
            comparison: [1, 5, 8, 9]
            targets: [8, 5, 13, 7]
            growth: [8, 7, 13, 9]
            trend_revenue: [1, 9, 7, 13]
            trend_volume: [7, 9, 13, 13]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "O laboratório está no ritmo da meta e do ano passado?"
            subtitle: "Selecione um único mês para comparar com o mês anterior. As metas não respondem ao filtro de convênio. As tendências mostram todos os meses, e o último pode estar incompleto."
          - { id: last_date, region: asof, kind: cardVisual, purpose: "Até que dia vão os dados?", field_bindings: "_Medidas[Última Data com Dados]", color_strategy: none }
          - { id: period_slicer, region: filters, kind: slicer, slicer_type: dropdown, field_bindings: "Calendário[Ano Mês]", default_selection: "Dez/2026", visual_filter: "_Medidas[Faturamento Faturado] não vazio", slot: 1, of: 3 }
          - { id: unit_slicer, region: filters, kind: slicer, slicer_type: dropdown, field_bindings: "d_unidade[Unidade]", slot: 2, of: 3 }
          - { id: payer_slicer, region: filters, kind: slicer, slicer_type: dropdown, field_bindings: "d_convenio[Convênio]", slot: 3, of: 3 }
          - { id: revenue_card, region: kpis, kind: cardVisual, purpose: "Quanto o laboratório faturou?", field_bindings: "_Medidas[Faturamento Faturado]", color_strategy: none, slot: 1, of: 5 }
          - { id: visits_card, region: kpis, kind: cardVisual, purpose: "Quantas visitas o laboratório recebeu?", field_bindings: "_Medidas[Atendimentos]", color_strategy: none, slot: 2, of: 5 }
          - { id: ticket_card, region: kpis, kind: cardVisual, purpose: "Quanto vale uma visita?", field_bindings: "_Medidas[Ticket Médio]", color_strategy: none, slot: 3, of: 5 }
          - { id: patients_card, region: kpis, kind: cardVisual, purpose: "Quantas pessoas diferentes foram atendidas?", field_bindings: "_Medidas[Pacientes Atendidos]", color_strategy: none, slot: 4, of: 5 }
          - { id: new_patients_card, region: kpis, kind: cardVisual, purpose: "Quantos pacientes novos conquistamos?", field_bindings: "_Medidas[Pacientes Novos]", color_strategy: none, slot: 5, of: 5 }
          - id: comparison_matrix
            region: comparison
            kind: pivotTable
            title: "Comparação com o mês e o ano anteriores"
            purpose: "Estamos melhor ou pior que no mês passado e no ano passado?"
            field_bindings:
              Columns: "Comparação de Período[Comparação]"
              Values: ["_Medidas[Faturamento Faturado]", "_Medidas[Atendimentos]", "_Medidas[Ticket Médio]", "_Medidas[Pacientes Atendidos]", "_Medidas[Pacientes Novos]", "_Medidas[% Meta Faturamento]", "_Medidas[% Meta Atendimentos]"]
            values_on_rows: true
            totals: none
            sort_policy: natural_order
            color_strategy: none
            comparison_basis: "Mês anterior e ano anterior, até o mesmo dia"
          - { id: targets_card, region: targets, kind: cardVisual, purpose: "Estamos batendo a meta?", field_bindings: ["_Medidas[% Meta Faturamento]", "_Medidas[% Meta Atendimentos]"], color_strategy: none, insight_basis: "Realizado sobre a meta proporcional aos dias úteis" }
          - { id: growth_card, region: growth, kind: cardVisual, purpose: "Quanto as unidades antigas cresceram, em valor e em volume?", field_bindings: ["_Medidas[% Crescimento Mesmas Unidades Faturamento Faturado]", "_Medidas[% Crescimento Mesmas Unidades Atendimentos]"], color_strategy: none, insight_basis: "Variação contra o ano anterior, sem unidades novas" }
          - { id: revenue_trend, region: trend_revenue, kind: lineChart, title: "Faturamento Faturado por mês", purpose: "Como evolui o faturamento?", field_bindings: { Category: "Calendário[Ano Mês]", Y: "_Medidas[Faturamento Faturado]" }, sort_policy: natural_order, color_strategy: measure_match }
          - { id: visits_trend, region: trend_volume, kind: lineChart, title: "Atendimentos por mês", purpose: "O crescimento é volume ou preço?", field_bindings: { Category: "Calendário[Ano Mês]", Y: "_Medidas[Atendimentos]" }, sort_policy: natural_order, color_strategy: measure_match }
        space_audit:
          content_cell_count: 120
          placed_cell_count: 120
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region: { name: comparison, pct_of_content: 23 }
          balance_rationale: "Os indicadores vêm primeiro, a comparação explica se estão bem, e as duas tendências têm o mesmo peso para comparar valor com volume."
  interaction_pattern:
    drill_targets: []
    cross_filter_rules:
      - "period_slicer -> revenue_trend: None"
      - "period_slicer -> visits_trend: None"
  accessibility:
    alt_text_strategy: "Título e o que o visual responde, em português"
    contrast_notes: "Texto e valores escuros sobre branco; nenhuma informação depende só de cor"
  theme:
    base: "Tema Golden Labs existente, preservado"
    user_overrides: "Não alterar cores, fontes, bordas nem fundo"
```
