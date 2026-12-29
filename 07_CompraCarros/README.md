# 🚗 Propensão à Compra de Carros: XGBoost e SVM

Modelos de classificação para prever se um cliente vai comprar um carro, a partir de gênero, idade e salário anual, em uma base de 1.000 clientes. O projeto compara dois algoritmos: **XGBoost** e **SVM**.

Projeto desenvolvido nos módulos 39 e 40 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. É possível prever a compra com base em gênero, idade e salário?
2. Quais variáveis mais pesam na previsão?
3. No SVM, o kernel linear ou o polinomial funciona melhor?
4. Qual algoritmo tem as melhores previsões?

---

## 📊 Principais resultados

**Quem compra são os clientes mais velhos ou de salário alto.** Entre os clientes com mais de 45 anos, 85% compraram; entre os mais jovens com salário acima de 100 mil, 84%. No restante da base, apenas 8%. A fronteira entre os grupos tem formato de "L", e não de uma linha reta, o que explica o desempenho de cada modelo.

![Distribuição da variável alvo e relação entre idade, salário e compra](images/visao_geral_dados.png)

**Comparação dos modelos no teste (200 clientes):**

| Modelo | Acurácia treino | Acurácia teste | Recall dos compradores |
|---|---|---|---|
| SVM (kernel linear) | 82,6% | 85,5% | 76,2% |
| SVM (kernel poly) | 84,2% | 87,5% | 76,2% |
| **XGBoost** | 96,0% | **91,0%** | 88,8% |
| SVM (kernel RBF), teste extra | 89,9% | 92,0% | 92,5% |

![Acurácia no teste por modelo](images/comparacao_modelos.png)

- **O XGBoost superou os dois SVMs do exercício,** principalmente em encontrar os compradores (recall de 89% contra 76%). Por ser baseado em árvores, ele separa os dados com cortes de idade e de salário, o que se encaixa no formato da fronteira.
- **No SVM, a escolha do kernel muda tudo.** Os kernels linear e polinomial ficaram limitados. Em um teste extra, o kernel RBF chegou a 92%, no mesmo nível do XGBoost.
- **Idade é a variável mais importante** (57%), seguida do salário (34%). O gênero quase não contribui.
- **O XGBoost tem overfitting leve:** 96% no treino contra 91% no teste.

<img src="images/importancia_variaveis.png" alt="Importância das variáveis no XGBoost" width="560">

<img src="images/matriz_confusao_xgboost.png" alt="Matriz de confusão do XGBoost" width="400">

---

## 🧭 Etapas do projeto

### Parte 1 — `01_XGBoost.ipynb`

- **Preparação:** verificação de tipos e dados faltantes, remoção do ID e codificação do gênero com `LabelEncoder`.
- **Análise:** distribuição da variável alvo, dispersão de idade e salário e matriz de correlação.
- **Modelagem:** `XGBClassifier` com 200 árvores, profundidade máxima 4 e taxa de aprendizado 0,1.
- **Avaliação:** probabilidades, acurácia em treino e teste, relatório de classificação e matriz de confusão.
- **Interpretação:** importância das variáveis, comparada com a correlação.

### Parte 2 — `02_SVM.ipynb`

- **Preparação:** mesma divisão de treino e teste da Parte 1, com padronização das variáveis (`StandardScaler`).
- **Modelagem:** SVM com kernel linear e com kernel polinomial.
- **Comparação:** os dois kernels entre si e com o XGBoost, treinado nos mesmos dados, mais um teste extra com kernel RBF.

---

## 🗂️ Base de dados

Arquivo `data/CARRO_CLIENTES.csv`, fornecido pela EBAC, com 1.000 clientes e 5 colunas:

| Coluna | Descrição |
|---|---|
| `User ID` | Identificador do cliente (removido antes da modelagem) |
| `Gender` | Gênero |
| `Age` | Idade |
| `AnnualSalary` | Salário anual |
| `Purchased` | Se o cliente comprou o carro (1) ou não (0); variável alvo |

A base não tem dados faltantes, e 40% dos clientes compraram o carro.

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn scikit-learn xgboost notebook
jupyter notebook
```

Abra a pasta `notebook` e execute as células em ordem (**Kernel → Restart & Run All**). Os dois notebooks são independentes e leem os dados pelo caminho relativo `../data/CARRO_CLIENTES.csv`.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── CARRO_CLIENTES.csv
├── images/
│   ├── comparacao_modelos.png
│   ├── importancia_variaveis.png
│   ├── matriz_confusao_xgboost.png
│   └── visao_geral_dados.png
└── notebook/
    ├── 01_XGBoost.ipynb
    └── 02_SVM.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para manipulação dos dados
- **Matplotlib** e **Seaborn** para as visualizações
- **XGBoost** (`XGBClassifier`)
- **scikit-learn** para o SVM (`SVC`), a padronização, a divisão dos dados e as métricas

---

## 💡 Aprendizados

- Olhar os dados antes de modelar ajuda a prever quais algoritmos vão funcionar: o formato da fronteira entre as classes já indicava que um modelo linear teria dificuldade.
- O SVM precisa de dados padronizados; modelos baseados em árvores, como o XGBoost, não.
- A correlação mede só relações lineares, e por isso subestimou o peso do salário.
- Comparar treino e teste mostra tanto o overfitting (XGBoost) quanto o modelo simples demais (SVM linear).
- Antes de concluir que um algoritmo é pior, vale testar outras configurações: o SVM mudou de patamar com outro kernel.

---

## 🔜 Próximos passos

- Ajustar os hiperparâmetros com validação cruzada (`GridSearchCV`).
- Reduzir o overfitting do XGBoost com menos árvores ou árvores mais rasas.
- Ajustar o limite de decisão de acordo com o custo de cada tipo de erro para o negócio.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
