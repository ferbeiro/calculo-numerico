# Aula 11 de Novembro — Interpolação Polinomial

Atividade guiada para **compreender, explorar e comparar** a interpolação polinomial: o que significa interpolar, como diferenciá-la de extrapolar e quais são suas limitações.

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Atividade_Explanatoria_Interpolacao_Polinomial (1).ipynb`](./Atividade_Explanatoria_Interpolacao_Polinomial%20%281%29.ipynb) | Notebook original da atividade, com o código e as perguntas em branco |
| [`Atividade_Interpolacao_Polinomial_Respostas_Fernanda_Ribeiro (1).ipynb`](./Atividade_Interpolacao_Polinomial_Respostas_Fernanda_Ribeiro%20%281%29.ipynb) | Notebook com as respostas |

## 🎯 Tópicos abordados

1. **Ideia central:** polinômio P(x) que reproduz exatamente os dados, P(xᵢ) = yᵢ.
2. **Nós e grau:** com m nós distintos existe um único polinômio de grau ≤ m − 1.
3. **Construção** com `numpy.polynomial.Polynomial.fit` e conferência nos nós.
4. **Visualizar não é validar:** o gráfico ajuda, mas não prova a qualidade da curva entre os nós nem fora deles.
5. **Interpolação × extrapolação** — cálculo de valores intermediários.
6. **Comparação de ferramentas** (GeoGebra, WolframAlpha, SageMath etc.).
7. **Sensibilidade a erros:** efeito de alterar uma medição.
8. **Fenômeno de Runge:** oscilações com grau alto e nós igualmente espaçados, usando f(t) = 1/(1 + 25t²) com 5, 9 e 15 nós.
9. **Interpolação × regressão.**

## 📊 Exemplos de resultados

- Dados (−2, 9), (−1, 4), (0, 1), (1, 0) → polinômio de grau 2: P(x) = (x − 1)².
- Interpolação do segundo conjunto de medições em x = 1,5 → P(1,5) = 2,3125.
- Ao alterar a medição em x = 2 de 2,7 para 3,2, a estimativa em x = 1,5 passa de 2,3125 para 2,59375.

## ▶️ Como executar

Abra os notebooks no Google Colab ou no Jupyter. Dependências: `numpy` e `matplotlib`.
