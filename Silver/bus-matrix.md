---
created: 2026-12-28
status: rascunho
tags:
  - bus-matrix
source:
  - "[[2026-12-14 Reunião diretoria - painel de gestão - ata]]"
---
# Bus matrix: Golden Labs

Mostra quais processos de negócio podem ser cortados por quais dimensões. As medidas de cada processo estão em `catalogo-de-medidas.csv`.

## 1. Processos e grão

| Processo | Tabela fato | Grão (1 linha =) | Data que posiciona no tempo |
|---|---|---|---|
| **Atendimento** | `f_atendimento` | 1 item (exame ou taxa) de um atendimento | `Data Atendimento` (relação ativa) |
| **Recebimento** | `f_atendimento` + `d_convenio[Prazo de Pagamento (dias)]` | 1 item | `Data Atendimento` + prazo (calculada na medida) |
| **Laudo** | `f_atendimento` | 1 item com laudo (sem taxas e sem cancelados) | `Data Liberação` (relação inativa, `USERELATIONSHIP`) |
| **Meta** | `f_meta` | 1 mês × unidade | `Mês` (dia 1) |
| **Cadastro de paciente** | `d_paciente` | 1 paciente | `Data de Cadastro` (sem relação, filtro na medida) |

## 2. A matriz

| Processo | Grão | Calendário | Unidade | Paciente | Convênio | Procedimento | Recepcionista |
|---|---|---|---|---|---|---|---|
| **Atendimento** | Item | X | X | X | X | X | X |
| **Recebimento** | Item | X ¹ | X | X | X | X | X |
| **Laudo** | Item com laudo | X ² | X | X | X | X | X |
| **Meta** | Mês × unidade | X (mês/ano) ³ | X | — ⁴ | — ⁴ | — ⁴ | — ⁴ |
| **Cadastro de paciente** | Paciente | X ⁵ | — ⁶ | X | — ⁶ | — ⁶ | — ⁶ |

## 3. Notas

1. **Recebimento × Calendário:** usa a data do atendimento + prazo do convênio. É previsão pelo contrato, não baixa real. De janeiro a abril de 2025 está subestimado, porque faltam os atendimentos de 2024.
2. **Laudo × Calendário:** usa a data da liberação. Exceção: Laudos Pendentes usa a data do atendimento, pois ainda não há liberação.
3. **Meta × Calendário:** só mês e ano, nunca dia. No mês aberto, a meta é proporcional aos dias úteis decorridos.
4. **Meta × Paciente, Convênio, Procedimento e Recepcionista:** a meta é definida só por mês e unidade. Com um desses filtros, as medidas de meta ficam vazias, em vez de repetir a meta cheia.
5. **Cadastro × Calendário:** não há relação entre `d_paciente` e `Calendário`; a medida aplica o filtro.
6. **Cadastro × Unidade, Convênio, Procedimento e Recepcionista:** o cadastro não guarda essas informações. Pacientes Cadastrados não responde aos filtros de unidade e convênio da página.

## 4. Dimensões conformadas

**Calendário** e **Unidade** ligam Atendimento e Meta. Realizado × meta só pode ser comparado por elas.

## 5. Regras das dimensões

- **Unidade:** sempre `f_atendimento[ID Unidade]`, onde o atendimento aconteceu. `d_recepcionista[ID Unidade]` é a lotação e não leva à unidade do atendimento.
- **Paciente:** só dado agregado, com no mínimo 10 pacientes por grupo. Localização sempre Cidade → Bairro.
- **Faixa Etária:** é a idade na data do atendimento, portanto um atributo do item, e não do paciente.
- **Convênio:** `Status` serve só para a lista de contratos vigentes, nunca para filtrar o histórico.
- **Procedimento:** o setor "Atendimento" são as taxas: entram no valor, mas não em exames nem em laudos. `Realização` separa Interno e Apoio.
