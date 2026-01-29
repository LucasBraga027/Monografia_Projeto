# Walkthrough: Análise Econométrica IA x Energia Elétrica

Este documento explica cada seção do notebook `ai_energy_analysis_v2.ipynb` criado para seu projeto.

## 📂 Arquivos Criados

| Arquivo | Localização | Descrição |
| :--- | :--- | :--- |
| `ai_energy_analysis_v2.ipynb` | Downloads | Notebook principal executável |

## 🔍 Explicação de Cada Seção

### Seção 1: Configuração e Carregamento

```python
import pandas as pd
import statsmodels.api as sm
# ... outras bibliotecas
df_raw = pd.read_excel('DATA.xlsx')
```

**O que faz:**
* Importa todas as bibliotecas necessárias (pandas, numpy, matplotlib, statsmodels)
* Carrega seu arquivo `DATA.xlsx` diretamente
* Mostra a estrutura dos dados (colunas, tipos)

### Seção 2: Tratamento e Preparação

**O que faz:**
* Verifica valores nulos e tipos de dados
* Cria variáveis temporais (lags, transformações logarítmicas se necessário)
* Define o índice temporal para análise de séries temporais

### Seção 3: Análise Exploratória (EDA)

**O que faz:**
* Plota a evolução histórica do Consumo de Energia, PIB e Variáveis de IA
* Analisa a correlação linear entre as variáveis (Matriz de Correlação)
* Verifica a estacionariedade das séries (Visual e Testes Estatísticos)

### Seção 4: Modelagem Econométrica

**O que faz:**
* Estima o modelo de Regressão Linear Múltipla (OLS)
* Equação: `Consumo_Energia = α + β1*PIB + β2*Capacidade_IA + ε`
* Apresenta os resultados detalhados (R², Coeficientes, P-valores)
* Realiza diagnósticos de resíduos (Normalidade, Homocedasticidade)

### Seção 5: Cenários e Projeções

**O que faz:**
* Define cenários futuros para a expansão da IA (Cenário Base, Moderado, Acelerado)
* Projeta a demanda de energia elétrica para os próximos anos usando os coeficientes estimados
* Gera gráficos comparativos das projeções de demanda
