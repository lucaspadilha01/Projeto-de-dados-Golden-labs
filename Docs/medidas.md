# Dicionário de medidas

> Gerado pela skill `documentacao-modelo` em 2026-12-30, a partir do commit `5e471f9`. Não edite à mão: gere de novo.

O texto vem de `Silver/catalogo-de-medidas.csv` e o DAX vem do TMDL, que é o que roda de verdade. As medidas ficam na tabela `_Medidas`, nas mesmas pastas usadas aqui.

O modelo não soma colunas sozinho: use sempre as medidas.

| Pasta | Medidas |
|---|---|
| Volume | Atendimentos, Exames Realizados |
| Faturamento | Faturamento Faturado, Faturamento Recebido, Ticket Médio, Taxas no Faturamento Faturado, % Taxas no Faturamento Faturado, % SUS no Faturamento Faturado, Faturamento Recebido Previsto |
| Pacientes | Pacientes Atendidos, Pacientes Cadastrados, Pacientes Novos |
| Metas | Meta Faturamento, Meta Atendimentos, Meta Faturamento Proporcional, Meta Atendimentos Proporcional, % Meta Faturamento, % Meta Atendimentos |
| Laudos | Laudos Liberados, Laudos Liberados no Prazo, Laudos Pendentes, % Laudos no Prazo |
| Crescimento | Faturamento Faturado Mesmas Unidades, Faturamento Faturado Mesmas Unidades Ano Anterior, % Crescimento Mesmas Unidades Faturamento Faturado, Atendimentos Mesmas Unidades, Atendimentos Mesmas Unidades Ano Anterior, % Crescimento Mesmas Unidades Atendimentos, Exames Realizados Mesmas Unidades, Exames Realizados Mesmas Unidades Ano Anterior, % Crescimento Mesmas Unidades Exames Realizados, Situação da Unidade, % Crescimento Total Faturamento Faturado |
| Auxiliar | Última Data com Dados |
| Comparação | % vs Mês Anterior Faturamento Faturado, % vs Mês Anterior Atendimentos, % vs Mês Anterior Ticket Médio, % vs Mês Anterior Pacientes Atendidos, % vs Mês Anterior Pacientes Novos, % vs Mês Anterior % Meta Faturamento, % vs Mês Anterior % Meta Atendimentos, % vs Ano Anterior (total) Faturamento Faturado, % vs Ano Anterior (total) Atendimentos, % vs Ano Anterior (total) Ticket Médio, % vs Ano Anterior (total) Pacientes Atendidos, % vs Ano Anterior (total) Pacientes Novos, % vs Ano Anterior (total) % Meta Faturamento, % vs Ano Anterior (total) % Meta Atendimentos |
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

Nenhuma. As 56 linhas do catálogo estão no modelo com o mesmo DAX, e o modelo não tem nada fora do catálogo.
