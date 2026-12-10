
Customer Churn Prediction & Threshold Optimization

Business Problem: A baseline churn classifier achieved high overall accuracy on imbalanced utility customer data but captured only 5.5% of actual churners, missing over 94% of at-risk accounts.

Solution:

• Feature Engineering & Modeling (Pandas, Scikit-learn): Cleaned customer usage/contract records and trained a Random Forest classifier to estimate churn probabilities.

• Threshold Tuning: Diagnosed that the default 0.50 probability cutoff suppressed minority-class recall; lowered the decision threshold to 0.15 to align predictions with retention costs.

Key Learnings & Business Value:

• What I Learned: High accuracy is misleading on imbalanced datasets—tuning the classification threshold for precision-recall trade-offs often delivers far bigger gains than hyperparameter tuning alone.

• How It Helps Businesses: Boosted churn recall nearly 7x (from 5.5% to ~38%), giving retention teams a targeted list of at-risk accounts to prioritize before contract cancellation.
