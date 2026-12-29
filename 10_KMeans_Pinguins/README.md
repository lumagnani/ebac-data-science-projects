# 🐧 Agrupamento de Pinguins com K-Means

Aplicação do algoritmo de clusterização **K-Means** a medidas físicas de 333 pinguins, para verificar se os grupos encontrados correspondem às três espécies da base, sem informar a espécie ao algoritmo.

Projeto desenvolvido no Módulo 30 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. É possível identificar grupos de pinguins só pelas medidas físicas?
2. Os grupos encontrados correspondem às espécies reais?
3. Quais pinguins o algoritmo confunde, e por quê?
4. Três é mesmo um bom número de clusters?

---

## 📊 Principais resultados

**O K-Means recuperou as espécies em 91,9% dos casos** (306 de 333), usando só quatro medidas físicas.

| Espécie | Cluster 0 | Cluster 1 | Cluster 2 |
|---|---|---|---|
| Adelie | **124** | 0 | 22 |
| Chinstrap | 5 | 0 | **63** |
| Gentoo | 0 | **119** | 0 |

![Clusters e centroides](images/clusters_centroides.png)

- **A Gentoo foi separada perfeitamente,** por ser bem maior e ter o bico menos profundo.
- **Adelie e Chinstrap têm tamanho parecido** e se distinguem pelo comprimento do bico.
- **Os erros têm um padrão:** os 22 Adelie agrupados com a outra espécie são todos machos, e os 5 Chinstrap são todos fêmeas. A diferença de tamanho entre os sexos aproxima as duas espécies.

**O número de clusters depende do contexto.** Pelo índice de silhueta, 2 clusters (0,53) seria melhor que 3 (0,45), porque Adelie e Chinstrap são fisicamente próximas. A escolha de 3 vem do conhecimento sobre as espécies.

![Método do cotovelo e índice de silhueta](images/numero_de_clusters.png)

---

## 🧭 Etapas do projeto

1. **Limpeza:** remoção de 11 linhas com valores faltantes e das colunas categóricas.
2. **Análise visual:** `pairplot` para identificar possíveis agrupamentos.
3. **Padronização:** `StandardScaler`, necessário porque o K-Means se baseia em distâncias.
4. **Clusterização:** K-Means com 3 clusters e análise do perfil de cada um.
5. **Validação:** comparação com a espécie real e análise dos pinguins confundidos.
6. **Número de clusters (extra):** método do cotovelo e índice de silhueta.
7. **Visualização:** gráficos de dispersão com os centroides.

---

## 🗂️ Base de dados

Arquivo `data/penguins.csv`, cópia da base `penguins` do pacote [Seaborn](https://github.com/mwaskom/seaborn-data), com 344 pinguins observados na Antártica.

| Coluna | Descrição |
|---|---|
| `species` | Espécie (Adelie, Chinstrap ou Gentoo); usada só para validação |
| `island` | Ilha onde o pinguim foi observado |
| `bill_length_mm` | Comprimento do bico (mm) |
| `bill_depth_mm` | Profundidade do bico (mm) |
| `flipper_length_mm` | Comprimento da nadadeira (mm) |
| `body_mass_g` | Massa corporal (g) |
| `sex` | Sexo |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn plotly scikit-learn notebook
jupyter notebook notebook/KMeans_Pinguins.ipynb
```

Depois, execute as células em ordem. Os gráficos interativos do Plotly só aparecem ao executar o notebook; no GitHub, a versão estática está logo abaixo deles.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── penguins.csv
├── images/
│   ├── clusters_centroides.png
│   ├── numero_de_clusters.png
│   └── pairplot_especies.png
└── notebook/
    └── KMeans_Pinguins.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento dos dados
- **scikit-learn** para a padronização, o K-Means e o índice de silhueta
- **Seaborn**, **Matplotlib** e **Plotly** para as visualizações

---

## 💡 Aprendizados

- O K-Means precisa de dados padronizados, senão a variável de maior escala domina as distâncias.
- O número de cada cluster é só um rótulo: o significado vem da análise do perfil do grupo.
- Investigar os casos confundidos revelou uma variável que o modelo não usou (o sexo).
- As métricas ajudam a escolher o número de clusters, mas o conhecimento do problema também conta.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
