# TY-NLP

This repository contains Jupyter notebooks and datasets for Natural Language Processing (NLP) and Machine Learning practical work.

**Author:** Pruthviraj Vaibhavraj Deshmukh  
**Roll No:** EN24107035

## Repository Structure

```text
TY-NLP/
├── 35-NLP-1.ipynb
├── 35_NLP_2.ipynb
├── 35_NLP_8.ipynb
├── 35_NLP_9.ipynb
├── README.md
└── wine+quality/
    ├── winequality-red.csv
    ├── winequality-white.csv
    └── winequality.names
```

## Notebooks

### 1. `35-NLP-1.ipynb` — Text Preprocessing with NLTK

Implements core text preprocessing techniques on a sample NLP corpus:

- Lowercasing and punctuation removal using regular expressions (`re.sub`)
- Sentence tokenization (`sent_tokenize`)
- Word tokenization (`TreebankWordTokenizer`, `wordpunct_tokenize`, `word_tokenize`)
- Stopword removal (`nltk.corpus.stopwords`)
- Stemming (`PorterStemmer`)
- Lemmatization (`WordNetLemmatizer`)

### 2. `35_NLP_2.ipynb` — Spell Checking and Correction (Minimum Edit Distance)

Implements the Minimum Edit Distance (Levenshtein distance) algorithm using dynamic programming (`min_edit(str1, str2)`) for spelling correction, using only pure Python (no external libraries or datasets required):

- Constructs an `(m + 1) × (n + 1)` dynamic programming matrix with cost `1` for insertion, deletion, and replacement, and `0` for matching characters
- Backtracks through the matrix to extract the edit operations (`Match`, `Replace`, `Insert`, `Delete`)
- Prints the DP matrix, total edit distance, and counts of edit operations
- Example run (`"adceg"` → `"abcfg"`):
  - Edit Distance: **2**
  - Operations: `Replace: 2`, `Insert: 0`, `Delete: 0`

### 3. `35_NLP_8.ipynb` — News Classification (AG News)

Classifies news articles from the AG News dataset (`train.csv`, 120,000 samples with `Class Index`, `Title`, and `Description`) into 4 predefined categories:

- Cleans, lowercases, removes English stopwords, and lemmatizes both `Title` and `Description`
- Extracts features using separate `TfidfVectorizer(max_features=5000)` instances for `Title` and `Description`, combined with `scipy.sparse.hstack`
- Splits the dataset 80/20 into training (96,000) and test (24,000) sets
- Trains and evaluates three classifiers with `accuracy_score` and `classification_report`:

| Model | Test Accuracy |
| :--- | :---: |
| Logistic Regression | **91.04%** |
| Multinomial Naive Bayes | 89.80% |
| Random Forest Classifier | 88.73% |

### 4. `35_NLP_9.ipynb` — Wine Quality Hierarchical Clustering

Combines the red and white UCI Wine Quality datasets (6,497 total samples) and applies agglomerative hierarchical clustering:

- Loads and concatenates `winequality-red.csv` and `winequality-white.csv` (`sep=";"`)
- Performs basic exploration (`isnull().sum()`, `describe()`, `info()`)
- Separates feature columns from `quality`
- Applies `AgglomerativeClustering(n_clusters=2)`
  - Cluster 0: 3,764 samples (mean quality: `5.86`)
  - Cluster 1: 2,733 samples (mean quality: `5.76`)
- Generates a Ward-linkage dendrogram (`scipy.cluster.hierarchy`)
- Evaluates clustering with silhouette score: **0.4874**

## Datasets

- **UCI Wine Quality (`wine+quality/`):** Included in this repository (`winequality-red.csv`, `winequality-white.csv`, and `winequality.names`).
- **AG News (`train.csv`):** Not included in this repository. Download the AG News dataset separately and update the CSV path in `35_NLP_8.ipynb` before running.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- `pandas`
- `numpy`
- `scikit-learn`
- `scipy`
- `matplotlib`
- `seaborn`
- `nltk`

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy scikit-learn scipy matplotlib seaborn nltk
```

NLTK resources used in the notebooks are downloaded via `nltk.download(...)` (`punkt`, `stopwords`, `wordnet`, `omw-1.4`).

## Running the Notebooks

```bash
source .venv/bin/activate
jupyter lab
```

Open the desired notebook and run all cells.

> **Note:** Check the file paths in the data-loading cells before executing:
> - `35_NLP_8.ipynb` reads from `/home/admin1/Downloads/train.csv`.
> - `35_NLP_9.ipynb` reads from `/Users/pruthvi/Desktop/TY-NLP/wine+quality/winequality-red.csv` and `winequality-white.csv`.

## Author

- **Name:** Pruthviraj Vaibhavraj Deshmukh
- **Roll No:** EN24107035
- **GitHub:** [@Pruthviraj2411](https://github.com/Pruthviraj2411)
