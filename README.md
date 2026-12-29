# Projetos de Ciência de Dados — EBAC

Projetos desenvolvidos durante a minha formação em Ciência de Dados na **EBAC** (Escola Britânica de Artes Criativas e Tecnologia). O repositório acompanha a evolução do curso: começa em lógica de programação, passa por análise de dados, SQL e Power BI, e chega a modelos de machine learning supervisionados e não supervisionados.

Cada pasta tem um README próprio, com o problema, os resultados, os gráficos e as instruções para executar.

---

## Projetos

| # | Projeto | O que foi feito | Principal resultado |
|---|---|---|---|
| 01 | [Calculadora Simples](01_CalculadoraSimples/) | Lógica de programação, funções e tratamento de erros | Calculadora interativa que valida as entradas do usuário |
| 02 | [Preços e Descontos de Supermercado](02_AnalisedeDadosMercado/) | Estatística descritiva, boxplot e treemap interativo | Só 10,7% dos 1.107 produtos têm desconto, concentrados em congelados e beleza |
| 03 | [Visualização de Dados de E-commerce](03_VisualizacaodeDadosEcommerce/) | Sete tipos de gráfico e análise de correlação | Preço não explica a nota do produto (correlação de -0,03) |
| 04 | [Análise de Churn em Telecom](04_AnaliseChurn/) | Pré-processamento e análise exploratória | Churn de 42,4% no contrato mensal contra 1,5% no de dois anos |
| 05 | [Previsão de Aluguel](05_RegressaoAluguel/) | Regressão linear simples, múltipla e polinomial | Incluir mais variáveis elevou o R² de teste de 0,35 para 0,44 |
| 06 | [Credit Score](06_Credit_Score/) | Naive Bayes e árvore de decisão | Naive Bayes superou a árvore (100% contra 92% de acurácia em um teste de 50 clientes) |
| 07 | [Propensão à Compra de Carros](07_CompraCarros/) | XGBoost e SVM | XGBoost com 91% de acurácia; idade é a variável mais importante |
| 08 | [SQL e Dashboard de E-commerce](08_SQL_Dashboard_Ecommerce/) | Consultas SQL, JOIN e dashboard no Power BI | A escolha do LEFT JOIN evitou esconder quase 19% das vendas |
| 09 | [Doenças Cardiovasculares](09_DoencasCardiovasculares/) | Regressão logística, curva ROC e limite de decisão | AUC de 0,70; ajustar o limite eleva de 63% para 84% os doentes identificados |
| 10 | [Agrupamento de Pinguins](10_KMeans_Pinguins/) | Clusterização com K-Means, cotovelo e silhueta | Recuperou as três espécies em 91,9% dos casos sem conhecer a resposta |
| 11 | [Pontuação de Vinhos](11_PontuacaoVinhos/) | Random Forest multiclasse e ajuste de hiperparâmetros | 61% de acurácia, após identificar que linhas duplicadas inflavam o resultado para 68% |
| 12 | [Segmentação de Clientes de Shopping](12_MarketingShopping/) | K-Means com perfil e estratégia por segmento | Cinco segmentos; quase metade dos clientes de renda alta gasta pouco |
| 13 | [Detecção de Incêndios](13_DeteccaoIncendios/) | Validação cruzada e investigação de vazamento de dados | Os 90% de acurácia não se mantêm em um experimento que o modelo nunca viu |
| 14 | [Previsão de Compra pelo Site](14_PredicaoCompraCliente/) | Regressão logística e Random Forest | Identifica 93% dos compradores frequentes; visitas ao site indicam compra quando se considera a renda |
| 15 | [Titanic: Previsão de Sobrevivência](15_Titanic/) | XGBoost, engenharia de variáveis e submissão no Kaggle | Score de 0,756 no Kaggle, com investigação da diferença para a validação (0,847) |
| 16 | [Dashboard de Vendas de Games](16_DashboardGames/) | Dashboard interativo no Power BI com tema personalizado | Nintendo concentra 63% das vendas dos 101 jogos mais vendidos |

---

## Projetos em destaque
Se você tem pouco tempo, comece por estes quatro:

- **[08 — SQL e Dashboard de E-commerce](08_SQL_Dashboard_Ecommerce/):** o fluxo completo de análise, do banco de dados ao dashboard.
- **[09 — Doenças Cardiovasculares](09_DoencasCardiovasculares/):** modelo de classificação com decisões justificadas pelo contexto do problema.
- **[13 — Detecção de Incêndios](13_DeteccaoIncendios/):** investigação de um resultado bom demais para ser verdade.
- **[04 — Análise de Churn](04_AnaliseChurn/):** tratamento de dados e recomendações de negócio.

**Dashboard do projeto 08, feito no Power BI:**

![Dashboard de e-commerce no Power BI](08_SQL_Dashboard_Ecommerce/images/dashboard.png)

---

## Tecnologias

| Área | Ferramentas |
|---|---|
| Linguagens | Python, SQL |
| Análise de dados | Pandas, NumPy |
| Visualização | Matplotlib, Seaborn, Plotly, Power BI |
| Machine learning | scikit-learn, XGBoost |
| Bancos de dados | SQLite, PostgreSQL |
| Ambiente | Jupyter Notebook |

---

## Como executar

```bash
git clone https://github.com/lumagnani/ebac-data-science-projects.git
cd ebac-data-science-projects
pip install -r requirements.txt
jupyter notebook
```

Abra a pasta `notebook` do projeto desejado e execute as células em ordem. Os dados já estão no repositório, e os notebooks usam caminhos relativos. Nos projetos com notebooks numerados, siga a numeração.

---

## Organização

Os projetos seguem a mesma estrutura, com as pastas que se aplicam a cada um:

```
NN_NomeDoProjeto/
├── README.md      → problema, resultados e como executar
├── data/          → bases de dados
├── images/        → gráficos usados no README
├── notebook/      → notebooks com código, resultados e análises
└── dashboard/     → arquivo do Power BI (projetos 08 e 16)
```

As bases de dados foram fornecidas pela EBAC para fins de estudo, exceto as dos projetos 15 e 16, que são bases públicas do Kaggle.

---

## Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)

Veja também meu portfólio de projetos próprios: [DataSciencePortfolio](https://github.com/lumagnani/DataSciencePortfolio)
