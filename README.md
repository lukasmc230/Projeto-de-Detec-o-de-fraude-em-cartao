# Detecção de fraude em cartão de crédito

Meu primeiro projeto de machine learning: um notebook que treina modelos para achar fraudes em transações reais.

**Resultado:** o modelo final achou 77 de 95 fraudes do teste, com 50 alarmes falsos.

## O problema

Só 0.17% das transações são fraude. Um modelo que diz "não é fraude" para tudo acerta quase sempre e não serve para nada. Por isso olhei o recall, a precisão e o F1 da classe de fraude, e não a acurácia.

## Preparação dos dados

- Li a base direto pelo [link](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv). Ela não está aqui porque passa do limite de 100 MB do GitHub.
- Tirei as linhas repetidas.
- Usei o log do valor (`np.log1p`) e padronizei com `StandardScaler`.
- Separei 80% para treino e 20% para teste, com `stratify`.
- Dei mais peso para as fraudes no treino.

## Comparação dos modelos

| Modelo | Limiar | Recall | Precisão | F1 |
|---|---|---|---|---|
| Regressão Logística | 0.5 | 0.874 | 0.055 | 0.104 |
| Regressão Logística | 0.3 | 0.874 | 0.025 | 0.049 |
| Random Forest | 0.5 | 0.705 | 0.985 | 0.822 |
| Random Forest | 0.3 | 0.737 | 0.946 | 0.828 |
| XGBoost | 0.5 | 0.758 | 0.923 | 0.832 |
| XGBoost | 0.3 | 0.758 | 0.911 | 0.828 |
| XGBoost ajustado | 0.5 | 0.8 | 0.768 | 0.784 |
| XGBoost ajustado | 0.3 | 0.811 | 0.606 | 0.694 |
| Regressão Logística + Undersampling | 0.5 | 0.874 | 0.066 | 0.123 |
| Regressão Logística + Oversampling | 0.5 | 0.874 | 0.056 | 0.105 |

![Curvas](imagens/curvas.png)

Fiz o ajuste no XGBoost porque ele treina rápido e já calcula os valores SHAP.

## Limiar

Usei 0.3 em vez de 0.5, porque deixar passar uma fraude costuma ser pior do que conferir um alarme falso. No modelo final, o recall foi de 0.8 para 0.811 e a precisão foi de 0.768 para 0.606.

## O que o SHAP mostrou

As variáveis que mais pesaram no geral foram V14, V4, V12, V10, V11.

![SHAP geral](imagens/shap_geral.png)

Também olhei uma fraude que o modelo achou. O que mais puxou para fraude foi V14, V12, V10.

![SHAP de uma transação](imagens/shap_transacao.png)

## O que mudei em relação à Expert

- Tirei as linhas repetidas antes de separar treino e teste.
- Testei o limiar de 0.3 em todos os modelos.
- Comparei undersampling e oversampling.

## O que dá para melhorar

Comparei os modelos no próprio teste. O próximo passo é separar uma parte só para validação.

## Como rodar

Abra o `deteccao_fraude_cartao.ipynb` no Google Colab e execute todas as células.
