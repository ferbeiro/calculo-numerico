# Aula 19 de Outubro — Método Iterativo de Gauss–Seidel

Resolução de um sistema linear pelo **método de Gauss–Seidel**, com análise de convergência e gráficos da evolução das aproximações e dos erros.

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Atividade_Calculo_Numerico_19_10 (1).ipynb`](./Atividade_Calculo_Numerico_19_10%20%281%29.ipynb) | Notebook com o código, a tabela de iterações e os gráficos |
| [`tarefa_gauss (1).pdf`](./tarefa_gauss%20%281%29.pdf) | Enunciado da lista (Profa. Raquel Lobosco) |
| [`ATIVIDADE_CÁLCULO_NUMÉRICO_19_10 (3).pdf`](./ATIVIDADE_C%C3%81LCULO_NUM%C3%89RICO_19_10%20%283%29.pdf) | PDF de entrega, com a parte manuscrita, o código e os gráficos |

## 🧮 O problema

$$
\begin{cases}
10x - y + 2z = 6\\
-x + 11y - z = 22\\
2x - y + 10z = -10
\end{cases}
$$

Aproximação inicial x⁽⁰⁾ = (0, 0, 0), critério de parada ‖x⁽ᵏ⁾ − x⁽ᵏ⁻¹⁾‖∞ < 10⁻⁵.

## 🎯 O que foi feito

1. Escrita do sistema na forma matricial `Ax = b`.
2. Verificação de **dominância diagonal** por linhas.
3. Dedução das fórmulas iterativas de Gauss–Seidel e cálculo manual das três primeiras iterações.
4. **Implementação em Python** do método.
5. Tabela das iterações (`k`, `x`, `y`, `z`, erro em norma infinito).
6. **Gráficos:**
   - evolução de `x`, `y` e `z` ao longo das iterações;
   - erro entre iterações em escala logarítmica.

## 📊 Resultado

- Convergência em **6 iterações**.
- Solução aproximada: **x ≈ 1, y ≈ 2, z ≈ −1**.
- Erro final ≈ 1,26 × 10⁻⁶.

## ▶️ Como executar

Abra o notebook no Google Colab ou no Jupyter. Dependências: `numpy`, `pandas` e `matplotlib`.

