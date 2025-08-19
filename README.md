# 📊 Análise de Evasão de Clientes (Churn)

## 🎯 Objetivo

Este projeto tem como objetivo analisar a evasão de clientes de uma empresa de **Internet e Streaming**, construindo modelos preditivos capazes de identificar padrões e prever a probabilidade de **Churn**.

---

## 📥 1. Carregamento e Exploração dos Dados
- 📂 Importação do dataset.  
- 👀 Análise descritiva inicial (`head`, `shape`, `info`, `describe`).  
- 🔎 Verificação de valores ausentes.  
- 📊 Distribuição da variável alvo **`Churn`**.  

---

## 🛠️ 2. Tratamento de Dados e Pré-processamento
- 🧹 Tratamento de valores ausentes.  
- 🔤 Conversão de variáveis categóricas em numéricas (**Label Encoding / One-Hot Encoding**).  
- 📏 Padronização dos dados (**StandardScaler**).  
- 📌 Verificação da proporção de evasão.  
- 🔗 Análise de Correlação e Separação de Variáveis  
  - Parte 1 ➝ Correlação sem separar `X` e `y`.  
  - Parte 2 ➝ Correlação com `Churn` (após separar `X` e `y`).  
- 🎯 Análises Direcionadas.  
- ✂️ Divisão dos dados em **Treino, Validação e Teste**.  

---

## 🤖 3. Modelagem Preditiva
### 🔮 Modelos Utilizados:
- 🌲 **Random Forest**  
   - Treinamento do modelo.  
   - 📉 Matriz de Confusão e interpretações.  

- 👥 **K-Nearest Neighbors (K-NN)**  
   - Normalização + **SMOTE** para balanceamento.  
   - 📉 Matriz de Confusão + Classification Report e interpretações.  

---

## 📈 4. Avaliação de Desempenho dos Modelos
- 📉 Matriz de confusão.  
- 📊 Métricas: **Acurácia, Precisão, Recall, F1-score**.  

---

## ⚖️ 5. Avaliação de Overfitting e Underfitting
- 🔎 Verificação de possíveis **cenários de overfitting ou underfitting** nos modelos treinados.  

---

## 🧐 6. Interpretações e Conclusões
- ⭐ Variáveis mais relevantes para a previsão de **Churn**.  
- ⚡ Impacto dos coeficientes (**K-NN vs Random Forest**).  
- 🔄 Comparação entre os modelos.  
- ✅ Conclusões finais e insights de negócio.  

---

## 🛠️ Tecnologias Utilizadas
- 🐍 **Python**  
   - 📚 Pandas, NumPy  
   - 🤖 Scikit-learn  
   - 📊 Matplotlib, Seaborn  
   - ⚖️ Imbalanced-learn  
- 📒 **Jupyter Notebook**  

---
