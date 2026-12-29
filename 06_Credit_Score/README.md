# 💳 Credit Score: Classificação de Clientes

Projeto completo de classificação para prever se um cliente tem score de crédito alto, da preparação dos dados à comparação de dois algoritmos: **Naive Bayes** e **Árvore de Decisão**.

Projeto desenvolvido nos módulos 17, 20 e 21 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Problema

O credit score representa a credibilidade de uma pessoa para cumprir obrigações financeiras. Prever esse score ajuda instituições financeiras a decidir sobre a concessão de crédito e a reduzir o risco de inadimplência.

A base original classifica os clientes em três níveis (`Low`, `Average` e `High`). Neste projeto o problema foi simplificado para uma classificação binária:

- **1** = score alto (`High`)
- **0** = score médio ou baixo (`Average` ou `Low`)

---

## 📊 Principais resultados

| Modelo | Acurácia treino | Acurácia teste | Recall macro teste |
|---|---|---|---|
| **Naive Bayes** | 99,4% | **100%** | 100% |
| Árvore de decisão (10 variáveis) | 100% | 92% | 91,3% |
| Árvore de decisão (2 variáveis) | 99,4% | 92% | 91,3% |

**O Naive Bayes teve o melhor desempenho,** sem queda entre treino e teste. A árvore de decisão acertou 92% no teste, com sinal de overfitting.

![Matrizes de confusão dos dois modelos](images/comparacao_matrizes_confusao.png)

**O tipo de moradia domina a previsão.** Dos clientes com casa própria, 98% têm score alto; entre os que moram de aluguel, apenas 8%. Na árvore de decisão, essa variável responde por 95% da importância.

<img src="images/score_por_moradia.png" alt="Score de crédito por tipo de moradia" width="520">

**Por que a árvore erra mais.** Ela se apoia quase só no tipo de moradia e erra os clientes que fogem da regra, como quem mora de aluguel e tem renda alta. O Naive Bayes combina todas as variáveis e acertou esses casos.

![Árvore de decisão](images/arvore_decisao.png)

**Menos variáveis, mesmo resultado.** Uma árvore com apenas 2 variáveis teve o mesmo acerto no teste que a árvore completa, com metade da profundidade.

### ⚠️ Como ler esses números

Acurácias perto de 100% pedem cautela. Neste projeto elas se explicam por três fatores, todos discutidos nos notebooks:

- A base tem um padrão muito forte (correlação de -0,92 entre morar de aluguel e ter score alto).
- A base é pequena: 164 clientes, com 50 no teste. A diferença entre os modelos é de 4 clientes.
- Há 45 linhas repetidas na base original, e perfis iguais podem aparecer no treino e no teste.

Os modelos funcionam muito bem nesta base, mas os resultados precisariam ser confirmados com mais dados antes de um uso real.

---

## 🧭 Etapas do projeto

### Parte 1 — `01_Processamento_Dados.ipynb`

- **Tratamento:** conversão da renda de texto para número e preenchimento da idade faltante (20,7%) com a mediana.
- **Análise exploratória:** análise univariada, verificação de outliers e oito perguntas de análise bivariada.
- **Correlação:** identificação das variáveis mais associadas ao score.
- **Preparação:** One Hot Encoding das variáveis categóricas e divisão em treino (70%) e teste (30%).
- **Balanceamento:** oversampling aplicado apenas na base de treino.

### Parte 2 — `02_Naive_Bayes.ipynb`

- Treinamento do `GaussianNB` e avaliação em treino e teste com acurácia, recall e matriz de confusão.

### Parte 3 — `03_Arvore_Decisao.ipynb`

- Treinamento da árvore com critério Gini, avaliação e análise dos erros.
- Visualização da árvore e importância das variáveis.
- Modelo simplificado com as 2 variáveis principais.
- Comparação com o Naive Bayes.

---

## 🗂️ Base de dados

| Arquivo | Descrição |
|---|---|
| `data/credit_score.csv` | Base original fornecida pela EBAC (164 clientes, 8 colunas) |
| `data/X_train.csv`, `data/y_train.csv` | Base de treino balanceada (162 linhas), gerada pela Parte 1 |
| `data/X_test.csv`, `data/y_test.csv` | Base de teste (50 linhas), gerada pela Parte 1 |

Variáveis originais: idade, gênero, renda, escolaridade, estado civil, número de filhos, tipo de moradia e score de crédito.

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn scikit-learn notebook
jupyter notebook
```

Abra a pasta `notebook` e execute os três notebooks **em ordem**, porque o primeiro gera as bases de treino e teste usadas pelos outros dois:

1. `01_Processamento_Dados.ipynb`
2. `02_Naive_Bayes.ipynb`
3. `03_Arvore_Decisao.ipynb`

Os notebooks leem os dados por caminho relativo (`../data/`), então basta manter a estrutura de pastas abaixo.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   ├── credit_score.csv
│   ├── X_train.csv
│   ├── y_train.csv
│   ├── X_test.csv
│   └── y_test.csv
├── images/
│   ├── arvore_decisao.png
│   ├── comparacao_matrizes_confusao.png
│   ├── matriz_correlacao.png
│   └── score_por_moradia.png
└── notebook/
    ├── 01_Processamento_Dados.ipynb
    ├── 02_Naive_Bayes.ipynb
    └── 03_Arvore_Decisao.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento e análise dos dados
- **Matplotlib** e **Seaborn** para as visualizações
- **scikit-learn** para os modelos (`GaussianNB`, `DecisionTreeClassifier`), o balanceamento (`resample`) e as métricas

---

## 💡 Aprendizados

- O balanceamento deve ser feito só na base de treino, para que o teste represente a proporção real das classes.
- Comparar treino e teste é o que revela o overfitting: a árvore com 100% no treino não era o melhor modelo.
- Olhar quais registros o modelo erra ensina mais do que olhar só a acurácia.
- Resultados muito altos precisam ser investigados antes de comemorados: tamanho da base, registros repetidos e variáveis dominantes mudam a leitura do número.
- Um modelo mais simples com o mesmo desempenho é preferível, por ser mais fácil de explicar.

---

## 🔜 Próximos passos

- Usar validação cruzada, para uma estimativa mais confiável em uma base tão pequena.
- Remover as linhas repetidas antes da divisão em treino e teste e comparar os resultados.
- Testar a classificação com as três classes originais (`Low`, `Average` e `High`).
- Limitar a profundidade da árvore para reduzir o overfitting.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
