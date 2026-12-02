# Aula 5 de Outubro — Lista de Exercícios: Sistemas Lineares

Lista de exercícios sobre **sistemas lineares** e **eliminação de Gauss**, com resolução manual e implementação em Python.

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Lista_Calculo_Numerico_Fernanda_Ribeiro.ipynb`](./Lista_Calculo_Numerico_Fernanda_Ribeiro.ipynb) | Resolução completa (manual em LaTeX + código Python) |
| [`calculo_numerico-atividade-5-10 (1).pdf`](./calculo_numerico-atividade-5-10%20%281%29.pdf) | Enunciado da lista |

## 🎯 Conteúdo

1. **Forma matricial** `Ax = b` de sistemas 2×2 e 3×3.
2. **Eliminação de Gauss** passo a passo, com matriz aumentada em cada etapa e substituição regressiva.
3. **Número de soluções** — identificação de sistemas com solução única, infinitas soluções ou nenhuma solução a partir do escalonamento.
4. **Implementação em Python** da eliminação de Gauss, comparada com `numpy.linalg.solve`.
5. **Aplicação:** modelo de balanço térmico com três incógnitas.

## 📊 Resultados

| Exercício | Resultado |
|---|---|
| Sistema da questão 2 (Gauss) | (x, y, z) = (2, 3, −1) |
| Sistema com `x+y=3` e `2x+2y=6` | infinitas soluções |
| Sistema com `x+y=3` e `2x+2y=7` | nenhuma solução |
| Sistema com `x+y=3` e `2x−y=0` | solução única (1, 2) |
| Balanço térmico | T₁ = T₂ = T₃ = 5 |

A implementação própria coincide com `numpy.linalg.solve` e com a resolução manual.

## ▶️ Como executar

Abra o notebook no Google Colab ou no Jupyter. Dependência: `numpy`.

