# Dicionário de medidas

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `abd4e2e`. Não edite à mão: gere de novo.

O texto vem de `Silver/catalogo-de-medidas.csv` e o DAX vem do TMDL, que é o que roda de verdade. As medidas ficam na tabela `_Medidas`, nas mesmas pastas usadas aqui.

O modelo não soma colunas sozinho: use sempre as medidas.

| Pasta | Medidas |
|---|---|
| Volume | Atendimentos, Exames Realizados |
| Faturamento | Faturamento Faturado, Faturamento Recebido, Ticket Médio, Taxas no Faturamento Faturado, % Taxas no Faturamento Faturado, % SUS no Faturamento Faturado, Faturamento Recebido Previsto |
| Pacientes | Pacientes Atendidos, Pacientes Cadastrados, Pacientes Novos |
| Metas | Meta Faturamento, Meta Atendimentos, Meta Faturamento Proporcional, Meta Atendimentos Proporcional, % Meta Faturamento, % Meta Atendimentos, Falta para a Meta Faturamento |
| Laudos | Laudos Liberados, Laudos Liberados no Prazo, Laudos Pendentes, % Laudos no Prazo, % Laudos no Prazo Interno, % Laudos no Prazo Apoio |
| Crescimento | Faturamento Faturado Mesmas Unidades, Faturamento Faturado Mesmas Unidades Ano Anterior, % Crescimento Mesmas Unidades Faturamento Faturado, Atendimentos Mesmas Unidades, Atendimentos Mesmas Unidades Ano Anterior, % Crescimento Mesmas Unidades Atendimentos, Exames Realizados Mesmas Unidades, Exames Realizados Mesmas Unidades Ano Anterior, % Crescimento Mesmas Unidades Exames Realizados, Situação da Unidade, % Crescimento Total Faturamento Faturado |
| Auxiliar | Última Data com Dados |
| Comparação | % vs Mês Anterior Faturamento Faturado, % vs Mês Anterior Atendimentos, % vs Mês Anterior Ticket Médio, % vs Mês Anterior Pacientes Atendidos, % vs Mês Anterior Pacientes Novos, % vs Mês Anterior % Meta Faturamento, % vs Mês Anterior % Meta Atendimentos, % vs Ano Anterior (total) Faturamento Faturado, % vs Ano Anterior (total) Atendimentos, % vs Ano Anterior (total) Ticket Médio, % vs Ano Anterior (total) Pacientes Atendidos, % vs Ano Anterior (total) Pacientes Novos, % vs Ano Anterior (total) % Meta Faturamento, % vs Ano Anterior (total) % Meta Atendimentos, Ano Anterior (total) Faturamento Faturado, Ano Anterior (total) Atendimentos, Meta Faturamento Proporcional no Gráfico, Ano Anterior (total) Faturamento Faturado no Gráfico, Meta Atendimentos Proporcional no Gráfico, Ano Anterior (total) Atendimentos no Gráfico |
| Títulos e Cores | Título Visão Geral, Título Falta para a Meta, Cor Falta para a Meta, Título Faturamento Faturado por Mês, Título Atendimentos por Mês, Aviso Mês Aberto, Título Financeiro, Título Faturado x Recebido, Título Recebido Previsto, Título Convênios, Título Unidades e Metas, Título Crescimento por Unidade, Título Pacientes, Título Pacientes por Mês, Título Faixa Etária, Cor Faixa Etária, Título Bairros, Título Laudos, Título Laudos por Mês, Título Setores, Cor Setor no Prazo, Título Pendentes por Mês, Título Pendentes por Setor, Cor Setor Pendentes |
| Comparação de Período | Mês Anterior, % vs Mês Anterior, Ano Anterior, % vs Ano Anterior (total) |

## Volume

#### Atendimentos (M01)

**O que é:** Uma visita do paciente ao laboratório, não importa quantos exames fez<br>
**Pergunta que responde:** Quantas visitas o laboratório recebeu?<br>
**Dono:** CEO · **Página:** Visão Geral; Unidades e Metas · **Formato:** `#,0`<br>
**Exceções:** Nunca contar linhas: cada linha é um item. Inclui as visitas em que todos os itens foram cancelados

```dax
DISTINCTCOUNT ( f_atendimento[ID Atendimento] )
```

#### Exames Realizados (M02)

**O que é:** Quantidade de exames feitos, sem as taxas e sem os cancelados<br>
**Pergunta que responde:** Quantos exames foram feitos?<br>
**Dono:** CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Exceções:** Fora: taxas de coleta domiciliar e urgência. Cancelado tem quantidade 0 e não soma

```dax
CALCULATE (
    SUM ( f_atendimento[Qtde Item] ),
    KEEPFILTERS ( d_procedimento[Setor] <> "Atendimento" )
)
```

## Faturamento

#### Faturamento Faturado (M03)

**O que é:** Valor cobrado, pela data do atendimento<br>
**Pergunta que responde:** Quanto o laboratório faturou?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral; Financeiro; Unidades e Metas · **Formato:** `\R$ #,0.00`<br>
**Exceções:** As taxas entram. Nunca usar o Preço Particular do catálogo (cerca de 40% maior). Nunca filtrar pelo status do convênio

```dax
SUM ( f_atendimento[Valor] )
```

#### Faturamento Recebido (M04)

**O que é:** O dinheiro que entra no caixa, na data prevista pelo prazo de pagamento do convênio<br>
**Pergunta que responde:** Quanto entra no caixa em cada mês?<br>
**Dono:** CFO · **Página:** Financeiro · **Formato:** `\R$ #,0.00`<br>
**Exceções:** Previsão pelo contrato, não baixa real: sem glosa nem atraso. SUS = 120 dias, particular = 0

```dax
VAR Datas = VALUES ( 'Calendário'[Data] )
RETURN
    SUMX (
        VALUES ( d_convenio[Prazo de Pagamento (dias)] ),
        VAR Prazo = d_convenio[Prazo de Pagamento (dias)]
        VAR DatasAtendimento =
            SELECTCOLUMNS ( Datas, "Data", 'Calendário'[Data] - Prazo )
        RETURN
            CALCULATE (
                SUM ( f_atendimento[Valor] ),
                REMOVEFILTERS ( 'Calendário' ),
                TREATAS ( DatasAtendimento, 'Calendário'[Data] )
            )
    )
```

#### Ticket Médio (M14)

**O que é:** Quanto cada visita deixa no laboratório<br>
**Pergunta que responde:** Quanto vale uma visita?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `\R$ #,0.00`<br>
**Não corte por:** Procedimento: dividiria o valor de um exame pelas visitas, e deixaria de ser o ticket da visita<br>
**Exceções:** Por visita, nunca por exame. As taxas entram

```dax
DIVIDE ( [Faturamento Faturado], [Atendimentos] )
```

#### Taxas no Faturamento Faturado (M20)

**O que é:** Valor das taxas de coleta domiciliar e de urgência<br>
**Pergunta que responde:** Quanto vem de taxas?<br>
**Dono:** CFO · **Página:** Financeiro · **Formato:** `\R$ #,0.00`<br>
**Exceções:** Só as taxas 101 (coleta domiciliar) e 102 (urgência)

```dax
CALCULATE (
    [Faturamento Faturado],
    KEEPFILTERS ( d_procedimento[Setor] = "Atendimento" )
)
```

#### % Taxas no Faturamento Faturado (M21)

**O que é:** Parte do Faturamento Faturado que vem das taxas<br>
**Pergunta que responde:** Quanto as taxas pesam no que faturamos?<br>
**Dono:** CFO · **Página:** Financeiro · **Formato:** `0.0%`<br>
**Não corte por:** Procedimento: o total considera todos os procedimentos<br>
**Exceções:** As taxas estão no numerador e no total

```dax
DIVIDE (
    [Taxas no Faturamento Faturado],
    CALCULATE ( [Faturamento Faturado], REMOVEFILTERS ( d_procedimento ) )
)
```

#### % SUS no Faturamento Faturado (M22)

