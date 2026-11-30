# MVP – Análise Exploratória e Pré-processamento: Custos Médicos

Análise exploratória e preparação dos dados da base **Medical Cost Personal Datasets** (Kaggle), que mostra o custo médico cobrado por planos de saúde de 1.338 pessoas nos EUA.

## Perguntas investigadas
- **H1:** fumantes têm custos médicos maiores?
- **H2:** o custo aumenta com a idade?
- **H3:** o efeito do IMC (obesidade) sobre o custo é diferente entre fumantes e não fumantes?

## Conteúdo do repositório
| Arquivo | Descrição |
|---|---|
| `MVP_Analise_Custos_Medicos.ipynb` | Notebook com o relatório completo (código, gráficos, decisões e conclusões) |
| `data/insurance.csv` | Cópia dos dados usados |
| `README.md` | Este arquivo |

## Como executar
1. Abra o notebook no Google Colab (link na entrega do MVP).
2. Menu **Ambiente de execução → Executar tudo**.

Os dados são lidos direto do GitHub pela URL *raw*. Não é preciso fazer upload nem ter login.

## Dependências
Python 3.11+, pandas 2.x, numpy, matplotlib, seaborn 0.13 e scikit-learn 1.4+, todos já instalados no Colab. A semente aleatória é `SEED = 42`.

## Fonte dos dados
CHOI, Miri. *Medical Cost Personal Datasets*. Kaggle: https://www.kaggle.com/datasets/mirichoi0218/insurance. Licença: Database Contents License (DbCL) v1.0. Os dados são simulados, com base no livro *Machine Learning with R*, de Brett Lantz.
