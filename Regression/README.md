# Customer Next-Month Spending Prediction (Regression)
- **Prediction date (cutoff):** 30 September 2026
- **Target:** each customer's total **net spend in October 2026** (SAR)
- **Main rule:** October data is used **only** to build the target, never as model input (no data leakage).
- ## Dataset Description
 
 
| File | Rows | Columns | One row represents |
|---|---|---|---|
| `customer_profiles_challenge.csv` | 420 | 11 | one customer |
| `customer_transactions_challenge.csv` | 4,887 | 13 | one order (June–October 2026) |
 
- **Customer profiles:** age, household size, annual income, city, loyalty tier, preferred channel, marketing opt-in, customer since, support tickets, app sessions.
- **Transactions:** order date, sales channel, product category, quantity, item subtotal, discount, shipping fee, refund amount, order status, payment method, promo code.
- The tables are linked by `customer_id` (one customer → many orders).
 ## Feature Engineering
 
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

**Final feature matrix:** 420 customers × 22 features.
## Model Implementation
 
Six regression algorithms were trained on the same train/test split. Hyperparameters were tuned with **5-fold GridSearchCV** on the training set, using MAE as the selection metric.
 
| Model | Hyperparameters tuned |
|---|---|
| Linear Regression | none  |
| K-Nearest Neighbors | `n_neighbors`, `weights`, `p` |
| Decision Tree | `max_depth`, `min_samples_leaf`, `min_samples_split` |
| Random Forest | `n_estimators`, `max_depth`, `min_samples_leaf`, `max_features` |
| Gradient Boosting | `n_estimators`, `learning_rate`, `max_depth`, `subsample` |
| SVR | `kernel`, `C`, `epsilon`, `gamma`, `degree` |