**O que é:** Parte do Faturamento Faturado que vem do SUS<br>
**Pergunta que responde:** Quanto dependemos do SUS?<br>
**Dono:** CFO · **Página:** Financeiro · **Formato:** `0.0%`<br>
**Não corte por:** Convênio: o total considera todos os convênios, então o filtro é ignorado<br>
**Exceções:** Particular entra no total

```dax
DIVIDE (
    CALCULATE (
        [Faturamento Faturado],
        REMOVEFILTERS ( d_convenio ),
        d_convenio[Modalidade ANS] = "Público (SUS)"
    ),
    CALCULATE ( [Faturamento Faturado], REMOVEFILTERS ( d_convenio ) )
)
```

#### Faturamento Recebido Previsto (M23)

**O que é:** O que ainda vai entrar no caixa, dos atendimentos já feitos<br>
**Pergunta que responde:** Quanto entra em janeiro e fevereiro do que já foi atendido?<br>
**Dono:** CFO · **Página:** Financeiro · **Formato:** `\R$ #,0.00`<br>
**Exceções:** Só atendimentos já realizados: não projeta atendimentos novos. Previsão pelo contrato, não baixa real

```dax
VAR Ultima = [Última Data com Dados]
VAR Futuras =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] > Ultima )
RETURN
    CALCULATE ( [Faturamento Recebido], Futuras )
```

## Pacientes

#### Pacientes Atendidos (M05)

**O que é:** Pacientes que vieram pelo menos uma vez no período<br>
**Pergunta que responde:** Quantas pessoas diferentes foram atendidas?<br>
**Dono:** CEO · **Página:** Visão Geral; Pacientes · **Formato:** `#,0`<br>
**Exceções:** Fica vazio com menos de 10 pacientes no grupo (LGPD)

```dax
VAR Qtd = DISTINCTCOUNT ( f_atendimento[ID Paciente] )
RETURN
    IF ( Qtd >= 10, Qtd )
```

#### Pacientes Cadastrados (M06)

**O que é:** A base inteira de pacientes com cadastro no laboratório<br>
**Pergunta que responde:** Qual o tamanho da nossa base?<br>
**Dono:** CEO · **Página:** Pacientes · **Formato:** `#,0`<br>
**Não corte por:** Unidade, Convênio, Procedimento, Recepcionista: o cadastro não guarda nenhum deles. Faixa Etária: depende de um atendimento<br>
**Exceções:** Fica vazio com menos de 10 pacientes no grupo (LGPD)

```dax
VAR Fim = MAX ( 'Calendário'[Data] )
VAR Qtd =
    CALCULATE (
        COUNTROWS ( d_paciente ),
        KEEPFILTERS ( d_paciente[Data de Cadastro] <= Fim )
    )
RETURN
    IF ( Qtd >= 10, Qtd )
```

#### Pacientes Novos (M07)

**O que é:** Pacientes com data de cadastro no período e pelo menos um atendimento no mesmo período<br>
**Pergunta que responde:** Quantos pacientes novos conquistamos?<br>
**Dono:** CEO · **Página:** Visão Geral; Pacientes · **Formato:** `#,0`<br>
**Exceções:** Nunca o primeiro atendimento da base, que começa em janeiro de 2025. Cadastro sem atendimento não conta. Fica vazio com menos de 10 pacientes no grupo (LGPD)

```dax
VAR Inicio = MIN ( 'Calendário'[Data] )
VAR Fim = MAX ( 'Calendário'[Data] )
VAR Qtd =
    CALCULATE (
        DISTINCTCOUNT ( f_atendimento[ID Paciente] ),
        KEEPFILTERS (
            d_paciente[Data de Cadastro] >= Inicio
                && d_paciente[Data de Cadastro] <= Fim
        )
    )
RETURN
    IF ( Qtd >= 10, Qtd )
```

## Metas

#### Meta Faturamento (M08)

**O que é:** A meta mensal de Faturamento Faturado de cada unidade, com o mês cheio<br>
**Pergunta que responde:** Qual é a meta do mês?<br>
**Dono:** CFO · **Página:** Unidades e Metas · **Formato:** `\R$ #,0.00`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Fica vazia com filtro de dia, convênio, exame, paciente ou recepcionista. A Recreio tem meta desde março de 2026

```dax
IF (
    HASONEVALUE ( 'Calendário'[Data] )
        || ISCROSSFILTERED ( d_convenio )
        || ISCROSSFILTERED ( d_procedimento )
        || ISCROSSFILTERED ( d_paciente )
        || ISCROSSFILTERED ( d_recepcionista ),
    BLANK (),
    SUM ( f_meta[Meta Faturamento] )
)
```

#### Meta Atendimentos (M09)

**O que é:** A meta mensal de atendimentos (visitas, não exames) de cada unidade, com o mês cheio<br>
**Pergunta que responde:** Qual é a meta do mês?<br>
**Dono:** CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Fica vazia com filtro de dia, convênio, exame, paciente ou recepcionista. A Recreio tem meta desde março de 2026

```dax
IF (
    HASONEVALUE ( 'Calendário'[Data] )
        || ISCROSSFILTERED ( d_convenio )
        || ISCROSSFILTERED ( d_procedimento )
        || ISCROSSFILTERED ( d_paciente )
        || ISCROSSFILTERED ( d_recepcionista ),
    BLANK (),
    SUM ( f_meta[Meta Atendimentos] )
)
```

#### Meta Faturamento Proporcional (M15)

**O que é:** A Meta Faturamento ajustada aos dias úteis que já passaram no mês aberto. Mês fechado usa a meta cheia<br>
**Pergunta que responde:** Quanto da meta já deveria ter sido atingido até hoje?<br>
**Dono:** CFO · **Página:** Unidades e Metas · **Formato:** `\R$ #,0.00`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Fica vazia com filtro de dia, convênio, exame, paciente ou recepcionista. Mês futuro: vazia ou zero

```dax
VAR Ultima = [Última Data com Dados]
RETURN
    IF (
        NOT HASONEVALUE ( 'Calendário'[Data] )
            && DAY ( MIN ( 'Calendário'[Data] ) ) = 1,
        SUMX (
            VALUES ( 'Calendário'[Início do Mês] ),
            VAR InicioMes = 'Calendário'[Início do Mês]
            VAR UteisMes =
                CALCULATE (
                    COUNTROWS ( 'Calendário' ),
                    REMOVEFILTERS ( 'Calendário' ),
                    'Calendário'[Início do Mês] = InicioMes,
                    'Calendário'[Dia Útil] = TRUE ()
                )
            VAR UteisDecorridos =
                CALCULATE (
                    COUNTROWS ( 'Calendário' ),
                    KEEPFILTERS ( 'Calendário'[Data] <= Ultima ),
                    KEEPFILTERS ( 'Calendário'[Dia Útil] = TRUE () )
                )
            RETURN
                [Meta Faturamento] * DIVIDE ( UteisDecorridos, UteisMes )
        )
    )
```

#### Meta Atendimentos Proporcional (M16)

**O que é:** A Meta Atendimentos ajustada aos dias úteis que já passaram no mês aberto. Mês fechado usa a meta cheia<br>
**Pergunta que responde:** Quanto da meta já deveria ter sido atingido até hoje?<br>
**Dono:** CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Fica vazia com filtro de dia, convênio, exame, paciente ou recepcionista. Mês futuro: vazia ou zero

```dax
VAR Ultima = [Última Data com Dados]
RETURN
    IF (
        NOT HASONEVALUE ( 'Calendário'[Data] )
            && DAY ( MIN ( 'Calendário'[Data] ) ) = 1,
        SUMX (
            VALUES ( 'Calendário'[Início do Mês] ),
            VAR InicioMes = 'Calendário'[Início do Mês]
            VAR UteisMes =
                CALCULATE (
                    COUNTROWS ( 'Calendário' ),
                    REMOVEFILTERS ( 'Calendário' ),
                    'Calendário'[Início do Mês] = InicioMes,
                    'Calendário'[Dia Útil] = TRUE ()
                )
            VAR UteisDecorridos =
                CALCULATE (
                    COUNTROWS ( 'Calendário' ),
                    KEEPFILTERS ( 'Calendário'[Data] <= Ultima ),
                    KEEPFILTERS ( 'Calendário'[Dia Útil] = TRUE () )
                )
            RETURN
                [Meta Atendimentos] * DIVIDE ( UteisDecorridos, UteisMes )
        )
    )
```

