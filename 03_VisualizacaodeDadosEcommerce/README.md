# 📊 Visualização de Dados — E-commerce de Moda

Análise exploratória de uma base com 2.199 produtos de um e-commerce de roupas, usando gráficos para entender avaliações, preços, marcas e perfil do catálogo.

Projeto desenvolvido no módulo **Visualização de Dados** do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. As notas dos produtos são, em sua maioria, altas ou baixas?
2. O preço influencia a nota?
3. Quais variáveis numéricas têm maior relação entre si?
4. Quais marcas aparecem com mais frequência?
5. Como os produtos se distribuem por gênero?
6. Em quais faixas de preço os produtos se concentram?
7. Existe tendência entre preço e avaliação?

---

## 📈 Principais resultados

**As avaliações são muito positivas.** Dos produtos avaliados, 95% têm nota 4,0 ou mais, com mediana de 4,6.

![Histograma das notas dos produtos](images/histograma_notas.png)

**Preço não explica a nota, mas vendas e avaliações andam juntas.** A correlação entre preço e nota é praticamente zero (-0,03). A única relação forte da base é entre número de avaliações e quantidade vendida (0,90).

<img src="images/mapa_calor_correlacao.png" alt="Mapa de calor das correlações" width="520">

**O catálogo tem preços acessíveis.** O pico de concentração fica em torno de R$ 50, a mediana é R$ 78,97 e 94% dos produtos custam até R$ 200.

![Densidade dos preços](images/densidade_precos.png)

**O foco é o público adulto.** Feminino e masculino somam cerca de 60% dos produtos, e o público infantil representa aproximadamente 28%.

<img src="images/pizza_genero.png" alt="Distribuição dos produtos por gênero" width="600">

**O catálogo é pulverizado.** São 842 marcas diferentes, e as 10 maiores somam apenas 16,7% dos produtos. A Lupo lidera, com 93 itens.

---

## 🗂️ Base de dados

Arquivo `data/ecommerce_preparados.csv`, fornecido pela EBAC, com 2.199 produtos e 23 colunas. As principais usadas na análise:

| Coluna | Descrição |
|---|---|
| `Nota` | Nota média de avaliação do produto (2,3 a 5,0) |
| `N_Avaliações` | Número de avaliações recebidas |
| `Preço` | Preço do produto em reais |
| `Desconto` | Percentual de desconto |
| `Marca` | Marca do produto |
| `Gênero` | Público do produto (feminino, masculino, bebês etc.) |
| `Qtd_Vendidos_Cod` | Quantidade vendida em formato numérico |

A base tem dados faltantes relevantes: 29% dos produtos não têm nota e 60% não têm desconto informado. Cada gráfico usa apenas os produtos com o dado disponível.

---

## 📉 Gráficos criados

| Gráfico | O que mostra |
|---|---|
| Histograma | Distribuição das notas |
| Dispersão | Relação entre preço e nota |
| Mapa de calor | Correlação entre as variáveis numéricas |
| Barras | 10 marcas com mais produtos |
| Pizza | Distribuição dos produtos por gênero |
| Densidade | Concentração dos preços |
| Regressão | Tendência entre preço e nota |

Todos têm título, eixos identificados e uma análise escrita com os números que sustentam a conclusão.

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas numpy matplotlib seaborn scipy notebook
jupyter notebook notebook/Visualizacao_Dados_Ecommerce.ipynb
```

Depois, execute as células em ordem (**Kernel → Restart & Run All**). O notebook lê os dados pelo caminho relativo `../data/ecommerce_preparados.csv`, então basta manter a estrutura de pastas abaixo.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── ecommerce_preparados.csv
├── images/
│   ├── densidade_precos.png
│   ├── histograma_notas.png
│   ├── mapa_calor_correlacao.png
│   └── pizza_genero.png
└── notebook/
    └── Visualizacao_Dados_Ecommerce.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** e **NumPy** para manipulação e cálculos
- **Matplotlib** e **Seaborn** para as visualizações

---

## 💡 Aprendizados

- Escolher o tipo de gráfico de acordo com a pergunta: distribuição, relação, comparação ou proporção.
- Padronizar categorias antes de visualizar (a coluna de gênero tinha valores preenchidos fora do padrão).
- Sustentar cada análise com números, e não só com a impressão visual do gráfico.
- Verificar dados faltantes antes de tirar conclusões, porque eles mudam quantos registros cada gráfico representa.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
