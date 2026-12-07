# Customer High-Spender Prediction (Classification)
Predicting whether a customer will become a **high spender next month**, and comparing seven supervised classification algorithms.
- **Prediction date (cutoff):** 30 September 2026
- **Target:** `high_spender_next_month = 1` if the customer's **net spend in October 2026 ≥ 250 SAR**, otherwise `0`
- **Main rule:** October data is used **only** to build the target, never as model input (no data leakage).
- ## Dataset Description
 
| File | Rows | Columns | One row represents |
|---|---|---|---|
| `customer_profiles_challenge.csv` | 420 | 11 | one customer |
| `customer_transactions_challenge.csv` | 4,887 | 13 | one order (June–October 2026) |
 
- **Customer profiles:** age, household size, annual income, city, loyalty tier, preferred channel, marketing opt-in, customer since, support tickets, app sessions.
- **Transactions:** order date, sales channel, product category, quantity, item subtotal, discount, shipping fee, refund amount, order status, payment method, promo code.
- The tables are linked by `customer_id` (one customer → many orders).

- ## Feature
 
All behavioural features use **only June–September 2026** data (one row per customer).
 
| Category | Features |
|---|---|
| RFM | `frequency`, `recency_days` |
| Order behaviour | `median_order_value`, `avg_order_value` |
| Discounts | `total_discount` |
| Cancellations | `cancellation_rate` |
| Variety | `category_diversity` |
| Time-based | `spend_last_30days` |
| Profile | `age`, `household_size`, `annual_income_sar`, `customer_tenure_days`, `tenure_missing`, `marketing_opt_in`, city and channel dummies |
 
`loyalty_tier`, `support_tickets_90d` and `app_sessions_30d` were **excluded** because of possible data leakage.
 
**Final feature matrix:** 420 customers × 22 features
 ## Model Implementation
 
Seven classification algorithms were trained on the same stratified split. Hyperparameters were tuned with **5-fold GridSearchCV** using **F1** as the selection metric.
 
| Model | Hyperparameters tuned |
|---|---|
| Logistic Regression | none |
| K-Nearest Neighbors | `n_neighbors`, `weights`, `p` |
| Decision Tree | `max_depth`, `min_samples_leaf`, `criterion` |
| Random Forest | `n_estimators`, `max_depth`, `min_samples_leaf`, `max_features` |
| Gradient Boosting | `n_estimators`, `learning_rate`, `max_depth`, `subsample` |
| SVC | `kernel`, `C`, `gamma`, `degree` |
| Naive Bayes (Gaussian) | `var_smoothing` |
