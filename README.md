# Classificação de Inadimplência com kNN

## Integrantes

- Geraldo Camargo Costa Maia Junior - gccmj@cin.ufpe.br
- Lucas de Assis Silva - las11@cin.ufpe.br
- Kauan Gabriel de Oliveira - kgo@cin.ufpe.br
- Matheus Miranda Borges dos Santos - mmbs2@cin.ufpe.br
- Guilherme Ricardo de Lemos - grl2@cin.ufpe.br

## 1. Identificação do projeto

- **Instituição:** Universidade Federal de Pernambuco (UFPE)
- **Centro:** Centro de Informática (CIn)
- **Disciplina:** CIN0208 — Ciência de Dados
- **Semestre:** 2026.2
- **Professora:** Juscimara G. Avelino

## 2. Contextualização e objetivos

Este projeto tem como objetivo investigar a aplicação do algoritmo k-Nearest Neighbors (kNN) na classificação de inadimplência de clientes, avaliando o impacto de diferentes técnicas de pré-processamento sobre o desempenho do modelo.

Considerando o desbalanceamento da variável-alvo, o estudo busca identificar configurações capazes de melhorar a identificação dos clientes inadimplentes, considerando métricas mais representativas do problema do que a acurácia isoladamente.

## 3. Base de dados

O conjunto de dados utilizado está disponibilizado no arquivo `dados_credito.csv`.

A base contém 25.000 registros, com atributos relacionados ao perfil e às características financeiras dos clientes.

A variável-alvo é `marcacao_default`, que representa:

- **Classe 0:** cliente adimplente.
- **Classe 1:** cliente inadimplente.

O atributo identificador `cliente` foi excluído das variáveis utilizadas pelo modelo.

## 4. Metodologia

O projeto foi desenvolvido integralmente em Python, utilizando o ambiente Databricks, e organizado em duas etapas principais.

### 4.1. Análise Exploratória de Dados (EDA)

- Investigação da estrutura da base.
- Análise dos tipos de dados.
- Identificação de valores ausentes.
- Análise de distribuições e valores atípicos.
- Investigação das relações entre os atributos.
- Análise do desbalanceamento da variável-alvo.

### 4.2. Tratamento de dados e modelagem

- Separação estratificada dos dados de desenvolvimento e teste.
- Imputação de valores ausentes.
- Escalonamento de atributos numéricos.
- Codificação de atributos categóricos com One-Hot Encoding.
- Seleção de atributos.
- Redução de dimensionalidade com PCA.
- Avaliação de estratégias de balanceamento.
- Construção de pipelines de pré-processamento e classificação.
- Validação cruzada estratificada.
- Treinamento final e avaliação no conjunto de teste reservado.

## 5. Protocolo experimental

A base foi dividida em:

| Conjunto | Registros | Proporção |
|---|---:|---:|
| Desenvolvimento | 20.000 | 80% |
| Teste reservado | 5.000 | 20% |
| Total | 25.000 | 100% |

A divisão foi realizada de maneira estratificada, utilizando `random_state=42`.

Durante o desenvolvimento, foram avaliadas 162 configurações experimentais, utilizando validação cruzada estratificada com 10 folds, totalizando 1.620 ajustes de modelos na grade experimental.

As transformações e estratégias de balanceamento foram ajustadas nos subconjuntos de treinamento de cada fold, evitando a utilização dos dados de validação durante o ajuste dessas operações.

O F1-score da classe inadimplente foi utilizado como principal critério de seleção da configuração vencedora.

Após a seleção, o modelo foi treinado com os 20.000 registros de desenvolvimento e avaliado no conjunto reservado de 5.000 registros.

## 6. Resultados

| Métrica | Referência (CV) | Vencedor (CV) | Teste final |
|---|---:|---:|---:|
| F1-score | 0,0685 | 0,1937 | 0,2063 |
| ROC AUC | 0,6278 | 0,7145 | 0,7373 |
| Acurácia | 93,60% | 65,92% | 67,06% |
| Sensibilidade (Recall) | 3,83% | 66,69% | 69,71% |
| Precisão | 32,19% | 11,33% | 12,10% |

Os resultados demonstram que a combinação de técnicas de pré-processamento e balanceamento aumentou substancialmente a capacidade de identificação dos clientes inadimplentes.

Embora tenha ocorrido uma redução da acurácia global, observou-se uma melhora expressiva no F1-score, na sensibilidade e na ROC AUC, evidenciando a importância da escolha adequada das métricas em problemas com classes desbalanceadas.

## 7. Organização do repositório

| Arquivo | Descrição |
|---|---|
| `01 - Análise exploratória de dados.ipynb` | Notebook de análise exploratória |
| `02 - Modelagem e KNN - Pipeline Original com Teste.ipynb` | Notebook de tratamento, modelagem e avaliação |
| `dados_credito.csv` | Conjunto de dados utilizado |
| `Relatorio_EDA_CIN0208.docx` | Relatório de análise exploratória |
| `Relatorio_Tratamento_Modelagem_CIN0208.docx` | Relatório de tratamento e modelagem |
| `Classificação de inadimplência com kNN.pptx` | Apresentação do projeto |
| `Projeto-CIN0208-26.2 (1).pdf` | Enunciado do projeto |
| `Relatório Consolidado final.pdf` | Relatório final consolidado do projeto |
| `README.md` | Documentação e instruções de reprodução |
| `requirements.txt` | Dependências Python |
| `.gitignore` | Exclusão de arquivos temporários |

## 8. Tecnologias utilizadas

- Python
- Databricks
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook
- GitHub

## 9. Instruções para reprodução dos experimentos

### 9.1. Clonar o repositório

```bash
git clone https://github.com/Camargo-Geraldo/CIN0208-Classificacao-Inadimplencia-KNN.git

cd CIN0208-Classificacao-Inadimplencia-KNN
```

### 9.2. Instalar as dependências

```bash
python -m pip install -r requirements.txt
```

### 9.3. Iniciar o JupyterLab

```bash
python -m jupyter lab
```

### 9.4. Configurar os caminhos

Nos dois notebooks, substitua o caminho original do Databricks por:

```python
caminho = "dados_credito.csv"
```

No notebook 02, altere também a pasta de exportação:

```python
from pathlib import Path
pasta = Path(".")
```

### 9.5. Executar os experimentos

Execute os notebooks 01 e 02, nessa ordem, com todas as células em sequência. A instalação de imbalanced-learn pode ser dispensada se já estiver instalada. A grade pode demorar conforme os recursos disponíveis.

O notebook 02 exporta os arquivos resultados_grade_knn_20000.csv e resultados_grade_knn_20000_por_fold.csv.

As versões originais das dependências não foram integralmente registradas. A reprodução local não foi reexecutada.

## 10. Limitações

- Desbalanceamento da variável-alvo.
- Baixa precisão positiva, apesar da melhora na sensibilidade.
- EDA sobre a base completa antes da separação do teste.
- Ausência de validação externa ou temporal.

## 11. Conclusão

Os resultados evidenciam a importância do pré-processamento, do balanceamento e da escolha de métricas adequadas na classificação de inadimplência com kNN.
