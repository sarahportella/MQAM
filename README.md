# MQAM

Este repositório reúne atividades da disciplina de Métodos Quantitativos Aplicados à Medicina (MQAM).

## ATV3 — Regressão logística

A ATV3 investiga a previsão de doença cardíaca a partir de variáveis demográficas, sintomas e resultados de exames. O trabalho usa a base [Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction), disponibilizada por fedesoriano no Kaggle, e tem como resposta a variável `HeartDisease`.

O relatório foi desenvolvido no notebook [`ATV3/atv3.ipynb`](ATV3/atv3.ipynb) e inclui análise exploratória, pré-processamento, seleção de variáveis com RFECV, comparação com um modelo baseline Dummy, regressão logística com validação cruzada estratificada e busca de hiperparâmetros. Também compara o limiar padrão de classificação com um limiar calibrado pela curva ROC, avaliando acurácia, precisão, recall, F1-score, ROC-AUC e matrizes de confusão.

Como o problema envolve identificar pacientes com doença, o trabalho dá atenção especial ao recall e aos falsos negativos. Os resultados são de caráter acadêmico e não devem ser usados para diagnóstico ou decisão clínica.

## Arquivos da ATV3

- `atv3.ipynb` — análise, modelagem, resultados e relatório.

## ATV4 — Análise de agrupamentos e redução de dimensionalidade

A ATV4 investiga a identificação de perfis de comportamento entre clientes de cartão de crédito a partir de variáveis quantitativas. O trabalho usa a base [Credit Card Customers](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers), disponibilizada por Sakshi Goyal no Kaggle, e compara agrupamentos obtidos com K-Means no espaço original e no espaço reduzido por PCA. A variável `Attrition_Flag` é reservada para comparação posterior e não é usada na formação dos grupos.

O relatório foi desenvolvido no notebook [`ATV4/atv4.ipynb`](ATV4/atv4.ipynb) e inclui análise da qualidade dos dados, seleção de variáveis, transformação Yeo–Johnson e padronização. Também aplica PCA para reduzir a dimensionalidade, avalia e compara os agrupamentos dos dois cenários e discute os perfis identificados. A análise tem caráter exploratório.

## Arquivos da ATV4

- `atv4.ipynb` — análise, agrupamentos, resultados e relatório.

## Execução

Abra `ATV3/atv3.ipynb` ou `ATV4/atv4.ipynb` no Jupyter ou no VS Code com suporte a notebooks e execute as células em ordem. Os notebooks utilizam Python e bibliotecas como pandas, NumPy, Matplotlib, Seaborn e scikit-learn; também utilizam `kagglehub` para obter as bases de dados. A disponibilidade dos datasets pelo Kaggle pode exigir conexão à internet e configuração de acesso.

A pasta local `.venv/` está listada no `.gitignore` e não deve ser enviada ao repositório. Dependências podem ser instaladas no ambiente Python usando:

```bash
pip install kagglehub numpy pandas matplotlib seaborn scikit-learn statsmodels scipy
```
