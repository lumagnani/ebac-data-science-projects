# 🧮 Calculadora Simples em Python

Calculadora interativa que realiza as quatro operações matemáticas básicas entre dois números informados pelo usuário. O programa funciona em loop, permitindo fazer várias operações seguidas até que o usuário escolha sair.

Projeto desenvolvido no curso de Ciência de Dados da **EBAC**, com foco em praticar lógica de programação: entrada de dados, condicionais, laços de repetição, funções e tratamento de erros.

---

## 🚀 Funcionalidades

- Soma (+), subtração (-), multiplicação (*) e divisão (/)
- Menu interativo, com opção de sair a qualquer momento
- Execução contínua até o usuário encerrar o programa
- Tratamento de erros:
  - divisão por zero
  - opção de menu inválida
  - entrada que não é número (o programa pede o valor de novo em vez de quebrar)
- Aceita vírgula ou ponto como separador decimal (`2,5` ou `2.5`)

---

## 💻 Exemplo de uso

```
Escolha uma operação:
1 - Soma (+)
2 - Subtração (-)
3 - Multiplicação (*)
4 - Divisão (/)
5 - Sair
Digite o número da operação: 4
Digite o primeiro número: 5
Digite o segundo número: 0
Erro: não é possível dividir por zero!

Escolha uma operação:
...
Digite o número da operação: 1
Digite o primeiro número: 8
Digite o segundo número: 10
Resultado: 8.0 + 10.0 = 18.0
```

---

## ▶️ Como executar

O projeto foi desenvolvido no **Jupyter Notebook**. Para rodar localmente:

```bash
pip install notebook
jupyter notebook notebook/CalculadoraSimples.ipynb
```

Depois, execute as células em ordem. Não é necessário instalar nenhuma biblioteca além do Python 3.

**Sem instalar nada:** o mesmo arquivo também abre no [Google Colab](https://colab.research.google.com) (Arquivo → Fazer upload de notebook).

---

## 📁 Estrutura do projeto

```
01_CalculadoraSimples/
├── README.md
└── notebook/
    └── CalculadoraSimples.ipynb
```

---

## 🛠️ Tecnologias e conceitos

- **Python 3** e **Jupyter Notebook / Google Colab**
- Laço de repetição (`while`) com `break` e `continue`
- Condicionais (`if / elif / else`)
- Funções (`def`)
- Tratamento de exceções (`try / except`)
- Entrada e saída de dados (`input()`, `print()`, f-strings)

---

## 👩‍💻 Autora

**Luiza Magnani** — [github.com/lumagnani](https://github.com/lumagnani)
