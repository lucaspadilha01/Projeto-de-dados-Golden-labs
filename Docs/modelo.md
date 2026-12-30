# Modelo semântico

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `91dd0a1` com as mudanças da branch `teste/paginas-skill`. Não edite à mão: gere de novo.

## Diagrama

```mermaid
erDiagram
    d_paciente ||--o{ f_atendimento : "ID Paciente"
    d_unidade ||--o{ f_atendimento : "ID Unidade"
    d_recepcionista ||--o{ f_atendimento : "ID Recepcionista"
    d_convenio ||--o{ f_atendimento : "ID Convênio"
    d_procedimento ||--o{ f_atendimento : "ID Procedimento"
    d_unidade ||--o{ f_meta : "ID Unidade"
    "Calendário" ||--o{ f_atendimento : "Data Atendimento"
    "Calendário" ||..o{ f_atendimento : "Data Liberação (inativo)"
    "Calendário" ||--o{ f_meta : "Mês"
```

Linha pontilhada: relacionamento inativo. `_Medidas` e `Comparação de Período` não aparecem porque não se relacionam com nenhuma tabela, de propósito.

## Tabelas

| Tabela | Tipo | Grão: o que é uma linha | Linhas | Fonte |
|---|---|---|---|---|
| `f_atendimento` | Fato | 1 item (exame ou taxa) de um atendimento | 502.962 | `02.Dataset/f_atendimento.csv` |
| `f_meta` | Fato | 1 mês × unidade | – | `02.Dataset/f_meta.csv` |
| `d_paciente` | Dimensão | 1 paciente | – | `02.Dataset/d_paciente.csv` |
| `d_unidade` | Dimensão | 1 unidade | – | `02.Dataset/d_unidade.csv` |
| `d_recepcionista` | Dimensão | 1 recepcionista | – | `02.Dataset/d_recepcionista.csv` |
| `d_convenio` | Dimensão | 1 plano de convênio | – | `02.Dataset/d_convenio.csv` |
| `d_procedimento` | Dimensão | 1 exame ou taxa | – | `02.Dataset/d_procedimento.csv` |
| `Calendário` | Dimensão | 1 dia, de 01/01/2025 a 31/12/2027 | 1.095 | Power Query, com `02.Dataset/feriados_rj.csv` |
| `_Medidas` | Medidas | Tabela técnica, só para guardar as 81 medidas | 1 | Calculada |
| `Comparar Gráficos` | Apoio | 1 opção de comparação dos gráficos da Visão Geral, sem relacionamento | 3 | Calculada |
| `Comparação de Período` | Grupo de cálculo | 1 tipo de comparação | 4 | Grupo de cálculo |

O traço indica contagem não consultada no modelo. As outras foram lidas pelo MCP em 29/12/2026.

## Relacionamentos

Todos são muitos-para-um, e o filtro vai só da dimensão para a fato.

| De | Para | Ativo | Por quê |
|---|---|---|---|
| `f_atendimento[ID Paciente]` | `d_paciente[ID Paciente]` | Sim | – |
| `f_atendimento[ID Unidade]` | `d_unidade[ID Unidade]` | Sim | A unidade é sempre onde o atendimento aconteceu, nunca a lotação da recepcionista |
| `f_atendimento[ID Recepcionista]` | `d_recepcionista[ID Recepcionista]` | Sim | – |
| `f_atendimento[ID Convênio]` | `d_convenio[ID Convênio]` | Sim | – |
| `f_atendimento[ID Procedimento]` | `d_procedimento[ID Procedimento]` | Sim | – |
| `f_meta[ID Unidade]` | `d_unidade[ID Unidade]` | Sim | – |
| `f_atendimento[Data Atendimento]` | `Calendário[Data]` | Sim | Data padrão de todas as medidas |
| `f_atendimento[Data Liberação]` | `Calendário[Data]` | **Não** | Só para laudos liberados, com `USERELATIONSHIP` |
| `f_meta[Mês]` | `Calendário[Data]` | Sim | A meta responde por mês e ano, nunca por dia |

**Relação que não existe de propósito:** `d_recepcionista[ID Unidade]` com `d_unidade`. Essa coluna é a lotação, e as volantes estão no Centro: a ligação inflaria o faturamento dele.

