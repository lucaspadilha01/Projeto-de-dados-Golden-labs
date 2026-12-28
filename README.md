O Golden Labs é um laboratório de análises clínicas **fictício** do Rio de Janeiro. Ele atende desde o check-up de rotina (hemograma, glicose, colesterol) até exames mais complexos, como os de genética e biologia molecular, que são enviados a um laboratório parceiro.

- **9 unidades:** Centro, Copacabana, Botafogo, Tijuca, Barra da Tijuca, Méier, Campo Grande, Niterói (Icaraí) e a mais nova, **Recreio**, inaugurada em março de 2026.
- **Coleta domiciliar:** uma equipe que vai até a casa do paciente.
- **Cerca de 60 mil atendimentos por ano:** pacientes particulares e de 16 convênios, incluindo o SUS.
- **Mais de 100 exames no catálogo:** cada um com o seu prazo de entrega do laudo.

A intenção deste projeto é desenvolver **um único painel de gestão em Power BI**, em que todo mundo olhe o mesmo número. O painel precisa responder a perguntas de negócios como:

- Quanto faturamos e quanto vamos receber?
- Quantos pacientes atendemos, e quantos são novos?
- Que unidade está batendo a meta?
- Os laudos estão saindo no prazo?

Os detalhes vêm numa reunião, e também de uma base de dados CSV.


| Arquivo | O que tem |
|---|---|
| `f_atendimento.csv` | Cada exame feito em cada atendimento, de jan/2025 até 10/12/2026 |
| `f_meta.csv` | A meta mensal de cada unidade |
| `d_paciente.csv` | Os pacientes (sem nome nem documento) |
| `d_unidade.csv` | As unidades |
| `d_recepcionista.csv` | A equipe de recepção |
| `d_convenio.csv` | Os convênios e planos |
| `d_procedimento.csv` | O catálogo de exames |
| `feriados_rj.csv` | Os feriados do Rio de Janeiro |

Para este Caso iremos trabalhar com Pbip, Git e Github, Claude Code

Segue a estrutura do Projeto

Golden_labs.pbip                    ← o atalho que abre o projeto no Desktop
Golden_labs.SemanticModel/          ← o MODELO SEMÂNTICO (TMDL)
├── definition/
│   ├── database.tmdl
│   ├── model.tmdl                  ← configurações do modelo e lista de tabelas
│   ├── relationships.tmdl          ← todos os relacionamentos
│   ├── expressions.tmdl            ← consultas e parâmetros do Power Query
│   ├── cultures/en-US.tmdl         ← idioma e formatos
│   └── tables/                     ← um arquivo por tabela
│       ├── f_atendimento.tmdl
│       └── d_unidade.tmdl …
├── diagramLayout.json              ← a posição das tabelas no diagrama
└── .pbi/                           ← arquivos locais (cache), ficam fora do Git
Golden_labs.Report/                 ← o RELATÓRIO (JSON, formato PBIR)
├── definition/
│   ├── report.json
│   └── pages/
│       ├── pages.json              ← ordem das páginas e página ativa
│       └── <id da página>/
│           ├── page.json           ← nome, tamanho e configuração da página
│           └── visuals/
│               └── <id do visual>/visual.json   ← um arquivo por visual
└── StaticResources/                ← temas e imagens
