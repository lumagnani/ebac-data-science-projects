# 🎮 Dashboard de Vendas de Video Games

Dashboard interativo no **Power BI** com as vendas dos **101 jogos mais vendidos** de uma base pública, entre 1982 e 2015. Mostra onde esses jogos venderam mais e quais gêneros, plataformas e publishers se destacam.

![Dashboard de vendas de video games](images/dashboard.png)

---

## 🎯 Perguntas respondidas

1. Quais regiões concentram as vendas?
2. Quais gêneros vendem mais, e isso muda de uma região para outra?
3. Quais plataformas e publishers lideram?

---

## 📊 Principais resultados

Os 101 jogos somam **1,47 bilhão de cópias vendidas**.

- **A América do Norte concentra quase metade das vendas** (48%), seguida por Europa (29%), Japão (14%) e outras regiões (9%).
- **A Nintendo domina:** responde por 63% das vendas e por 53 dos 101 jogos. No Japão, chega a 87%.
- **O Wii é a plataforma líder,** com 338 milhões de cópias, à frente do DS (207 milhões) e do Xbox 360 (190 milhões).
- **Shooter e Platform estão praticamente empatados** como gêneros mais vendidos (258 e 252 milhões).
- **O gosto muda por região:** no Japão, RPG representa 31% das vendas e Shooter, só 2%. Na América do Norte, Shooter lidera, com 22%.
- **Um único jogo pesa muito:** Wii Sports, com 83 milhões de cópias, responde por 47% das vendas do gênero Sports.

---

## 🖥️ O dashboard

| Visual | O que mostra |
|---|---|
| Colunas | Vendas por região |
| Rosca | Vendas por gênero |
| Barras | 8 plataformas com mais vendas |
| Barras | 8 publishers com mais vendas |

Os gráficos são interativos: ao clicar em uma região, por exemplo, os demais mostram os dados dela. O visual usa um **tema escuro personalizado**, criado em JSON.

---

## 🗂️ Base de dados

Arquivo `data/games_dashboard_powerbi.csv`, com um recorte da base pública [Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales), do Kaggle. São 404 linhas: 101 jogos × 4 regiões.

| Coluna | Descrição |
|---|---|
| `Rank` | Posição no ranking mundial de vendas |
| `Jogo` | Nome do jogo |
| `Plataforma` | Console em que foi lançado |
| `Ano` | Ano de lançamento |
| `Genero` | Gênero |
| `Publisher` | Empresa que publicou o jogo |
| `Regiao` | América do Norte, Europa, Japão ou Outros |
| `Vendas_Milhoes` | Cópias vendidas, em milhões |

**Limitações:**

- Os resultados valem para os jogos mais vendidos, e não para o mercado inteiro.
- Um jogo lançado em mais de uma plataforma aparece uma vez para cada uma, como GTA V.
- Alguns valores da base original parecem inconsistentes. GTA: San Andreas, por exemplo, tem 0,4 milhão de cópias na Europa e 10,57 milhões em "Outros". FIFA Soccer 13 está classificado como Action. Mantive os dados como na fonte.

---

## ▶️ Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, para Windows).
2. Abra `dashboard/Dashboard_Vendas_Video_Games.pbix`. Os dados já estão dentro do arquivo.
3. Para atualizar os dados, aponte a fonte para o CSV da pasta `data/` em **Transformar dados > Configurações da fonte de dados**.

---

## 📂 Estrutura do projeto

```
├── README.md
├── dashboard/
│   ├── Dashboard_Vendas_Video_Games.pbix
│   └── tema_games_dark.json
├── data/
│   └── games_dashboard_powerbi.csv
└── images/
    └── dashboard.png
```

---

## 🛠️ Tecnologias

- **Power BI Desktop** para o dashboard
- **Power Query** para a importação e os tipos dos dados
- **JSON** para o tema personalizado

---

## 💡 Aprendizados

- Conferir os números de um gráfico com a base: um filtro Top N ordenado pelo campo errado esconde os líderes sem mostrar nenhum erro.
- Organizar os dados em formato longo, com uma linha por região, facilita os filtros no Power BI.
- Um tema em JSON mantém cores e fontes iguais em todos os visuais.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
