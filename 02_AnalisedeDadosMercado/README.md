# 🛒 Análise de Preços e Descontos de Supermercado

Análise exploratória de uma base com 1.107 produtos de supermercado, usando estatística descritiva e visualizações para entender como preços e descontos se comportam em cada categoria.

Projeto desenvolvido no módulo **Fundamentos da Descoberta de Dados** do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. Qual a média e a mediana de preço em cada categoria? Onde a média fica acima ou abaixo da mediana?
2. Qual categoria tem os preços mais dispersos (maior desvio padrão)?
3. Como é a distribuição de preços dessa categoria? Há muitos outliers?
4. Quais categorias oferecem os maiores descontos?
5. Quais marcas, dentro de cada categoria, têm os maiores descontos?

---

## 📊 Principais resultados

**Os preços são assimétricos.** Em 6 das 7 categorias a média é maior que a mediana: poucos produtos caros puxam a média para cima. Por isso a mediana descreve melhor o preço típico.

**Laticínios é a categoria mais dispersa.** Tem o maior desvio padrão (3.926) e média de 2.385 contra mediana de 989. O boxplot mostra 43 outliers, quase todos packs de 12 unidades de leite e leite em pó em embalagens grandes. Não são erros: são produtos vendidos em maior quantidade.

<img src="images/boxplot_lacteos.png" alt="Boxplot do preço normal da categoria lacteos" width="350">

**Os descontos são raros e concentrados.** Só 10,7% dos produtos têm desconto. Congelados e beleza e cuidado pessoal lideram, enquanto frutas, verduras e instantâneos não têm nenhum produto em promoção.

![Média de desconto por categoria](images/desconto_por_categoria.png)

**Marcas com maior desconto médio:** Magnum (congelados), Nido (laticínios), Oral Fresh e Rexona Clinical (beleza e cuidado pessoal).

![Treemap da média de desconto por categoria e marca](images/treemap_desconto.png)

**Atenção aos zeros.** 26,6% dos produtos têm preço normal igual a zero. Na maioria dos casos isso significa que o produto está em oferta (o preço está em outra coluna), e não que custa zero. O notebook mostra que as conclusões principais se mantêm mesmo sem esses registros.

---

## 📁 Conjunto de dados

Arquivo `data/base_supermercado.csv`, fornecido pela EBAC, com 1.107 linhas e 7 colunas:

| Coluna | Descrição |
|---|---|
| `title` | Nome do produto |
| `Marca` | Marca do produto |
| `Preco_Normal` | Preço normal (zero quando o produto está em oferta) |
| `Preco_Desconto` | Preço com desconto |
| `Preco_Anterior` | Preço antes do desconto |
| `Desconto` | Valor do desconto (preço anterior menos preço com desconto) |
| `Categoria` | Categoria do produto (7 categorias) |

Os nomes de produtos, marcas e categorias estão em espanhol.

---

## 🧭 Etapas do projeto

1. **Carregamento e visão geral:** leitura do CSV, tipos de dados e estatísticas descritivas.
2. **Limpeza e padronização:** nomes de colunas em minúsculas, verificação de valores faltantes e duplicados.
3. **Análise por categoria:** média, mediana e desvio padrão do preço normal.
4. **Visualizações:** boxplot (Matplotlib), gráfico de barras (Matplotlib) e treemap interativo (Plotly).
5. **Qualidade dos dados:** investigação dos preços zerados e do impacto deles nos resultados.

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib plotly notebook
jupyter notebook notebook/Projeto_Supermercado.ipynb
```

Depois, execute as células em ordem (**Kernel → Restart & Run All**). O notebook lê os dados pelo caminho relativo `../data/base_supermercado.csv`, então basta manter a estrutura de pastas abaixo.

O gráfico interativo do exercício 5 só aparece com interação ao executar o notebook; o GitHub mostra a versão em imagem.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── base_supermercado.csv
├── images/
│   ├── boxplot_lacteos.png
│   ├── desconto_por_categoria.png
│   └── treemap_desconto.png
└── notebook/
    └── Projeto_Supermercado.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para manipulação e agregação dos dados
- **Matplotlib** para boxplot e gráfico de barras
- **Plotly** para o gráfico interativo

---

## 💡 Aprendizados

- Comparar média e mediana é um jeito rápido de identificar distribuições assimétricas.
- Outliers nem sempre são erros: vale olhar quais registros estão por trás deles antes de removê-los.
- É preciso entender o que um zero significa na base antes de calcular estatísticas.
- Gráficos interativos ajudam a explorar dados com dois níveis de agrupamento (categoria e marca).

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
