# 🛒 Previsão de Compra pelo Site

Modelo de classificação para identificar quais clientes compram com frequência pelo site de uma empresa, a partir de dados demográficos e do histórico de compras. O objetivo é direcionar melhor as ações de marketing.

Projeto desenvolvido no Módulo 37 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. O que diferencia quem compra com frequência pelo site?
2. Visitar mais o site significa comprar menos?
3. Qual modelo prevê melhor: Regressão Logística ou Random Forest?
4. O modelo funciona para um cliente novo, sem histórico de compras?

---

## 📊 Principais resultados

**O Random Forest identifica 93% dos compradores frequentes,** com 88% de acurácia no teste.

| Modelo | Validação cruzada | Teste | AUC (teste) |
|---|---|---|---|
| Regressão Logística | 83,5% | 83,5% | 0,88 |
| **Random Forest** | 90,3% | **88,3%** | 0,94 |

![Matrizes de confusão dos dois modelos](images/matrizes_confusao.png)

**Visitas ao site: a conclusão muda quando se considera a renda.** Com todos os clientes juntos, quem mais visita o site parece comprar menos. Comparando clientes de renda parecida, a relação se inverte: **quem visita mais compra mais**. É um caso do **paradoxo de Simpson**.

<img src="images/visitas_por_renda.png" alt="Correlação entre visitas e compra, no geral e por faixa de renda" width="650">

**O site não substitui a loja física.** Quem compra com frequência pelo site tem renda maior, gasta mais e também compra mais na loja.

![Perfil dos clientes](images/perfil_clientes.png)

**Funciona para clientes novos, com menos precisão.** Sem o histórico de compras, a acurácia na validação cruzada cai de 90% para 82%.

<img src="images/importancia_variaveis.png" alt="Variáveis mais importantes do Random Forest" width="600">

**Limitação:** o modelo descreve o comportamento dos últimos 2 anos, e não uma compra futura.

---

## 🔍 Sobre a variável alvo

A coluna `WebPurchases` é descrita como "número de compras pelo site", mas só tem os valores 0 e 1. A comparação com a versão pública original da base (*Customer Personality Analysis*, no Kaggle) mostrou o significado real:

- **0** = de 0 a 3 compras pelo site
- **1** = 4 ou mais compras

Ou seja, o modelo separa quem compra **pouco** de quem compra **com frequência**, e não quem compra de quem nunca comprou.

---

## 🧭 Etapas do projeto

1. **Limpeza:** remoção de duplicatas, rendas faltantes ou irreais, idades impossíveis e estados civis inválidos (de 2.240 para 2.005 clientes).
2. **Storytelling:** perfil dos clientes, crianças em casa e visitas ao site por faixa de renda.
3. **Pré-processamento:** correlação, One Hot Encoding e separação em treino (80%) e teste (20%).
4. **Modelagem:** Regressão Logística e Random Forest.
5. **Avaliação:** métricas, matriz de confusão, validação cruzada e importância das variáveis.

---

## 🗂️ Base de dados

Arquivo `data/marketing_campaign.csv`, fornecido pela EBAC, com 2.240 clientes e 16 colunas:

| Coluna | Descrição |
|---|---|
| `Year_Birth`, `Education`, `Marital_Status`, `Income`, `Kidhome` | Dados do cliente e da família |
| `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` | Valor gasto por categoria em 2 anos |
| `NumStorePurchases` | Compras na loja física |
| `NumWebVisitsMonth` | Visitas ao site no último mês |
| `Recency`, `Complain` | Dias desde a última compra e reclamações |
| `WebPurchases` | Compra com frequência pelo site (1) ou não (0); variável alvo |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn scikit-learn notebook
jupyter notebook notebook/Previsao_Compra_Site.ipynb
```

Depois, execute as células em ordem.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── marketing_campaign.csv
├── images/
│   ├── importancia_variaveis.png
│   ├── matrizes_confusao.png
│   ├── perfil_clientes.png
│   └── visitas_por_renda.png
└── notebook/
    └── Previsao_Compra_Site.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento e análise dos dados
- **Matplotlib** e **Seaborn** para as visualizações
- **scikit-learn** para os modelos, o pipeline e as métricas

---

## 💡 Aprendizados

- Conferir o que a variável alvo realmente mede, antes de modelar.
- Uma correlação geral pode esconder a relação real entre duas variáveis.
- Uma variável com correlação fraca ainda pode ser útil quando combinada com outras.
- Testar o modelo sem as variáveis mais fortes mostra se ele serve para outras situações.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
