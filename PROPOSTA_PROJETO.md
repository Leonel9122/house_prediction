# PROPOSTA DE PROJETO: Sistema de Previsão de Preços de Casas em Lisboa

## 1. Declaração do Problema e Definição da Tarefa

### Problema
O mercado imobiliário de Lisboa é altamente dinâmico, dificultando a avaliação rápida e precisa de preços de propriedades. Compradores, vendedores e agentes imobiliários enfrentam dificuldades em determinar preços justos para casas com base em características específicas.

### Tarefa
Desenvolver um **sistema de previsão de preços de propriedades** que, dado um conjunto de características de uma casa (localização, área, número de quartos, etc.), estime o seu preço de venda em EUR.

**Entrada:** Características da propriedade
- Localização (latitude, longitude)
- Número de quartos e casas de banho
- Área bruta (m²)
- Lugares de estacionamento
- Tipo e subtipo de propriedade
- Condição (usado/novo)

**Saída:** Preço estimado em EUR (contínuo)

**Exemplo:**
- Input: 3 quartos, 2 banheiros, 150m², sem estacionamento, Apartment em Lisboa
- Output: €364.468

---

## 2. Comportamento de Entrada/Saída

### Dados Utilizados
**Dataset:** `lisbon-houses.csv` com 248 propriedades
- Fonte: Base de dados de casas em Lisboa
- Atributos: 17 características (Price, AreaGross, Bedrooms, etc.)
- Range de preços: €85.000 - €1.700.000
- Localização: Centro de Lisboa (38.7136, -9.1394)

### Exemplos Concretos

| Caso | Input | Output |
|------|-------|--------|
| Pequeno apartamento | 1 qt, 1 bh, 60m², 0 estac | €110.000-€130.000 |
| Apartamento médio | 2 qt, 1 bh, 70m², 0 estac | €155.000-€300.000 |
| Apartamento grande | 3 qt, 2 bh, 150m², 0 estac | €280.000-€450.000 |
| Duplex premium | 5 qt, 3 bh, 380m², 0 estac | €1.000.000+ |

---

## 3. Métrica de Avaliação

### Métricas Utilizadas

1. **MAE (Mean Absolute Error)** - Erro médio em EUR
   - Interpretação direta: quantos EUR o modelo erra em média
   
2. **RMSE (Root Mean Squared Error)** - Penaliza erros grandes
   - Importante para evitar previsões muito erradas
   
3. **R² Score** - Proporção de variância explicada
   - Objetivo: R² > 0.7 (explica >70% da variância dos preços)

### Justificação
- **MAE/RMSE:** Métricas financeiras diretas (EUR), apropriadas para stakeholders
- **R²:** Indica qualidade geral do modelo
- Combinação fornece visão holística do desempenho

---

## 4. Trabalhos Relacionados

1. **Zillow Home Value Prediction (Zestimate)**
   - Algoritmos de ML para estimativa de preços imobiliários
   
2. **Kaggle House Price Prediction Competitions**
   - Modelos Random Forest, Gradient Boosting, redes neurais
   
3. **Estudos académicos em Real Estate**
   - Hedonic pricing models usando regressão linear múltipla
   - Importância de localização (lat/long) e características físicas

4. **Plataformas Portuguesas**
   - Imovirtual, OLX, Idealista usam previsão para sugestões de preço

---

## 5. Baseline e Oráculos

### Baselines (Limites Inferiores)

1. **Baseline Média**
   - Predictor: Preço médio do dataset (€425.000)
   - Esperado: R² ≈ 0, MAE alto
   - Propósito: Verificar se o modelo aprende mais que media

2. **Regressão Linear com Scaling**
   - Modelo simples, interpretável
   - Features escaladas (StandardScaler)
   - Esperado: R² ≈ 0.5-0.6

3. **KNN (k=5) com Scaling**
   - Abordagem baseada em similaridade
   - Esperado: R² ≈ 0.6-0.7

### Oráculo (Limite Superior)

- **Oracle:** Informação perfeita de histórico de vendas semelhantes
- Limite teórico: R² = 0.95+ (variabilidade individual sempre existe)

### Implementação
✓ Todos os baselines foram implementados e comparados

---

## 6. Metodologia

### Abordagem: Machine Learning (Regressão)

**Por que ML?**
- Relações não-lineares entre features (e.g., localização, área)
- Dados suficientes (248 propriedades)
- Problema real e mensurável

### Pipeline de Desenvolvimento

```
1. PRÉ-PROCESSAMENTO
   ├─ Limpeza (valores em falta → mediana/moda)
   ├─ Encoding (One-Hot para variáveis categóricas)
   └─ Scaling (StandardScaler para baselines)

2. DIVISÃO DADOS
   ├─ 80% treino, 20% teste
   └─ Random state = 42 (reprodutibilidade)

3. MODELOS TREINADOS
   ├─ Baselines: Média, Linear Reg, KNN
   └─ Principal: Random Forest (100 árvores, depth=15)

4. AVALIAÇÃO
   ├─ Métricas: MAE, RMSE, R²
   └─ Comparação: RF vs Baselines
```

### Desafios e Fenómenos Capturados

**Desafios:**
- Variabilidade de preços por localização (Lisboa é heterogénea)
- Correlação entre features (área e número de quartos)
- Outliers (propriedades premium com preços excecionais)

**Fenómenos:**
- Relação não-linear: Área e preço (não é linear puro)
- Localização crítica: Mesmo tipo/tamanho, preços variam 2-3x
- Características interativas: Escadas + estacionamento

### Por que Random Forest?

✓ Captura relações não-lineares
✓ Robustez a outliers
✓ Não requer scaling dos inputs
✓ Feature importance automática
✓ Performance consistente em ML imobiliário

---

## 7. Resultados Esperados

**Objetivo:** R² > 0.70 (modelo explica >70% da variância)

**Comparação esperada:**
| Modelo | R² | MAE (EUR) |
|--------|-----|-----------|
| Baseline Média | ~0.00 | ~€300.000 |
| Linear Regression | ~0.55 | ~€200.000 |
| KNN | ~0.60 | ~€180.000 |
| **Random Forest** | **~0.75+** | **~€120.000** |

---

**Conclusão:** Este projeto aborda um problema real com dados suficientes, baselines estabelecidos e metodologia apropriada (Random Forest). A métrica R² é adequada para avaliar a capacidade de previsão do modelo.
