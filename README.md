# Customer Churn Analysis

Projeto de análise de churn de clientes utilizando Python, SQL, Machine Learning e Power BI. O objetivo é identificar os principais fatores associados ao cancelamento de clientes, construir um modelo preditivo e apresentar os resultados em um dashboard executivo.

## Objetivo do Projeto

O projeto tem como objetivo analisar o comportamento de clientes que cancelaram serviços, identificar padrões de risco e apoiar decisões estratégicas para retenção de clientes.

A análise busca responder perguntas como:

* Qual é a taxa geral de churn?
* Quais perfis de clientes mais cancelam?
* Quais contratos, métodos de pagamento e serviços estão mais associados ao churn?
* Quais clientes apresentam maior risco de cancelamento?
* Como um modelo de Machine Learning pode auxiliar na identificação de clientes críticos?

## Fonte dos Dados

Os dados utilizados neste projeto foram obtidos na plataforma Kaggle e representam informações de clientes, contratos, serviços contratados, cobranças, churn score e status de cancelamento.

Dataset utilizado para fins educacionais e desenvolvimento de portfólio em análise de dados.

## Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* XGBoost
* Jupyter Notebook
* SQL
* SQLite
* DBeaver
* Power BI
* Git e GitHub

## Estrutura do Projeto

```text
Customer Churn Analysis/
│
├── data/
│   ├── churn.csv
│   └── vw_churn_resume.csv
│
├── notebooks/
│   └── analise_churn.ipynb
│
├── sql/
│   └── consultas_churn.sql
│
├── powerbi/
│   └── dashboard_churn.pbix
│
├── images/
│   ├── pagina_1_visao_geral.png
│   ├── pagina_2_predicao.png
│   └── pagina_3_perfil_clientes.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Etapas do Projeto

## 1. Análise Exploratória dos Dados

A primeira etapa do projeto foi realizada em Python, utilizando Pandas para carregamento, exploração e tratamento dos dados.

Foram analisadas variáveis como:

* Tipo de contrato
* Método de pagamento
* Serviço de internet
* Tempo de permanência
* Churn Score
* CLTV
* Status de churn
* Perfil demográfico dos clientes

Durante a análise, foram criadas faixas para facilitar a interpretação dos dados:

* Faixa de permanência
* Faixa de risco baseada no Churn Score

## 2. Análises em SQL

Após a etapa de exploração em Python, os dados foram analisados também em SQL utilizando SQLite no DBeaver.

Foram criadas consultas para responder perguntas de negócio, como:

* Total de clientes
* Clientes ativos e cancelados
* Taxa geral de churn
* Churn por tipo de contrato
* Churn por método de pagamento
* Churn por serviço de internet
* Churn por faixa de permanência
* Receita perdida por churn
* Ranking de clientes com maior risco

Também foi criada uma view para consolidar os dados tratados e facilitar a construção do dashboard.

## 3. Modelagem Preditiva

Foi desenvolvido um modelo de Machine Learning para prever clientes com maior probabilidade de churn.

Modelos avaliados:

* Logistic Regression
* Random Forest
* XGBoost

O modelo apresentou bom desempenho na identificação de clientes com risco de cancelamento.

Principais métricas obtidas:

| Métrica   | Resultado |
| --------- | --------: |
| Accuracy  |       93% |
| Precision |       87% |
| Recall    |       86% |
| F1-Score  |       86% |
| ROC AUC   |     0,978 |

## 4. Principais Fatores de Churn

A análise de importância das variáveis indicou que os principais fatores associados ao churn foram:

| Variável                      | Importância |
| ----------------------------- | ----------: |
| Churn Score                   |      36,95% |
| Faixa Churn Score Crítico     |      17,25% |
| Faixa Churn Score Médio       |       7,29% |
| Tenure Months                 |       5,97% |
| Faixa Churn Score Alto        |       5,17% |
| Contract Two Year             |       3,95% |
| Internet Service Fiber Optic  |       2,92% |
| Dependents Yes                |       2,45% |
| Monthly Charges               |       2,23% |
| Faixa Permanência 49-72 meses |       2,13% |

## 5. Dashboard em Power BI

O dashboard foi desenvolvido no Power BI com foco em análise executiva e tomada de decisão.

Foram criadas três páginas principais:

### Página 1 - Visão Geral do Churn

Esta página apresenta os principais indicadores gerais do negócio:

* Clientes ativos
* Clientes cancelados
* Taxa de churn
* CLTV médio
* Receita perdida
* Total de clientes

Também apresenta os cancelamentos por:

* Tipo de contrato
* Método de pagamento
* Serviço de internet
* Faixa de permanência

![Visão Geral do Churn](images/pagina_1_visao_geral.png)

### Página 2 - Análise de Risco e Predição

Esta página apresenta os resultados relacionados ao modelo preditivo e ao risco de churn.

Indicadores exibidos:

* Clientes críticos
* Churn Score médio
* CLTV médio
* Precisão do modelo
* ROC AUC

Também foram incluídos gráficos de clientes por faixa de risco, cancelamentos por faixa de risco e uma tabela com os clientes de maior risco de churn.

![Análise de Risco e Predição](images/pagina_2_predicao.png)

### Página 3 - Perfil dos Clientes

Esta página apresenta características dos clientes que cancelaram, permitindo entender melhor o perfil associado ao churn.

Foram analisados:

* Gênero
* Senior Citizen
* Partner
* Serviço de internet
* CLTV médio dos cancelados

![Perfil dos Clientes](images/pagina_3_perfil_clientes.png)

## Principais Insights

* A taxa geral de churn encontrada foi de aproximadamente 26,54%.
* Clientes com contrato Month-to-month concentram a maior parte dos cancelamentos.
* Clientes com método de pagamento Electronic Check apresentam maior incidência de churn.
* Clientes com serviço de internet Fiber Optic possuem maior volume de cancelamentos.
* Clientes com menor tempo de permanência, especialmente até 12 meses, concentram grande parte dos cancelamentos.
* O Churn Score demonstrou forte capacidade de segmentar clientes por nível de risco.
* O modelo preditivo alcançou ROC AUC de 0,978, indicando alta capacidade de separação entre clientes ativos e clientes propensos ao churn.

## Recomendações de Negócio

Com base nos resultados obtidos, algumas recomendações estratégicas são:

* Criar campanhas de retenção para clientes com contratos Month-to-month.
* Incentivar a migração para contratos anuais ou de longo prazo.
* Monitorar clientes com Churn Score classificado como Alto ou Crítico.
* Criar ações específicas para clientes com até 12 meses de permanência.
* Avaliar a experiência dos clientes que utilizam Fiber Optic.
* Oferecer benefícios ou condições diferenciadas para clientes com maior mensalidade.
* Monitorar métodos de pagamento associados a maior churn, como Electronic Check.

## Conclusão

Este projeto demonstrou como a combinação de análise exploratória, SQL, Machine Learning e Power BI pode apoiar a identificação de clientes com maior risco de churn.

A análise permitiu compreender os principais fatores associados ao cancelamento, construir um modelo preditivo com bom desempenho e transformar os resultados em um dashboard executivo voltado para tomada de decisão.

O projeto evidencia habilidades em:

* Tratamento e análise de dados
* Criação de consultas SQL
* Modelagem preditiva
* Avaliação de modelos de Machine Learning
* Construção de dashboards em Power BI
* Storytelling com dados
* Comunicação de insights de negócio

## Como Executar o Projeto

1. Clone este repositório:

```bash
git clone https://github.com/jessyenes/customer-churn-analysis.git
```

2. Acesse a pasta do projeto:

```bash
cd customer-churn-analysis
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Abra o notebook:

```bash
jupyter notebook
```

5. Execute o arquivo localizado em:

```text
notebooks/analise_churn.ipynb
```

## Autora

Projeto desenvolvido por Jéssica Rainara de Oliveira.

LinkedIn: https://www.linkedin.com/in/jessica-rainara-248828191/

GitHub: https://github.com/jessyenes
