# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a comprehensive statistics and data science project using Jupyter notebooks for statistical analysis, machine learning, and data visualization. The project contains implementations of simple and multiple linear regression with detailed theoretical explanations and practical examples.

## Environment Setup

The project uses a conda environment with Python 3.13 and comprehensive data science packages. To work with this codebase:

```bash
# Activate the statistics environment
conda activate statistics

# Launch Jupyter for notebook development
jupyter notebook
# OR for modern interface
jupyter lab
```

## Project Structure

- **Notebooks**: Primary development happens in Jupyter notebooks
  - `simple_linear_regression.ipynb` - Complete implementation of simple linear regression with theory and practice
  - `multiple_linear_regression.ipynb` - Multiple linear regression implementation
- **Data**: CSV datasets stored in `databases/` directory
- **Environment**: `environment.yml` defines the complete conda environment with all dependencies

## Key Dependencies

The environment includes all essential data science packages:
- **Core**: NumPy, Pandas, SciPy, Scikit-learn, Statsmodels
- **Visualization**: Matplotlib, Seaborn, Plotly, Bokeh
- **Development**: Jupyter Notebook, JupyterLab, IPython

## Data Processing Patterns

When working with CSV data in this project:
- Data files use semicolon (`;`) as separator
- Numeric columns may use European decimal format (comma instead of dot)
- Convert decimal format: `pd.to_numeric(df[col].astype(str).str.replace(",", "."))`
- Always verify data types after loading

## Statistical Analysis Workflow

The notebooks follow a structured approach for regression analysis:
1. **Data exploration** - Load, clean, and describe the dataset
2. **Variable selection** - Use Pearson correlation and significance testing
3. **Model estimation** - Calculate regression parameters (β₀, β₁)
4. **Model validation** - R², F-statistics, parameter significance tests
5. **Inference** - Confidence intervals and predictions

## Visualization Conventions

- Use `plt.style.use('seaborn-v0_8-whitegrid')` for consistent styling
- Create correlation plots with coefficient and p-value annotations
- Include scatter plots with regression lines for model visualization
- Display statistical results in formatted tables

## Notebook Development Standards

### Standard Notebook Structure

All statistical analysis notebooks in this project should follow this consistent structure:

#### 1. Header Section
```markdown
# [Topic] Linear Regression
Brief description in Portuguese explaining the statistical concept and its purpose.

## Porque usar regressao
- **Explicacao**: Como as variáveis X explicam a variabilidade de Y
- **Previsao**: Possue valores de X que preveem Y

## Definições
Mathematical definitions using LaTeX notation for key formulas and concepts.
```

#### 2. Setup Section
```python
# Standard import block (always include all)
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats
from sklearn import linear_model
from sklearn import feature_selection

# Apply consistent styling
plt.style.use('seaborn-v0_8-whitegrid')

# Load dataset with European format handling
df = pd.read_csv('databases/[dataset_name].csv', sep=';')

# Handle European decimal format if needed
numerical_columns = ['col1', 'col2']
for col in numerical_columns:
    df[col] = pd.to_numeric(df[col].astype(str).str.replace(",", "."))
```

#### 3. Data Analysis and Model Definition
```markdown
# Analise e definição do modelo
Um bom modelo requer uma alta qualidade em tres aspectos: **dados**, **modelo** e **estimação**.

## Escolha das variaveis explicativas
### Quantificando a relação entre as variáveis
### Teste de significancia para a relação
### Analise empirica
```

#### 4. Statistical Analysis Framework
Follow the three-step validation process:
1. **Pearson Correlation Analysis** - Quantify relationships
2. **Significance Testing** - Statistical validation using standard function
3. **Empirical Analysis** - Visual verification with plots

#### 5. Parameter Estimation
```markdown
## Estimação dos parametros
Include both theoretical formulas and practical implementation
```

#### 6. Model Evaluation
```markdown
## Analise do modelo
### Coeficiente de determinação
### Significancia da regressão (F-test)
### Significancia dos parametros (t-tests)
### Intervalo de Confiança dos Parâmetros
```

#### 7. Inference and Prediction
```markdown
## Inferência na regressão
### Estimando o valor medio
### Intervalo de confianca para media
### Estimando valores especificos
### Intervalo de confianca para valores especificos
```

### Code Style Guidelines

#### Variable Naming Conventions
```python
# Response and explanatory variables
response_col = 'target_variable_name'
interest_cols = ['var1', 'var2']  # or explanatory_cols
```

#### Standard Functions
```python
# Significance testing function (use in all notebooks)
def significant_test(variable, p_valor, alpha=0.05):
    prefix = f"Hipotese para variavel {variable} => \t"
    if p_valor < alpha:
        return f"{prefix} Decisão: Rejeitar a hipótese nula (H0). (p-valor = {p_valor:.4f} < {alpha})"
    else:
        return f"{prefix} Decisão: Não rejeitar a hipótese nula (H0). (p-valor = {p_valor:.4f} >= {alpha})"
```

#### Visualization Standards
- Use Portuguese titles and labels
- Include correlation coefficients and p-values in plots
- Apply consistent color schemes
- Always include grid with `alpha=0.5` for scatter plots
- Use `tight_layout()` for subplot arrangements

#### Mathematical Notation
- Use LaTeX for all mathematical formulas
- Follow consistent notation: β₀, β₁, etc.
- Include both theoretical formulas and implementation
- Explain statistical concepts in Portuguese

### Statistical Analysis Principles

#### Model Building Approach
1. **Theory First**: Always start with theoretical explanation
2. **Data Exploration**: Comprehensive descriptive analysis
3. **Variable Selection**: Systematic correlation and significance testing
4. **Model Fitting**: Both manual calculations and library implementations
5. **Validation**: Multiple diagnostic approaches
6. **Interpretation**: Clear explanation of results in context

#### Required Diagnostic Tests
- **Correlation Analysis**: Pearson correlation matrices
- **Significance Testing**: Individual parameter and overall model F-tests
- **Model Quality**: R², Adjusted R², confidence intervals
- **Assumptions**: Residual analysis when applicable

#### Documentation Standards
- Write explanations in Portuguese
- Include interpretation of statistical results
- Explain practical implications of findings
- Use academic tone while remaining accessible
- Comment code in English for technical details

## Common Commands

```bash
# Verify installation
python -c "import numpy, pandas, scipy, sklearn, matplotlib, seaborn; print('All packages imported successfully!')"

# Update environment
conda update --all

# Export updated environment
conda env export --name statistics --file environment.yml
```