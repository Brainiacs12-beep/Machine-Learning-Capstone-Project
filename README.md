# Machine-Learning-Capstone-Project
# Titanic Survival Prediction: Machine Learning Case Study

A capstone project that predicts whether a passenger survived the Titanic disaster, using supervised machine learning in a Jupyter Notebook. Built as part of the Honeywell Future Skills Internship.

## Business Goal
Predict passenger survival from historical data and identify the factors that influenced survival. This shows how predictive modeling supports risk analysis and decision-making.

## Problem Type
Supervised Learning: Binary Classification (`Survived` = 0 or 1)

## Dataset
The Titanic dataset contains 891 passengers. Each row is a passenger and each column is an attribute.

| Feature | Description |
|---|---|
| `Pclass` | Passenger class (1st, 2nd, 3rd) |
| `Sex` | Gender |
| `Age` | Age in years |
| `SibSp` | Siblings or spouses aboard |
| `Parch` | Parents or children aboard |
| `Fare` | Ticket price |
| `Embarked` | Port of embarkation |
| `Survived` | Target variable (0 = No, 1 = Yes) |

## Project Workflow
1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Handling missing values (median for `Age`, mode for `Embarked`, dropped `Cabin`)
4. Removing irrelevant columns (`PassengerId`, `Name`, `Ticket`, `Cabin`)
5. Encoding categorical variables (`Sex`, `Embarked`, `Pclass`)
6. Train-test split (80% / 20%)
7. Model training
8. Model evaluation and comparison
9. Overfitting check and feature importance
10. Final recommendation

## Models Used
| Model | Description |
|---|---|
| Logistic Regression | Linear model, easy to interpret |
| Decision Tree | Rule-based model with intuitive splits |
| Random Forest | Ensemble of trees, reduces overfitting |
| K-Nearest Neighbours (KNN) | Distance-based classification |

## Evaluation Metrics
Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.

## Results
Test set performance (replace with the numbers from your notebook):

Model                      	Accuracy	         Precision	          Recall	        F1-Score
Logistic Regression        	0.804	              0.793            	0.667	             0.724
Decision Tree	              0.799              	0.837	            0.594	             0.695
Random Forest	              0.827	              0.806	            0.725	             0.763
KNN                        	0.816	              0.810	              0.681            0.740 


## Key Finding
- Women survived at a much higher rate than men
- First-class passengers had better survival rates than third-class passengers
- Gender, fare, age, and passenger class were the most important factors


## Final Recommendation
- If **performance** is the priority: best model from your results, typically Random Forest
- If **interpretability** is the priority: Logistic Regression

## Screenshots

### Model Comparison
![Model Comparison](screenshots/model_comparison.png)

### Confusion Matrices
![Confusion Matrices](screenshots/confusion_matrices.png)

### Feature Importance
![Feature Importance](screenshots/feature_importance.png)

## Project Structure
```
titanic-survival-prediction/
├── titanic_analysis.ipynb
├── titanic.csv
├── screenshots/
│   ├── model_comparison.png
│   ├── confusion_matrices.png
│   └── feature_importance.png
└── README.md
```

## How to Run
1. Clone or download this repository
2. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open `titanic_analysis.ipynb` in Jupyter Notebook
4. Click **Kernel → Restart & Run All**

## Tools and Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook

## Future Improvements
- Tune hyperparameters with GridSearchCV
- Use cross-validation for more reliable results
- Engineer new features such as family size and passenger title
- Try other models such as Gradient Boosting or SVM

## Author
[Your Name]
Honeywell Future Skills Internship