#### % Meta Faturamento (M17)

**O que é:** Quanto da meta foi atingido, comparando Faturamento Faturado com a meta do período<br>
**Pergunta que responde:** Quem está batendo a meta?<br>
**Dono:** CEO · **Página:** Visão Geral; Unidades e Metas · **Formato:** `0.0%`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Mês aberto usa a meta proporcional; mês fechado, a meta cheia. Fica vazia com filtro de dia, convênio, exame, paciente ou recepcionista

```dax
DIVIDE ( [Faturamento Faturado], [Meta Faturamento Proporcional] )
```

#### % Meta Atendimentos (M18)

**O que é:** Quanto da meta foi atingido, comparando Atendimentos com a meta do período<br>
**Pergunta que responde:** Quem está batendo a meta?<br>
**Dono:** CEO · **Página:** Visão Geral; Unidades e Metas · **Formato:** `0.0%`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Mês aberto usa a meta proporcional; mês fechado, a meta cheia. Fica vazia com filtro de dia, convênio, exame, paciente ou recepcionista

```dax
DIVIDE ( [Atendimentos], [Meta Atendimentos Proporcional] )
```

#### Falta para a Meta Faturamento (M49)

**O que é:** Quanto falta, em reais, para o Faturamento Faturado chegar à meta do período. Negativo: passou da meta<br>
**Pergunta que responde:** Onde falta mais dinheiro para a meta?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral; Unidades e Metas · **Formato:** `\R$ #,0.00`<br>
**Exceções:** As mesmas das medidas usadas

```dax
VAR Meta = [Meta Faturamento Proporcional]
RETURN
    IF ( NOT ISBLANK ( Meta ), Meta - [Faturamento Faturado] )
```

## Laudos

#### Laudos Liberados (M10)

**O que é:** Laudos que já saíram, pela data da liberação<br>
**Pergunta que responde:** Quantos laudos foram liberados?<br>
**Dono:** CEO · **Página:** Laudos · **Formato:** `#,0`<br>
**Exceções:** Taxas, cancelados e pendentes ficam fora. Fica vazio com menos de 10 pacientes no grupo (LGPD)

```dax
CALCULATE (
    IF (
        DISTINCTCOUNT ( f_atendimento[ID Paciente] ) >= 10,
        COUNTROWS ( f_atendimento )
    ),
    USERELATIONSHIP ( f_atendimento[Data Liberação], 'Calendário'[Data] ),
    KEEPFILTERS ( NOT ISBLANK ( f_atendimento[Data Liberação] ) ),
    KEEPFILTERS ( f_atendimento[Qtde Item] > 0 ),
    KEEPFILTERS ( d_procedimento[Setor] <> "Atendimento" )
)
```

#### Laudos Liberados no Prazo (M11)

**O que é:** Laudos liberados dentro do prazo do exame<br>
**Pergunta que responde:** Quantos laudos saíram no prazo?<br>
**Dono:** CEO · **Página:** Laudos · **Formato:** `#,0`<br>
**Exceções:** Taxas, cancelados e pendentes ficam fora. Fica vazio com menos de 10 pacientes no grupo (LGPD)

```dax
CALCULATE (
    [Laudos Liberados],
    KEEPFILTERS ( f_atendimento[Laudo no Prazo] = "Sim" )
)
```

#### Laudos Pendentes (M12)

**O que é:** Exames feitos cujo laudo ainda não saiu<br>
**Pergunta que responde:** Quantos laudos ainda faltam sair?<br>
**Dono:** CEO · **Página:** Laudos · **Formato:** `#,0`<br>
**Exceções:** Pendente não é atrasado. Fica fora do % no prazo. Fica vazio com menos de 10 pacientes no grupo (LGPD)

```dax
CALCULATE (
    IF (
        DISTINCTCOUNT ( f_atendimento[ID Paciente] ) >= 10,
        COUNTROWS ( f_atendimento )
    ),
    KEEPFILTERS ( ISBLANK ( f_atendimento[Data Liberação] ) ),
    KEEPFILTERS ( f_atendimento[Qtde Item] > 0 ),
    KEEPFILTERS ( d_procedimento[Setor] <> "Atendimento" )
)
```

#### % Laudos no Prazo (M19)

**O que é:** Percentual dos laudos liberados que saíram dentro do prazo<br>
**Pergunta que responde:** Estamos entregando os laudos no prazo?<br>
**Dono:** CEO · **Página:** Laudos · **Formato:** `0.0%`<br>
**Exceções:** Pendentes fora do cálculo. Separar Interno e Apoio (d_procedimento[Realização]). Fica vazio com menos de 10 pacientes no grupo, nos liberados ou nos liberados no prazo (LGPD)

```dax
DIVIDE ( [Laudos Liberados no Prazo], [Laudos Liberados] )
```

#### % Laudos no Prazo Interno (M67)

**O que é:** Percentual no prazo dos exames feitos no próprio laboratório<br>
**Pergunta que responde:** O nosso laboratório cumpre o prazo?<br>
**Dono:** CEO e CFO · **Página:** Laudos · **Formato:** `0.0%`<br>
**Exceções:** As mesmas das medidas usadas

```dax
CALCULATE (
    [% Laudos no Prazo],
    KEEPFILTERS ( d_procedimento[Realização] = "Interno" )
)
```

#### % Laudos no Prazo Apoio (M68)

**O que é:** Percentual no prazo dos exames feitos pelo laboratório de apoio<br>
**Pergunta que responde:** O parceiro cumpre o prazo?<br>
**Dono:** CEO e CFO · **Página:** Laudos · **Formato:** `0.0%`<br>
**Exceções:** As mesmas das medidas usadas

```dax
CALCULATE (
    [% Laudos no Prazo],
    KEEPFILTERS ( d_procedimento[Realização] = "Apoio" )
)
```

## Crescimento

#### Faturamento Faturado Mesmas Unidades (M24)

**O que é:** Faturamento Faturado só das unidades que têm os dois períodos completos<br>
**Pergunta que responde:** Quanto faturaram as unidades que já existiam no ano passado?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `\R$ #,0.00`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Faturamento Faturado],
            KEEPFILTERS ( d_unidade[Data de Inauguração] <= InicioAnterior )
        )
    )
```

#### Faturamento Faturado Mesmas Unidades Ano Anterior (M25)

**O que é:** O mesmo número no mesmo período do ano anterior, com as mesmas unidades<br>
**Pergunta que responde:** Quanto faturaram as mesmas unidades um ano antes?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `\R$ #,0.00`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia. Mês aberto: até o mesmo dia

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Faturamento Faturado],
            DATEADD ( Datas, -1, YEAR ),
            KEEPFILTERS ( d_unidade[Data de Inauguração] <= InicioAnterior )
        )
    )
```

#### % Crescimento Mesmas Unidades Faturamento Faturado (M26)

**O que é:** Quanto cresceu Faturamento Faturado, comparando só as mesmas unidades com o ano anterior<br>
**Pergunta que responde:** Quanto as unidades antigas cresceram?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral; Unidades e Metas · **Formato:** `0.0%`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia. Mostrar faturamento ao lado de volume

```dax
VAR Atual = [Faturamento Faturado Mesmas Unidades]
VAR Anterior = [Faturamento Faturado Mesmas Unidades Ano Anterior]
RETURN
    IF ( NOT ISBLANK ( Atual ), DIVIDE ( Atual - Anterior, Anterior ) )
```

#### Atendimentos Mesmas Unidades (M27)

**O que é:** Atendimentos só das unidades que têm os dois períodos completos<br>
**Pergunta que responde:** Quantas visitas receberam as unidades que já existiam no ano passado?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Atendimentos],
            KEEPFILTERS ( d_unidade[Data de Inauguração] <= InicioAnterior )
        )
    )
```

#### Atendimentos Mesmas Unidades Ano Anterior (M28)

