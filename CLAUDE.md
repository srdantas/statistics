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

## Common Commands

```bash
# Verify installation
python -c "import numpy, pandas, scipy, sklearn, matplotlib, seaborn; print('All packages imported successfully!')"

# Update environment
conda update --all

# Export updated environment
conda env export --name statistics --file environment.yml
```