# Golden Labs: painel de gestão em Power BI

Painel de gestão único para o **Golden Labs**, um laboratório de análises clínicas **fictício** do Rio de Janeiro. O objetivo é que a diretoria olhe sempre o mesmo número e pare de discutir qual planilha está certa.

O projeto usa Power BI no formato PBIP, com versionamento em Git e GitHub e apoio do Claude Code.

## Sumário

- [O negócio](#o-negócio)
- [Situação do projeto](#situação-do-projeto)
- [Números de confiança](#números-de-confiança)
- [Documentação](#documentação)
- [Como abrir o projeto](#como-abrir-o-projeto)
- [Dados](#dados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Pendências](#pendências)
- [Fora do escopo](#fora-do-escopo)

## O negócio

- **9 unidades:** Centro, Copacabana, Botafogo, Tijuca, Barra da Tijuca, Méier, Campo Grande, Niterói (Icaraí) e **Recreio**, inaugurada em março de 2026.
- **Coleta domiciliar:** uma equipe que vai até a casa do paciente.
- **Cerca de 60 mil atendimentos por ano**, de pacientes particulares e de 16 convênios, incluindo o SUS.

O painel responde a perguntas como:

- Quanto faturamos e quanto vamos receber?
- Quantos pacientes atendemos, e quantos são novos?
- Que unidade está batendo a meta?
- Os laudos estão saindo no prazo?

## Situação do projeto

O modelo semântico, as medidas e o tema estão prontos. As páginas estão em construção:

| Página | Para quem | Situação |
|---|---|---|
| Visão Geral | CEO | Montada, em validação |
| Financeiro | CFO (só diretoria) | Montada, em validação |
| Unidades e Metas | Diretoria e gerentes | Montada, em validação |
| Pacientes | Diretoria e marketing | Montada, em validação |
| Laudos | Diretoria e operação | Montada, em validação |

## Números de confiança

- **Critério de aceite:** Faturamento Faturado de 2025 = **R$ 4.237.874,85**, o fechamento contábil da CFO. O modelo bate com esse valor, como registra a [auditoria de 30/12/2026](<Silver/auditoria/2026-12-30 auditoria.md>).
- **Período dos dados:** 02/01/2025 a 10/12/2026. Dezembro de 2026 está incompleto.

## Documentação

| Documento | O que tem |
|---|---|
| [Visão geral da documentação](Docs/README.md) | Ponto de partida e índice |
| [Modelo](Docs/modelo.md) | Diagrama, tabelas, relacionamentos e colunas calculadas |
| [Medidas](Docs/medidas.md) | O que cada medida significa, quando não usar e o DAX |
| [Relatório](Docs/relatorio.md) | As páginas: o que existe e o que falta |
| [Ata da reunião](<Silver/2026-12-14 Reunião diretoria - painel de gestão - ata.md>) | Definições e decisões da diretoria |
| [Catálogo de medidas](Silver/catalogo-de-medidas.csv) | Fonte da verdade das medidas |
| [Regras do projeto](CLAUDE.md) | Regras de negócio, arquitetura e convenções |

## Como abrir o projeto

Você precisa do Power BI Desktop e do Git, no Windows.

1. Clone o repositório:

   ```bash
   git clone https://github.com/lucaspadilha01/Projeto-de-dados-Golden-labs.git
   ```

2. Abra `Golden_labs.pbip` no Power BI Desktop.
3. Em **Transformar dados → Editar parâmetros**, troque `Pasta_Dataset` pelo caminho completo da pasta `02.Dataset` no seu computador, com a barra `\` no final.
4. Clique em **Atualizar**.
5. Confira o critério de aceite: Faturamento Faturado de 2025 = R$ 4.237.874,85.

> [!IMPORTANT]
> Feche o Power BI Desktop antes de editar os arquivos do projeto. Ao salvar, ele sobrescreve o que foi mudado por fora.

## Dados

Os arquivos ficam em `02.Dataset/`.

| Arquivo | O que tem |
|---|---|
| `f_atendimento.csv` | Cada item (exame ou taxa) de cada atendimento |
| `f_meta.csv` | A meta mensal de cada unidade |
| `d_paciente.csv` | Os pacientes (sem nome nem documento) |
| `d_unidade.csv` | As unidades |
| `d_recepcionista.csv` | A equipe de recepção |
| `d_convenio.csv` | Os convênios e planos |
| `d_procedimento.csv` | O catálogo de exames e taxas |
| `feriados_rj.csv` | Os feriados do Rio de Janeiro |

**Privacidade (LGPD):** a regra do projeto é mostrar só dados agregados, com no mínimo 10 pacientes por grupo.

## Estrutura do repositório

```text
.
├── Golden_labs.pbip              # abre o projeto no Power BI Desktop
├── Golden_labs.SemanticModel/    # modelo semântico (TMDL)
│   └── definition/
│       ├── model.tmdl            # configurações e lista de tabelas
│       ├── relationships.tmdl    # relacionamentos
│       ├── expressions.tmdl      # parâmetros e consultas
│       └── tables/               # um arquivo por tabela
├── Golden_labs.Report/           # relatório (PBIR)
│   ├── definition/
│   │   ├── report.json           # configurações e tema
│   │   └── pages/                # uma pasta por página, um arquivo por visual
│   └── StaticResources/          # temas
├── 02.Dataset/                   # dados em CSV
├── Bronze/                       # transcrição da reunião
├── Silver/                       # ata, bus matrix, catálogo e auditoria
├── Docs/                         # documentação gerada a partir do projeto
├── _brief/                       # plano aprovado das páginas
├── .claude/skills/               # instruções de trabalho do Claude Code
├── CLAUDE.md                     # regras do projeto
└── AGENTS.md                     # aponta para o CLAUDE.md
```

## Pendências

- Conferir as cinco páginas com as áreas.
- Conferir à mão uma amostra do % Laudos no Prazo, que é critério de aceite.
- Confirmar com a CFO se as medidas de faturamento, atendimentos e exames também devem ficar vazias em grupos com menos de 10 pacientes. Hoje, só as de pacientes e de laudos ficam.
- Definir quem responde pela meta da Coleta Domiciliar.

## Fora do escopo

- Bot de WhatsApp (fase 2)
- Acesso por unidade para os gerentes (segunda entrega)
- Glosa, atraso de operadora e baixa real: o Faturamento Recebido é previsão pelo contrato
