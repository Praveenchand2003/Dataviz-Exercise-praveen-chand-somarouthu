[![Validate notebooks](https://github.com/Praveenchand2003/Dataviz-Exercise-praveen-chand-somarouthu/actions/workflows/validate-notebooks.yml/badge.svg)](https://github.com/Praveenchand2003/Dataviz-Exercise-praveen-chand-somarouthu/actions/workflows/validate-notebooks.yml)

# Data Visualization: World Happiness Report 2023

An exploratory data-visualisation project using the 2023 World Happiness Report dataset. The notebook examines country-level happiness scores and compares selected regional indicators through interactive charts.

## Research and visualisations

The notebook currently includes:

1. **Country happiness ranking** — an interactive horizontal bar chart comparing reported Ladder Scores across countries.
2. **Happiness gap** — a comparison of the highest- and lowest-scoring countries, with the dataset-wide average shown as a reference.
3. **Selected regional indicators** — grouped comparisons of average logged GDP per capita and freedom to make life choices for a defined selection of countries grouped into regions.

The regional chart covers only the countries explicitly mapped in the notebook. It should not be interpreted as a complete or official regional classification.

## Dataset

The notebook uses the [World Happiness Report 2023 dataset on Kaggle](https://www.kaggle.com/datasets/ajaypalsinghlo/world-happiness-report-2023).

Download `WHR2023.csv` and place it in a local `data/` folder, or attach the dataset in Kaggle Notebooks. The notebook also supports the `WORLD_HAPPINESS_DATA_PATH` environment variable for a custom file location.

## Repository contents

- `DATAVIZ-EXERCISE 1.ipynb` — data exploration and interactive Plotly visualisations.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes local datasets, environments, and generated files.

## Setup

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
```

Activate the environment:

- Windows: `.venv\\Scripts\\activate`
- macOS/Linux: `source .venv/bin/activate`

Install dependencies and launch Jupyter:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

Open `DATAVIZ-EXERCISE 1.ipynb` and run the cells in order.

## Interpretation notes

- Ladder Score is the happiness measure used in the source dataset; it should not be described as a direct measure of every aspect of wellbeing.
- Regional comparisons are descriptive averages, not evidence that one factor causes happiness.
- The notebook's country groupings are manually defined for this exercise and may not match an official statistical regional scheme.

## Future improvements

- Add a reproducible country-to-region mapping with a cited classification source.
- Include missing-value and data-quality checks before plotting.
- Add a concise written insight below each chart.
- Export selected interactive charts to an `outputs/` folder after verifying them.

## Author

**Praveen Chand Somarouthu**

## Notebook validation

Run `python scripts/validate_notebooks.py` to check notebook JSON and Python cell syntax locally. GitHub Actions runs the same check on pushes and pull requests.
