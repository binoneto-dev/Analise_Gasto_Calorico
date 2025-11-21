# Projeto Burns_Calories_Bin - Análise e Classificação

Bem-vindo ao projeto de análise e classificação do gasto calórico de indivíduos durante sessões de treino.  
O objetivo é mostrar como **dados fisiológicos, nutricionais e de treino** podem ser utilizados para prever o gasto calórico em categorias: Low, Medium, High e Very High.

---

## 📄 Coleta de Dados

O dataset contém informações de 54 variáveis, incluindo:

- Dados fisiológicos: `Age`, `Weight (kg)`, `Height (m)`, `Max_BPM`, `Avg_BPM`, `Resting_BPM`, `lean_mass_kg`
- Dados de treino: `Session_Duration (hours)`, `Workout_Type`
- Nutrição: `Calories_Burned`, `cal_from_macros`, `pct_carbs`, `protein_per_kg`, `cal_balance`
- Variável-alvo: `Burns_Calories_Bin` (Low, Medium, High, Very High)

> **Instrução:** Antes de iniciar a modelagem, explore estatísticas descritivas e distribuições para compreender variações e possíveis outliers.

---

## 🔹 Análise Exploratória

### 1. Relação Peso x Calorias Queimadas

- Gráfico de dispersão (`Weight (kg)` vs `Calories_Burned`) com distinção por `Gender`.
- **Observação:** Indivíduos com maior peso tendem a queimar mais calorias, mas intensidade do treino e composição corporal modificam o efeito.

### 2. BPM Médio por Gênero

- Boxplot de `Avg_BPM` por `Gender`.
- **Observação:** Homens e mulheres apresentam variação na frequência cardíaca média; outliers indicam treinos extremamente intensos.

### 3. Matriz de Correlação

- Heatmap de correlação entre variáveis numéricas.
- **Observação:** `Avg_BPM`, `Max_BPM`, `Session_Duration`, `Weight` e `lean_mass_kg` mostram correlação positiva com `Calories_Burned`.

> **Instrução:** Identifique variáveis altamente correlacionadas para selecionar features relevantes e evitar redundâncias.

---

## 🔹 Modelagem com Random Forest

- Modelo escolhido: **Random Forest Classifier**, adequado para classificação multiclasse e captura de relações não-lineares.
- Pré-processamento:
  - One-hot encoding para variáveis categóricas (`Workout_Type`, `Gender`)
  - Divisão treino/teste: 75% / 25%
  - Padronização opcional de variáveis numéricas

### Top 10 Variáveis Mais Importantes

- **Principais features:** `Avg_BPM`, `pct_maxHR`, `pct_HRR`, `lean_mass_kg`, `Weight`, `Session_Duration`, `Workout_Type`
- **Insight:** Intensidade do treino, composição corporal e duração da sessão são os principais preditores.

---

## 🔹 Avaliação do Modelo

### Classification Report

| Classe    | Precision | Recall | F1-score | Support |
| --------- | --------- | ------ | -------- | ------- |
| High      | 0.71      | 0.83   | 0.77     | 12      |
| Low       | 1.00      | 1.00   | 1.00     | 10      |
| Medium    | 1.00      | 0.92   | 0.96     | 12      |
| Very High | 0.71      | 0.62   | 0.67     | 8       |

- **Accuracy geral:** 86%
- **Macro Avg:** Precision 0.86 | Recall 0.84 | F1-score 0.85
- **Weighted Avg:** Precision 0.86 | Recall 0.86 | F1-score 0.86

---

## 🔹 Conclusões e Recomendações

1. **Intensidade do treino é fundamental**

   - `Avg_BPM`, `pct_maxHR` e `pct_HRR` são determinantes para identificar gasto calórico.

2. **Composição corporal influencia significativamente**

   - Indivíduos com maior massa magra ou peso tendem a queimar mais calorias, reforçando a importância de `Weight` e `lean_mass_kg`.

3. **Duração da sessão e tipo de treino**

   - Sessões longas e intensas (HIIT, Strength) → classes “High” ou “Very High”
   - Sessões leves ou Yoga → classes “Low” ou “Medium”

4. **Random Forest é adequado para este problema**

   - Captura relações não-lineares entre intensidade, duração e composição corporal.
   - Modelo robusto e confiável para classificação multiclasse.

> **Instrução Final:** Este projeto serve como guia de análise exploratória, modelagem, interpretação de variáveis e avaliação de performance.  
> Os gráficos e métricas apresentados permitem decisões embasadas sobre treino e gasto calórico, podendo ser utilizados em recomendações fitness personalizadas.
