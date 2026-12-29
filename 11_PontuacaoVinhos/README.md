# 🍷 Pontuação de Vinhos com Random Forest

Modelo de classificação multiclasse para prever a nota de qualidade de vinhos tintos a partir das suas características químicas, como teor alcoólico, acidez e sulfatos.

Projeto desenvolvido no Módulo 32 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. Quais características químicas estão mais associadas à nota de um vinho?
2. É possível prever a nota só com essas características?
3. Como o desbalanceamento das notas afeta o modelo?
4. Ajustar os hiperparâmetros melhora as previsões?

---

## 📊 Principais resultados

**O modelo acerta a nota exata em 61% dos vinhos,** contra 43% de quem chutasse sempre a nota mais comum. O desempenho é moderado e desigual: funciona para as notas 5 e 6 e falha nas extremas (3, 4 e 8), que têm poucos exemplos.

<img src="images/matriz_confusao.png" alt="Matriz de confusão do Random Forest" width="450">

**As notas são muito desbalanceadas.** As notas 5 e 6 somam 82% da base, e as notas 3, 4 e 8, apenas 5,9%.

![Distribuição das notas dos vinhos](images/distribuicao_notas.png)

**O teor alcoólico é a característica que mais pesa,** mas a nota não depende de um único fator.

![Importância das variáveis](images/importancia_variaveis.png)

**Ajustar o modelo não resolveu o problema dos dados:**

| Modelo | Validação cruzada | Teste | F1 macro (teste) |
|---|---|---|---|
| Random Forest padrão | 57,2% | 61,4% | 0,29 |
| Com random search | 61,1% | 58,8% | 0,27 |
| Com `class_weight='balanced'` | não avaliado | 52,9% | 0,29 |

O random search reduziu o overfitting, mas nenhuma das versões melhorou a previsão das notas raras. O limite está na quantidade de exemplos.

### ⚠️ Linhas duplicadas e vazamento de dados

A base original tem 240 linhas repetidas. Um teste no notebook mostrou que isso inflava o resultado:

| Vinhos do teste | Quantidade | Acurácia |
|---|---|---|
| Com cópia idêntica no treino | 76 | 100% |
| Realmente novos | 244 | 57,8% |
| Teste completo | 320 | 67,8% |

Por isso as duplicatas foram removidas antes da separação entre treino e teste. A acurácia final é menor, mas representa melhor o desempenho em vinhos que o modelo nunca viu.

---

## 🧭 Etapas do projeto

1. **Pré-processamento:** tipos de dados, valores faltantes e análise das duplicatas.
2. **Análise exploratória:** outliers, balanceamento das notas e correlação.
3. **Seleção de variáveis:** as 6 com correlação mais forte com a nota.
4. **Modelagem:** Random Forest, com 80% dos dados para treino e 20% para teste.
5. **Avaliação:** métricas por nota, matriz de confusão e importância das variáveis.
6. **Ajuste:** busca de hiperparâmetros com `RandomizedSearchCV` e teste de pesos por classe.

---

## 🗂️ Base de dados

Arquivo `data/winequality-red.csv`, fornecido pela EBAC, com 1.599 vinhos tintos e 12 colunas:

| Coluna | Descrição |
|---|---|
| `fixed acidity`, `volatile acidity`, `citric acid` | Medidas de acidez |
| `residual sugar` | Açúcar residual |
| `chlorides` | Cloretos |
| `free sulfur dioxide`, `total sulfur dioxide` | Dióxido de enxofre livre e total |
| `density`, `pH` | Densidade e pH |
| `sulphates` | Sulfatos |
| `alcohol` | Teor alcoólico |
| `quality` | Nota do vinho (de 3 a 8 nesta base); variável alvo |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn scikit-learn notebook
jupyter notebook notebook/Random_Forest_Vinhos.ipynb
```

Depois, execute as células em ordem. A busca de hiperparâmetros é a etapa mais demorada.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── winequality-red.csv
├── images/
│   ├── distribuicao_notas.png
│   ├── importancia_variaveis.png
│   └── matriz_confusao.png
└── notebook/
    └── Random_Forest_Vinhos.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento dos dados
- **Matplotlib** e **Seaborn** para as visualizações
- **scikit-learn** para o Random Forest, o random search e as métricas

---

## 💡 Aprendizados

- Linhas duplicadas entre treino e teste causam vazamento de dados e inflam a acurácia.
- Em classes desbalanceadas, a acurácia esconde o desempenho nas classes raras.
- Comparar com um chute simples mostra quanto o modelo realmente aprendeu.
- Ajustar hiperparâmetros não compensa a falta de exemplos.

---

## 🔜 Próximos passos

- Agrupar as notas em faixas (baixa, média e alta).
- Tratar a nota como número, com um modelo de regressão, para aproveitar a ordem entre elas.
- Comparar com XGBoost.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
