# scikit_learn Project

This repository is organized as a **standard data science project** inspired by the Cookiecutter Data Science structure.

## Project structure

- `data/`
  - `raw/` – Original, immutable data dumps (e.g., `heightweight.csv`).
  - `processed/` – Cleaned data ready for modeling.
  - `interim/` – Intermediate data between raw and processed.
  - `external/` – Data from third-party sources.
- `notebooks/` – Jupyter notebooks for exploration, EDA, and experiments.
- `src/` – Project source code as a Python package.
  - `src/data/` – Data loading and preprocessing utilities.
  - `src/features/` – Feature engineering code.
  - `src/models/` – Model training, evaluation, and persistence.
  - `src/visualization/` – Plotting and reporting utilities.
- `models/` – Serialized models, model artifacts, and checkpoints.
- `reports/`
  - `figures/` – Generated plots and figures for reports.

## Getting started

1. **Create a virtual environment (recommended)**  
   On Windows (PowerShell):
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start exploring the data**
   - Use the CSV file at `data/raw/heightweight.csv`.
   - Create notebooks in `notebooks/` for EDA and modeling.
   - Put reusable code into the `src/` package so it can be imported from notebooks and scripts.

## Importing the package

From the project root, you can import your code like:

```python
from src.data import ...
from src.features import ...
from src.models import ...
from src.visualization import ...
```

