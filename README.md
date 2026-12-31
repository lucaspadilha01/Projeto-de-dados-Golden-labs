# Golden Labs: painel de gestão em Power BI

Um laboratório com 9 unidades, coleta em domicílio, 16 planos de convênio e uma diretoria que passava as reuniões discutindo qual planilha estava certa. Este projeto troca as planilhas por **um painel único, com cada número definido por escrito**.

> [!NOTE]
> Projeto de portfólio. O laboratório, as pessoas e os dados são fictícios.

![Página Visão Geral: faturamento, atendimentos, ticket médio e pacientes, com a comparação contra a meta](Docs/imagens/visao-geral.png)

| O que tem aqui | Quanto |
|---|---|
| Linhas de atendimento analisadas | 502.962, de janeiro de 2025 a dezembro de 2026 |
| Modelo | Esquema estrela, com 2 tabelas fato, 5 dimensões e calendário |
| Medidas DAX | 81, todas documentadas |
| Páginas | 5, cada uma para um público |
| Conferência | Faturamento de 2025 igual ao fechamento contábil: **R$ 4.237.874,85** |

**Ferramentas:** Power BI (PBIP, TMDL e PBIR), DAX, Power Query, Git e GitHub, com o Claude Code como assistente.

## As páginas

O título de cada página e de quase todos os gráficos é uma medida: ele diz a conclusão e muda com os filtros. O laranja marca o ponto que pede atenção ou separa a segunda linha de um gráfico.

### Visão Geral

**Para o CEO: estamos no ritmo da meta?** É a página da imagem acima.

- **Cartões:** quanto o laboratório faturou, quantas visitas recebeu, quanto cada visita rende, quantas pessoas atendeu e quantas são novas.
- **Botões:** comparam os gráficos com a meta, com o ano anterior ou com os dois.
- **Barras:** quanto falta, em reais, para cada unidade chegar à meta.

### Financeiro

**Para a CFO: quanto faturamos e quando esse dinheiro entra?**

![Página Financeiro: faturado e recebido por mês, previsão de recebimento e tabela por convênio](Docs/imagens/financeiro.png)

- **Faturado e Recebido:** o Faturado conta na data do atendimento. O Recebido conta quando o convênio deve pagar, em até 120 dias.
- **Recebido Previsto:** o que ainda vai entrar dos atendimentos já feitos, mês a mês.
- **Tabela:** o peso e o prazo de pagamento de cada convênio.

### Unidades e Metas

**Para a diretoria: quem está batendo a meta e quem está crescendo?**

![Página Unidades e Metas: percentual da meta, falta para a meta e crescimento por unidade](Docs/imagens/unidades-e-metas.png)

- **% da meta:** no mês em andamento, a meta é proporcional aos dias úteis que já passaram.
- **Crescimento de mesmas unidades:** compara só as unidades que existiam nos dois anos. A unidade inaugurada em 2026 fica fora, para não inflar o resultado.
- **Faturamento ao lado de atendimentos:** separa o crescimento que veio de mais visitas do que veio de preço.

### Pacientes

**Para a diretoria e o marketing: quem atendemos e de onde vem quem é novo?**

![Página Pacientes: atendidos e novos por mês, faixa etária e bairros](Docs/imagens/pacientes.png)

- **Três contagens separadas:** cadastrados (a base toda), atendidos (vieram no período) e novos (cadastrados e atendidos no período).
- **Faixa etária:** a idade no dia do atendimento, não a de hoje.
- **Bairros:** onde moram os pacientes novos. Grupos com menos de 10 pessoas não aparecem, por privacidade.

### Laudos

**Para a operação: os resultados saem no prazo?**

![Página Laudos: percentual no prazo, laboratório interno e de apoio, setores e pendentes](Docs/imagens/laudos.png)

- **% no prazo:** conta em dias úteis, sem sábados nem feriados do Rio de Janeiro.
- **Interno e Apoio:** separa os exames feitos no laboratório dos enviados a um parceiro.
- **Pendentes:** ficam fora do percentual, mas aparecem à parte.

