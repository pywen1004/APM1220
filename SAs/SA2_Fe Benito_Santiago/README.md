# Multivariate Statistical Analysis of the Palmer Penguins Dataset

**Course:** APM1220 — Multivariate Statistical Analysis (Summative Assessment 2)  
**Institution:** Far Eastern University (FEU) – Manila  
**Group:** Group 5  
**Members:** Emmanuel Fe Benito, Owen Santiago  

---

## Overview & Research Problem

*Can the three penguin species be told apart using four body measurements, and do the measurements alone form the same groups?*

Using morphological and geographic records from the Palmer Archipelago (Antarctica), this project investigates four core questions:

1. **Species Classification:** How accurately can penguin species (*Adelie*, *Chinstrap*, and *Gentoo*) be classified using bill, flipper, and body mass measurements?
2. **Sexual Dimorphism:** How strongly do body measurements differ between male and female penguins within each species, and which binary classifier predicts sex better?
3. **Unsupervised Structure & Ordination:** Without using species labels, can clustering and multidimensional scaling (MDS) naturally recover the three penguin species and represent their geometric similarities?
4. **Geographic Association:** How strongly are the three penguin species associated with the islands (*Biscoe*, *Dream*, and *Torgersen*) where they were observed?

---

## Dataset Description

This study analyzes the **Palmer Penguins** dataset collected between 2007 and 2009 by Dr. Kristen Gorman and the Palmer Station Long Term Ecological Research (LTER) program (Horst et al., 2020).

- **Sample Size & Cleaning:**
  - **Raw dataset:** $344$ penguin observations ($152$ *Adelie*, $124$ *Gentoo*, $68$ *Chinstrap*; $168$ male, $165$ female, and $11$ rows with missing values).
  - **Cleaned dataset (`df_clean`):** $n = 333$ complete observations after removing $11$ incomplete records:
    - **Adelie:** $146$ ($43.8\%$)
    - **Chinstrap:** $68$ ($20.4\%$)
    - **Gentoo:** $119$ ($35.7\%$)
- **Variables:**
  - **Quantitative measurements (4):** `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`
  - **Categorical variables (3):** `species` (*Adelie*, *Chinstrap*, *Gentoo*), `island` (*Biscoe*, *Dream*, *Torgersen*), `sex` (*female*, *male*)
  - **Study metadata:** `year` (`2007`, `2008`, `2009`)
- **Preprocessing & Train–Test Split:**
  - All four quantitative variables were standardized to mean $0$ and standard deviation $1$ (`df_scaled`) so body mass in grams does not dominate millimeter measurements.
  - For supervised learning (Parts II–III), the cleaned data were partitioned into a **70% training set ($n = 233$)** and **30% test set ($n = 100$)** stratified by `species` (`random_state=1220`).

---

## How to Obtain the Dataset

The Palmer Penguins dataset is released under a **CC-0 (Public Domain)** license. Because our notebook loads the dataset programmatically via Python rather than reading a local CSV file, no separate data file is required to run the code. You can obtain the dataset through any of the following official sources:

### 1. Python Package (`palmerpenguins` — Used in Notebook)
Install the Python wrapper from PyPI:
```bash
pip install palmerpenguins
```
Load the dataset directly as a `pandas.DataFrame`:
```python
from palmerpenguins import load_penguins

df = load_penguins()
```
- **PyPI Package Page:** https://pypi.org/project/palmerpenguins/
- **Python Wrapper Repository:** https://github.com/mcnakhaee/palmerpenguins

### 2. Original R Package & Official Dataset Repository
- **Official GitHub Repository:** https://github.com/allisonhorst/palmerpenguins
- **Documentation Site:** https://allisonhorst.github.io/palmerpenguins/
- **R Installation:** `install.packages("palmerpenguins")`

### 3. Direct Raw CSV Links
- **Official Package CSV (`penguins.csv`):**  
  https://raw.githubusercontent.com/allisonhorst/palmerpenguins/main/inst/extdata/penguins.csv
- **TidyTuesday Mirror CSV:**  
  https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-07-28/penguins.csv

---

## Methodology (Parts I–VII)

1. **Part I — Exploratory Data Analysis & Preparation:** Computed descriptive statistics, species-level summaries, missing-value diagnostics, $1.5 \times \text{IQR}$ outlier checks ($0$ outliers detected), and z-score standardization.
2. **Part II — Discriminant Analysis:** Tested equality of covariance matrices using Box's M test, then fit **Linear Discriminant Analysis (LDA)** and **Quadratic Discriminant Analysis (QDA)** to classify `species` and compare test error rates.
3. **Part III — Binary Classification:** Fit **Binary Logistic Regression** (interpreting odds ratios) and a pruned **CART Decision Tree** (`max_depth=3`) to predict `sex` from body measurements and species.
4. **Part IV — Hierarchical Clustering:** Computed Euclidean distances on standardized features and compared **Ward's**, **Complete**, and **Average** linkage dendrograms cut at $K = 3$.
5. **Part V — Nonhierarchical & Model-Based Clustering:** Evaluated **K-means** ($K = 2$ to $6$, `n_init=20`) using Within-Cluster Sum of Squares (WCSS), the elbow method, and silhouette scores, then compared results against **Gaussian Mixture Models (GMM)** selected via AIC and BIC.
6. **Part VI — Multidimensional Scaling (MDS):** Constructed a $333 \times 333$ Euclidean distance matrix and compared **Classical Metric MDS** and **Nonmetric MDS** across $d = 1$ to $4$ dimensions using Kruskal Stress-1 and Shepard diagrams.
7. **Part VII — Correspondence Analysis:** Built the `species` $\times$ `island` contingency table, performed a Pearson chi-square test of independence, and decomposed total inertia into a 2D symmetric map.

---

## Repository Structure

```text
├── APM1220_SA2_Fe_Benito_Santiago.ipynb   # Google Colab notebook (Parts I–VII code & outputs)
├── APM1220_SA2_Fe_Benito_Santiago.pdf     # Exported report / notebook PDF
└── README.md                              # Project overview, dataset instructions, and methodology
```

---

## Requirements & Execution

- **Environment:** Python 3.9+ (developed and executed in Google Colab)
- **Libraries:** `palmerpenguins`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, `statsmodels`

To reproduce the analysis:
1. Open `APM1220_SA2_Fe_Benito_Santiago.ipynb` in Google Colab or Jupyter Notebook.
2. Run the first cell (`!pip install palmerpenguins`) to install the dataset package.
3. Execute all cells sequentially from top to bottom (`Runtime > Run all`).

---

## References

- Horst, A. M., Hill, A. P., & Gorman, K. B. (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data* (R package). https://github.com/allisonhorst/palmerpenguins
- Gorman, K. B., Williams, T. D., & Fraser, W. R. (2014). Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus *Pygoscelis*). *PLoS ONE*, 9(3), e90081. https://doi.org/10.1371/journal.pone.0090081