**O que é:** O mesmo número no mesmo período do ano anterior, com as mesmas unidades<br>
**Pergunta que responde:** Quantas visitas receberam as mesmas unidades um ano antes?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia. Mês aberto: até o mesmo dia

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Atendimentos],
            DATEADD ( Datas, -1, YEAR ),
            KEEPFILTERS ( d_unidade[Data de Inauguração] <= InicioAnterior )
        )
    )
```

#### % Crescimento Mesmas Unidades Atendimentos (M29)

**O que é:** Quanto cresceu Atendimentos, comparando só as mesmas unidades com o ano anterior<br>
**Pergunta que responde:** Quanto do crescimento é volume, e não preço?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral; Unidades e Metas · **Formato:** `0.0%`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia. Mostrar faturamento ao lado de volume

```dax
VAR Atual = [Atendimentos Mesmas Unidades]
VAR Anterior = [Atendimentos Mesmas Unidades Ano Anterior]
RETURN
    IF ( NOT ISBLANK ( Atual ), DIVIDE ( Atual - Anterior, Anterior ) )
```

#### Exames Realizados Mesmas Unidades (M30)

**O que é:** Exames Realizados só das unidades que têm os dois períodos completos<br>
**Pergunta que responde:** Quantos exames fizeram as unidades que já existiam no ano passado?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Exames Realizados],
            KEEPFILTERS ( d_unidade[Data de Inauguração] <= InicioAnterior )
        )
    )
```

#### Exames Realizados Mesmas Unidades Ano Anterior (M31)

**O que é:** O mesmo número no mesmo período do ano anterior, com as mesmas unidades<br>
**Pergunta que responde:** Quantos exames fizeram as mesmas unidades um ano antes?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `#,0`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia. Mês aberto: até o mesmo dia

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Exames Realizados],
            DATEADD ( Datas, -1, YEAR ),
            KEEPFILTERS ( d_unidade[Data de Inauguração] <= InicioAnterior )
        )
    )
```

#### % Crescimento Mesmas Unidades Exames Realizados (M32)

**O que é:** Quanto cresceu Exames Realizados, comparando só as mesmas unidades com o ano anterior<br>
**Pergunta que responde:** Quanto do crescimento é volume, e não preço?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `0.0%`<br>
**Exceções:** Só unidades inauguradas até o início do período do ano anterior. A Recreio (02/03/2026) fica fora. Sem ano anterior na base (2025), fica vazia. Mostrar faturamento ao lado de volume

```dax
VAR Atual = [Exames Realizados Mesmas Unidades]
VAR Anterior = [Exames Realizados Mesmas Unidades Ano Anterior]
RETURN
    IF ( NOT ISBLANK ( Atual ), DIVIDE ( Atual - Anterior, Anterior ) )
```

#### Situação da Unidade (M33)

**O que é:** Marca a unidade que ainda não tem o ano anterior completo como Unidade nova<br>
**Pergunta que responde:** Quais unidades ainda não dá para comparar?<br>
**Dono:** CEO · **Página:** Unidades e Metas · **Formato:** sem formato (texto)<br>
**Não corte por:** Demais dimensões: a situação é da unidade<br>
**Exceções:** Unidade nova mostra o próprio Faturamento Faturado, sem % de crescimento

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
RETURN
    IF (
        HASONEVALUE ( d_unidade[ID Unidade] )
            && NOT ISBLANK ( [Faturamento Faturado] )
            && SELECTEDVALUE ( d_unidade[Data de Inauguração] ) > InicioAnterior,
        "Unidade nova"
    )
```

#### % Crescimento Total Faturamento Faturado (M34)

**O que é:** Quanto cresceu a empresa inteira, incluindo as unidades novas<br>
**Pergunta que responde:** Quanto a empresa cresceu no total?<br>
**Dono:** CEO e CFO · **Página:** Unidades e Metas · **Formato:** `0.0%`<br>
**Não corte por:** Unidade: por unidade, usar o crescimento mesmas unidades (M26)<br>
**Exceções:** Inclui a Recreio. Sempre com o nome completo, ao lado de mesmas unidades

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
VAR Atual = [Faturamento Faturado]
VAR Anterior =
    CALCULATE ( [Faturamento Faturado], DATEADD ( Datas, -1, YEAR ) )
RETURN
    IF (
        InicioAnterior >= InicioBase && NOT ISBLANK ( Atual ),
        DIVIDE ( Atual - Anterior, Anterior )
    )
