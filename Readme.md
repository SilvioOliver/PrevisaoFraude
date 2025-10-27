Previsão de Fraudes — Projeto de Machine Learning

Este repositório contém um projeto passo a passo para criar um modelo de Machine Learning para prever fraudes. Aqui você encontrará desde a preparação e exploração dos dados até o treinamento, avaliação e otimização de modelos preditivos.

Visão geral

O objetivo é construir um pipeline completo para detecção de fraude, passando por todas as etapas essenciais:

Análise exploratória (variáveis categóricas e numéricas)

Verificação e tratamento de valores faltantes (missing / nulos)

Tratamento e análise de outliers

Visualizações e gráficos para entendimento dos dados

Padronização e normalização de variáveis

Codificação de variáveis categóricas (One-Hot Encoding)

Balanceamento da variável alvo (ex.: SMOTE)

Seleção de variáveis / análise de importância

Treinamento, ajuste de hiperparâmetros e avaliação de modelos

Comparação entre algoritmos (Random Forest, SVM, KNN)

Observação: para balanceamento de classes usamos técnicas como SMOTE (Synthetic Minority Over-sampling Technique) — normalmente implementada com a biblioteca imbalanced-learn (imblearn).


Tecnologias e bibliotecas

Principais pacotes usados (Python):

pandas — manipulação de dados

numpy — operações numéricas

matplotlib / seaborn — visualização

scikit-learn (sklearn) — pré-processamento, modelos, GridSearchCV

imbalanced-learn (imblearn) — SMOTE e outras técnicas de oversampling

joblib — salvar/carregar modelos treinados

Passos principais (pipeline)

Carregamento dos dados

Leitura com pandas, inspeção inicial (head, info, describe).

Análise exploratória (EDA)

Estatísticas descritivas para variáveis numéricas e categóricas.

Histogramas, boxplots, heatmap de correlação.

Tratamento de missing values

Estratégias: remoção, imputação por média/mediana/moda, imputação por modelos.

Tratamento de outliers

Identificação (IQR, Z-score), decisão de remover ou transformar.

Pré-processamento

Normalização / padronização (StandardScaler, MinMaxScaler).

One-Hot Encoding para categóricas.

Balanceamento da variável alvo

Aplicar SMOTE (após separação treino/teste) ou outras técnicas (RandomOverSampler, ADASYN).

Treinamento & validação

Separar treino/teste (ex.: train_test_split, validação cruzada).

Treinar algoritmos: Random Forest, SVM (Support Vector Machine), KNN.

Ajuste fino de hiperparâmetros com GridSearchCV.

Avaliação de modelos

Métricas: acurácia, precisão, recall, F1-score, AUC-ROC, matriz de confusão.

Escolher modelo final com base nas métricas relevantes para detecção de fraude (tipicamente recall / precision e AUC).

Salvar modelo

Exportar o pipeline + modelo com joblib.dump() para implantação.

Boas práticas / Observações

Aplicar SMOTE somente no conjunto de treino (após split) — nunca antes do split.

Ajuste as métricas de avaliação ao contexto: em fraude, minimizar falsos negativos costuma ser prioridade.

Teste também técnicas de feature engineering e seleção (e.g., SelectKBest, feature_importances_).

Documente cada experimento (hiperparâmetros, métricas, observações) para reprodutibilidade.

Referências úteis

scikit-learn — documentação oficial

imbalanced-learn — SMOTE e outras técnicas para dados desbalanceados

Artigos e tutoriais sobre SMOTE e tratamento de classes desbalanceadas