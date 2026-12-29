# ❤️ Previsão de Doenças Cardiovasculares com Regressão Logística

Modelo de classificação para indicar se um paciente tem propensão a doenças cardiovasculares, a partir de idade, medidas corporais, exames e hábitos, em uma base com dados reais de 10.000 pacientes.

Projeto desenvolvido no Módulo 27 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. Quais características dos pacientes estão mais associadas à doença cardiovascular?
2. É possível prever a doença com as informações disponíveis?
3. Como o modelo deve ser usado, considerando que em saúde os erros têm custos diferentes?

---

## 📊 Principais resultados

**Colesterol, glicose e sedentarismo aumentam a proporção de pacientes com doença.** O colesterol tem o padrão mais forte: a taxa de doença sobe de 45% com colesterol normal para 78% com colesterol muito acima do normal.

![Taxa de doença cardiovascular por colesterol, glicose e atividade física](images/taxa_doenca_por_fator.png)

**O modelo tem desempenho moderado e estável.**

| Métrica | Treino | Teste |
|---|---|---|
| Acurácia | 63,2% | 64,3% |
| AUC | | 0,70 |

Os resultados de treino e teste são praticamente iguais, sem sinal de overfitting. O AUC de 0,70 indica que o modelo captura um padrão real, mas com poder de discriminação limitado.

<img src="images/curva_roc.png" alt="Curva ROC" width="480">

**Colesterol, idade e peso são os fatores que mais pesam no modelo.** Cada desvio padrão a mais em cada um deles aumenta a chance de doença em 51%, 50% e 43%, respectivamente.

<img src="images/coeficientes_modelo.png" alt="Coeficientes da regressão logística" width="620">

Os coeficientes descrevem associações nesta base, e não relações de causa e efeito. O notebook discute dois casos que pedem cuidado: a glicose, que aparece com sinal negativo por ser correlacionada com o colesterol, e o tabagismo, com efeito praticamente nulo em uma base com poucos fumantes.

**O limite de decisão muda o uso do modelo.** Com o limite padrão de 50%, o modelo identifica 63% dos pacientes com doença. Baixando para 40%, passa a identificar 84%, ao custo de mais alarmes falsos.

| Limite de decisão | Acurácia | Pacientes com doença identificados | Não identificados |
|---|---|---|---|
| 50% | 64,3% | 62,7% | 547 |
| 45% | 64,3% | 74,5% | 374 |
| 40% | 62,9% | 84,5% | 228 |

<img src="images/matriz_confusao.png" alt="Matriz de confusão no teste" width="400">

**Conclusão:** o modelo serve como ferramenta de triagem inicial, e não de diagnóstico. O principal limite está nos dados, que não incluem variáveis mais diretamente ligadas à saúde cardiovascular, como pressão arterial.

---

## 🧭 Etapas do projeto

1. **Tratamento dos dados:** conversão do peso (24 registros com vírgula decimal), remoção de 360 duplicatas e de 24 registros com altura ou peso impossíveis.
2. **Análise exploratória:** relação da doença com idade, IMC, colesterol, glicose e atividade física.
3. **Correlação:** identificação das variáveis mais relacionadas à doença e entre si.
4. **Preparação:** divisão em treino (70%) e teste (30%), padronização com `StandardScaler` e verificação do balanceamento.
5. **Modelagem:** regressão logística, com interpretação dos coeficientes e das razões de chances.
6. **Avaliação:** acurácia, precisão, recall, matriz de confusão, curva ROC e análise do limite de decisão.

### Uma decisão de tratamento que vale destacar

A regra do IQR, muito usada para outliers, trataria como erro todo paciente acima de 107,5 kg. Mas esses 245 pacientes são reais e têm taxa de doença de 70%, contra 51% na base toda: são justamente o grupo de maior risco. Por isso o projeto usa **limites de plausibilidade** (altura entre 140 e 200 cm e peso entre 40 e 180 kg), que removem apenas os valores impossíveis.

---

## 🗂️ Base de dados

Arquivo `data/CARDIO_BASE.csv`, fornecido pela EBAC, com 10.000 pacientes e 10 colunas:

| Coluna | Descrição |
|---|---|
| `age` | Idade |
| `gender` | Gênero (codificado como 1 ou 2) |
| `height` | Altura, em centímetros |
| `weight` | Peso, em quilos |
| `cholesterol` | Nível de colesterol (1 = normal, 2 = acima do normal, 3 = muito acima) |
| `gluc` | Nível de glicose (mesma escala) |
| `smoke` | Fumante (1) ou não (0) |
| `alco` | Consome álcool (1) ou não (0) |
| `active` | Pratica atividade física (1) ou não (0) |
| `cardio_disease` | Tem doença cardiovascular (1) ou não (0); variável alvo |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
jupyter notebook notebook/Regressao_Logistica_Doencas_Cardiovasculares.ipynb
```

Depois, execute as células em ordem (**Kernel → Restart & Run All**). O notebook lê os dados pelo caminho relativo `../data/CARDIO_BASE.csv`.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── CARDIO_BASE.csv
├── images/
│   ├── coeficientes_modelo.png
│   ├── curva_roc.png
│   ├── matriz_confusao.png
│   └── taxa_doenca_por_fator.png
└── notebook/
    └── Regressao_Logistica_Doencas_Cardiovasculares.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** e **NumPy** para tratamento dos dados
- **Matplotlib** e **Seaborn** para as visualizações
- **scikit-learn** para a padronização, o modelo (`LogisticRegression`) e as métricas

---

## 💡 Aprendizados

- Regras automáticas de outliers precisam ser conferidas com conhecimento do problema: aqui, o IQR removeria os pacientes de maior risco.
- Balanceamento só é necessário quando as classes são desbalanceadas; com 51% e 49%, não havia o que corrigir.
- Coeficientes de um modelo não são prova de causa e efeito, e variáveis correlacionadas entre si podem ter sinais inesperados.
- A acurácia não conta a história toda: em saúde, o recall dos doentes e o limite de decisão importam mais.
- Um modelo de desempenho moderado ainda pode ser útil, desde que usado para o fim certo (triagem, e não diagnóstico).

---

## 🔜 Próximos passos

- Incluir variáveis clínicas, como pressão arterial, se disponíveis.
- Testar o IMC no lugar de peso e altura.
- Comparar com outros algoritmos, como árvores de decisão e XGBoost.
- Definir o limite de decisão com base no custo real de cada tipo de erro.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