```

## Auxiliar

#### Última Data com Dados (M13)

**O que é:** O último dia com atendimentos carregados no painel<br>
**Pergunta que responde:** Até que dia vão os dados?<br>
**Dono:** BI · **Página:** Todas as páginas · **Formato:** `dd/mm/yyyy`<br>
**Não corte por:** Todas: ignora os filtros de propósito<br>
**Exceções:** Define até onde vai o mês aberto

```dax
CALCULATE (
    MAX ( f_atendimento[Data Atendimento] ),
    REMOVEFILTERS ()
)
```

## Comparação

#### % vs Mês Anterior Faturamento Faturado (M35)

**O que é:** Variação de Faturamento Faturado contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral; Financeiro · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia

```dax
CALCULATE (
    [Faturamento Faturado],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Mês Anterior Atendimentos (M36)

**O que é:** Variação de Atendimentos contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia

```dax
CALCULATE (
    [Atendimentos],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Mês Anterior Ticket Médio (M37)

**O que é:** Variação de Ticket Médio contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Não corte por:** Procedimento: dividiria o valor de um exame pelas visitas, e deixaria de ser o ticket da visita<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia

```dax
CALCULATE (
    [Ticket Médio],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Mês Anterior Pacientes Atendidos (M38)

**O que é:** Variação de Pacientes Atendidos contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral; Pacientes · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia. Fica vazia com menos de 10 pacientes no grupo (LGPD)

```dax
CALCULATE (
    [Pacientes Atendidos],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Mês Anterior Pacientes Novos (M39)

**O que é:** Variação de Pacientes Novos contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral; Pacientes · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia. Fica vazia com menos de 10 pacientes no grupo (LGPD)

```dax
CALCULATE (
    [Pacientes Novos],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Mês Anterior % Meta Faturamento (M40)

**O que é:** Variação de % Meta Faturamento contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia

```dax
CALCULATE (
    [% Meta Faturamento],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Mês Anterior % Meta Atendimentos (M41)

**O que é:** Variação de % Meta Atendimentos contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Só com um único mês selecionado; com mais de um, fica vazia

```dax
CALCULATE (
    [% Meta Atendimentos],
    'Comparação de Período'[Comparação] = "% vs Mês Anterior"
)
```

#### % vs Ano Anterior (total) Faturamento Faturado (M42)

**O que é:** Variação de Faturamento Faturado contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral; Financeiro · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Faturamento Faturado],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### % vs Ano Anterior (total) Atendimentos (M43)

**O que é:** Variação de Atendimentos contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Atendimentos],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### % vs Ano Anterior (total) Ticket Médio (M44)

**O que é:** Variação de Ticket Médio contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Não corte por:** Procedimento: dividiria o valor de um exame pelas visitas, e deixaria de ser o ticket da visita<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Ticket Médio],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### % vs Ano Anterior (total) Pacientes Atendidos (M45)

**O que é:** Variação de Pacientes Atendidos contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral; Pacientes · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34). Fica vazia com menos de 10 pacientes no grupo (LGPD)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Pacientes Atendidos],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### % vs Ano Anterior (total) Pacientes Novos (M46)

**O que é:** Variação de Pacientes Novos contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral; Pacientes · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34). Fica vazia com menos de 10 pacientes no grupo (LGPD)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [Pacientes Novos],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### % vs Ano Anterior (total) % Meta Faturamento (M47)

**O que é:** Variação de % Meta Faturamento contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [% Meta Faturamento],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### % vs Ano Anterior (total) % Meta Atendimentos (M48)

**O que é:** Variação de % Meta Atendimentos contra o mesmo período do ano anterior, com a empresa inteira, incluindo unidades novas, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `+0.0%;-0.0%;0.0%`<br>
**Não corte por:** Dia: a meta é mensal. Convênio, Procedimento, Paciente e Recepcionista: a meta só existe por mês e unidade<br>
**Exceções:** Fica vazia quando o período inclui 2025, porque não há dados de 2024 para comparar (mesma proteção da M34)

```dax
VAR InicioAnterior = EDATE ( MIN ( 'Calendário'[Data] ), -12 )
VAR InicioBase = MINX ( ALL ( 'Calendário'[Data] ), 'Calendário'[Data] )
RETURN
    IF (
        InicioAnterior >= InicioBase,
        CALCULATE (
            [% Meta Atendimentos],
            'Comparação de Período'[Comparação] = "% vs Ano Anterior (total)"
        )
    )
```

#### Ano Anterior (total) Faturamento Faturado (M76)

**O que é:** Faturamento Faturado no mesmo período do ano anterior, com a empresa inteira, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Quanto foi no mesmo período do ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral · **Formato:** `\R$ #,0.00`<br>
**Exceções:** As mesmas das medidas usadas

```dax
CALCULATE (
    [Faturamento Faturado],
    'Comparação de Período'[Comparação] = "Ano Anterior"
)
```

#### Ano Anterior (total) Atendimentos (M77)

**O que é:** Atendimentos no mesmo período do ano anterior, com a empresa inteira, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Quanto foi no mesmo período do ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral · **Formato:** `#,0`<br>
**Exceções:** As mesmas das medidas usadas

```dax
CALCULATE (
    [Atendimentos],
    'Comparação de Período'[Comparação] = "Ano Anterior"
)
```

#### Meta Faturamento Proporcional no Gráfico (M78)

**O que é:** Meta Faturamento Proporcional, só quando a comparação escolhida é Meta ou Ambos<br>
**Pergunta que responde:** Estamos acima da meta e do ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral · **Formato:** `\R$ #,0.00`<br>
**Exceções:** As mesmas das medidas usadas

```dax
IF ( SELECTEDVALUE ( 'Comparar Gráficos'[Comparar com], "Meta" ) IN { "Meta", "Ambos" }, [Meta Faturamento Proporcional] )
```

#### Ano Anterior (total) Faturamento Faturado no Gráfico (M79)

**O que é:** Faturamento Faturado do ano anterior, só quando a comparação escolhida é Ano anterior ou Ambos<br>
**Pergunta que responde:** Estamos acima da meta e do ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral · **Formato:** `\R$ #,0.00`<br>
**Exceções:** As mesmas das medidas usadas

```dax
IF ( SELECTEDVALUE ( 'Comparar Gráficos'[Comparar com], "Meta" ) IN { "Ano anterior", "Ambos" }, [Ano Anterior (total) Faturamento Faturado] )
```

#### Meta Atendimentos Proporcional no Gráfico (M80)

**O que é:** Meta Atendimentos Proporcional, só quando a comparação escolhida é Meta ou Ambos<br>
**Pergunta que responde:** Estamos acima da meta e do ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral · **Formato:** `#,0`<br>
**Exceções:** As mesmas das medidas usadas

```dax
IF ( SELECTEDVALUE ( 'Comparar Gráficos'[Comparar com], "Meta" ) IN { "Meta", "Ambos" }, [Meta Atendimentos Proporcional] )
```

#### Ano Anterior (total) Atendimentos no Gráfico (M81)

**O que é:** Atendimentos do ano anterior, só quando a comparação escolhida é Ano anterior ou Ambos<br>
**Pergunta que responde:** Estamos acima da meta e do ano passado?<br>
**Dono:** CEO e CFO · **Página:** Visão Geral · **Formato:** `#,0`<br>
**Exceções:** As mesmas das medidas usadas

```dax
IF ( SELECTEDVALUE ( 'Comparar Gráficos'[Comparar com], "Meta" ) IN { "Ano anterior", "Ambos" }, [Ano Anterior (total) Atendimentos] )
```

## Títulos e Cores

Textos e cores que mudam com os filtros. Não são números de negócio.

#### Título Visão Geral (M50)

**O que é:** Título da Visão Geral: % da meta e quantas unidades ficaram abaixo<br>
**Pergunta que responde:** Estamos no ritmo da meta?<br>
**Dono:** BI · **Página:** Visão Geral · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR P = [% Meta Faturamento]
VAR Unidades =
    FILTER ( VALUES ( d_unidade[Unidade] ), NOT ISBLANK ( [% Meta Faturamento] ) )
VAR Total = COUNTROWS ( Unidades )
VAR Abaixo = COUNTROWS ( FILTER ( Unidades, [% Meta Faturamento] < 1 ) ) + 0
RETURN
    IF (
        ISBLANK ( P ),
        "Sem meta para este filtro",
        "Faturamento Faturado está em " & FORMAT ( P, "0.0%" ) & " da meta; "
            & SWITCH (
                TRUE (),
                Total = 1 && Abaixo = 0, "a unidade bateu a meta",
                Total = 1, "a unidade está abaixo",
                Abaixo = 0, "nenhuma unidade abaixo",
                Abaixo = Total, "nenhuma das " & Total & " unidades bateu a meta",
                Abaixo & " de " & Total & " unidades abaixo"
            )
    )
```

#### Título Falta para a Meta (M51)

**O que é:** Título do gráfico: a unidade onde falta mais dinheiro para a meta<br>
**Pergunta que responde:** Onde falta mais dinheiro para a meta?<br>
**Dono:** BI · **Página:** Visão Geral; Unidades e Metas · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Unidades =
    FILTER (
        ADDCOLUMNS ( VALUES ( d_unidade[Unidade] ), "@Falta", [Falta para a Meta Faturamento] ),
        NOT ISBLANK ( [@Falta] )
    )
VAR Valor = MAXX ( Unidades, [@Falta] )
VAR Nome = MAXX ( FILTER ( Unidades, [@Falta] = Valor ), d_unidade[Unidade] )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Valor ), "Sem meta para este filtro",
        Valor <= 0, "Meta de Faturamento Faturado batida em todas as unidades",
        COUNTROWS ( Unidades ) = 1, Nome & ": faltam R$ " & FORMAT ( Valor, "#,0" ) & " para a meta",
        Nome & " é onde mais falta para a meta: R$ " & FORMAT ( Valor, "#,0" )
    )
```

#### Cor Falta para a Meta (M52)

**O que é:** Laranja na unidade com a maior falta; cinza nas demais<br>
**Pergunta que responde:** Onde falta mais dinheiro para a meta?<br>
**Dono:** BI · **Página:** Visão Geral; Unidades e Metas · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Valor = [Falta para a Meta Faturamento]
VAR Extremo = MAXX ( ALLSELECTED ( d_unidade[Unidade] ), [Falta para a Meta Faturamento] )
RETURN
    IF ( NOT ISBLANK ( Valor ) && Valor = Extremo && Valor > 0, "#E07A2E", "#BFC5CD" )
```

#### Título Faturamento Faturado por Mês (M53)

**O que é:** Título do gráfico: em quantos meses o Faturamento Faturado ficou abaixo da meta e acima do ano anterior, conforme a comparação escolhida<br>
**Pergunta que responde:** Em quantos meses ficamos abaixo da meta?<br>
**Dono:** BI · **Página:** Visão Geral · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Escolha = SELECTEDVALUE ( 'Comparar Gráficos'[Comparar com], "Meta" )
VAR Meses = VALUES ( 'Calendário'[Início do Mês] )
VAR MesesMeta = FILTER ( Meses, NOT ISBLANK ( [% Meta Faturamento] ) )
VAR TotalMeta = COUNTROWS ( MesesMeta )
VAR Abaixo = COUNTROWS ( FILTER ( MesesMeta, [% Meta Faturamento] < 1 ) ) + 0
VAR MesesAno =
    FILTER ( Meses, NOT ISBLANK ( [Ano Anterior (total) Faturamento Faturado] ) && NOT ISBLANK ( [Faturamento Faturado] ) )
VAR TotalAno = COUNTROWS ( MesesAno )
VAR Acima = COUNTROWS ( FILTER ( MesesAno, [Faturamento Faturado] > [Ano Anterior (total) Faturamento Faturado] ) ) + 0
VAR TextoMeta =
    SWITCH (
        TRUE (),
        ISBLANK ( TotalMeta ), "sem meta para este filtro",
        TotalMeta = 1, IF ( Abaixo = 1, "abaixo da meta no mês", "na meta ou acima dela no mês" ),
        Abaixo = 0, "na meta ou acima dela em todos os " & TotalMeta & " meses",
        Abaixo = TotalMeta, "abaixo da meta em todos os " & TotalMeta & " meses",
        "abaixo da meta em " & Abaixo & " de " & TotalMeta & " meses"
    )
VAR TextoAno =
    SWITCH (
        TRUE (),
        ISBLANK ( TotalAno ), "sem ano anterior para comparar",
        TotalAno = 1, IF ( Acima = 1, "acima do", "abaixo do" ) & " ano anterior (total) no mês",
        Acima = TotalAno, "acima do ano anterior (total) em todos os " & TotalAno & " meses",
        "acima do ano anterior (total) em " & Acima & " de " & TotalAno & " meses"
    )
RETURN
    "Faturamento Faturado "
        & SWITCH (
            Escolha,
            "Meta", TextoMeta,
            "Ano anterior", TextoAno,
            TextoMeta & " e " & TextoAno
        )
```

#### Título Atendimentos por Mês (M54)

**O que é:** Título do gráfico: em quantos meses os Atendimentos ficaram abaixo da meta e acima do ano anterior, conforme a comparação escolhida<br>
**Pergunta que responde:** Em quantos meses ficamos abaixo da meta?<br>
**Dono:** BI · **Página:** Visão Geral · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Escolha = SELECTEDVALUE ( 'Comparar Gráficos'[Comparar com], "Meta" )
VAR Meses = VALUES ( 'Calendário'[Início do Mês] )
VAR MesesMeta = FILTER ( Meses, NOT ISBLANK ( [% Meta Atendimentos] ) )
VAR TotalMeta = COUNTROWS ( MesesMeta )
VAR Abaixo = COUNTROWS ( FILTER ( MesesMeta, [% Meta Atendimentos] < 1 ) ) + 0
VAR MesesAno =
    FILTER ( Meses, NOT ISBLANK ( [Ano Anterior (total) Atendimentos] ) && NOT ISBLANK ( [Atendimentos] ) )
VAR TotalAno = COUNTROWS ( MesesAno )
VAR Acima = COUNTROWS ( FILTER ( MesesAno, [Atendimentos] > [Ano Anterior (total) Atendimentos] ) ) + 0
VAR TextoMeta =
    SWITCH (
        TRUE (),
        ISBLANK ( TotalMeta ), "sem meta para este filtro",
        TotalMeta = 1, IF ( Abaixo = 1, "abaixo da meta no mês", "na meta ou acima dela no mês" ),
        Abaixo = 0, "na meta ou acima dela em todos os " & TotalMeta & " meses",
        Abaixo = TotalMeta, "abaixo da meta em todos os " & TotalMeta & " meses",
        "abaixo da meta em " & Abaixo & " de " & TotalMeta & " meses"
    )
VAR TextoAno =
    SWITCH (
        TRUE (),
        ISBLANK ( TotalAno ), "sem ano anterior para comparar",
        TotalAno = 1, IF ( Acima = 1, "acima do", "abaixo do" ) & " ano anterior (total) no mês",
        Acima = TotalAno, "acima do ano anterior (total) em todos os " & TotalAno & " meses",
        "acima do ano anterior (total) em " & Acima & " de " & TotalAno & " meses"
    )
RETURN
    "Atendimentos "
        & SWITCH (
            Escolha,
            "Meta", TextoMeta,
            "Ano anterior", TextoAno,
            TextoMeta & " e " & TextoAno
        )
```

#### Aviso Mês Aberto (M55)

**O que é:** Avisa até que dia vão os dados quando o período inclui o mês aberto<br>
**Pergunta que responde:** O último mês está completo?<br>
**Dono:** BI · **Página:** Visão Geral; Financeiro; Pacientes; Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Ultima = [Última Data com Dados]
VAR NoPeriodo = Ultima IN VALUES ( 'Calendário'[Data] )
RETURN
    IF (
        NoPeriodo && Ultima < EOMONTH ( Ultima, 0 ),
        "Mês aberto: " & FORMAT ( Ultima, "mmm/yyyy" ) & " só tem dados até "
            & FORMAT ( Ultima, "dd/mm" ),
        "Só meses fechados no período"
    )
```

#### Título Financeiro (M56)

**O que é:** Título do Financeiro: crescimento nas mesmas unidades e quanto ainda vai entrar<br>
**Pergunta que responde:** Quanto faturamos e quanto ainda entra?<br>
**Dono:** BI · **Página:** Financeiro · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Cresc = [% Crescimento Mesmas Unidades Faturamento Faturado]
VAR Previsto =
    CALCULATE ( [Faturamento Recebido Previsto], REMOVEFILTERS ( 'Calendário' ) )
VAR Parte1 =
    IF (
        ISBLANK ( Cresc ),
        "Faturamento Faturado de R$ " & FORMAT ( [Faturamento Faturado] + 0, "#,0" ),
        "Faturamento Faturado " & IF ( Cresc >= 0, "cresceu ", "caiu " )
            & FORMAT ( ABS ( Cresc ), "0.0%" ) & " nas mesmas unidades"
    )
RETURN
    Parte1
        & IF (
            ISBLANK ( Previsto ),
            "; sem Recebido previsto",
            "; R$ " & FORMAT ( Previsto, "#,0" ) & " ainda vão entrar"
        )
```

#### Título Faturado x Recebido (M57)

**O que é:** Título do gráfico: diferença entre Faturamento Recebido e Faturado no período<br>
**Pergunta que responde:** O que entra acompanha o que faturamos?<br>
**Dono:** BI · **Página:** Financeiro · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Dif = [Faturamento Recebido] - [Faturamento Faturado]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( [Faturamento Faturado] ) || ISBLANK ( [Faturamento Recebido] ),
        "Faturamento Faturado x Recebido por mês",
        ABS ( Dif ) < 1,
        "Recebido igual ao Faturado no período",
        "Recebido ficou R$ " & FORMAT ( ABS ( Dif ), "#,0" )
            & IF ( Dif >= 0, " acima", " abaixo" ) & " do Faturado no período"
    )
```

#### Título Recebido Previsto (M58)

**O que é:** Título do gráfico: parte do previsto que entra até o fim do mês seguinte<br>
**Pergunta que responde:** Quando o dinheiro entra?<br>
**Dono:** BI · **Página:** Financeiro · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Ultima = [Última Data com Dados]
VAR Limite = EOMONTH ( Ultima, 1 )
VAR Total =
    CALCULATE ( [Faturamento Recebido Previsto], REMOVEFILTERS ( 'Calendário' ) )
VAR Perto =
    CALCULATE (
        [Faturamento Recebido Previsto],
        REMOVEFILTERS ( 'Calendário' ),
        'Calendário'[Data] <= Limite
    )
RETURN
    IF (
        ISBLANK ( Total ),
        "Sem Recebido previsto para este filtro",
        FORMAT ( DIVIDE ( Perto, Total, 0 ), "0%" ) & " do Recebido previsto entra até "
            & FORMAT ( Limite, "mmm/yyyy" )
    )
```

#### Título Convênios (M59)

**O que é:** Título da tabela: o convênio com maior Faturamento Faturado e a parte dele no total<br>
**Pergunta que responde:** De quem depende o faturamento?<br>
**Dono:** BI · **Página:** Financeiro · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Lista =
    FILTER (
        ADDCOLUMNS ( VALUES ( d_convenio[Convênio] ), "@Fat", [Faturamento Faturado] ),
        [@Fat] > 0
    )
VAR Valor = MAXX ( Lista, [@Fat] )
VAR Nome = MAXX ( FILTER ( Lista, [@Fat] = Valor ), d_convenio[Convênio] )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Valor ), "Sem Faturamento Faturado para este filtro",
        COUNTROWS ( Lista ) = 1, Nome & ": R$ " & FORMAT ( Valor, "#,0" ) & " de Faturamento Faturado",
        Nome & " lidera, com " & FORMAT ( DIVIDE ( Valor, [Faturamento Faturado] ), "0.0%" )
            & " do Faturamento Faturado"
    )
```

#### Título Unidades e Metas (M60)

**O que é:** Título de Unidades e Metas: quantas unidades bateram a meta e quanto cresceram as mesmas unidades<br>
**Pergunta que responde:** Quais unidades batem a meta e quanto crescemos?<br>
**Dono:** BI · **Página:** Unidades e Metas · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Unidades =
    FILTER ( VALUES ( d_unidade[Unidade] ), NOT ISBLANK ( [% Meta Faturamento] ) )
VAR Total = COUNTROWS ( Unidades )
VAR Bateram = COUNTROWS ( FILTER ( Unidades, [% Meta Faturamento] >= 1 ) ) + 0
VAR Cresc = [% Crescimento Mesmas Unidades Faturamento Faturado]
VAR Parte1 =
    SWITCH (
        TRUE (),
        ISBLANK ( Total ), "Sem meta para este filtro",
        Total = 1, "A unidade está em " & FORMAT ( [% Meta Faturamento], "0.0%" ) & " da meta de Faturamento Faturado",
        Bateram = 0, "Nenhuma das " & Total & " unidades bateu a meta de Faturamento Faturado",
        Bateram & " de " & Total & IF ( Bateram = 1, " unidades bateu a meta", " unidades bateram a meta" ) & " de Faturamento Faturado"
    )
RETURN
    Parte1
        & IF (
            NOT ISBLANK ( Cresc ),
            "; mesmas unidades " & IF ( Cresc >= 0, "cresceram ", "caíram " )
                & FORMAT ( ABS ( Cresc ), "0.0%" )
        )
```

#### Título Crescimento por Unidade (M61)

**O que é:** Título do gráfico: a unidade que menos cresceu em Faturamento Faturado<br>
**Pergunta que responde:** Quem cresce menos?<br>
**Dono:** BI · **Página:** Unidades e Metas · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Unidades =
    FILTER (
        ADDCOLUMNS (
            VALUES ( d_unidade[Unidade] ),
            "@Cresc", [% Crescimento Mesmas Unidades Faturamento Faturado]
        ),
        NOT ISBLANK ( [@Cresc] )
    )
VAR Valor = MINX ( Unidades, [@Cresc] )
VAR Nome = MAXX ( FILTER ( Unidades, [@Cresc] = Valor ), d_unidade[Unidade] )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Valor ), "Sem ano anterior completo para comparar",
        COUNTROWS ( Unidades ) = 1, Nome & ": " & FORMAT ( Valor, "+0.0%;-0.0%" ) & " em Faturamento Faturado",
        Nome & " teve o menor crescimento de Faturamento Faturado: " & FORMAT ( Valor, "+0.0%;-0.0%" )
    )
```

#### Título Pacientes (M62)

**O que é:** Título de Pacientes: atendidos no período e quantos deles são novos<br>
**Pergunta que responde:** Quem atendemos e quantos são novos?<br>
**Dono:** BI · **Página:** Pacientes · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Atendidos = [Pacientes Atendidos]
VAR Novos = [Pacientes Novos]
RETURN
    IF (
        ISBLANK ( Atendidos ),
        "Menos de 10 pacientes neste filtro",
        FORMAT ( Atendidos, "#,0" ) & " Pacientes Atendidos"
            & IF ( NOT ISBLANK ( Novos ), ", dos quais " & FORMAT ( Novos, "#,0" ) & " são Novos" )
    )
```

#### Título Pacientes por Mês (M63)

**O que é:** Título do gráfico: o mês com mais Pacientes Atendidos<br>
**Pergunta que responde:** Quando atendemos mais gente?<br>
**Dono:** BI · **Página:** Pacientes · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Meses =
    FILTER (
        ADDCOLUMNS ( VALUES ( 'Calendário'[Início do Mês] ), "@Qtd", [Pacientes Atendidos] ),
        NOT ISBLANK ( [@Qtd] )
    )
VAR Valor = MAXX ( Meses, [@Qtd] )
VAR Mes = MAXX ( FILTER ( Meses, [@Qtd] = Valor ), 'Calendário'[Início do Mês] )
RETURN
    IF (
        COUNTROWS ( Meses ) > 1,
        "Pico de Pacientes Atendidos em " & FORMAT ( Mes, "mmm/yyyy" ) & ": " & FORMAT ( Valor, "#,0" ),
        "Pacientes Atendidos e Novos no mês"
    )
```

#### Título Faixa Etária (M64)

**O que é:** Título do gráfico: a faixa etária com mais Pacientes Atendidos<br>
**Pergunta que responde:** Que idade tem quem atendemos?<br>
**Dono:** BI · **Página:** Pacientes · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Faixas =
    FILTER (
        ADDCOLUMNS ( VALUES ( f_atendimento[Faixa Etária] ), "@Qtd", [Pacientes Atendidos] ),
        NOT ISBLANK ( [@Qtd] )
    )
VAR Valor = MAXX ( Faixas, [@Qtd] )
VAR Nome = MAXX ( FILTER ( Faixas, [@Qtd] = Valor ), f_atendimento[Faixa Etária] )
RETURN
    IF (
        ISBLANK ( Valor ),
        "Menos de 10 pacientes por faixa etária",
        "A faixa " & Nome & " tem mais atendidos: " & FORMAT ( Valor, "#,0" )
    )
```

#### Cor Faixa Etária (M65)

**O que é:** Laranja na faixa com mais Pacientes Atendidos; cinza nas demais<br>
**Pergunta que responde:** Que idade tem quem atendemos?<br>
**Dono:** BI · **Página:** Pacientes · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Valor = [Pacientes Atendidos]
VAR Extremo = MAXX ( ALLSELECTED ( f_atendimento[Faixa Etária] ), [Pacientes Atendidos] )
RETURN
    IF ( NOT ISBLANK ( Valor ) && Valor = Extremo, "#E07A2E", "#BFC5CD" )
```

#### Título Bairros (M66)

**O que é:** Título da matriz: o bairro que traz mais Pacientes Novos, com a cidade<br>
**Pergunta que responde:** De onde vêm os novos?<br>
**Dono:** BI · **Página:** Pacientes · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Bairros =
    FILTER (
        ADDCOLUMNS (
            SUMMARIZE ( d_paciente, d_paciente[Cidade], d_paciente[Bairro] ),
            "@Novos", [Pacientes Novos]
        ),
        NOT ISBLANK ( [@Novos] )
    )
VAR Valor = MAXX ( Bairros, [@Novos] )
VAR Nome =
    MAXX (
        FILTER ( Bairros, [@Novos] = Valor ),
        d_paciente[Bairro] & " (" & d_paciente[Cidade] & ")"
    )
RETURN
    IF (
        ISBLANK ( Valor ),
        "Menos de 10 Pacientes Novos por bairro",
        Nome & " traz mais Pacientes Novos: " & FORMAT ( Valor, "#,0" )
    )
```

#### Título Laudos (M69)

**O que é:** Título de Laudos: % no prazo, total, Interno e Apoio<br>
**Pergunta que responde:** Os laudos saem no prazo?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Total = [% Laudos no Prazo]
VAR Interno = [% Laudos no Prazo Interno]
VAR Apoio = [% Laudos no Prazo Apoio]
RETURN
    IF (
        ISBLANK ( Total ),
        "Sem laudos suficientes para este filtro",
        FORMAT ( Total, "0.0%" ) & " dos laudos saíram no prazo"
            & IF (
                NOT ISBLANK ( Interno ) && NOT ISBLANK ( Apoio ),
                ": Interno " & FORMAT ( Interno, "0.0%" ) & ", Apoio " & FORMAT ( Apoio, "0.0%" )
            )
    )
```

#### Título Laudos por Mês (M70)

**O que é:** Título do gráfico: em quantos meses o Apoio ficou abaixo do Interno<br>
**Pergunta que responde:** O atraso é nosso ou do parceiro?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Meses =
    FILTER (
        VALUES ( 'Calendário'[Início do Mês] ),
        NOT ISBLANK ( [% Laudos no Prazo Interno] ) && NOT ISBLANK ( [% Laudos no Prazo Apoio] )
    )
VAR Total = COUNTROWS ( Meses )
VAR Abaixo =
    COUNTROWS ( FILTER ( Meses, [% Laudos no Prazo Apoio] < [% Laudos no Prazo Interno] ) ) + 0
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Total ) || Total = 1, "% Laudos no Prazo: Interno x Apoio",
        Abaixo = Total, "Apoio cumpre menos o prazo que o Interno em todos os " & Total & " meses",
        "Apoio cumpre menos o prazo que o Interno em " & Abaixo & " de " & Total & " meses"
    )
```

#### Título Setores (M71)

**O que é:** Título do gráfico: o setor com o menor % Laudos no Prazo<br>
**Pergunta que responde:** Que setor mais atrasa?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Setores =
    FILTER (
        ADDCOLUMNS ( VALUES ( d_procedimento[Setor] ), "@Pct", [% Laudos no Prazo] ),
        NOT ISBLANK ( [@Pct] )
    )
VAR Valor = MINX ( Setores, [@Pct] )
VAR Nome = MAXX ( FILTER ( Setores, [@Pct] = Valor ), d_procedimento[Setor] )
RETURN
    IF (
        ISBLANK ( Valor ),
        "Sem laudos suficientes por setor",
        Nome & " tem o menor % no prazo: " & FORMAT ( Valor, "0.0%" )
    )
```

#### Cor Setor no Prazo (M72)

**O que é:** Laranja no setor com o menor % Laudos no Prazo; cinza nos demais<br>
**Pergunta que responde:** Que setor mais atrasa?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Valor = [% Laudos no Prazo]
VAR Extremo = MINX ( ALLSELECTED ( d_procedimento[Setor] ), [% Laudos no Prazo] )
RETURN
    IF ( NOT ISBLANK ( Valor ) && Valor = Extremo, "#E07A2E", "#BFC5CD" )
```

#### Título Pendentes por Mês (M73)

**O que é:** Título do gráfico: o mês do atendimento com mais Laudos Pendentes<br>
**Pergunta que responde:** Os pendentes são antigos?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Meses =
    FILTER (
        ADDCOLUMNS ( VALUES ( 'Calendário'[Início do Mês] ), "@Qtd", [Laudos Pendentes] ),
        NOT ISBLANK ( [@Qtd] )
    )
VAR Valor = MAXX ( Meses, [@Qtd] )
VAR Mes = MAXX ( FILTER ( Meses, [@Qtd] = Valor ), 'Calendário'[Início do Mês] )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Valor ), "Sem Laudos Pendentes para mostrar neste filtro",
        Valor = [Laudos Pendentes],
            "Os " & FORMAT ( Valor, "#,0" ) & " Laudos Pendentes são de atendimentos de " & FORMAT ( Mes, "mmm/yyyy" ),
        FORMAT ( Valor, "#,0" ) & " de " & FORMAT ( [Laudos Pendentes], "#,0" )
            & " Laudos Pendentes são de atendimentos de " & FORMAT ( Mes, "mmm/yyyy" )
    )
```

#### Título Pendentes por Setor (M74)

**O que é:** Título do gráfico: o setor com mais Laudos Pendentes<br>
**Pergunta que responde:** Onde estão os pendentes?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Setores =
    FILTER (
        ADDCOLUMNS ( VALUES ( d_procedimento[Setor] ), "@Qtd", [Laudos Pendentes] ),
        NOT ISBLANK ( [@Qtd] )
    )
VAR Valor = MAXX ( Setores, [@Qtd] )
VAR Nome = MAXX ( FILTER ( Setores, [@Qtd] = Valor ), d_procedimento[Setor] )
RETURN
    IF (
        ISBLANK ( Valor ),
        "Sem Laudos Pendentes para mostrar neste filtro",
        Nome & " tem mais pendentes: " & FORMAT ( Valor, "#,0" )
    )
```

#### Cor Setor Pendentes (M75)

**O que é:** Laranja no setor com mais Laudos Pendentes; cinza nos demais<br>
**Pergunta que responde:** Onde estão os pendentes?<br>
**Dono:** BI · **Página:** Laudos · **Formato:** texto<br>
**Exceções:** Texto ou cor de visual: não é um número de negócio

```dax
VAR Valor = [Laudos Pendentes]
VAR Extremo = MAXX ( ALLSELECTED ( d_procedimento[Setor] ), [Laudos Pendentes] )
RETURN
    IF ( NOT ISBLANK ( Valor ) && Valor = Extremo, "#E07A2E", "#BFC5CD" )
```

## Comparação de Período

É um grupo de cálculo: cada item se aplica à medida que estiver no visual. Use só com Atendimentos, Faturamento Faturado, Pacientes Atendidos, Pacientes Novos, Ticket Médio, % Meta Faturamento e % Meta Atendimentos. O modelo não impede o uso com outras medidas.

#### Mês Anterior (T01)

**O que é:** O mesmo número no mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Quanto foi no mês passado, até este mesmo dia?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** herda da medida<br>
**Não corte por:** As mesmas da medida selecionada<br>
**Exceções:** Mês aberto: dias 1 a 10/12 contra 1 a 10/11 e contra 1 a 10/12/2025

```dax
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
VAR UmMes = HASONEVALUE ( 'Calendário'[Ano Mês Número] )
RETURN
    IF (
        UmMes,
        CALCULATE ( SELECTEDMEASURE (), DATEADD ( Datas, -1, MONTH ) )
    )
```

#### % vs Mês Anterior (T02)

**O que é:** Variação contra o mês anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Estamos melhor ou pior que no mês passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `0.0%`<br>
**Não corte por:** As mesmas da medida selecionada<br>
**Exceções:** Mês aberto: dias 1 a 10/12 contra 1 a 10/11 e contra 1 a 10/12/2025

```dax
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
VAR UmMes = HASONEVALUE ( 'Calendário'[Ano Mês Número] )
VAR Atual = SELECTEDMEASURE ()
VAR Anterior =
    CALCULATE ( SELECTEDMEASURE (), DATEADD ( Datas, -1, MONTH ) )
RETURN
    IF (
        UmMes && NOT ISBLANK ( Atual ),
        DIVIDE ( Atual - Anterior, Anterior )
    )
```

#### Ano Anterior (T03)

**O que é:** O mesmo número no mesmo período do ano anterior, até o mesmo dia se o mês estiver aberto<br>
**Pergunta que responde:** Quanto foi no mesmo período do ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** herda da medida<br>
**Não corte por:** As mesmas da medida selecionada<br>
**Exceções:** Mês aberto: dias 1 a 10/12 contra 1 a 10/11 e contra 1 a 10/12/2025

```dax
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
RETURN
    CALCULATE ( SELECTEDMEASURE (), DATEADD ( Datas, -1, YEAR ) )
```

#### % vs Ano Anterior (total) (T04)

**O que é:** Variação da empresa inteira contra o mesmo período do ano anterior, incluindo unidades novas<br>
**Pergunta que responde:** Estamos melhor ou pior que no ano passado?<br>
**Dono:** CEO · **Página:** Visão Geral · **Formato:** `0.0%`<br>
**Não corte por:** As mesmas da medida selecionada<br>
**Exceções:** Mês aberto: dias 1 a 10/12 contra 1 a 10/11 e contra 1 a 10/12/2025

```dax
VAR Ultima = [Última Data com Dados]
VAR Datas =
    FILTER ( VALUES ( 'Calendário'[Data] ), 'Calendário'[Data] <= Ultima )
VAR Atual = SELECTEDMEASURE ()
VAR Anterior =
    CALCULATE ( SELECTEDMEASURE (), DATEADD ( Datas, -1, YEAR ) )
RETURN
    IF (
        NOT ISBLANK ( Atual ),
        DIVIDE ( Atual - Anterior, Anterior )
    )
```

## Divergências entre catálogo e modelo

Nenhuma. As 89 linhas do catálogo (81 medidas, 4 colunas calculadas e 4 itens do grupo de cálculo) estão no modelo com o mesmo DAX, e o modelo não tem nada fora do catálogo.
