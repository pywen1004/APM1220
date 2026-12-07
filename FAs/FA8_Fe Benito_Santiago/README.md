# Exploratory Cluster Analysis of Wholesale Customers

**Course:** APM1220 – Formative Assessment 8  
**Authors:** Owen Reign Santiago & Emmanuel M. Fe Benito  
**Program:** BS in Applied Mathematics (Data Science) – Far Eastern University – Manila  

---

## Overview
This repository contains the source code, rendered final report, dataset, and supporting visualizations for **Formative Assessment 8: Cluster Analysis – Hierarchical, Nonhierarchical, and Model-Based Clustering**. The study segments $N = 440$ wholesale distributor clients across six annual spending categories (`Fresh`, `Milk`, `Grocery`, `Frozen`, `Detergents_Paper`, and `Delicassen`) using agglomerative hierarchical clustering (Ward's, Complete, and Average linkage), $K$-means clustering, and Gaussian Mixture Models (GMM), then profiles the resulting segments against `Channel` and `Region`.

---

## Repository Structure

```text
APM1220_FA8_Fe_Benito_Santiago/
├── README.md                                  # Assessment description, dataset citation, and reproduction steps
├── APM1220_FA8_Fe_Benito_Santiago.ipynb       # Complete Google Colab / Jupyter Notebook (Parts 1–5)
├── APM1220_FA8_Fe_Benito_Santiago.pdf         # Rendered final statistical report (Part 6)
├── Wholesale customers data.csv               # UCI Wholesale Customers dataset (N = 440)
└── figures and supporting files/              # Generated plots and LaTeX source files
    ├── fig1_distributions.png
    ├── fig2_correlations.png
    ├── fig3_dendrograms.png
    ├── fig4_kmeans_selection.png
    ├── fig5_gmm_bic.png
    ├── fig6_cluster_comparison_pca.jpg
    └── fig7_cluster_profiles.png
```

---

## Dataset Source & Citation
The dataset is obtained from the **UCI Machine Learning Repository** and is included directly in the root directory as `Wholesale customers data.csv`.

* **Official URL:** [https://archive.ics.uci.edu/dataset/292/wholesale+customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers)
* **Citation:** Abreu, N. (2011). *Wholesale customers* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5030X

---

## Instructions for Reproducing the Analysis

### 1. Running the Notebook (Google Colab or Local Jupyter)
1. Open `APM1220_FA8_Fe_Benito_Santiago.ipynb` in **Google Colab** or a local **Jupyter** environment.
2. Ensure `Wholesale customers data.csv` is uploaded to the working directory.
3. Install the required Python libraries if running locally:
   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn
   ```
4. Execute all cells sequentially from **Cell 1 (Part 1)** through **Cell 5 (Part 5)** using `random_state = 42` to reproduce all descriptive tables, clustering metrics, and output figures.

### 2. Compiling the Rendered Report (Optional)
* The final compiled report is available directly in the root directory as `APM1220_FA8_Fe_Benito_Santiago.pdf`.
* If recompiling from the LaTeX source inside `figures and supporting files/`, place all seven figure files (`fig1_distributions.png` through `fig7_cluster_profiles.png`) in the same root directory as the `.tex` file and compile with `pdfLaTeX`.

---

## Summary of Key Findings
* **Optimal Number of Clusters ($K = 3$):** Ward's dendrogram fusion jump, the $K$-means Elbow/Silhouette curves ($\text{WCSS} = 1,553.34$, $\text{Silhouette} = 0.2592$), and the Gaussian Mixture Model BIC minimum ($\text{BIC} = 6,268.32$) all support a 3-cluster segmentation.
* **Recommended Model:** The **3-component Full-Covariance GMM** provides the strongest statistical fit and closest alignment with external business channels ($96.8\%$ Horeca in Component 2 and $80.3\%$ Retail in Component 3), while posterior membership probabilities ($\max_k \hat{\gamma}_{ik} < 0.70$) flag $28$ hybrid clients ($6.4\%$) for targeted cross-selling.
