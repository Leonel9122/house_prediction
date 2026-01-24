# House Price Prediction - Lisbon 2026

## Dataset

**Ficheiro:** `lisbon-houses.csv`

O dataset contém informações sobre propriedades em Lisboa com as seguintes características:
- **Colunas removidas na limpeza:** Id, AreaNet, Price M2, Country, Municipality, Parish
- **Variáveis numéricas:** Latitude, Longitude, Bedrooms, Bathrooms, AreaGross, Parking
- **Variáveis categóricas:** PropertyType, PropertySubType
- **Target (Alvo):** Price (Preço em euros)

## Tecnologias Utilizadas

- Python 3.12
- pandas - manipulação de dados
- numpy - operações numéricas
- scikit-learn - machine learning
  - train_test_split - divisão treino/teste
  - StandardScaler - normalização
  - LinearRegression - modelo linear
  - RandomForestRegressor - modelo ensemble
  - Métricas: MAE, RMSE, R²
- matplotlib & seaborn - visualização

## Pipeline de Processamento

### Passo 1: Importação de Bibliotecas
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### Passo 2: Carregamento e Exploração de Dados
```python
dados = pd.read_csv('lisbon-houses.csv')
dados.head()      # Primeiras linhas
dados.shape       # Dimensões
dados.info()      # Informações das colunas
dados.describe()  # Estatísticas descritivas
dados.isnull().sum()  # Valores faltantes
```

### Passo 3: Análise Exploratória

**Visualizações criadas:**
- Boxplot do preço das casas
- Histograma da distribuição de preços
- Scatter plot: Preço vs Área

### Passo 4: Limpeza de Dados
```python
dados_preco_casas = dados.drop(
    columns=["Id", "AreaNet", "Price M2", "Country", "Municipality", "Parish"],
    axis="columns"
)
```

### Passo 5: Preparação de Features

**Separação de variáveis:**
- Features (X): Todas as colunas exceto Price
- Target (y): Coluna Price

**Identificação de tipos:**
```python
colunas_numericas = X.select_dtypes(include=['int64', 'float64']).columns.tolist()
colunas_categoricas = X.select_dtypes(include=['object']).columns.tolist()
```

### Passo 6: Tratamento de Valores Faltantes

**Para variáveis numéricas:** Preenchimento com mediana
```python
valor_mediana = X[coluna].median()
X[coluna] = X[coluna].fillna(valor_mediana)
```

**Para variáveis categóricas:** Preenchimento com moda
```python
valor_moda = X[coluna].mode()[0]
X[coluna] = X[coluna].fillna(valor_moda)
```

### Passo 7: Codificação de Variáveis Categóricas

```python
X = pd.get_dummies(X, columns=colunas_categoricas, drop_first=True, dtype='int')
```

One-Hot Encoding aplicado para converter variáveis categóricas em numéricas.

### Passo 8: Divisão Treino/Teste

```python
from sklearn.model_selection import train_test_split

X_treino, X_teste, y_treino, y_teste = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

- **Treino:** 80% dos dados
- **Teste:** 20% dos dados
- **Random State:** 42 (para reprodutibilidade)

### Passo 9: Normalização Seletiva

```python
from sklearn.preprocessing import StandardScaler

escalador = StandardScaler()
X_treino_escalado[colunas_numericas] = escalador.fit_transform(X_treino[colunas_numericas])
X_teste_escalado[colunas_numericas] = escalador.transform(X_teste[colunas_numericas])
```

**Nota:** Random Forest utiliza dados brutos (não escalados), enquanto baselines usam dados escalados.

## Modelos Treinados

### 1. Baseline Média
- Previsão simples: média de todos os preços de treino
- Utilizado como referência mínima

### 2. Regressão Linear
```python
modelo_lr = LinearRegression()
modelo_lr.fit(X_treino_escalado, y_treino)
y_pred_lr = modelo_lr.predict(X_teste_escalado)
```

Modelo linear com dados escalados.

### 3. Random Forest (Modelo Principal)
```python
modelo_rf = RandomForestRegressor(
    n_estimators=100,     # 100 árvores
    max_depth=15,         # Profundidade máxima
    random_state=42,      # Reprodutibilidade
    n_jobs=-1             # Usar todos os processadores
)
modelo_rf.fit(X_treino, y_treino)
```

Ensemble de árvores de decisão com dados brutos.

##  Métricas de Avaliação

Todos os modelos são avaliados com as seguintes métricas:

- **MAE (Mean Absolute Error):** Erro médio absoluto em euros
- **RMSE (Root Mean Squared Error):** Raiz do erro quadrático médio
- **R² Score:** Coeficiente de determinação (0-1, onde 1 é perfeito)

**Fórmula de Comparação:**
```python
def calcular_metricas(y_true, y_pred, nome_modelo):
    mae = mean_absolute_error(y_true, y_pred)
    rmse = np.sqrt(mean_squared_error(y_true, y_pred))
    r2 = r2_score(y_true, y_pred)
    return [nome_modelo, mae, rmse, r2]
```

##  Simulador de Preço

O notebook inclui um simulador interativo que permite prever o preço de uma casa com base em:

**Entrada do utilizador:**
- Número de quartos (Bedrooms)
- Número de casas de banho (Bathrooms)
- Área bruta em m² (AreaGross)
- Número de lugares de estacionamento (Parking)

**Parâmetros Fixos:**
- Latitude: 38.7136 (Centro de Lisboa)
- Longitude: -9.1394
- Tipo: Homes
- Subtipo: Apartment

**Saída:**
- Preço estimado em euros
- Referência de mercado (mín, médio, máx dos dados de treino)

```python
preco_previsto = modelo_rf.predict(df_user)[0]
print(f"Preço estimado: €{preco_previsto:,.2f}")
```
