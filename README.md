<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=200&color=0:0D1117,50:102A43,100:0077B6&text=HEALTH%20DATA%20INTELLIGENCE&fontColor=FFFFFF&fontSize=34&fontAlignY=45&desc=PUBLIC%20HEALTH%20%7C%20VACCINATION%20ANALYTICS%20%7C%20BRAZIL&descAlignY=65&descSize=13"/>

<br>

<img src="https://img.shields.io/badge/PROJECT-PUBLIC_HEALTH_ANALYTICS-0077B6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/PYTHON-DATA_ANALYSIS-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/MYSQL-DATABASE-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/POWER_BI-BUSINESS_INTELLIGENCE-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>

<br><br>

**FROM PUBLIC HEALTH DATA TO ACTIONABLE INSIGHTS**

Análise da cobertura vacinal brasileira entre 2015 e 2023, identificando desigualdades regionais, tendências históricas e indicadores de saúde pública.

</div>

---

## `01 / EXECUTIVE SUMMARY`

### Visão geral

Este projeto apresenta uma solução de análise de dados aplicada à saúde pública brasileira, utilizando dados governamentais para investigar a evolução da cobertura vacinal entre 2015 e 2023.

A análise considera diferentes dimensões geográficas e temporais, permitindo comparar o desempenho dos estados e regiões brasileiras, identificar períodos de queda e investigar a relação entre cobertura vacinal e notificações de sarampo.

A solução integra MySQL, Python e Power BI em um fluxo analítico que transforma dados brutos em indicadores, visualizações e informações relevantes para a compreensão dos desafios da imunização no Brasil.

### Project Scope

| Indicador | Descrição |
|:---|:---|
| Domínio | Saúde Pública |
| País | Brasil |
| Período analisado | 2015–2023 |
| Dimensões | Estado, região, vacina e ano |
| Fonte | Dados governamentais brasileiros |
| Processamento | Python e MySQL |
| Visualização | Power BI |
| Gráficos automatizados | 5 categorias principais |
| Dashboard | Interativo |

---

## `02 / TECHNOLOGY STACK`

<div align="center">

<img src="https://skillicons.dev/icons?i=python,mysql,git,github,vscode&theme=dark"/>

<br><br>

<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>

</div>

| Tecnologia | Aplicação |
|---|---|
| Python 3 | Processamento e automação analítica |
| Pandas | Manipulação e tratamento dos dados |
| MySQL | Armazenamento e consultas relacionais |
| Matplotlib | Construção de gráficos |
| Seaborn | Visualização estatística |
| Power BI | Dashboard interativo |
| Excel | Organização e disponibilização dos dados |

---

## `03 / DATA PIPELINE`

<div align="center">

```text
       GOVERNMENT DATA
              │
              ▼
       DATA COLLECTION
              │
              ▼
       DATA PROCESSING
          PYTHON
              │
              ▼
        MYSQL DATABASE
              │
              ▼
    EXPLORATORY DATA ANALYSIS
              │
              ▼
     AUTOMATED VISUALIZATION
              │
              ▼
          POWER BI
              │
              ▼
      PUBLIC HEALTH INSIGHTS
```

</div>

### Etapas do processamento

**01. Data Collection**

Obtenção das bases de dados relacionadas à cobertura vacinal e notificações de doenças.

**02. Data Processing**

Limpeza, tratamento, organização e padronização das informações utilizando Python e Pandas.

**03. Data Storage**

Estruturação dos dados em um banco relacional MySQL, permitindo consultas e cruzamentos analíticos.

**04. Exploratory Data Analysis**

Investigação de tendências históricas, diferenças regionais, desempenho estadual e indicadores de saúde.

**05. Automated Visualization**

Geração automática de gráficos analíticos por meio dos scripts Python.

**06. Business Intelligence**

Construção de um dashboard interativo no Power BI para exploração dos indicadores.

---

## `04 / VACCINATION PERFORMANCE`

### Evolução da cobertura vacinal brasileira

<div align="center">

<img width="100%" src="images/grafico_evolucao_nacional.png"/>

</div>

A análise histórica demonstra uma redução expressiva da cobertura vacinal brasileira durante o período investigado.

| Ano | Cobertura |
|:---:|---:|
| 2015 | 96,0% |
| 2020 | 65,5% |
| 2023 | 71,5% |

**Principal resultado:** entre 2015 e 2023, a cobertura apresentou uma redução de 24,5 pontos percentuais.

---

### Evolução por região

<div align="center">

<img width="100%" src="images/grafico_evolucao_regiao.png"/>

</div>

A análise regional permite identificar diferenças na evolução da imunização ao longo dos anos.

- Norte: apresentou uma das quedas mais expressivas.
- Sul: demonstrou recuperação relativamente superior em 2023.
- Nordeste: permanece entre as regiões que exigem atenção.
- Sudeste e Centro-Oeste: também apresentam desafios para recuperação dos indicadores.

---

### Cobertura vacinal por estado — 2023

<div align="center">

<img width="100%" src="images/grafico_cobertura_estados_2023.png"/>

</div>

Nenhum dos 14 estados analisados atingiu a referência de 95% utilizada na análise.

