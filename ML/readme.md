# IBM HR Analytics: Employee Attrition Prediction & Churn Management

[![Python](https://img.shields.io/badge/Python-3.10%252B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit_Learn-orange.svg)](https://scikit-learn.org/)
[![Streamlit](https://img.shields.io/badge/App-Streamlit-red.svg)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🇵🇹 Português

### Sobre o Projeto
Este projeto de Machine Learning aborda a **rotatividade voluntária de colaboradores (*Employee Attrition*)**. O objetivo principal é desenvolver um modelo preditivo capaz de identificar precocemente funcionários em risco de saída, permitindo que a equipa de Recursos Humanos transite de uma gestão reativa para uma **estratégia preditiva de retenção de talentos**.

### Recursos Tecnológicos
* **Linguagem:** Python
* **Manipulação e Análise:** Pandas, NumPy
* **Machine Learning & Pré-processamento:** Scikit-Learn (`LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`, `StandardScaler`)
* **Persistência de Modelos:** Joblib
* **Interface & Visualização:** Streamlit, Matplotlib, Seaborn

---

### Metodologia e Resultados

1. **Tratamento de Desbalanceamento:** O dataset apresentava forte assimetria (**83.87% Permanece / 16.13% Saiu**). Utilizou-se o parâmetro `class_weight='balanced'` para penalizar os erros na classe minoritária e maximizar o *Recall*.
2. **Engenharia de Atributos:** Aplicação de *One-Hot Encoding* (`pd.get_dummies`) para variáveis categóricas e padronização contínua com *StandardScaler*.
3. **Avaliação e Seleção do Modelo:**
   A prioridade estratégica foi maximizar a deteção de saídas reais (*Recall*), evitando os custos elevados de falsos negativos.

| Modelo | Precision (Classe 1) | Recall (Classe 1) | F1-Score | ROC-AUC | Accuracy Geral | Diagnóstico |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Logistic Regression (Escolhido)** | 0.35 | **0.62** | **0.44** | **0.7983** | 0.7517 | **Equilibrado / Produção** |
| **Decision Tree (depth=5)** | 0.36 | 0.53 | 0.43 | 0.6517 | 0.7721 | Equilibrado |
| **Random Forest (depth=6)** | **0.50** | 0.34 | 0.41 | 0.7683 | **0.8401** | *Overfitting Acentuado* |

**Justificativa Técnica:** Embora o *Random Forest* apresente maior *Accuracy* global (84%), sofreu de *overfitting* acentuado e falhou criticamente na captura de saídas reais (*Recall* de apenas 34%). A **Regressão Logística** foi selecionada por garantir estabilidade, excelente capacidade de generalização e o **maior Recall (62%) e ROC-AUC (0.7983)**.

---

### Principais Insights de Negócio
* **Horas Extraordinárias (`OverTime`):** O principal motor de aceleração do *churn*.
* **Experiência Total (`TotalWorkingYears`):** Maior volatilidade e risco de saída concentrados em perfis juniores nos primeiros anos.
* **Rendimento Mensal (`MonthlyIncome`):** Fator crítico de fixação salarial face à exigência das funções.

---

## 🇬🇧 English

### About the Project
This Machine Learning project focuses on predicting and mitigating voluntary **Employee Attrition**. The primary goal is to build a robust predictive model that identifies high-risk employees early, empowering Human Resources teams to shift from reactive management to a **proactive talent retention strategy**.

### Tech tools
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning & Preprocessing:** Scikit-Learn (`LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`, `StandardScaler`)
* **Model Persistence:** Joblib
* **Deployment & Visualization:** Streamlit, Matplotlib, Seaborn

---

### Methodology & Results

1. **Handling Class Imbalance:** The dataset showed severe class imbalance (**83.87% Retained / 16.13% Attrition**). Applied `class_weight='balanced'` to penalize misclassifications on the minority class and boost *Recall*.
2. **Feature Engineering:** *One-Hot Encoding* (`pd.get_dummies`) for categorical features and continuous scaling using *StandardScaler*.
3. **Model Evaluation & Selection:**
   The strategic priority was maximizing the detection of actual departures (*Recall*), mitigating the high business costs of false negatives.

| Model | Precision (Class 1) | Recall (Class 1) | F1-Score | ROC-AUC | Overall Accuracy | Diagnosis |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Logistic Regression (Selected)** | 0.35 | **0.62** | **0.44** | **0.7983** | 0.7517 | **Balanced / Production** |
| **Decision Tree (depth=5)** | 0.36 | 0.53 | 0.43 | 0.6517 | 0.7721 | Balanced |
| **Random Forest (depth=6)** | **0.50** | 0.34 | 0.41 | 0.7683 | **0.8401** | *Severe Overfitting* |

**Technical Rationale:** Although *Random Forest* yielded higher overall accuracy (84%), it suffered from severe overfitting and failed to capture true churn cases (*Recall* dropped to 34%). **Logistic Regression** was chosen for its stability, robust generalization, and **highest Recall (62%) and ROC-AUC (0.7983)**.

---

### 💡 Key Business Insights
* **Overtime (`OverTime`):** Identified as the primary driver accelerating employee attrition.
* **Total Working Years (`TotalWorkingYears`):** Higher turnover vulnerability observed among junior profiles during early tenure.
* **Monthly Income (`MonthlyIncome`):** Serves as a critical retention lever relative to job demands.

---

## Como Executar o Projeto / How to Run

1. Clone o repositório / Clone the repository:
   ```bash
   git clone [https://github.com/teu-utilizador/hr-attrition-ml-predict.git](https://github.com/teu-utilizador/hr-attrition-ml-predict.git)
   cd hr-attrition-ml-predict