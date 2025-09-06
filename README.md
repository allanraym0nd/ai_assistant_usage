**Analysis Sections & Insights
Part A – Data Loading & Inspection**

Imported libraries (pandas, matplotlib, seaborn).
Loaded the dataset and checked its shape, columns, and first rows.
Identified key variables such as SessionLengthMin, TaskType, StudentLevel, FinalOutcome, AI_AssistanceLevel.

**Part B – Exploratory Data Analysis (EDA)**

Histograms & Boxplots: Distribution of session lengths and differences by student level.
Bar Charts & Countplots: Frequency of sessions by student level and task type.
Pie Charts: Distribution of final outcomes (e.g., success vs. failure).
Scatterplots: Relationship between session length and total prompts.
Line Charts: Average AI assistance level over time.
Heatmaps: Correlations among numeric features.

Insight: Longer sessions often involved more prompts; outcomes varied by student level; strong correlations between session characteristics and outcomes.

**Part C – Descriptive Analysis**

Found average session length per task type.
Identified which discipline had the most sessions.
Compared AI assistance levels across student levels.
Found the most common outcome for graduate students.
Calculated median session lengths by outcome.

Insight: Different disciplines and student levels showed unique usage patterns; graduate students had a distinct dominant outcome.

**Part D – Feature Engineering**

Extracted Year, Month, Day from SessionDate.
Encoded categorical variables (StudentLevel, TaskType).
Created new feature: Prompts per Minute.
Categorized sessions into Short, Medium, Long.

Insight: Engineered features improved ability to differentiate session characteristics and set up for predictive modeling.

**Part E – Predictive Modeling**

Implemented multiple models to predict FinalOutcome and UsedAgain:
Decision Tree
Logistic Regression
Random Forest
KNN
Naive Bayes
Gradient Boosting
XGBoost

Evaluated models using accuracy, confusion matrix, classification reports.
Insight: Ensemble models (Random Forest, Gradient Boosting, XGBoost) generally outperformed simpler models, indicating complex patterns in the data.

**Part F – Model Tuning & Comparison**

Applied cross-validation for stability checks.
Used GridSearchCV to tune hyperparameters for Decision Trees and Random Forest.
Compared all models’ performance on predicting outcomes.
Insight: Hyperparameter tuning significantly improved accuracy. Random Forest and Gradient Boosting emerged as strong contenders for predicting AI assistant session outcomes.

Requirements

Python 3.7+
pandas, matplotlib, seaborn
scikit-learn
xgboost
Jupyter Notebook
