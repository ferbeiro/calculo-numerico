<img width="800" height="500" alt="secante_f3" src="https://github.com/user-attachments/assets/ec2655e7-b8cf-48e3-b22b-e7549218a768" /># Aula 28 de Setembro — Atividade Prática III: Zeros de Funções

Implementação e comparação de três métodos iterativos para encontrar raízes de funções (**bisseção**, **Newton** e **secante**), com animações gráficas que mostram como cada método se aproxima da raiz.

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Atividade_Prática_III_Cálculo_Numérico_Fernanda_Ribeiro.ipynb`](./Atividade_Pr%C3%A1tica_III_C%C3%A1lculo_Num%C3%A9rico_Fernanda_Ribeiro.ipynb) | Notebook com as implementações, testes, análise e geração das animações |
| [`atividade_3.pdf`](./atividade_3.pdf) | Enunciado da atividade (Profa. Raquel J. Lobosco) |
| [`gifs/`](./gifs) | Animações geradas pelo notebook |

## 🎯 O que foi feito

1. **Implementação dos métodos** como funções independentes — `bissecao`, `newton` e `secante` — com tolerância de `1e-6`, máximo de 100 iterações e detecção de falhas:
   - bisseção: `f(a)·f(b) > 0` (sem mudança de sinal);
   - Newton: derivada nula ou muito próxima de zero;
   - secante: denominador nulo ou muito próximo de zero.
2. **Aplicação** às quatro funções do enunciado, com os valores iniciais sugeridos.
3. **Análise** da robustez e da velocidade de convergência de cada método.
4. **Animações** (GIFs) do processo iterativo.

### Funções investigadas

| Função | Bisseção | Newton | Secante |
|---|---|---|---|
| f₁(x) = x² − 2 | [1, 2] | x₀ = 1,5 | (1, 2) |
| f₂(x) = x³ − x − 2 | [1, 2] | x₀ = 1,5 | (1, 2) |
| f₃(x) = e⁻ˣ − x | [0, 1] | x₀ = 0,5 | (0, 1) |
| f₄(x) = x³ − 2x + 2 | [−2, −1] | x₀ = −2 | (−2, −1) |

### Resultados (número de iterações)

| Função | Raiz aproximada | Bisseção | Newton | Secante |
|---|---|:---:|:---:|:---:|
| f₁ | 1,4142136 | 21 | 4 | 6 |
| f₂ | 1,5213797 | 22 | 3 | 7 |
| f₃ | 0,5671433 | 20 | 3 | 5 |
| f₄ | −1,7692924 | 21 | 4 | 7 |

A bisseção é a mais lenta, porém a mais previsível. Newton e secante convergem em poucas iterações com os valores iniciais usados, mas dependem de bons chutes iniciais e podem falhar nas situações descritas acima.

## 🎞️ Animações

### Bisseção — f₁(x) = x² − 2
O intervalo que contém a raiz é reduzido pela metade a cada iteração.

<img width="800" height="500" alt="bissecao_f1" src="https://github.com/user-attachments/assets/3c18b3b3-77ae-49a8-95c9-c8e01cd1ba1f" />


![Animação do método da bisseção aplicado a f1](./gifs/bissecao_f1.gif)

### Newton — f₂(x) = x³ − x − 2
Cada nova aproximação é o ponto onde a reta tangente cruza o eixo x.

<img width="800" height="500" alt="newton_f2" src="https://github.com/user-attachments/assets/f90852d3-6502-4cde-a0bb-094f16e591d6" />


![Animação do método de Newton aplicado a f2](./gifs/newton_f2.gif)

### Secante — f₃(x) = e⁻ˣ − x
A reta secante, traçada por duas aproximações anteriores, produz a próxima aproximação.

<img width="800" height="500" alt="secante_f3" src="https://github.com/user-attachments/assets/0d5d026e-43d5-4d3f-b83d-390d7b58a820" />


![Animação do método da secante aplicado a f3](./gifs/secante_f3.gif)

## ▶️ Como executar

Abra o notebook no Google Colab ou no Jupyter. Dependências: `numpy`, `pandas`, `matplotlib` e `pillow` (usado pelo `PillowWriter` para salvar os GIFs).
