# Previsão de Saída de Colaboradores | IBM HR Analytics

[English](README.md) | [Português](README.pt.md)

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-yellow)

Projeto de machine learning que prevê quais os colaboradores em risco de saída, para que os Recursos Humanos atuem antes da demissão. Comparam-se três modelos de classificação, escolhidos pelo **recall**, porque deixar escapar uma saída custa mais do que uma reunião individual a mais.

> **Nota sobre os dados:** o conjunto IBM HR Analytics Employee Attrition é **público e fictício** (criado por cientistas de dados da IBM). Os resultados ilustram o método e não descrevem uma empresa real.

## Resultados em resumo

| Métrica | Valor |
|---|---|
| Colaboradores analisados | 1.470 (16,12% saíram) |
| Modelo escolhido | Regressão Logística |
| Recall em validação cruzada (5 partições) | **71% ± 4** |
| ROC-AUC em validação cruzada (5 partições) | **0,824 ± 0,024** |
| Recall no conjunto de teste de 294 colaboradores | 61,7% (29 de 47 saídas) |
| Precision no conjunto de teste | 35% |

No conjunto de teste, os alertas têm **2,2 vezes mais probabilidade de ser saídas reais** do que uma escolha ao acaso (35% de precision contra 16% de taxa base), mas cerca de 2 em cada 3 alertas são falsos alarmes.

![Matriz de confusão](images/churn_confusion_matrix.png)

## Metodologia

1. **Dados:** 1.470 colaboradores (1.233 ficaram, 237 saíram: 83,88% / 16,12%). Foram removidas 4 colunas constantes ou de identificação.
2. **Pré-processamento:** one-hot encoding nas variáveis categóricas; `StandardScaler` ajustado só ao conjunto de treino, para evitar fuga de dados; divisão estratificada 80/20.
3. **Desbalanceamento:** `class_weight='balanced'`. Os modelos são avaliados por recall, F1 e ROC-AUC, e não pela accuracy.
4. **Modelos:** Regressão Logística, Árvore de Decisão (profundidade 5) e Random Forest (profundidade 6).
5. **Validação:** conjunto de teste e validação cruzada estratificada com 5 partições.

## Comparação de modelos

| Modelo | Precision | Recall | F1 | ROC-AUC | Recall treino → teste | Recall (CV 5) | ROC-AUC (CV 5) |
|---|---|---|---|---|---|---|---|
| **Regressão Logística** (escolhida) | 0,35 | **61,7%** | 0,44 | **0,798** | 79,5% → 61,7% | **0,71 ± 0,04** | **0,824 ± 0,024** |
| Árvore de Decisão | 0,36 | 53,2% | 0,43 | 0,652 | 72,6% → 53,2% | 0,57 ± 0,05 | 0,697 ± 0,028 |
| Random Forest | 0,50 | 34,0% | 0,41 | 0,768 | 81,6% → 34,0% | 0,43 ± 0,03 | 0,794 ± 0,024 |

Precision, recall, F1 e ROC-AUC (primeiras colunas) medem-se no conjunto de teste.

![Comparação de modelos](images/churn_model_comparison.png)

**Porquê a Regressão Logística:** tem o maior recall no teste e na validação cruzada, e o melhor ROC-AUC. A Random Forest atinge 84% de accuracy, o mesmo que prever que ninguém sai (84,0% do conjunto de teste ficou), mas apanha só 34% das saídas. O seu recall também desce de 81,6% no treino para 34,0% no teste, sinal claro de overfitting.

## O que está associado à saída

- **Horas extra:** 30,5% dos colaboradores com horas extra saíram, contra 10,4% dos restantes (2,9 vezes mais).
- **Início de carreira:** o primeiro corte da árvore de decisão está nos **2,5 anos** de experiência total.
- **Colaboradores experientes:** as horas extra e o rendimento mensal são os cortes decisivos da árvore.
- **Coeficientes da Regressão Logística:** horas extra, viagens frequentes e anos desde a última promoção associam-se a maior risco; experiência total, anos com o mesmo gestor e satisfação com o trabalho e o ambiente, a menor risco.

![Associações](images/churn_drivers.png)

São associações num conjunto fictício, e não causas. `JobLevel` e `MonthlyIncome` estão muito correlacionadas, por isso os seus coeficientes não se interpretam individualmente.

## Limitações

- O conjunto de teste tem apenas 47 saídas, por isso o recall é incerto (cerca de 47–74% a 95% de confiança). A validação cruzada é o valor mais fiável.
- Não houve otimização de hiperparâmetros nem do limiar de decisão.
- Conjunto de dados fictício. O modelo está guardado com `joblib`, mas não foi colocado em produção.

## Estrutura do repositório

```
├── hr_attrition_prediction.ipynb   Análise, modelos e avaliação
├── images/                         Figuras usadas neste README
├── models/                         Modelo guardado (joblib)
├── README.md                       Documentação em inglês
└── README.pt.md                    Documentação em português
```

## Como executar

```bash
git clone https://github.com/litomanen/hr_attrition_prediction.git
cd hr_attrition_prediction
pip install pandas numpy scikit-learn matplotlib seaborn joblib jupyter
jupyter notebook hr_attrition_prediction.ipynb
```

Descarrega o conjunto IBM HR Analytics Employee Attrition & Performance (disponível no Kaggle) e coloca o CSV onde o notebook o lê.

---

Parte do meu [portefólio de análise de dados](https://github.com/litomanen).

---

## Como Executar o Projeto / How to Run

1. Clone o repositório / Clone the repository:
   ```bash
   git clone [https://github.com/teu-utilizador/hr-attrition-ml-predict.git](https://github.com/teu-utilizador/hr-attrition-ml-predict.git)
   cd hr-attrition-ml-predict