## Colunas que pedem explicação

| Coluna | O que é | Regra |
|---|---|---|
| `f_atendimento[Data Atendimento]` | Só a data, sem a hora | É a que se liga à `Calendário`. A coluna `Data/Hora` não serve, porque só a meia-noite encontraria correspondência |
| `f_atendimento[Data Liberação]` | Só a data em que o laudo saiu | Em branco quando não há liberação registrada |
| `f_atendimento[Valor]` | Valor cobrado | É a base de todo faturamento |
| `d_procedimento[Preço Particular (R$)]` | Tabela particular de 2026 | Nunca usar para calcular faturamento: dá cerca de 40% a mais |
| `d_convenio[Status]` | Situação do contrato hoje | Nunca filtrar o histórico por ela |
| `d_paciente`, hierarquia `Cidade > Bairro` | Localização do paciente | Usar sempre a hierarquia: "Centro" existe em 3 cidades |
| `Calendário[Dia Útil]` | Segunda a sexta, fora de feriados e pontos facultativos | Sábado não conta |
| `Calendário[Índice Dia Útil]` | Quantos dias úteis passaram desde 01/01/2025 | A diferença entre dois índices dá os dias úteis entre duas datas |
| `Calendário[Recebimento Potencialmente Incompleto]` | Marca janeiro a abril de 2025 | O Faturamento Recebido fica subestimado nesse período, porque faltam os atendimentos de 2024 |

As colunas de ID e `d_paciente[Data de Nascimento]` estão ocultas do painel de campos. Ocultar não impede o acesso de quem edita o arquivo.

## Colunas calculadas

Ficam em `f_atendimento`.

#### Idade no Atendimento (C01)

**O que é:** A idade do paciente no dia em que foi atendido<br>
**Exceções:** Oculta

```dax
VAR Nasc = RELATED ( d_paciente[Data de Nascimento] )
VAR Atend = f_atendimento[Data Atendimento]
RETURN
    IF (
        NOT ISBLANK ( Nasc ),
        YEAR ( Atend ) - YEAR ( Nasc )
            - IF (
                MONTH ( Atend ) * 100 + DAY ( Atend )
                    < MONTH ( Nasc ) * 100 + DAY ( Nasc ),
                1,
                0
            )
    )
```

#### Faixa Etária (C02)

**O que é:** Faixa de idade na data do atendimento: 0-17, 18-39, 40-59 e 60+<br>
**Exceções:** Nunca a idade de hoje

```dax
VAR Idade = f_atendimento[Idade no Atendimento]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Idade ), BLANK (),
        Idade <= 17, "0-17",
        Idade <= 39, "18-39",
        Idade <= 59, "40-59",
        "60+"
    )
```

#### Dias Úteis até a Liberação (C03)

**O que é:** Quantos dias úteis o laudo levou para sair, contados da data do atendimento<br>
**Exceções:** Dia útil = segunda a sexta, fora dos feriados e pontos facultativos<br>
**Contagem:** o dia do atendimento é o dia 0. Na coleta de sábado, a segunda-feira é o dia 1

```dax
VAR Atend = f_atendimento[Data Atendimento]
VAR Lib = f_atendimento[Data Liberação]
VAR TemLaudo =
    RELATED ( d_procedimento[Setor] ) <> "Atendimento"
        && f_atendimento[Qtde Item] > 0
        && NOT ISBLANK ( Lib )
RETURN
    IF (
        TemLaudo,
        LOOKUPVALUE ( 'Calendário'[Índice Dia Útil], 'Calendário'[Data], Lib )
            - LOOKUPVALUE ( 'Calendário'[Índice Dia Útil], 'Calendário'[Data], Atend )
    )
```

#### Laudo no Prazo (C04)

**O que é:** Diz se o laudo saiu dentro do prazo do exame: Sim ou Não<br>
**Exceções:** Prazo 3 e saiu em 3: está no prazo. Taxas, cancelados e pendentes ficam em branco

```dax
VAR Dias = f_atendimento[Dias Úteis até a Liberação]
RETURN
    IF (
        ISBLANK ( Dias ),
        BLANK (),
        IF ( Dias <= RELATED ( d_procedimento[Prazo (dias úteis)] ), "Sim", "Não" )
    )
```
