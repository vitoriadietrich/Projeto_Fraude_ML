# 💳 Detecção de Fraudes com Machine Learning

## 📌 Visão Geral

Este projeto tem como objetivo desenvolver um modelo de Machine Learning capaz de identificar transações fraudulentas em cartões de crédito.

A proposta simula um cenário real do setor financeiro, onde o principal desafio é detectar fraudes — que são raras — em meio a um grande volume de transações legítimas.

---

## 🧠 Problema de Negócio

Instituições financeiras precisam minimizar perdas causadas por fraudes sem prejudicar a experiência do cliente.

Isso gera um trade-off importante entre:

- Detectar o máximo possível de fraudes (**Recall**)  
- Evitar bloquear transações legítimas (**Precision**)  

---

## 🎯 Objetivo

Desenvolver um modelo de classificação que responda:

> "Essa transação é fraude ou não?"

---

## 📊 Dataset

- Fonte: Credit Card Fraud Detection (Kaggle)  
- Dados anonimizados por segurança  
- Dataset altamente desbalanceado:
  - ~99.8% transações normais  
  - ~0.2% fraudes  

---

## ⚙️ Tecnologias Utilizadas

- Python  
- pandas  
- scikit-learn  

---

## 🏗️ Etapas do Projeto

### 1. Carregamento dos Dados
- Leitura e análise inicial do dataset  

### 2. Preparação dos Dados
- Separação entre variáveis (X) e target (y)  
- Divisão em treino e teste  

### 3. Treinamento do Modelo
- Algoritmo utilizado: **Regressão Logística**  

### 4. Avaliação do Modelo
Métricas utilizadas:

- Precision  
- Recall  
- F1-score  

---

## 📈 Resultados


---

## 🧠 Análise dos Resultados

- O modelo apresentou boa **precision (0.80)** para fraudes  
- Porém, o **recall (0.50)** indica que apenas metade das fraudes foram detectadas  

### ⚠️ Insight Importante

A acurácia elevada pode ser enganosa em datasets desbalanceados.

> Um modelo pode parecer muito bom, mas ainda falhar em detectar eventos críticos, como fraudes.

---

## ⚠️ Desafios do Projeto

- Forte desbalanceamento de classes  
- Trade-off entre segurança e experiência do cliente  
- Risco de interpretação incorreta de métricas  

---

## 🔧 Possíveis Melhorias

- Balanceamento de dados (undersampling / oversampling)  
- Testar modelos mais robustos (Random Forest, Gradient Boosting)  
- Ajuste de hiperparâmetros  
- Feature engineering  
- Deploy do modelo (API ou aplicação web)  

---

## 🎯 Aprendizados

- Construção de um pipeline completo de Machine Learning  
- Trabalho com dados reais e desbalanceados  
- Interpretação de métricas além da acurácia  
- Conexão entre decisões técnicas e impacto de negócio  

---

## 🚀 Próximos Passos

- Melhorar a performance do modelo  
- Criar visualizações dos dados  
- Desenvolver uma interface ou API  
- Simular um sistema real de detecção de fraude  

---

## 👩‍💻 Autora

Projeto desenvolvido como parte do aprendizado em Machine Learning e Ciência de Dados, com foco em aplicações reais no setor financeiro.
