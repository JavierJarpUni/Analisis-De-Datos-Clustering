# Clustering Assignment — Analysis of Netflix Titles

This repository contains the files for the clustering assignment in the "Tendencias de Software" course. The goal is to explore and cluster Netflix titles (movies and TV shows) using unsupervised learning techniques and data analysis.

## Contents

- `Clustering-HW.ipynb` — Jupyter notebook with the full analysis, data cleaning, feature engineering, clustering experiments, visualizations, and conclusions.
- `Netflix TV Shows and Movies.csv` — Original dataset with Netflix catalog metadata used for analysis.
- `.gitignore` — Files and patterns to ignore in git.

## Assignment goals

- Load and clean the Netflix dataset.
- Engineer features suitable for clustering (e.g., genre encoding, release year, duration/type indicators, text features from descriptions).
- Run and compare multiple clustering algorithms (k-means, hierarchical clustering, DBSCAN, etc.).
- Evaluate clusters and present insights with visualizations.

## How to run

1. Install Python (3.8+ recommended) and create a virtual environment.

   python -m venv .venv
   source .venv/bin/activate

2. Install required packages. At minimum you'll need:

   pip install -r requirements.txt

If `requirements.txt` is not present, the notebook typically requires: pandas, numpy, scikit-learn, matplotlib, seaborn, jupyter, and scikit-learn-extra (optional).

3. Start Jupyter and open the notebook:

   jupyter notebook Clustering-HW.ipynb

4. Run the notebook cells in order. The notebook contains explanations and code cells; follow the narrative from data loading to conclusions.

## Notes and assumptions

- The notebook is the primary deliverable and should be executed interactively. It includes code and markdown explanations for each step.
- If you add or change dependencies, consider generating a `requirements.txt` with `pip freeze > requirements.txt` from the virtual environment used to run the notebook.

## Suggested next steps / improvements

- Add a `requirements.txt` with pinned package versions for reproducibility.
- Include example outputs or exported figures in an `outputs/` directory.
- Add unit tests for any reusable data-processing functions if extracting code from the notebook into modules.
