# NBA Players Performance and Salaries Analysis (2017-2018)

This project analyzes the relationship between **statistical performance** and **player salaries** in the NBA during the 2017-2018 season.  
The analysis was developed as a university project by **Giulia de Innocentiis** and **Tommaso Pozzi**.

## 📊 Dataset
Two datasets were used (source: Kaggle):
- [NBA Season 2017-18 Salary](https://www.kaggle.com/code/koki25ando/nba-salary-prediction-using-multiple-regression/input?select=NBA_season1718_salary.csv)  
- [NBA Season 2017-18 Player Stats](https://www.kaggle.com/code/koki25ando/nba-salary-prediction-using-multiple-regression/input?select=Seasons_Stats.csv)  

The datasets were merged through the unique player name and cleaned from missing values.  
A **variable selection via PCA** was then performed, keeping only the most relevant ones.

## 🔍 Methodology
The project is structured into three main phases:

1. **Model-based Clustering**  
   - Identification of potential groups of players using Gaussian mixtures.  
   - Comparison of models (BIC and ICL).  
   - Interpretation of clusters based on age, rebounds, shooting percentages, and games played.

2. **Model-based Classification**  
   - Division of players into three salary classes: **Low**, **Medium**, **High**.  
   - Estimation of EDDA models and comparison through Cross Validation, BIC, and Classification Error Rate.  
   - Predictive evaluation on a **training/test split** with an accuracy of ≈ **87%**.

3. **Mixture of Experts Model (MoE)**  
   - Use of covariates (selected through PCA) to explain the **salary** variable (log-transformed).  
   - Identification of 3 distinct salary clusters (top players, mid-level players, bench players).  

## 📈 Key Findings
- NBA salaries are **strongly linked to performance**.  
- **Well-defined clusters** were identified:  
  - **Young emerging players** (low salary, few games played).  
  - **Mid-level players** (medium salary, average stats).  
  - **Top players** (high salary, strong performance: e.g., LeBron James, Stephen Curry).  
- The models show **good predictive power**, despite the presence of latent variables (injuries, psychological factors, etc.).

