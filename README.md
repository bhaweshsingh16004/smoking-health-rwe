Smoking vs Health Outcomes (Real-World Evidence Study)
Overview
This project analyzes the relationship between smoking status and health risk using real-world observational data. The goal is to estimate the association between smoking and cardiovascular risk using epidemiological methods.
Objective
To evaluate whether current smokers have higher odds of adverse health outcomes compared to non-smokers.
Dataset
This project uses the **Smoking and Drinking Dataset with Body Signal** from Kaggle:
 https://www.kaggle.com/datasets/sooyoungher/smoking-drinking-dataset
To run this project:
1. Download dataset from Kaggle
2. Place file in `/data` folder
3. Rename it to: smoking_drinking_dataset_Ver01.csv
Methods
•	Data cleaning and preprocessing
•	Feature engineering (smoking status, high-risk indicator)
•	Exploratory data analysis (EDA)
•	Contingency table construction
•	Odds Ratio (OR) calculation
•	95% Confidence Interval estimation

Key Results
•	Smokers demonstrated higher odds of elevated health risk
•	Odds Ratio quantified the strength of association
•	Confidence intervals assessed statistical significance
Interpretation
The analysis suggests a positive association between smoking and cardiovascular risk indicators in a real-world dataset.
Tools Used
•	Python (Pandas, NumPy)
•	Matplotlib / Seaborn
•	Jupyter Notebook
Project Structure
datalink/
notebook/
outputs/
README.md

How to Run
1.	Clone the repository
2.	Place dataset in /data
3.	Open the notebook and run all cells
Disclaimer
This is an observational analysis and does not establish causation.

