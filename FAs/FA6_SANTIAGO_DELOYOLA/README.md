# Formative Assessment 6: Discrimination and Classification (LDA and QDA)

**Author:** Owen Reign Santiago  & Jhen Reyniel Deloyola
**Program:** BS Applied Mathematics (Data Science) – Far Eastern University, Manila  

## Dataset Source
- **Dataset:** UCI Machine Learning Repository – Seeds Dataset  
- **Link:** https://archive.ics.uci.edu/dataset/236/seeds  
- **Description:** The dataset contains 210 wheat kernel observations across three varieties (*Kama*, *Rosa*, and *Canadian*, with 70 observations per variety) measured on seven continuous geometrical properties (`Area`, `Perimeter`, `Compactness`, `Kernel_Length`, `Kernel_Width`, `Asymmetry_Coefficient`, and `Kernel_Groove_Length`).

## Brief Description of the Analysis
This study evaluates whether the three wheat varieties can be classified using their geometrical measurements and compares the performance of **Linear Discriminant Analysis (LDA)** and **Quadratic Discriminant Analysis (QDA)**. 

The workflow includes:
1. **Data Exploration and Preparation:** Summarizing the seven predictors, verifying class balance, and checking for missing values and outliers.
2. **Exploratory Analysis and Assumption Checking:** Visualizing feature distributions, assessing multivariate normality (Shapiro-Wilk, Mardia's test, and Chi-Square Q-Q plots), and testing covariance equality using Box's M-test.
3. **Model Development:** Splitting the dataset into a 70% training set (147 seeds) and 30% testing set (63 seeds) via stratified random sampling (`random_state=42`), and fitting both LDA and QDA models.
4. **Model Evaluation and Comparison:** Evaluating test confusion matrices, accuracy, misclassification rate, one-vs-rest sensitivity and specificity, and 10-fold stratified cross-validation.
5. **Statistical Interpretation:** Analyzing discriminant weights, decision boundaries, covariance structures, and practical recommendations.

### Key Results
- **Box's M-Test:** Rejected equal covariance matrices across varieties ($\text{Box's } M = 707.74$, $p < 0.0001$).
- **Testing Performance (30% Holdout):** Both LDA and QDA achieved **90.48% accuracy** (9.52% misclassification rate) with 100% sensitivity on *Rosa*.
- **10-Fold Cross-Validation:** LDA achieved a higher mean accuracy (**96.19% ± 3.56%**) than QDA (**94.76% ± 3.96%**), making LDA the recommended classifier.

## Repository Structure
```text
├── FA6_SANTIAGO_DELOYOLA.ipynb       # Google Colab / Jupyter Notebook with all Python code and outputs
├── FA6_SANTIAGO_DELOYOLA.pdf         # Rendered statistical report compiled from LaTeX
├── seeds_dataset.txt                # Raw UCI Seeds Dataset file
├── README.md                        # Project overview and instructions for reproduction
