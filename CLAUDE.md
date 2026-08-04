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
- **Learnings**: All the theory and concepts learned in the courses, folders by content (like "linear regression" have notebooks with theory, code, interpretation, math context)
- **Analytcs**: Folder `analytics/` have the notebooks with the analysis of the datasets, thats is a real analysis of same content, the database analised define notebook name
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
1. **Data exploration** - Load, clean, and describe the dataset with EDA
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

### Flexible Educational Cell Structure

All notebooks should prioritize **educational context** over efficiency. Each analytical concept must be broken into digestible pieces following the **4-Cell Pattern**: Theory → Code → Interpretation → Mathematical Context.

#### Core Educational Principles

1. **Source Material**: All content must derive from course slides only
2. **Small Focused Cells**: Each cell performs ONE clear educational function
3. **Progressive Complexity**: Build concepts incrementally
4. **Self-Contained Learning**: Each section can be understood independently
5. **Academic Rigor**: Mathematical formulations and statistical foundations

#### Standard Notebook Structure

**1. Header Section** (Markdown)
```markdown
# [Topic] Linear Regression
Brief description in Portuguese explaining the statistical concept and its purpose.

## Porque usar regressao
- **Explicacao**: Como as variáveis X explicam a variabilidade de Y
- **Previsao**: Possue valores de X que preveem Y

## Definições
Mathematical definitions using LaTeX notation for key formulas and concepts.
```

**2. Setup Section** (Code + Context)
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
```

```python
# Load dataset with European format handling
df = pd.read_csv('databases/[dataset_name].csv', sep=';')

# Handle European decimal format if needed
numerical_columns = ['col1', 'col2']
for col in numerical_columns:
    df[col] = pd.to_numeric(df[col].astype(str).str.replace(",", "."))
```

#### 4-Cell Educational Pattern

For every statistical concept or analysis step, follow this pattern:

**🔸 Theory Cell** (Markdown)
```markdown
### [Concept Name]
**Context from slides:** Explain why this step is needed
**Mathematical foundation:** Include formulas, assumptions, conditions
**Hypothesis setup:** If applicable, state H₀ and H₁ clearly
```

**🔹 Code Cell** (Python)
```python
# Single-purpose code block
# Calculate ONE specific thing
# Keep it focused and readable
```

**🔸 Interpretation Cell** (Markdown)
```markdown
**Results:** What do the numbers mean?
**Practical significance:** Real-world implications
**Decision:** Based on statistical criteria
```

**🔹 Mathematical Context Cell** (Markdown)
```markdown
**Formula explanation:** Break down what was calculated
**Statistical context:** Degrees of freedom, distributions used
**Assumptions verified:** What conditions are met/not met
```

#### Topic-Specific Structures

**For Variable Selection:**
1. **Theory**: Why correlation analysis matters
2. **Code**: Calculate Pearson correlation for each variable
3. **Interpretation**: Which variables show strong relationships
4. **Math**: Correlation coefficient interpretation (-1 to 1)

**For Significance Testing:**
1. **Theory**: Hypothesis formulation for the specific test
2. **Code**: Execute one significance test
3. **Interpretation**: Decision based on p-value
4. **Math**: Test statistic distribution and critical values

**For Model Estimation:**
1. **Theory**: Parameter estimation theory (e.g., least squares)
2. **Code**: Fit model or calculate parameters
3. **Interpretation**: What the coefficients represent
4. **Math**: How estimation formulas work

**For Model Comparison:**
1. **Theory**: Why compare models, what criteria to use
2. **Code**: Calculate comparison metrics (AIC, R², F-test)
3. **Interpretation**: Which model is better and why
4. **Math**: Statistical basis for model selection criteria

#### Examples of GOOD vs BAD Cell Structure

**❌ BAD (Monolithic):**
```python
# Big cell doing everything
X = df[['var1', 'var2']]
model = LinearRegression().fit(X, y)
print("R² =", model.score(X, y))
print("Coefficients:", model.coef_)
print("Significance test results...")
# ... 50 more lines
```

**✅ GOOD (Educational):**

**Theory Cell:**
```markdown
### Estimação dos Parâmetros por Mínimos Quadrados
Os parâmetros β₀ e β₁ são estimados minimizando a soma dos quadrados dos resíduos.
**Fórmula:** β₁ = Σ(xi - x̄)(yi - ȳ) / Σ(xi - x̄)²
```

**Code Cell:**
```python
# Estimate model parameters
X = df[['var1']]
y = df['response']
model = LinearRegression().fit(X, y)
```

**Interpretation Cell:**
```markdown
**Resultados:** β₀ = 2.34, β₁ = 0.67
**Interpretação:** Para cada unidade de aumento em X, Y aumenta 0.67 unidades
```

**Math Context Cell:**
```markdown
**Verificação matemática:** β₁ = 0.67 indica relação positiva moderada
**Pressupostos:** Linearidade, homocedasticidade verificadas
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

