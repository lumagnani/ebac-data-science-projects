# 📉 Análise de Churn em Telecom

Pré-processamento e análise exploratória de uma base de 2.500 clientes de uma empresa de telecomunicações (internet, telefone e TV), com o objetivo de entender quais características estão associadas ao cancelamento do serviço (**churn**).

Projeto desenvolvido nos módulos 14 e 15 do curso de Ciência de Dados da **EBAC**, cobrindo as duas etapas que antecedem a modelagem.

---

## 🎯 Perguntas respondidas

1. O tipo de contrato influencia o churn?
2. Quem cancela paga mais por mês?
3. Clientes novos cancelam mais do que clientes antigos?
4. O método de pagamento está relacionado ao churn?
5. Ter dependentes influencia o churn?

---

## 📊 Principais resultados

A taxa geral de churn é de **26%**: 649 dos 2.495 clientes cancelaram o serviço.

**O tipo de contrato é o fator que mais separa quem cancela de quem fica.** No contrato mensal a taxa de churn é de 42,4%, contra 11,2% no anual e 1,5% no de dois anos.

![Taxa de churn por tipo de contrato](images/churn_por_contrato.png)

**O primeiro ano é o período mais crítico.** Quase metade dos clientes com até 12 meses cancela (45,8%). Acima de 49 meses, a taxa cai para 9,9%.

![Taxa de churn por tempo como cliente](images/churn_por_tempo_cliente.png)

**O cheque eletrônico concentra o churn.** A taxa é de 45,6%, mais que o dobro dos outros métodos de pagamento.

![Taxa de churn por método de pagamento](images/churn_por_metodo_pagamento.png)

Outros achados:

- Clientes de fibra óptica cancelam mais (42%) do que os de DSL (17,2%).
- Quem cancela paga, em média, mensalidade mais alta (75,94 contra 62,99).
- Clientes sem dependentes cancelam cerca de duas vezes mais (31,2% contra 14,8%).
- Gênero praticamente não faz diferença (27,2% contra 24,8%).

**Perfil de maior risco:** contrato mensal, primeiro ano de casa, fibra óptica, pagamento por cheque eletrônico e sem serviços adicionais como suporte técnico e segurança.

---

## 🧭 Etapas do projeto

### Parte 1 — Pré-processamento (`01_Pre_Processamento.ipynb`)

| Problema encontrado | Tratamento | Justificativa |
|---|---|---|
| Colunas de sim ou não com tipo inadequado | Conversão para booleano | Tipo coerente com o conteúdo |
| `Churn` com 0,2% de faltantes | Exclusão das linhas | É a variável alvo e a perda é mínima |
| `PhoneService` com 59% de faltantes | Exclusão da coluna | Informação insuficiente para preencher com segurança |
| `Genero` com 0,5% de faltantes | Preenchimento pela moda | Variável categórica com poucos faltantes |
| `Pagamento_Mensal` com 13% de faltantes | Preenchimento pela mediana | Distribuição assimétrica |
| Categorias escritas de formas diferentes | Padronização (`f`/`female`, `DSL`/`dsl`) | Evita categorias duplicadas |
| Nomes de colunas em dois idiomas | Renomeação para português | Padronização |

Resultado: base tratada com 2.495 clientes e 15 colunas, sem valores faltantes.

### Parte 2 — Análise exploratória (`02_Analise_Exploratoria.ipynb`)

- **Análise univariada:** estatísticas descritivas, distribuição das variáveis numéricas e balanceamento das variáveis booleanas.
- **Outliers:** verificação pelo método do IQR nas três variáveis numéricas. Nenhum outlier encontrado.
- **Análise bivariada:** taxa de churn por categoria, respondendo às cinco perguntas acima.
- **Variáveis mais relevantes:** ranking das variáveis que mais diferenciam quem cancela de quem fica.

---

## 🗂️ Base de dados

| Arquivo | Descrição |
|---|---|
| `data/churn_telecom_bruto.csv` | Base original fornecida pela EBAC (2.500 linhas, 16 colunas) |
| `data/churn_tratado.csv` | Base tratada, gerada pela Parte 1 e usada na Parte 2 |

Principais variáveis: gênero, idade (idoso ou não), estado civil, dependentes, tempo como cliente, serviços contratados (internet, segurança, suporte, streaming), tipo de contrato, método de pagamento, pagamento mensal, total pago e churn.

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn notebook
jupyter notebook
```

Abra a pasta `notebook` e execute os dois notebooks **em ordem**, porque o primeiro gera o arquivo usado pelo segundo:

1. `01_Pre_Processamento.ipynb`
2. `02_Analise_Exploratoria.ipynb`

Os notebooks leem os dados por caminho relativo (`../data/`), então basta manter a estrutura de pastas abaixo.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   ├── churn_telecom_bruto.csv
│   └── churn_tratado.csv
├── images/
│   ├── churn_por_contrato.png
│   ├── churn_por_metodo_pagamento.png
│   └── churn_por_tempo_cliente.png
└── notebook/
    ├── 01_Pre_Processamento.ipynb
    └── 02_Analise_Exploratoria.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento e análise dos dados
- **Matplotlib** e **Seaborn** para as visualizações

---

## 💡 Aprendizados

- Conferir o resultado de cada conversão de tipo: transformar texto em booleano do jeito errado pode apagar a informação da coluna sem gerar nenhum erro.
- Padronizar categorias antes de calcular a moda ou contar valores.
- Decidir entre excluir linhas, excluir colunas ou preencher valores de acordo com a quantidade de dados faltantes e o papel da variável.
- Comparar grupos por taxa (percentual), e não por quantidade absoluta, quando eles têm tamanhos diferentes.
- Análise exploratória mostra associação, e não causa e efeito.

---

## 🔜 Próximos passos

Usar a base tratada para treinar um modelo de classificação que estime a probabilidade de churn de cada cliente.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
