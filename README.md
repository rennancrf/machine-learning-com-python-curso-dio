# Análise de Anomalias em Transações de Cartão de Crédito

Este repositório contém um pipeline completo em Python para a detecção de transações fraudulentas em cartões de crédito. O objetivo principal é identificar atividades suspeitas de forma eficiente, minimizando falsos positivos e maximizando a captura de fraudes reais.

## 📊 Sobre a Base de Dados
A análise foi realizada utilizando o conjunto de dados público de transações de cartão de crédito do TensorFlow:
* **Link dos dados:** [Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
* **Características:** O dataset é extremamente desbalanceado (apenas ~0.17% das transações são fraudes) e possui 31 colunas, sendo a maioria delas componentes resultantes de uma transformação PCA (V1 a V28), além do tempo (`Time`), valor da transação (`Amount`) e a classe alvo (`Class`).

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python
* **Processamento e Análise de Dados:** `pandas`, `numpy`
* **Modelagem e Avaliação:** `scikit-learn`, `xgboost`
* **Otimização:** `GridSearchCV`
* **Explicabilidade:** `SHAP (SHapley Additive exPlanations)`
* **Visualização:** `matplotlib`

## 🔄 Pipeline do Projeto

1. **Exploração e Análise Focada:**
   * Identificação do desbalanceamento severo da classe alvo (`Class`).
2. **Engenharia de Features e Pré-processamento:**
   * Criação de escala logarítmica para os valores das transações (`amount_log`).
   * Padronização do valor das transações (`amount_scaled`) utilizando `StandardScaler`.
3. **Divisão de Dados:**
   * Divisão estratificada em 70% treino e 30% teste para preservar a proporção de fraudes em ambos os conjuntos.
4. **Treinamento e Avaliação de Modelos:**
   * **Regressão Logística:** Modelo inicial simples atuando como baseline.
   * **Random Forest:** Introdução de florestas de decisão com balanceamento de pesos (`class_weight="balanced"`).
   * **XGBoost:** Utilização de Gradient Boosting avançado configurado com peso de classe positiva (`scale_pos_weight=10`).
5. **Ajuste de Threshold (Limiar de Decisão):**
   * Implementação de limiar customizado de probabilidade para `0.3` no XGBoost e Regressão Logística, visando otimizar a relação entre Precisão e Recall nas fraudes.
6. **Otimização de Hiperparâmetros:**
   * Uso de `GridSearchCV` focando na otimização da métrica F1-Score para encontrar os melhores parâmetros do XGBoost sem perder a capacidade de generalização.
7. **Explicabilidade do Modelo:**
   * Uso de SHAP para interpretar quais variáveis (como `V4`, `V14` e `V12`) mais impactam as decisões de fraude do modelo.

## 📈 Resultados
O modelo **XGBoost Otimizado com Threshold de 0.3** apresentou os resultados mais robustos e equilibrados para a classe de fraude (1):
* **Precisão:** 91%
* **Recall (Sensibilidade):** 79%
* **F1-Score:** 85%

---
*Desenvolvido no Google Colab.*
