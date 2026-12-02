# Aula 18 de Novembro — Erros em Métodos de Interpolação

Tarefa investigativa que combina um modelo simplificado de transferência de calor com interpolação numérica: **reconstruir a temperatura ao longo de uma barra aquecida** a partir de medições de sensores e avaliar o erro de cada método.

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Tarefa_Interpolacao_Erros (1).ipynb`](./Tarefa_Interpolacao_Erros%20%281%29.ipynb) | Notebook original da tarefa (enunciado e código-base) |
| [`Tarefa_Interpolacao_Erros_Fernanda_Ribeiro (1).ipynb`](./Tarefa_Interpolacao_Erros_Fernanda_Ribeiro%20%281%29.ipynb) | Notebook resolvido |

## 🌡️ O problema

Barra homogênea de comprimento L = 6 m, com temperaturas fixas nas extremidades (T(0) = 18 °C e T(L) = 20,4 °C) e uma fonte de calor distribuída. Sensores medem a temperatura em posições discretas, e é preciso estimar a temperatura onde não há sensor. O perfil analítico serve como referência para medir os erros.

## 🧮 Métodos comparados

- Polinômio interpolador global de **Lagrange** (forma baricêntrica)
- **Spline linear**
- **Spline quadrática**
- **Spline cúbica natural**

## 📏 Métricas de erro

- **Erro máximo absoluto** (E_max)
- **Erro médio absoluto** (MAE)
- **Raiz do erro quadrático médio** (RMSE)

## 🎯 Etapas

1. **Dados exatos:** sete sensores igualmente espaçados; comparação dos erros dos quatro métodos.
2. **Número e posição dos sensores:** como a quantidade e a distribuição dos sensores afetam o erro.
3. **Estudo de caso e decisão técnica.**
4. **Recomendação técnica:** qual método usar e com quais cuidados.

## ▶️ Como executar

Abra os notebooks no Google Colab ou no Jupyter. Dependências: `numpy`, `pandas`, `matplotlib` e `scipy`.

