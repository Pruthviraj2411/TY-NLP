# TY-NLP

This repository contains Jupyter notebooks and the UCI Wine Quality datasets used for machine learning and natural language processing practical work.

## Added notebook: 35-NLP-8.ipynb

`35-NLP-8.ipynb` combines the red and white wine datasets, explores the data, and applies hierarchical (agglomerative) clustering:

- Loads `winequality-red.csv` and `winequality-white.csv`
- Combines both datasets
- Examines the features and quality distribution
- Uses `AgglomerativeClustering` with two clusters
- Compares clusters with the wine quality values
- Creates a dendrogram
- Calculates the silhouette score

## Dataset

The data files are located in:

```text
wine+quality/
├── winequality-red.csv
├── winequality-white.csv
└── winequality.names
```

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- numpy
- scikit-learn
- scipy
- matplotlib

## Setup

From the repository directory:

```bash
cd /Users/pruthvi/Desktop/TY-NLP
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy scikit-learn scipy matplotlib
```

## Run the notebook

```bash
cd /Users/pruthvi/Desktop/TY-NLP
source .venv/bin/activate
jupyter lab
```

Open `35-NLP-8.ipynb` and run all cells from the Jupyter menu.

## Git commands

Add the new notebook and README:

```bash
cd /Users/pruthvi/Desktop/TY-NLP
git add 35-NLP-8.ipynb README.md
git status
git commit -m "Add wine quality clustering notebook and README"
git push
```

To also include changes to `35-NLP-1.ipynb`, run:

```bash
git add 35-NLP-1.ipynb
git commit -m "Update NLP text preprocessing notebook"
git push
```