## Como foi construído

1. **Reunião e ata.** A [transcrição](<Bronze/2026-12-14 Reunião diretoria - painel de gestão.md>) virou uma [ata](<Silver/2026-12-14 Reunião diretoria - painel de gestão - ata.md>) em que cada regra aponta para o minuto da fala.
2. **Catálogo de medidas.** Cada número foi definido no [catálogo](Silver/catalogo-de-medidas.csv) antes de existir no Power BI.
3. **Modelo e medidas.** O esquema estrela e o DAX saem do catálogo. A [documentação do modelo](Docs/modelo.md) traz o diagrama.
4. **Páginas.** Cada uma começou por um [plano](_brief/) com o público e a pergunta a responder.
5. **Auditoria.** Uma [lista fixa de regras](.claude/skills/auditoria-modelo/SKILL.md) verifica o modelo e o relatório, e os totais são recalculados direto dos arquivos de origem. A [última auditoria](<Silver/auditoria/2026-12-30 auditoria 2.md>) terminou sem erros.

O Claude Code trabalhou com regras escritas no [CLAUDE.md](CLAUDE.md) e com [instruções próprias para cada etapa](.claude/skills/), que fazem parte deste repositório.

## Decisões que mudam os números

| Situação | O que o painel faz |
|---|---|
| "Faturamento" pode significar duas coisas | O termo nunca aparece sozinho: é sempre Faturado ou Recebido |
| A tabela de preços dá cerca de 40% a mais que o cobrado | Usa só o valor cobrado no atendimento |
| Dezembro de 2026 só tem dados até o dia 10 | Compara com os mesmos dias do ano ou do mês anterior |
| Uma visita pode ter vários exames | Conta visitas, não linhas da tabela |
| Um convênio encerrado teve movimento em 2025 | O histórico inclui os contratos encerrados |

## Como abrir o projeto

Você precisa do Power BI Desktop e do Git, no Windows.

1. Clone o repositório:

   ```bash
   git clone https://github.com/lucaspadilha01/Projeto-de-dados-Golden-labs.git
   ```

2. Abra `Golden_labs.pbip` no Power BI Desktop.
3. Em **Transformar dados → Editar parâmetros**, troque `Pasta_Dataset` pelo caminho completo da pasta `02.Dataset` no seu computador, com a barra `\` no final.
4. Clique em **Atualizar**.
5. Confira: o Faturamento Faturado de 2025 deve ser R$ 4.237.874,85.

> [!IMPORTANT]
> Feche o Power BI Desktop antes de editar os arquivos do projeto. Ao salvar, ele sobrescreve o que foi mudado por fora.

## O que tem em cada pasta

| Pasta | Conteúdo |
|---|---|
| [02.Dataset](02.Dataset/) | Os dados, em CSV |
| [Bronze](Bronze/) | A transcrição da reunião |
| [Silver](Silver/) | Ata, catálogo de medidas, matriz do modelo e auditorias |
| [Golden_labs.SemanticModel](Golden_labs.SemanticModel/) | O modelo de dados e as medidas |
| [Golden_labs.Report](Golden_labs.Report/) | As páginas e o tema visual |
| [Docs](Docs/README.md) | Documentação do [modelo](Docs/modelo.md), das [medidas](Docs/medidas.md) e do [relatório](Docs/relatorio.md) |
| [_brief](_brief/) | O plano de cada página |
| [.claude/skills](.claude/skills/) | As instruções usadas pelo Claude Code em cada etapa |

## Limites e próximos passos

- O Faturamento Recebido é uma previsão pelo prazo do contrato, não o dinheiro que entrou de fato.
- Falta conferir à mão uma amostra dos laudos no prazo.
- Ficaram para uma segunda fase um assistente no WhatsApp e o acesso separado por unidade para os gerentes.
- As pendências completas estão na [documentação](Docs/README.md#pendências).
