# Documentação do painel Golden Labs

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `abd4e2e`. Não edite à mão: gere de novo.

## O projeto

O Golden Labs é um laboratório de análises clínicas (fictício) do Rio de Janeiro, com 9 unidades e coleta domiciliar. Este projeto é o painel de gestão único em Power BI, pedido por Henrique Vasconcelos (CEO) e Patrícia Lemos (CFO) para que a diretoria pare de discutir qual planilha está certa. As regras de negócio completas estão no [CLAUDE.md](../CLAUDE.md).

**Situação em 30/12/2026:** o modelo e as medidas estão prontos. As cinco páginas aprovadas estão montadas.

## Os números de confiança

**Critério de aceite:** Faturamento Faturado de 2025 = **R$ 4.237.874,85**, o fechamento contábil da CFO. O modelo bate com esse valor. A conferência foi feita no modelo aberto e refeita direto nos CSVs, e está na [segunda auditoria de 30/12/2026](<../Silver/auditoria/2026-12-30 auditoria 2.md>).

**Período dos dados:** 02/01/2025 a 10/12/2026. Dezembro de 2026 está incompleto, e as comparações usam só os mesmos dias.

## Índice

| Arquivo | O que tem |
|---|---|
| [modelo.md](modelo.md) | Diagrama, tabelas, relacionamentos e colunas calculadas |
| [medidas.md](medidas.md) | O que cada medida significa, quando não usar e o DAX |
| [relatorio.md](relatorio.md) | As páginas: o que existe e o que falta |

## Pendências

- **Medidas pendentes no catálogo:** nenhuma.
- **Visão Geral:** decidir se as variações de Pacientes Novos e dos % da meta voltam para a página. Cinco medidas ficaram sem uso.
- **Laudos:** falta o registro da amostra do % Laudos no Prazo conferida à mão, que é critério de aceite.
- **Mapa em Pacientes:** a ata pede mapa por cidade e bairro, e a página usa barras. Falta a confirmação da diretoria.
- **Grupos com menos de 10 pacientes:** as medidas de pacientes e de laudos ficam vazias. Falta confirmar com a CFO se as de faturamento, atendimentos e exames também devem ficar.
- **Ata desatualizada:** ela ainda lista como em aberto quatro dúvidas que o catálogo registra como decididas em 28/12/2026: sábado na meta, % da meta na Visão Geral, início da contagem do laudo e grupos com menos de 10 pacientes.
- **Coleta Domiciliar:** a ata pergunta quem responde pela meta dela. Continua em aberto.

## Fora do escopo

- Bot de WhatsApp (fase 2)
- Acesso por unidade para os gerentes (segunda entrega)
- Glosa, atraso de operadora e baixa real: o Faturamento Recebido é previsão pelo contrato
