# 💳 Detecção de Fraudes em Cartões de Crédito

Projeto de Ciência de Dados e Machine Learning desenvolvido para identificar transações potencialmente fraudulentas em operações com cartões de crédito.

O objetivo é construir, treinar e avaliar modelos de classificação capazes de identificar fraudes em uma base de dados altamente desbalanceada, utilizando métricas adequadas para problemas de detecção de anomalias.

---

## 🎯 Objetivo do Projeto

Desenvolver modelos de Machine Learning para classificação de transações financeiras, comparando diferentes algoritmos e estratégias de balanceamento de classes.

O projeto busca compreender como melhorar a identificação de transações fraudulentas, considerando o equilíbrio entre Precision, Recall e F1-score.

## 📊 Base de Dados

**Credit Card Fraud Detection**

- Origem: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- Registros: 284.807 transações.
- Variáveis: 30 características preditoras e 1 variável alvo.
- Classe 0: Transações legítimas.
- Classe 1: Transações fraudulentas.

A base apresenta forte desbalanceamento entre as classes, tornando a acurácia uma métrica insuficiente para avaliar os modelos.

## 🛠️ Tecnologias e Bibliotecas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- SHAP
- Google Colab

## ⚙️ Etapas do Projeto

### 1. Análise Exploratória de Dados (EDA)
- Inspeção da estrutura e dos tipos de dados.
- Análise estatística descritiva.
- Identificação do desbalanceamento das classes.
- Análise das distribuições de valores e variáveis temporais.
- Análise de correlação e visualizações.

### 2. Pré-processamento e Engenharia de Features
- Verificação de valores ausentes e duplicatas.
- Criação de variáveis temporais e complementares.
- Separação entre variáveis preditoras e variável alvo.
- Divisão estratificada entre treino e teste.
- Padronização dos dados quando necessária.

### 3. Treinamento dos Modelos
Foram explorados algoritmos de classificação, incluindo:

- Regressão Logística.
- Regressão Logística com `class_weight="balanced"`.
- Árvore de Decisão.
- Random Forest.

### 4. Tratamento do Desbalanceamento

Foram aplicadas duas estratégias para comparar o desempenho dos modelos:

- **Undersampling:** redução da quantidade de exemplos da classe majoritária.
- **Oversampling:** aumento da quantidade de exemplos da classe minoritária.

As técnicas foram aplicadas somente aos dados de treinamento.

### 5. Avaliação e Comparação

Os modelos foram avaliados utilizando métricas adequadas para classificação desbalanceada:

| Métrica | Finalidade |
|---|---|
| Precision | Mede a proporção de previsões positivas corretas. |
| Recall | Mede a capacidade de identificar fraudes reais. |
| F1-score | Equilibra Precision e Recall. |
| ROC-AUC | Avalia a capacidade de separação entre classes. |
| Average Precision | Avalia o desempenho na identificação da classe minoritária. |

### 6. Análise e Interpretabilidade

- Comparação dos resultados dos modelos.
- Análise de diferentes thresholds de classificação.
- Matrizes de confusão.
- Análise de importância das variáveis.
- Interpretação dos resultados com SHAP.

---

## 📈 Resultados

O projeto permite comparar o desempenho do Random Forest em três cenários:

1. Random Forest original.
2. Random Forest com Undersampling.
3. Random Forest com Oversampling.

A comparação considera principalmente Recall, Precision, F1-score e Average Precision, buscando compreender os impactos de cada estratégia na identificação de fraudes.

*Os resultados numéricos devem ser apresentados com base nas métricas obtidas durante a execução do notebook.*

## 📂 Estrutura do Repositório

```text
Deteccao-Fraudes-Cartao/
│
├── notebook/
│   └── deteccao_fraudes.ipynb
│
├── README.md
│
└── requirements.txt
```

## ▶️ Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/Deteccao-Fraudes-Cartao.git
```

2. Entre na pasta:

```bash
cd Deteccao-Fraudes-Cartao
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Abra o notebook no Google Colab ou Jupyter Notebook.

5. Disponibilize o arquivo `creditcard.csv` no ambiente e execute as células na sequência.

## 🧠 Competências Praticadas

- Análise Exploratória de Dados (EDA).
- Manipulação e tratamento de dados com Pandas e NumPy.
- Engenharia de Features.
- Pré-processamento de dados.
- Machine Learning supervisionado.
- Classificação binária.
- Tratamento de dados desbalanceados.
- Avaliação e comparação de modelos.
- Otimização de thresholds.
- Interpretabilidade de modelos com SHAP.
- Visualização e interpretação de dados.

## ⚠️ Observações

Este projeto possui finalidade educacional e foi desenvolvido para praticar conceitos de Ciência de Dados e Machine Learning.

Os resultados obtidos não representam um sistema financeiro de produção. Uma aplicação real exigiria validação adicional, monitoramento contínuo, análise de custos operacionais e estratégias de atualização dos modelos.

---

## 👨‍💻 Autor

**Lucas Braga Scudeler**

Estudante de Ciência da Computação | Interesse em Ciência de Dados, Análise de Dados e Desenvolvimento.

[LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/)

