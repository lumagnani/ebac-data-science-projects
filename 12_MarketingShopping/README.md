# 🛍️ Segmentação de Clientes de um Shopping com K-Means

Segmentação de 200 clientes de um shopping por renda e comportamento de gasto, usando o algoritmo **K-Means**, com sugestões de marketing para cada grupo.

Projeto final de Modelos Avançados, desenvolvido no Módulo 33 do curso de Ciência de Dados da **EBAC**. As etapas eram livres, e cada decisão está justificada no notebook.

---

## 🎯 Perguntas respondidas

1. Quem ganha mais também gasta mais?
2. Quantos perfis de clientes existem na base?
3. O que caracteriza cada perfil?
4. Que ações de marketing fazem sentido para cada um?

---

## 📊 Principais resultados

O modelo encontrou **cinco segmentos** bem definidos (índice de silhueta de 0,555).

![Segmentação de clientes por renda e gasto](images/segmentos_clientes.png)

| Segmento | Clientes | Renda média | Gasto médio (1 a 100) | Idade | Estratégia sugerida |
|---|---|---|---|---|---|
| Consumidores Padrão | 81 (40,5%) | US$ 55 mil | 50 | 18 a 70 | Fidelidade e comunicação constante |
| Clientes Premium | 39 (19,5%) | US$ 87 mil | 82 | 27 a 40 | Programa VIP e atendimento personalizado |
| Oportunidade Inexplorada | 35 (17,5%) | US$ 88 mil | 17 | 19 a 59 | Pesquisa e ofertas personalizadas |
| Sensíveis a Preço | 23 (11,5%) | US$ 26 mil | 21 | 19 a 67 | Promoções e bom custo-benefício |
| Gastadores Aspiracionais | 22 (11%) | US$ 26 mil | 79 | 18 a 35 | Novidades e produtos de entrada |

**Renda alta não garante gasto alto.** Renda e gasto não têm correlação (0,01), e quase metade dos clientes de renda alta (35 de 74) gasta pouco. É onde está a maior oportunidade de crescimento.

**Quem mais gasta é jovem.** Nenhum cliente dos dois segmentos de maior gasto tem mais de 40 anos. A idade não entrou no modelo: o padrão apareceu ao descrever os grupos.

![Idade dos clientes em cada segmento](images/idade_por_segmento.png)

**Por que cinco grupos?** O método do cotovelo e o índice de silhueta apontam para o mesmo número.

![Método do cotovelo e índice de silhueta](images/numero_de_clusters.png)

**Limitações:** a base é pequena, e a pontuação de gasto é calculada pelo shopping, sem explicação de como. As estratégias são hipóteses a testar.

---

## 🧭 Etapas do projeto

1. **Exploração:** distribuições, correlações e análise por gênero.
2. **Tratamento:** escolha das variáveis e padronização com `StandardScaler`.
3. **Modelagem:** escolha do número de clusters e comparação com um modelo que inclui a idade.
4. **Interpretação:** perfil de cada segmento e sugestões de marketing.

---

## 🗂️ Base de dados

Arquivo `data/Mall_Customers.csv`, fornecido pela EBAC, com 200 clientes e 5 colunas:

| Coluna | Descrição |
|---|---|
| `CustomerID` | Identificador do cliente |
| `Gender` | Gênero |
| `Age` | Idade |
| `Annual Income (k$)` | Renda anual, em milhares de dólares |
| `Spending Score (1-100)` | Pontuação de gasto atribuída pelo shopping |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn plotly scikit-learn notebook
jupyter notebook notebook/Segmentacao_Clientes_KMeans.ipynb
```

Depois, execute as células em ordem. O gráfico interativo do Plotly só aparece ao executar o notebook; no GitHub, a versão estática está logo abaixo dele.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── Mall_Customers.csv
├── images/
│   ├── idade_por_segmento.png
│   ├── numero_de_clusters.png
│   └── segmentos_clientes.png
└── notebook/
    └── Segmentacao_Clientes_KMeans.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento dos dados
- **scikit-learn** para a padronização, o K-Means e o índice de silhueta
- **Matplotlib**, **Seaborn** e **Plotly** para as visualizações

---

## 💡 Aprendizados

- Variáveis que ficam fora do modelo ainda ajudam a descrever os grupos, como a idade.
- Usar mais de um critério para escolher o número de clusters dá mais segurança à decisão.
- Dar nome aos segmentos e traduzi-los em ações é o que torna o modelo útil para o negócio.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
