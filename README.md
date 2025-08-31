# Statistics Project

A comprehensive statistics and data science environment with all essential packages for statistical analysis, machine learning, and data visualization.

## Setup

### Prerequisites

#### 1. Install Miniconda

**macOS:**
```bash
# Download and install Miniconda
brew install --cask miniconda

# Initialize conda for your shell
conda init zsh  # or bash if using bash

# Restart your terminal or run:
source ~/.zshrc  # or ~/.bashrc
```

**Linux:**
```bash
# Download Miniconda installer
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# Install Miniconda
bash Miniconda3-latest-Linux-x86_64.sh

# Follow the installation prompts and restart your terminal
```

**Windows:**
1. Download Miniconda from https://docs.conda.io/en/latest/miniconda.html
2. Run the installer and follow the setup wizard
3. Open Anaconda Prompt from the Start menu

#### 2. Accept Conda Terms of Service (if needed)
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

### Environment Setup

#### Create Environment from YAML File
```bash
# Clone or download this repository
git clone <repository-url>
cd statistics

# Create the statistics environment from the YAML file
conda env create -f environment.yml

# Activate the environment
conda activate statistics
```

#### Alternative: Manual Environment Creation
If you prefer to create the environment manually:
```bash
# Create a new environment with Python 3.13
conda create --name statistics python=3.13 -y

# Activate the environment
conda activate statistics

# Install all packages
conda install -y numpy pandas scipy matplotlib seaborn scikit-learn \
                 jupyter notebook ipython statsmodels plotly bokeh
```

### Verify Installation
```bash
# Check installed packages
conda list

# Test Python imports
python -c "import numpy, pandas, scipy, sklearn, matplotlib, seaborn; print('All packages imported successfully!')"
```

### Launch Jupyter Environment
```bash
# Start Jupyter Notebook
jupyter notebook

# Or start JupyterLab (modern interface)
jupyter lab
```

## Package Overview

This environment includes:

### 📊 Core Data Science & Statistics
- **NumPy** - Numerical computing
- **Pandas** - Data manipulation and analysis
- **SciPy** - Scientific computing
- **Scikit-learn** - Machine learning
- **Statsmodels** - Statistical modeling

### 📈 Visualization
- **Matplotlib** - Basic plotting
- **Seaborn** - Statistical visualization
- **Plotly** - Interactive plots
- **Bokeh** - Interactive web-based visualization

### 🔬 Development Tools
- **Jupyter Notebook** - Classic notebook interface
- **JupyterLab** - Modern notebook environment
- **IPython** - Interactive Python shell

## Usage

Always remember to activate the environment before working:
```bash
conda activate statistics
```

To deactivate when done:
```bash
conda deactivate
```

## Updating the Environment

To update packages:
```bash
conda activate statistics
conda update --all
```

To export updated environment:
```bash
conda env export --name statistics --file environment.yml
```
