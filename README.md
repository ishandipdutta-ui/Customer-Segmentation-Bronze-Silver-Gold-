# Customer-Segmentation-Bronze-Silver-Gold- 
# Customer Segmentation using Decision Tree

A machine learning project that classifies customers into **Bronze, Silver or Gold** loyalty segments using a Decision Tree classifier built with scikit-learn.

## Problem Statement
Businesses need to group customers into loyalty tiers so they can target offers and rewards. This project predicts a customer's segment from their purchase behaviour and profile, using rules that are easy to explain.

- **Problem type:** Multi-class classification
- **Algorithm:** Decision Tree
- **Target column:** `customer_segment` (Bronze / Silver / Gold)

## Dataset
`ishandip_decision_tree.xlsx` has 2,000 customer records.

| Column | Description |
|---|---|
| `customer_id` | Unique customer ID |
| `city` | Kolkata, Delhi, Mumbai or Chennai |
| `annual_spend_k` | Annual spend (in thousands) |
| `visits_per_year` | Number of store visits per year |
| `avg_basket_value` | Average basket value |
| `membership_years` | Years as a member |
| `customer_segment` | Target: Bronze, Silver or Gold |

## Project Workflow
1. **Data cleaning**
   - Standardised inconsistent city names (case and whitespace) and labelled missing cities as `Unknown`
   - Removed 29 duplicate rows
   - Flagged impossible or extreme values (negative or very large visits and basket values) as missing
   - Imputed missing numeric values with the median, inside a pipeline so the test data does not leak into training
2. **Exploratory data analysis:** class balance, segment by city, box plots and correlations
3. **Train/test split:** 80/20, stratified by segment
4. **Baseline model:** unrestricted Decision Tree
5. **Hyperparameter tuning:** GridSearchCV with 5-fold cross-validation (criterion, depth, min samples per leaf and per split, pruning)
6. **Evaluation:** accuracy, classification report and confusion matrix
7. **Interpretation:** feature importance, tree plot and text rules
8. **Prediction** for new customers

## Results

| Model | Test accuracy |
|---|---|
| Unrestricted Decision Tree (overfits) | 97.5% |
| **Tuned Decision Tree (max depth 4)** | **99.2%** |

- Cross-validation accuracy of the tuned model: 98.7%
- Precision, recall and F1 are about 0.99 for all three segments

## Key Insights
- `annual_spend_k` is the dominant feature (about 92% importance). `membership_years` is the only other one that matters (about 8%).
- Visits per year, basket value and city add almost no predictive power.
- Rough segment rules the tree learned:
  - Spend up to about 50k: **Bronze**
  - Spend about 50k to 100k: **Silver**
  - Spend above 100k: **Gold** for members of more than 4.5 years or spend above about 150k, otherwise **Silver**

## Tech Stack
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## How to Run
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
jupyter notebook Ishandip_Decision_Tree_Customer_Segmentation.ipynb
```
Keep `ishandip_decision_tree.xlsx` in the same folder as the notebook.

## Repository Structure
```
├── Ishandip_Decision_Tree_Customer_Segmentation.ipynb
├── ishandip_decision_tree.xlsx
└── README.md
```

## Future Improvements
- Try Random Forest or Gradient Boosting and compare accuracy against interpretability
- Add behavioural features such as purchase recency and product categories
- Deploy as a small Streamlit app for live segment prediction

## Author
**Ishandip Dutta** · MBA (Marketing), Bhawanipur Global Campus (MAKAUT)
