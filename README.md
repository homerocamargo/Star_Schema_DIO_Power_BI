# Star Schema - Análise de Professores

Projeto desenvolvido como atividade prática de Power BI da DIO.

## Objetivo

Criar um modelo dimensional no formato **Star Schema**, tendo o professor como objeto principal de análise.

O modelo permite analisar as ministrações realizadas pelos professores considerando diferentes dimensões, como departamento, disciplina, curso e período.

## Modelo Dimensional

O projeto possui uma tabela fato e cinco tabelas dimensão:

### Tabela Fato

- **FATO_MINISTRACAO**

### Tabelas Dimensão

- **DIM_PROFESSOR**
- **DIM_DEPARTAMENTO**
- **DIM_DISCIPLINA**
- **DIM_CURSO**
- **DIM_DATA**

### Granularidade

Cada registro da `FATO_MINISTRACAO` representa uma **ministração de uma disciplina por um professor em uma determinada data**.

## Estrutura do Star Schema

![Modelo Star Schema](imagens/ModeloStarSchemaP.png)

## Relatório Power BI

O relatório apresenta indicadores e análises relacionadas às ministrações dos professores.

Principais indicadores:

- Total de Professores
- Total de Ministrações
- Carga Horária Total

Principais análises:

- Ministrações por Professor
- Ministrações por Departamento
- Ministrações por Curso
- Análise por período/ano

![Dashboard Power BI](imagens/DashboardStarSchemaP.png)

## Medidas DAX


### Total de Ministrações

```DAX
Total de Ministrações =
COUNTROWS(FATO_MINISTRACAO)
```

### Total de Professores

```DAX
Total de Professores =
DISTINCTCOUNT(FATO_MINISTRACAO[sk_professor])
```

### Carga Horária Total

```DAX
Carga Horária Total =
SUM(FATO_MINISTRACAO[carga_horaria])
```

## Ferramentas utilizadas:

- Power BI Desktop
- Power Query
- DAX
- GitHub

## Estrutura do projeto
````
dio-powerbi-star-schema-professores/
│
├── README.md
│
├── imagens/
│   ├── modelo-star-schema.png
│   └── dashboard.png
│
└── powerbi/
    └── Projeto_Star_Schema_Professores.pbix
````
## Observações

Os dados utilizados no projeto são dados simulados para fins acadêmicos e de demonstração da modelagem dimensional.