**Destaques:**

- SP, RS e MG: aproximadamente 78%.
- AM: aproximadamente 64%.
- Todos os estados analisados permaneceram abaixo da referência estabelecida.

---

### Estados com maior redução de cobertura

<div align="center">

<img width="100%" src="images/grafico_queda_estados.png"/>

</div>

| Estado | Variação 2015–2023 |
|---|---:|
| Amazonas | -31,7 pp |
| Mato Grosso | -29,6 pp |
| Pará | -29,4 pp |

A análise evidencia diferenças importantes na evolução da cobertura vacinal entre os estados.

---

## `05 / KEY PUBLIC HEALTH INSIGHTS`

### Principais descobertas

<div align="center">

<table>
<tr>
<td align="center" width="33%">

<strong>96,0%</strong>

<br>

Cobertura em 2015

</td>
<td align="center" width="33%">

<strong>65,5%</strong>

<br>

Cobertura em 2020

</td>
<td align="center" width="33%">

<strong>71,5%</strong>

<br>

Cobertura em 2023

</td>
</tr>
</table>

</div>

**01. Redução da cobertura nacional**

O Brasil apresentou uma queda de 24,5 pontos percentuais entre 2015 e 2023.

**02. Desigualdade regional**

A evolução dos indicadores demonstra que os desafios de imunização não são distribuídos igualmente pelo território brasileiro.

**03. Vulnerabilidade estadual**

Os estados analisados permaneceram abaixo da referência de 95% em 2023.

**04. Recuperação insuficiente**

Apesar de uma melhora após 2020, os indicadores nacionais ainda não retornaram aos níveis observados em 2015.

**05. Importância do monitoramento**

A análise histórica reforça a importância do acompanhamento contínuo dos indicadores de saúde pública.

---

## `06 / MEASLES & VACCINATION ANALYSIS`

### Casos de sarampo versus cobertura vacinal

<div align="center">

<img width="100%" src="images/grafico_sarampo_cobertura.png"/>

</div>

O projeto também investiga a relação entre a cobertura vacinal e os casos notificados de sarampo.

O ano de 2019 apresentou aproximadamente 1.800 casos na base analisada, permitindo investigar a relação entre a redução da imunização e o comportamento das notificações.

**Insight analítico:**

A análise de dispersão permite investigar uma possível associação negativa entre cobertura vacinal e número de casos notificados.

É importante destacar que correlação estatística não comprova causalidade. A interpretação também deve considerar fatores epidemiológicos, populacionais e de vigilância.

---

## `07 / EXECUTIVE DASHBOARD`

### Power BI — Vaccination Intelligence

Dashboard interativo desenvolvido para facilitar a exploração dos indicadores de cobertura vacinal.

**Funcionalidades:**
- Filtros por região.
- Seleção por estado.
- Análise por vacina.
- Filtros temporais.
- Comparação entre regiões.
- Monitoramento dos indicadores.

<div align="center">

### Regional Analysis

**Northeast**

<img width="100%" src="images/Dashboard.png"/>

<br><br>

**Southeast**

<img width="100%" src="images/Dashboard1.png"/>

</div>

---

## `08 / BUSINESS QUESTIONS`

O projeto foi desenvolvido para responder às seguintes perguntas:

| Pergunta | Objetivo analítico |
|---|---|
| Quais estados possuem maior cobertura? | Identificar os melhores indicadores |
| Quais regiões apresentam maior queda? | Investigar desigualdades regionais |
| Como evoluiu a cobertura entre 2015 e 2023? | Analisar tendências históricas |
| Quais estados tiveram as maiores reduções? | Identificar pontos críticos |
| Existe associação entre vacinação e sarampo? | Investigar relações epidemiológicas |
| O Brasil atingiu a referência de 95%? | Avaliar o desempenho nacional |

---

## `09 / DATABASE MODELING`

### Modelagem relacional — MySQL

A estrutura do banco de dados organiza as informações em entidades relacionadas, permitindo consultas e cruzamentos entre indicadores.

```text
          ESTADOS
       ┌──────────────┐
       │ estado_id PK │
       │ nome         │
       │ regiao       │
       └──────┬───────┘
              │
              │ 1:N
              ▼
      COBERTURA_VACINAL
       ┌──────────────────┐
       │ estado_id FK     │
       │ vacina_id FK     │
       │ ano              │
       │ doses_aplicadas  │
       │ cobertura_pct    │
       └────────┬─────────┘
                │
                │ N:1
                ▼
             VACINAS
       ┌────────────────┐
       │ vacina_id PK   │
       │ nome           │
       │ tipo           │
       └────────────────┘


          ESTADOS
              │
              │ 1:N
              ▼
    DOENCAS_NOTIFICADAS
       ┌──────────────────┐
       │ estado_id FK     │
       │ doenca           │
       │ ano              │
       │ casos_notificados│
       └──────────────────┘
```

**Estrutura lógica:**
- Estados: identificação geográfica e regional.
- Vacinas: identificação e classificação dos imunizantes.
- Cobertura vacinal: indicadores de imunização.
- Doenças notificadas: registros epidemiológicos
