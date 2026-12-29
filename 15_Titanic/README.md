# 🚢 Titanic: Previsão de Sobrevivência

Modelo de classificação que prevê quais passageiros sobreviveram ao naufrágio do Titanic, com submissão na competição [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic), do Kaggle.

Projeto "Duelo de Modelos", desenvolvido no curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. Quais fatores estão mais ligados à sobrevivência?
2. A engenharia de variáveis e o ajuste de hiperparâmetros melhoram o modelo?
3. O desempenho na validação se confirma no Kaggle?

---

## 📊 Principais resultados

**Score no Kaggle: 0,75598** (316 acertos em 418 passageiros).

<img src="images/score_kaggle.png" alt="Score da submissão no Kaggle" width="650">

**Sexo, classe e família foram decisivos.** Entre as mulheres da 1ª classe, 97% sobreviveram; entre os homens da 3ª, 14%. Famílias de 2 a 4 pessoas se saíram melhor do que quem viajava sozinho ou em grupos grandes.

![Sobrevivência por classe, sexo e tamanho da família](images/sobrevivencia.png)

**A variável mais importante foi criada por mim:** o título extraído do nome (Mr, Mrs, Miss, Master).

<img src="images/importancia_variaveis.png" alt="Variáveis mais importantes do XGBoost" width="600">

**A validação cruzada era otimista.** O ajuste de hiperparâmetros parecia elevar a acurácia de 0,823 para 0,847, mas o Kaggle deu 0,756, um pouco abaixo da regra simples "todas as mulheres sobrevivem" (0,766). Por isso, investiguei a diferença:

<img src="images/validacao_x_kaggle.png" alt="Acurácia em cada tipo de avaliação" width="700">

- A nota da busca é a melhor entre 50 combinações. Com validação aninhada, ela cai para 0,823.
- O modelo se ajustou demais ao treino (92,4% de acerto nos dados que já viu).
- Passageiros com o mesmo bilhete em folds diferentes explicam cerca de 1 ponto.
- O restante da diferença não pôde ser explicado com os dados disponíveis.

---

## 🧭 Etapas do projeto

1. **Exploração:** dados faltantes e sobrevivência por classe, sexo e família.
2. **Engenharia de variáveis:** título, tamanho da família, se viajava sozinho e se tinha cabine registrada.
3. **Tratamento de faltantes:** idade preenchida com a mediana por título e classe.
4. **Modelagem:** XGBoost com `RandomizedSearchCV` (50 combinações) e validação cruzada de 5 folds.
5. **Submissão no Kaggle** e investigação da diferença entre a validação e o score.

---

## 🗂️ Base de dados

Dados da competição do Kaggle, na pasta `data/`:

| Arquivo | Conteúdo |
|---|---|
| `train.csv` | 891 passageiros, com a variável alvo `Survived` |
| `test.csv` | 418 passageiros, sem a resposta |
| `submission.csv` | Previsões enviadas ao Kaggle |

O dicionário das colunas está no início do notebook.

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn scikit-learn xgboost==3.1.1 notebook
jupyter notebook notebook/Titanic_XGBoost.ipynb
```

Depois, execute as células em ordem. A versão do XGBoost está fixada porque outras versões podem mudar algumas previsões.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   ├── submission.csv
│   ├── test.csv
│   └── train.csv
├── images/
│   ├── importancia_variaveis.png
│   ├── score_kaggle.png
│   ├── sobrevivencia.png
│   └── validacao_x_kaggle.png
└── notebook/
    └── Titanic_XGBoost.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento e engenharia de variáveis
- **Matplotlib** e **Seaborn** para as visualizações
- **XGBoost** para o modelo
- **scikit-learn** para a busca de hiperparâmetros e a validação cruzada

---

## 💡 Aprendizados

- A melhor nota de uma busca de hiperparâmetros é otimista; a validação aninhada dá uma estimativa mais realista.
- Comparar com uma regra simples mostra quanto o modelo realmente acrescenta.
- Criar variáveis a partir de texto, como o título no nome, pode valer mais do que ajustar o algoritmo.

---

## 🔜 Próximos passos

- Testar modelos mais simples, como árvores rasas e regressão logística.
- Usar a validação por bilhete na busca de hiperparâmetros.
- Fazer uma nova submissão e comparar os scores.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
