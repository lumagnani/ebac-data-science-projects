# 🛍️ SQL e Dashboard de E-commerce no Power BI

Projeto de análise de dados com **SQL** e **Power BI**: junção de duas tabelas de um e-commerce com SQL, exportação dos dados consolidados e construção de um dashboard interativo com as principais métricas de vendas. Inclui também as atividades de fundamentos de SQL que prepararam o projeto.

Projeto desenvolvido nos módulos 24, 25 e 26 do curso de Ciência de Dados da **EBAC**.

---

## 📊 Dashboard

![Dashboard de e-commerce no Power BI](images/dashboard.png)

O dashboard (`dashboard/dashboard_ecommerce.pbix`) apresenta:

- **Quatro indicadores:** total de vendas, número de transações, clientes distintos e ticket médio.
- **Vendas por categoria** e **vendas por estado**, em gráficos de barras.
- **Clientes por gênero**, em gráfico de rosca.
- **Filtro por categoria**, que atualiza todos os visuais.

As métricas de cliente usam contagem distinta, porque o mesmo cliente pode ter mais de uma transação.

---

## 🔎 Principais resultados

| Indicador | Valor |
|---|---|
| Total de vendas | 27.074,56 |
| Número de transações | 367 |
| Clientes distintos | 241 |
| Ticket médio | 73,77 |

- **Categorias:** Kids (1.840,31) e Beauty (1.825,60) lideram o faturamento. As vendas são bem distribuídas entre as 22 categorias, e nenhuma passa de 7% do total.
- **Estados:** Califórnia e Texas concentram as maiores vendas entre os clientes identificados, seguidos de DC, Flórida e Louisiana.
- **Perfil:** o público identificado é equilibrado entre feminino (77 clientes) e masculino (74).
- **Ponto de atenção:** 71 clientes (29%) compraram sem ter cadastro, e respondem por quase 19% das vendas. Sem esses dados, não é possível conhecer o perfil nem a localização de uma parte relevante dos compradores.

Todos os números do dashboard foram conferidos com consultas SQL no notebook do projeto.

---

## 🔗 A decisão do JOIN

As duas tabelas se ligam pela coluna `id_client`, mas não se encaixam perfeitamente: 71 transações são de clientes sem cadastro, e 5 clientes cadastrados nunca compraram.

Usei **LEFT JOIN** com a tabela de transações à esquerda, porque o dashboard é sobre vendas e nenhuma transação pode ficar de fora.

| Tipo de JOIN | Transações | Total de vendas |
|---|---|---|
| **LEFT JOIN (escolhido)** | 367 | 27.074,56 |
| INNER JOIN | 296 | 22.025,02 |

Com INNER JOIN, o dashboard deixaria de mostrar 5.049,54 em vendas. Os dados ausentes dos clientes sem cadastro foram preenchidos com "Não identificado", usando `COALESCE`, para ficarem visíveis e fáceis de filtrar.

```sql
SELECT
    t.id_client,
    COALESCE(c.First_name, 'Não identificado') AS first_name,
    COALESCE(c.Gender,     'Não identificado') AS gender,
    COALESCE(c.Job_Title,  'Não identificado') AS job_title,
    COALESCE(c.state_name, 'Não identificado') AS state_name,
    t.Category    AS category,
    t.Price       AS price,
    t."Card Type" AS card_type
FROM tb_transacoes t
LEFT JOIN tb_clientes c
    ON t.id_client = c.Id_client
```

---

## 🧭 Conteúdo do projeto

| Notebook | Módulo | Conteúdo |
|---|---|---|
| `01_SQL_Primeiras_Consultas.ipynb` | 24 | `SELECT`, `LIMIT`, `AVG`, colunas calculadas e conceitos de bancos relacionais e não relacionais |
| `02_SQL_Operacoes_Basicas.ipynb` | 25 | `DISTINCT`, `COUNT`, `WHERE`, `GROUP BY`, `ORDER BY` e subconsulta |
| `03_Projeto_Dashboard_Ecommerce.ipynb` | 26 | Análise das tabelas, `LEFT JOIN`, `COALESCE`, exportação para CSV e conferência das métricas do dashboard |

As consultas da primeira atividade também foram executadas no **PostgreSQL**, pelo pgAdmin. Os prints estão em `docs/consultas_postgresql.pdf`.

---

## 🗂️ Base de dados

| Arquivo | Descrição |
|---|---|
| `data/TB_VENDAS_TAREFA.csv` | Vendas de uma loja de roupas (24 compras), usada nas atividades de fundamentos |
| `data/TB_TRANSACOES_PROJETO_ECOMM.csv` | Transações do e-commerce (367 linhas): cliente, categoria, preço e tipo de cartão |
| `data/TB_CLIENTES_PROJETO_ECOMM.csv` | Cadastro dos clientes (175 linhas): nome, gênero, cargo e estado |
| `data/dados_ecommerce_final_powerbi.csv` | Resultado do JOIN, gerado pelo notebook 3 e usado no Power BI |

Todas as bases foram fornecidas pela EBAC e contêm dados fictícios.

---

## ▶️ Como executar

**Notebooks:** o projeto foi desenvolvido no Jupyter Notebook. O SQLite já vem com o Python, então só é preciso instalar o pandas.

```bash
pip install pandas notebook
jupyter notebook
```

Abra a pasta `notebook` e execute as células em ordem. Os notebooks leem os dados pelo caminho relativo `../data/`.

**Dashboard:** abra `dashboard/dashboard_ecommerce.pbix` no Power BI Desktop. Se o Power BI não encontrar a fonte de dados, vá em **Transformar dados → Configurações da fonte de dados** e aponte para o arquivo `data/dados_ecommerce_final_powerbi.csv`.

---

## 📂 Estrutura do projeto

```
├── README.md
├── dashboard/
│   └── dashboard_ecommerce.pbix
├── data/
│   ├── TB_VENDAS_TAREFA.csv
│   ├── TB_TRANSACOES_PROJETO_ECOMM.csv
│   ├── TB_CLIENTES_PROJETO_ECOMM.csv
│   └── dados_ecommerce_final_powerbi.csv
├── docs/
│   └── consultas_postgresql.pdf
├── images/
│   └── dashboard.png
└── notebook/
    ├── 01_SQL_Primeiras_Consultas.ipynb
    ├── 02_SQL_Operacoes_Basicas.ipynb
    └── 03_Projeto_Dashboard_Ecommerce.ipynb
```

---

## 🛠️ Tecnologias

- **SQL** (SQLite e PostgreSQL)
- **Power BI** para o dashboard
- **Python 3**, **Pandas** e **Jupyter Notebook** para executar as consultas e exportar os dados

---

## 💡 Aprendizados

- Investigar como as tabelas se relacionam antes de escolher o JOIN: a escolha errada faria o dashboard esconder quase 19% das vendas.
- Tratar valores ausentes de forma explícita (`COALESCE`), em vez de deixar campos em branco no dashboard.
- Usar contagem distinta para métricas de cliente quando a tabela está no nível da transação.
- Conferir os números do dashboard com consultas SQL independentes.
- Definir um critério de desempate no `ORDER BY` para que o resultado de um "top N" seja sempre o mesmo.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
