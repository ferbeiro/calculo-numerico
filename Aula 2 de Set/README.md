# Aula 2 de Setembro — Atividade Prática II: Estabilidade e Overflow

Investigação da relação entre **estabilidade numérica**, **passo de tempo** e **overflow** em uma simulação simplificada de dinâmica dos fluidos: o escoamento de um fluido entre duas placas paralelas (problema de Couette), resolvido por diferenças finitas explícitas.

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Atividade_Calculo_Numerico_Estabilidade_Overflow_Fernanda_Ribeiro.ipynb`](./Atividade_Calculo_Numerico_Estabilidade_Overflow_Fernanda_Ribeiro.ipynb) | Notebook com simulações, gráficos e discussão |
| [`calculo_numerico-8.pdf`](./calculo_numerico-8.pdf) | Enunciado da atividade (Profa. Raquel J. Lobosco) |

## 🧪 O problema

Fluido inicialmente parado entre duas placas separadas por H = 0,01 m. A placa em y = 0 passa a se mover com U = 1 m/s e a placa em y = H permanece fixa. Viscosidade cinemática ν = 10⁻⁴ m²/s.

## 🎯 O que foi feito

- **Condição de estabilidade:** r = ν·Δt/Δy² ≤ 0,5. Com 21 pontos, Δy = 0,0005 m e Δt_max = 0,00125 s.
  - Δt = 0,001 s → r = 0,40 → **estável**
  - Δt = 0,002 s → r = 0,80 → **instável**
- **Detecção de overflow** em Python com `np.errstate`, comparando `float32` e `float64`.
- **Refinamento da malha:** com 41 pontos, Δt_max cai para 0,0003125 s; um Δt = 0,0002 s (r = 0,32) é estável.
- **Verificação do perfil:** a solução estável converge para o perfil linear estacionário `u(y) = U·(1 − y/H)`, com erro máximo da ordem de 10⁻¹⁴ m/s.

## 📊 Principais resultados

| Tipo | Δt (s) | r | Overflow | Passo da falha |
|---|---|:---:|:---:|:---:|
| float32 | 0,001 | 0,4 | Não | — |
| float32 | 0,002 | 0,8 | Sim | 121 |
| float64 | 0,001 | 0,4 | Não | — |
| float64 | 0,002 | 0,8 | Sim | 917 |

## 💡 Conclusões

- **Instabilidade numérica e overflow não são a mesma coisa.** A instabilidade amplifica erros e gera valores fisicamente incorretos; o overflow acontece depois, quando esses valores ultrapassam a capacidade do tipo numérico.
- Trocar `float32` por `float64` **não elimina** a instabilidade — apenas adia o overflow.
- Refinar a malha exige reduzir o passo de tempo, pois o limite de estabilidade depende de Δy².

## ▶️ Como executar

Abra o notebook no Google Colab ou no Jupyter. Dependências: `numpy`, `pandas` e `matplotlib`.

