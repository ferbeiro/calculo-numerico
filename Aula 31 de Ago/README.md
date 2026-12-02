# Aula 31 de Agosto — Atividade Prática I: Erros, Truncamento e Arredondamento

Estudo de como **truncar** e **arredondar** números afeta resultados: primeiro em valores isolados, depois em medidas reais (pressão arterial) e em fórmulas físicas sensíveis a pequenas variações (vazão em tubos).

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| [`Calculo_Numerico_Atividade_I_Resolvida.ipynb`](./Calculo_Numerico_Atividade_I_Resolvida.ipynb) | Notebook com os cálculos, tabelas, gráficos e respostas |

## 🧮 Medidas de erro utilizadas

- **Erro absoluto:** Eₐ = |x − x̃|
- **Erro relativo:** Eᵣ = Eₐ / |x|
- **Erro percentual:** Eₚ = 100 · Eᵣ

## 🎯 Conteúdo

### Parte A — Truncamento e arredondamento
Comparação dos dois métodos para x₁ = 3,14159265, x₂ = 98,76543 e x₃ = 0,00498765, com n de 0 a 4 casas decimais, incluindo gráfico da evolução do erro absoluto em escala logarítmica.

**Conclusão:** o arredondamento gera erro menor ou igual ao do truncamento, pois escolhe o valor mais próximo na precisão adotada. Exemplo, com x₁ e n = 3: truncando, 3,141 (Eₐ = 0,00059265); arredondando, 3,142 (Eₐ = 0,00040735).

### Parte B — Medidas de pressão arterial
Dez medições de pressão (mmHg), originais, arredondadas para inteiros e truncadas, comparando média, mínimo, máximo e amplitude.

| Série | Média (mmHg) | Erro absoluto | Erro percentual |
|---|:---:|:---:|:---:|
| Original | 121,12 | — | — |
| Arredondada | 121,10 | 0,02 | ≈ 0,0165 % |
| Truncada | 120,70 | 0,42 | ≈ 0,3468 % |

### Parte C — Vazão em um tubo de pequeno diâmetro
Usa a lei de Poiseuille, Q = π r⁴ Δp / (8 μ L), com r = 0,80 mm, L = 0,20 m, μ = 3,5 × 10⁻³ Pa·s e Δp = 1200 Pa. Vazão de referência: **Q ≈ 2,757 × 10⁻⁷ m³/s**.

- **C.1:** efeito de arredondar e truncar r, μ e Δp. Só a viscosidade muda (0,0035 → 0,004 ou 0,003 Pa·s), e como Q ∝ 1/μ o arredondamento causa cerca de 12,5 % de erro em Q.
- **C.2:** sensibilidade ao raio, com 201 valores entre 0,70 e 0,90 mm. Como Q ∝ r⁴, um erro de ≈ 1 % no raio gera ≈ 4 % de erro na vazão (ΔQ/Q ≈ 4 Δr/r).

### Parte D — Escoamento em um nanocateter
Mesmo modelo, em escala nanométrica (r₀ = 50 nm, L = 10 µm, Δp = 5000 Pa; Q ≈ 3,506 × 10⁻¹⁹ m³/s). **D.1** avalia o erro geométrico ao variar o raio em até ±5 nm e compara com a aproximação linear de 4 Δr/r.

> ⚠️ A Parte D parou em D.1: o notebook termina nessa etapa, sem as saídas executadas.

## ▶️ Como executar

Abra o notebook no Google Colab ou no Jupyter. Dependências: `numpy`, `pandas` e `matplotlib`.
