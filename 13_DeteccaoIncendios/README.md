# 🔥 Detecção de Incêndios com Validação Cruzada

Avaliação de um modelo que prevê incêndios a partir de sensores ambientais, em uma base com 62.630 medições. O foco do projeto é a **validação cruzada**: como usá-la e quando desconfiar do resultado.

Projeto desenvolvido no Módulo 35 do curso de Ciência de Dados da **EBAC**.

---

## 🎯 Perguntas respondidas

1. Qual o desempenho de uma regressão logística na detecção de incêndios?
2. O resultado é estável entre as partes da validação cruzada?
3. Esse resultado se mantém em uma situação que o modelo nunca viu?

---

## 📊 Principais resultados

**Na validação cruzada com 5 folds, o modelo parece muito bom:**

| Métrica | Média | Desvio padrão |
|---|---|---|
| Acurácia | 89,6% | 0,1 p.p. |
| Acurácia balanceada | 85,5% | 0,2 p.p. |
| Precisão | 90,8% | 0,1 p.p. |
| Recall | 95,2% | 0,1 p.p. |

Referência: responder sempre "incêndio" já daria 71,5% de acurácia.

**Mas, em um experimento que o modelo nunca viu, o resultado cai para o nível de um chute:**

![Acurácia balanceada nos folds embaralhados e por experimento](images/validacao_por_experimento.png)

### 🔍 O que a investigação mostrou

- **O horário entregava a resposta.** Um modelo só com o horário e o contador de amostras, sem nenhum sensor, acerta 99,99%. Ele decora quando o alarme estava ligado. Por isso as colunas `UTC` e `CNT` ficaram fora do modelo.
- **A base tem muitas linhas, mas pouca variedade.** As medições vêm de 5 gravações contínuas, uma medição por segundo.
- **Duas gravações são cópias de outras.** Todos os sensores são idênticos em 100% das linhas; só mudam o horário e a temperatura. Na prática, são 3 experimentos diferentes.

**Conclusão:** folds estáveis não garantem que o modelo generaliza. Com medições quase iguais no treino e no teste, a validação cruzada embaralhada é otimista demais. Esta base não tem variedade suficiente para saber se o modelo funcionaria em um lugar novo.

---

## 🧭 Etapas do projeto

1. **Verificação dos dados:** tipos, valores nulos e balanceamento da variável alvo.
2. **Escolha do modelo:** regressão logística, em um pipeline com padronização.
3. **Seleção das variáveis:** identificação do vazamento causado por `UTC` e `CNT`.
4. **Validação cruzada:** 5 folds estratificados, com quatro métricas.
5. **Investigação (extra):** identificação das gravações e validação por experimento (`LeaveOneGroupOut`).

---

## 🗂️ Base de dados

Arquivo `data/smoke_detection_iot.csv`, fornecido pela EBAC, com 62.630 medições:

| Coluna | Descrição |
|---|---|
| `UTC`, `CNT` | Horário e contador de amostras (fora do modelo) |
| `Temperature[C]`, `Humidity[%]`, `Pressure[hPa]` | Temperatura, umidade e pressão do ar |
| `TVOC[ppb]`, `eCO2[ppm]` | Compostos orgânicos voláteis e CO2 equivalente |
| `Raw H2`, `Raw Ethanol` | Hidrogênio e etanol brutos |
| `PM1.0`, `PM2.5`, `NC0.5`, `NC1.0`, `NC2.5` | Material particulado, por tamanho |
| `Fire Alarm` | Incêndio (1) ou não (0); variável alvo |

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**.

```bash
pip install pandas matplotlib seaborn scikit-learn notebook
jupyter notebook notebook/Validacao_Cruzada_Incendios.ipynb
```

Depois, execute as células em ordem.

---

## 📂 Estrutura do projeto

```
├── README.md
├── data/
│   └── smoke_detection_iot.csv
├── images/
│   └── validacao_por_experimento.png
└── notebook/
    └── Validacao_Cruzada_Incendios.ipynb
```

---

## 🛠️ Tecnologias

- **Python 3** e **Jupyter Notebook**
- **Pandas** para tratamento dos dados
- **scikit-learn** para o pipeline, os modelos e a validação cruzada
- **Matplotlib** e **Seaborn** para as visualizações

---

## 💡 Aprendizados

- A validação cruzada só é confiável quando a divisão dos dados imita o uso real do modelo.
- Colunas de horário e contagem podem entregar a resposta sem trazer informação útil.
- Quantidade de linhas não é o mesmo que variedade de dados.
- Resultados quase perfeitos são um motivo para investigar.

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
