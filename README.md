# Predição de Atrasos em Entregas 🚚

## Contexto e Problema de Negócio
A empresa fictícia EntregaCerta enfrenta dificuldades em cumprir os prazos de entrega prometidos aos clientes. Os atrasos podem comprometer a satisfação dos consumidores e aumentar os custos operacionais. Por isso, a empresa busca identificar os fatores associados aos atrasos e prever quais pedidos apresentam maior risco de não serem entregues no prazo.

## Objetivos do Projeto
- Analisar os fatores associados aos atrasos nas entregas, desenvolvendo e comparando modelos de Machine Learning para classificar os pedidos quanto à ocorrência de atrasos.
- Desenvolver um dashboard no Power BI para apoiar a tomada de decisões e contribuir para a melhoria do planejamento logístico.

## Base de Dados
A base de dados é sintética, gerada pelo ChatGPT, e composta por aproximadamente 30 mil registros de pedidos de uma empresa fictícia de comércio eletrônico. Ela possui informações relacionadas às entregas de produtos para diferentes regiões do Brasil, incluindo:
- Características dos pedidos;
- Categorias de produtos;
- Transportadoras e modalidades de envio;
- Distâncias percorridas;
- Prazos prometidos;
- Disponibilidade de estoque;
- Condições operacionais.

## Modelos de Machine Learning
Foram utilizados os seguintes modelos:
- Regressão Logística
- KNN
- Random Forest
- XGBoost

## Avaliação dos Modelos
Os modelos foram avaliados antes e após a otimização dos hiperparâmetros, utilizando as métricas de Acurácia, Precisão, Recall, F1-score e ROC-AUC.

### Antes da Otimização

| Modelo | Acurácia | Precisão | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 64,33% | 62,67% | 50,65% | 56,02% | 67,67% |
| KNN | 53,88% | 48,32% | 40,69% | 44,18% | 54,25% |
| Random Forest | 62,00% | 59,73% | 46,90% | 52,54% | 65,23% |
| XGBoost | 61,52% | 58,37% | 49,54% | 53,59% | 64,09% |

### Após a Otimização

| Modelo | Acurácia | Precisão | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 63,25% | 58,64% | 61,32% | 59,95% | 67,62% |
| KNN | 53,72% | 48,13% | 41,06% | 44,32% | 54,11% |
| Random Forest | 62,45% | 60,11% | 48,38% | 53,61% | 66,08% |
| XGBoost | 63,85% | 62,17% | 49,54% | 55,14% | 66,99% |

### Modelo Selecionado
A Regressão Logística foi selecionada como modelo final por apresentar os melhores resultados de Recall, F1-score e ROC-AUC após a otimização. Como o objetivo do projeto é identificar pedidos com risco de atraso, priorizou-se a capacidade de detectar corretamente os pedidos atrasados.

## Dashboard no Power BI
<img src="dashboard/screenshots/dash.png" alt="Dashboard" width="100%" />

## Principais Descobertas
- O volume de pedidos diminui à medida que a distância de entrega aumenta;
- Aproximadamente 44,8% dos pedidos apresentaram atraso, enquanto 55,2% foram entregues no prazo;
- As maiores correlações com a variável-alvo foram observadas em carga do centro de distribuição (+0,16), disponibilidade de estoque (-0,14), dias prometidos (+0,10) e distância (+0,09), embora todas apresentem baixa intensidade. O estoque como correlação negativa sugere que pedidos com estoque disponível tendem a apresentar menos atrasos.

## Limitações
- Base de dados sintética;
- Desempenho moderado dos modelos, indicando que ainda existem dificuldades na identificação de pedidos que efetivamente apresentarão atrasos;
- Outliers: não foi realizado um tratamento específico, nem avaliado seu impacto no desempenho dos modelos.

## Tecnologias
- Python 
- Pandas 
- Numpy
- Matplotlib
- Plotly
- Seaborn
- Scikit-Learn
- XGBoost
- Power BI

## Como Executar
### 1. Clone o repositório

```bash
git clone https://github.com/elisvw/delivery-delay-prediction.git
```

### 2. Acesse a pasta do projeto

```bash
cd delivery-delay-prediction
```

### 3. Crie e ative um ambiente virtual

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Instale as dependências

```bash
pip install -r requirements.txt
```

### 5. Execute o projeto

Abra o Jupyter Notebook e acesse os arquivos disponíveis na pasta `notebooks` para acompanhar as etapas de análise exploratória, preparação dos dados, treinamento e avaliação dos modelos.

```bash
jupyter notebook
```

O dashboard desenvolvido no Power BI está disponível na pasta `dashboard`.