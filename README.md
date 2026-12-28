# Análise de Risco de Crédito

Projeto de ciência de dados para explorar o histórico de clientes de cartão de crédito e estimar a probabilidade de inadimplência no mês seguinte.

## Sobre o projeto

O notebook apresenta a análise exploratória, os gráficos e a comparação entre regressão logística e Random Forest. O conteúdo foi escrito em português para facilitar o estudo e a apresentação em entrevistas.

## Gráficos e principais descobertas

### 1. Taxa de inadimplência

![Distribuição da inadimplência](graficos/01_taxa_inadimplencia.png)

Na base completa, 22,12% dos registros apresentam inadimplência no mês seguinte.

### 2. Histórico de atrasos

![Relação entre meses de atraso e inadimplência](graficos/02_atrasos_inadimplencia.png)

A taxa observada é maior nos grupos com mais meses de atraso. Essa associação não demonstra causalidade.

### 3. Limite de crédito

![Inadimplência por faixa de limite](graficos/03_limite_inadimplencia.png)

Os grupos com limites maiores apresentam taxas menores nesta base. As faixas foram construídas por quantis e podem ter tamanhos diferentes.

### 4. Comparação dos modelos

![Métricas dos modelos no teste](graficos/04_comparacao_modelos.png)

A Random Forest teve maior ROC-AUC, recall e F1 no teste. A regressão logística teve maior precisão com limiar de 0,5.

## Estrutura

```text
analise-risco-credito/
├── analise_risco_credito.ipynb
├── data/
│   └── credit_card.xls
├── graficos/
│   └── arquivos PNG
├── requirements.txt
└── README.md
```

## Como executar

Use Python 3.12. Abra o terminal na pasta do projeto.

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

### Linux ou macOS

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python -m jupyterlab
```

No JupyterLab, abra `analise_risco_credito.ipynb` e execute todas as células pelo menu **Run → Run All Cells**. A planilha original acompanha o projeto. Se ela estiver ausente, o notebook tentará baixá-la da UCI pela internet.

## Etapas

1. Leitura da planilha com Pandas e verificação de nulos e duplicados.
2. Exploração da taxa de inadimplência por histórico de atraso e limite de crédito.
3. Separação estratificada em treino e teste, com 80% e 20% dos registros.
4. Treinamento dos dois modelos com pré-processamento ajustado no treino.
5. Avaliação com precisão, recall, F1, ROC-AUC e matriz de confusão.
6. Interpretação dos coeficientes da regressão logística e discussão das limitações.

O modelo usa limite de crédito, histórico de pagamentos, faturas e valores pagos. ID, sexo, escolaridade, estado civil e idade ficam fora das entradas.

## Resultados no teste

| Modelo | Precisão | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|
| Regressão logística | 0,701 | 0,240 | 0,358 | 0,706 |
| Random Forest | 0,662 | 0,356 | 0,463 | 0,774 |

As classes previstas usam limiar de 0,5. A Random Forest identificou uma parcela maior dos inadimplentes neste teste. A regressão logística teve maior precisão. Os resultados são reproduzíveis com a semente fixa usada no notebook.

Na base completa, 22,12% dos registros apresentaram inadimplência. A taxa foi de 11,71% no grupo sem meses com atraso positivo e de 70,32% no grupo com atraso positivo nos seis meses.

## Para apresentar em uma entrevista

- **Qual era o objetivo?** Estimar a probabilidade de inadimplência no mês seguinte a partir de informações financeiras anteriores.
- **Como evitei vazamento?** Separei treino e teste antes de ajustar a imputação e a padronização. O alvo e os dados demográficos ficaram fora das entradas.
- **O que aprendi?** O histórico de atraso teve forte associação com a inadimplência. A floresta obteve maior ROC-AUC neste teste, enquanto a regressão logística foi mais fácil de interpretar pelos coeficientes.

## Limitações

A base é histórica e refere-se a Taiwan. A divisão aleatória não mede a mudança ao longo do tempo. As probabilidades não foram avaliadas quanto à calibração. Também não foram analisados custos financeiros ou equidade entre grupos. A exclusão de atributos demográficos não garante ausência de vieses. Este projeto é educacional e não deve ser usado diretamente para conceder crédito.

## Tecnologias

Python, Pandas, Matplotlib, Seaborn, Scikit-learn e JupyterLab.

## Fonte dos dados

I-Cheng Yeh. *Default of Credit Card Clients*. UCI Machine Learning Repository. [Página da base](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) · [DOI](https://doi.org/10.24432/C55S3H). Licença dos dados [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). A planilha original foi incluída sem alterações.