### Advanced Patterns for Complex Topics

#### Model Comparison and Selection
When comparing multiple models (e.g., additive vs. interaction models):

**🔸 Theoretical Foundation**
```markdown
### Comparação de Modelos: Efeitos Aditivos vs. Multiplicativos
**Modelo Aditivo:** Y = β₀ + β₁X + β₂D + ε (retas paralelas)
**Modelo Multiplicativo:** Y = β₀ + β₁X + β₂D + β₃XD + ε (retas concorrentes)
**Teste:** H₀: β₃ = 0 vs. H₁: β₃ ≠ 0
```

**🔹 Model Estimation (Separate Cells)**
```python
# Model 1: Additive effects only
X_additive = df[['var1', 'dummy']]
model_additive = LinearRegression().fit(X_additive, y)
```

```python
# Model 2: With interaction term
df['interaction'] = df['var1'] * df['dummy']
X_interaction = df[['var1', 'dummy', 'interaction']]
model_interaction = LinearRegression().fit(X_interaction, y)
```

**🔸 Statistical Comparison**
```markdown
**Critérios de Comparação:**
- R² ajustado: Penaliza complexidade adicional
- Teste F: Significância da interação
- AIC/BIC: Balanceiam ajuste e parcimônia
```

**🔹 Formal Testing**
```python
# F-test for nested models
from statsmodels.stats.anova import anova_lm
f_test_result = anova_lm(model_additive, model_interaction)
```

**🔸 Decision and Interpretation**
```markdown
**Resultado do Teste F:** F = 15.2, p < 0.001
**Decisão:** Rejeitar H₀ - Interação é significativa
**Implicação:** Efeito de X varia conforme valor de D
```

#### Residual Analysis Pattern
For model diagnostics, break into assumption-specific blocks:

**🔸 Assumption Theory**
```markdown
### Verificação de Homocedasticidade
**Pressuposição:** Var(εᵢ) = σ² para todo i
**Teste:** Breusch-Pagan H₀: variância constante
**Método visual:** Resíduos vs. valores ajustados
```

**🔹 Diagnostic Calculation**
```python
# Calculate residuals and fitted values
residuals = model.resid
fitted_values = model.predict(X)
```

**🔸 Visual Diagnosis**
```markdown
**Interpretação do gráfico:**
- Padrão aleatório: homocedasticidade
- Padrão cônico: heterocedasticidade
- Tendências: não-linearidade
```

**🔹 Formal Test**
```python
# Breusch-Pagan test
from statsmodels.stats.diagnostic import het_breuschpagan
bp_stat, bp_pvalue, _, _ = het_breuschpagan(residuals, X)
```

#### Categorical Variables Pattern
For dummy variable creation and interpretation:

**🔸 Coding Theory**
```markdown
### Criação de Variáveis Dummy
**Regra k-1:** Para k categorias, criar k-1 dummies
**Categoria de referência:** Grupo omitido (dummy = 0)
**Interpretação:** Coeficiente = diferença em relação à referência
```

**🔹 Dummy Creation**
```python
# Create dummy variable (choose reference category)
df['category_dummy'] = np.where(df['category'] == 'group1', 1, 0)
```

**🔸 Model Interpretation**
```markdown
**Equações por grupo:**
- Grupo referência: Y = β₀ + β₁X
- Grupo codificado: Y = (β₀ + β₂) + β₁X
**Diferença entre grupos:** β₂ (constante para todos os valores de X)
```

### Key Principles for All Patterns

#### 1. Slides-Only Content
- Every concept must derive from course slides
- No external statistical sources or interpretations
- Maintain academic consistency with course material

#### 2. Progressive Learning
- Each 4-cell pattern builds on previous knowledge
- Concepts flow logically from simple to complex
- Mathematical rigor increases appropriately

#### 3. Self-Contained Sections
- Each analytical step can be understood independently
- Complete mathematical context in each section
- No dependency on monolithic code blocks

#### 4. Interpretation Priority
- Statistical significance AND practical meaning
- Real-world implications of results
- Clear decision criteria for hypothesis tests

#### 5. Mathematical Rigor
- Always include formulas and assumptions
- Explain statistical distributions used
- Connect theory to implementation

### Quality Control Checklist

For each statistical concept section, verify:
- [ ] **Theory cell:** Mathematical foundation from slides
- [ ] **Code cell:** Single-purpose, readable implementation
- [ ] **Interpretation cell:** Clear practical meaning
- [ ] **Math cell:** Formula explanation and assumptions
- [ ] **Flow:** Logical progression from previous sections
- [ ] **Independence:** Section stands alone conceptually

## Common Commands

```bash
# Verify installation
python -c "import numpy, pandas, scipy, sklearn, matplotlib, seaborn; print('All packages imported successfully!')"

# Update environment
conda update --all

# Export updated environment
conda env export --name statistics --file environment.yml
```
- prefer using small and doing single thing at code cell