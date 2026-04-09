Task 1

Identify which column in the dataset is the label, and which column, if included as a feature, would introduce data leakage. For each, write one sentence justifying your choice.

The Label: repeat_purchase_flag

Justification: This column represents the specific outcome you are trying to predict (the dependent variable), where 1 indicates the event occurred and 0 indicates it did not.

The Data Leakage Feature: discount_used_on_repeat_order

Justification: This column contains information about the repeat purchase itself; since it can only be known after the repeat purchase has already happened, including it would give the model "future" information that wouldn't be available at the time of prediction.


Task 2

Your manager skips straight to training a gradient boosting model. Suggest two steps from the complete ML workflow that should have been completed first, and briefly explain why each step matters before jumping to a complex model.



1. Exploratory Data Analysis (EDA)
Before modeling, you need to understand the underlying patterns, distributions, and anomalies in your retail data.

Reason: EDA helps you identify outliers (like a customer with an unusually high avg_order_value) or missing values that could bias your model. It also allows you to see the correlation between features. For instance, if days_since_last_order is already highly correlated with the repeat_purchase_flag, you might not even need a complex gradient boosting model; a simpler one might suffice.

2. Feature Engineering & Preprocessing
Raw data is rarely in the best format for a machine learning algorithm to digest. This step involves transforming the existing columns into more "informative" features.

Reason: Gradient boosting models are powerful, but they perform significantly better when features are scaled or combined meaningfully. For example, you might create a new feature called customer_loyalty_score by combining order_count_last_90d and avg_order_value. Additionally, you must handle the target leakage risk—notice that discount_used_on_repeat_order likely contains information about the future (the repeat purchase) that wouldn't be available at the time of prediction.

