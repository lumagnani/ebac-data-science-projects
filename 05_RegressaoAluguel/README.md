# 🏠 Previsão de Aluguel com Regressão

Modelos de regressão para prever o valor do aluguel de apartamentos a partir das características do imóvel, em uma base com 7.203 anúncios. O projeto compara regressão linear simples, regressão múltipla e regressão polinomial.

Projeto desenvolvido nos módulos 18 (Regressão Linear) e 34 (Regressão: Conceitos Avançados) do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. Quanto do valor do aluguel a metragem sozinha consegue explicar?
2. Incluir as outras características do imóvel melhora a previsão?
3. Uma curva (regressão polinomial) descreve os dados melhor do que uma reta?
4. Aumentar o grau do polinômio melhora o modelo?

---

## 📊 Principais resultados

### Parte 1 — Regressão linear (aluguéis de até R$ 5.975)

| Modelo | R² treino | R² teste | Erro médio (MAE) |
|---|---|---|---|
| Regressão simples (metragem) | 0,338 | 0,350 | R$ 692 |
| Regressão múltipla (6 variáveis) | 0,417 | 0,436 | R$ 631 |

**A regressão múltipla é melhor,** porque condomínio e número de vagas trazem informação sobre o padrão do imóvel que a metragem sozinha não captura. Os dois modelos têm desempenho parecido em treino e teste, sem overfitting, mas explicam menos da metade da variação do aluguel.

<img src="images/real_x_previsto_multipla.png" alt="Valor real x valor previsto na regressão múltipla" width="480">

O modelo tende a superestimar os aluguéis baratos e subestimar os caros. Faltam variáveis importantes que não estão na base, como a localização.

<img src="images/matriz_correlacao.png" alt="Matriz de correlação" width="600">

### Parte 2 — Regressão polinomial (base completa)

| Grau do polinômio | R² treino | R² teste | Erro médio (MAE) |
|---|---|---|---|
| 1 (reta) | 0,521 | 0,570 | R$ 1.212 |
| 2 | 0,530 | 0,571 | R$ 1.225 |
| 4 | 0,547 | 0,559 | R$ 1.194 |

**Aumentar o grau do polinômio praticamente não melhora o modelo.** A curva de grau 2 tem resultado quase igual ao da reta, e a de grau 4 passa a oscilar nas metragens altas, onde há poucos imóveis, chegando a prever aluguel menor para imóveis maiores.

![Comparação das curvas ajustadas](images/comparacao_curvas_polinomiais.png)

**Conclusão geral:** o que melhora a previsão é incluir mais variáveis, e não mais potências da mesma variável.

Os resultados das duas partes não são diretamente comparáveis: a Parte 1 remove os aluguéis acima de R$ 5.975 (outliers) e a Parte 2 usa a base completa, como na aula.

---

## 🧭 Etapas do projeto

### Parte 1 — `01_Regressao_Linear.ipynb`

- **Pré-processamento:** verificação de tipos, valores faltantes e duplicados.
- **Outliers:** remoção dos aluguéis acima do limite do IQR (749 imóveis, 10,4% da base).
- **Análise bivariada:** relação do aluguel com metragem, condomínio, vagas e quartos.
- **Correlação:** identificação das variáveis mais relevantes e da multicolinearidade entre banheiros e suítes.
- **Modelagem:** regressão simples e múltipla, com separação em treino (80%) e teste (20%).

### Parte 2 — `02_Regressao_Polinomial.ipynb`

- **Escolha da variável:** metragem, a de maior correlação com o aluguel.
- **Transformação:** `PolynomialFeatures` com grau 2 e grau 4, seguida de padronização.
- **Avaliação:** R², MAE e RMSE em treino e teste, com comparação contra uma reta.
- **Conceitos:** explicação de Ridge, Lasso e Elastic Net.

---

## 🗂️ Base de dados

Arquivo `data/aluguel.csv`, fornecido pela EBAC, com 7.203 imóveis e 7 colunas:

| Coluna | Descrição |
|---|---|
| `Valor_Aluguel` | Valor do aluguel (variável alvo) |
| `Valor_Condominio` | Valor do condomínio |
| `Metragem` | Metragem do apartamento |
| `N_Quartos` | Número de quartos |
| `N_banheiros` | Número de banheiros |
| `N_Suites` | Número de suítes |
| `N_Vagas` | Número de vagas de garagem |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
jupyter notebook
```

Abra a pasta `notebook` e execute as células em ordem (**Kernel → Restart & Run All**). Os dois notebooks são independentes e leem os dados pelo caminho relativo `../data/aluguel.csv`.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── aluguel.csv
├── images/
│   ├── comparacao_curvas_polinomiais.png
│   ├── matriz_correlacao.png
│   └── real_x_previsto_multipla.png
└── notebook/
    ├── 01_Regressao_Linear.ipynb
    └── 02_Regressao_Polinomial.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** e **NumPy** para manipulação dos dados
- **Matplotlib** e **Seaborn** para as visualizações
- **scikit-learn** para os modelos (`LinearRegression`, `PolynomialFeatures`, `StandardScaler`) e as métricas

---

## 💡 Aprendizados

- Separar treino e teste é o que permite saber se o modelo generaliza ou apenas decorou os dados.
- R² parecido em treino e teste indica ausência de overfitting, mas não garante que o modelo seja bom.
- Um modelo mais complexo precisa ser comparado com um mais simples: sem a reta como referência, o polinômio pareceria melhor do que é.
- Polinômios de grau alto ficam instáveis onde há poucos dados.
- Padronizar as variáveis antes de uma regressão polinomial evita instabilidade numérica.
- Remover outliers muda o alcance do modelo: ele passa a valer só para a faixa de valores que ficou na base.

---

## 🔜 Próximos passos

- Testar regularização (Ridge e Lasso) na regressão múltipla.
- Incluir variáveis de localização, se disponíveis.
- Avaliar modelos não lineares, como árvores de decisão.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
