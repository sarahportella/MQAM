# MQAM

Este repositório reúne atividades da disciplina de Métodos Quantitativos Aplicados à Medicina (MQAM).

## ATV3 — Regressão logística

A ATV3 investiga a previsão de doença cardíaca a partir de variáveis demográficas, sintomas e resultados de exames. O trabalho usa a base [Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction), disponibilizada por fedesoriano no Kaggle, e tem como resposta a variável `HeartDisease`.

O relatório foi desenvolvido no notebook [`ATV3/atv3.ipynb`](ATV3/atv3.ipynb) e inclui análise exploratória, pré-processamento, seleção de variáveis com RFECV, comparação com um modelo baseline Dummy, regressão logística com validação cruzada estratificada e busca de hiperparâmetros. Também compara o limiar padrão de classificação com um limiar calibrado pela curva ROC, avaliando acurácia, precisão, recall, F1-score, ROC-AUC e matrizes de confusão.

Como o problema envolve identificar pacientes com doença, o trabalho dá atenção especial ao recall e aos falsos negativos. Os resultados são de caráter acadêmico e não devem ser usados para diagnóstico ou decisão clínica.

## Arquivos da ATV3

- `atv3.ipynb` — análise, modelagem, resultados e relatório.
- `Ativ3_Enunciado1111.pdf` — enunciado da atividade.
- `Slides_RegressaoLogistica.pdf` — material de apoio sobre regressão logística e curva ROC.
- `RegLogistica_Titanic_03.ipynb` — notebook de referência fornecido para calibração do limiar.

## Execução

Abra `ATV3/atv3.ipynb` no Jupyter ou no VS Code com suporte a notebooks e execute as células em ordem. O notebook utiliza Python e bibliotecas como pandas, NumPy, Matplotlib, Seaborn e scikit-learn; também utiliza `kagglehub` para obter a base de dados. A disponibilidade do dataset pelo Kaggle pode exigir conexão à internet e configuração de acesso.

A pasta local `.venv/` está listada no `.gitignore` e não deve ser enviada ao repositório. Dependências podem ser instaladas no ambiente Python usando:

```bash
pip install kagglehub numpy pandas matplotlib seaborn scikit-learn statsmodels scipy
```
