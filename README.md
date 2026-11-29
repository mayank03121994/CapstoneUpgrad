# Credit Card Fraud Detection – Capstone Project

## Results at a Glance

| | |
|---|---|
| **Data** | 1,852,394 simulated card transactions (Jan 2019 – Dec 2020), 0.52% fraud |
| **Final model** | Random Forest with ADASYN oversampling |
| **Fraud caught (test-set recall)** | **95%** of fraudulent transactions on unseen data |
| **ROC-AUC (test set)** | **0.95** |
| **Monthly fraud cost** | **$213,462 → $15,083** after deployment |
| **Estimated savings** | **~$198,380 per month (~93% reduction)** |

**Key design choice:** the model is tuned for recall rather than precision. Precision on the fraud class is about 8%, so roughly 1 in 12 flagged transactions is actually fraud. That trade-off is deliberate. A false alarm costs the bank only a $1.5 SMS / call-centre verification, while a missed fraud costs the full transaction amount (about $531 on average). Catching 95% of frauds outweighs the cost of the extra checks by a wide margin. See the [Results](#results) section for details.

# Problem Statement
In the banking industry, detecting credit card fraud using machine learning is not just a trend; it is a necessity for banks, as they need to put proactive monitoring and fraud prevention mechanisms in place. Machine learning helps these institutions reduce time-consuming manual reviews, costly chargebacks and fees, and denial of legitimate transactions.

As a part of the analytics team working on a fraud detection model and its cost-benefit analysis. We need to develop a machine learning model to detect fraudulent transactions based on the historical transactional data of customers with a pool of merchants.Based on your understanding of the model, we have to analyse the business impact of these fraudulent transactions and recommend the optimal ways that the bank can adopt to mitigate the fraud risks.

 

# Understanding and Defining Fraud

Credit card fraud is any dishonest act or behaviour to obtain information without the proper authorisation of the account holder for financial gain. Among the different ways of committing fraud, skimming is the most common one. Skimming is a method used for duplicating information located on the magnetic stripe of the card.  Apart from this, other ways of making fraudulent transactions are as follows:

Manipulation or alteration of genuine cards
Creation of counterfeit cards
Stolen or lost credit cards
Fraudulent telemarketing

Data : https://www.kaggle.com/datasets/kartik2112/fraud-detection/data?select=fraudTest.csv

# Data Understanding

This is a simulated data set taken from the Kaggle website and contains both legitimate and fraudulent transactions. You can download the data set using this link.
The data set contains credit card transactions of around 1,000 cardholders with a pool of 800 merchants from 1 Jan 2019 to 31 Dec 2020. It contains a total of 18,52,394 transactions, out of which 9,651 are fraudulent transactions. The data set is highly imbalanced, with the positive class (frauds) accounting for 0.52% of the total transactions. Now, since the data set is highly imbalanced, it needs to be handled before model building. The feature 'amt' represents the transaction amount. The feature 'is_fraud' represents class labelling and takes the value 1 the transaction is a fraudulent transaction and 0, otherwise.

# Business Impact:

After the model has been built and evaluated with the appropriate metrics, we have demonstrated its potential benefits by performing a cost-benefit analysis which can be presented to the relevant business stakeholders. 

To perform this analysis, we have compared the costs incurred before and after the model is deployed. Earlier, the bank paid the entire transaction amount to the customer for every fraudulent transaction which accounted for a heavy loss to the bank.

Now after the model has been deployed, the bank plans to provide a second layer of authentication for each of the transactions that the model predicts as fraudulent. If a payment gets flagged by the model, an SMS will be sent to the customer requesting them to call on a toll-free number to confirm the authenticity of the transaction. A customer experience executive will also be made available to respond to any queries if necessary. Developing this service would cost the bank $1.5 per fraudulent transaction.

For the fraudulent transactions that are still not identified by the model, the bank will need to pay the customer the entire transaction amount as it was doing earlier.

# Cost-Benefit Analysis


Part I: We have Analysed the dataset and found the following figures:

Average number of transactions per month 
Average number of fraudulent transactions per month
Average amount per fraudulent transaction 

Part II: Compare the cost incurred per month by the bank before and after the model deployment:

Cost incurred per month before the model was deployed = Average amount per fraudulent transaction * Average number of fraudulent transactions per month
Cost incurred per month after the model is built and deployed: Use the test metric from the model evaluation part and the calculations performed in Part I to compute the values given below
 

Let TF be the average number of transactions per month detected as fraudulent by the model and let the cost of providing customer executive support per fraudulent transaction detected by the model = $1.5

Total cost of providing customer support per month for fraudulent transactions detected by the model = 1.5 * TF.
Let FN be the average number of transactions per month that are fraudulent but not detected by the model 

Cost incurred due to these fraudulent transactions left undetected by the model = Average amount per fraudulent transaction * FN
Therefore, the cost incurred per month after the model is built and deployed = 1.5*TF + Average amount per fraudulent transaction * FN
Final savings = Cost incurred before - Cost incurred after.
Thus, the cost incurred now is due to the left out fraudulent transactions that the model fails to detect and the installation cost of the second level authentication service. Hence, the total savings for the bank would be the difference of costs incurred after and before the model deployment.

# Results

## Approach

1. **Data preparation:** parsed timestamps and date of birth, derived `age`, `trans_month` and customer–merchant `distance`, and dropped identifiers and PII (card number, name, street, zip, transaction ID).
2. **Feature engineering:** gender encoding, one-hot encoding of the 14 merchant categories, and a `PowerTransformer` to reduce skew.
3. **Class imbalance:** oversampled the training set with **ADASYN**. The test set (555,719 transactions) was left untouched so the evaluation reflects real-world class balance.
4. **Model comparison:** Logistic Regression → Decision Tree → Random Forest → Random Forest with ADASYN.

## Model Comparison (fraud class)

| Model | Evaluated on | Precision | Recall | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | Train | 0.01 | 0.00 | 0.50 |
| Decision Tree | Train | 0.80 | 0.68 | 0.90 |
| Random Forest | Train | 0.91 | 0.51 | 0.95 |
| **Random Forest + ADASYN (final)** | **Test (unseen)** | **0.08** | **0.95** | **0.95** |

Without oversampling, the models missed most frauds (recall of 0.51 or below). The final model catches 95% of them on unseen data.

**Test-set confusion matrix (final model):**

| | Predicted legit | Predicted fraud |
|---|---|---|
| **Actual legit** | 530,911 | 22,663 |
| **Actual fraud** | 116 | 2,029 |

**Top predictive features:** transaction amount (`amt`, ~74% of importance), followed by transaction month, online shopping and grocery categories, and customer age.

## Cost-Benefit Analysis

| Metric | Value |
|---|---|
| Average transactions per month | 77,183 |
| Average fraudulent transactions per month | 402 |
| Average amount per fraudulent transaction | $531 |
| **Monthly cost before model** (402 × $531) | **$213,462** |
| Transactions flagged by model per month (TF) | 4,037 |
| Verification cost (TF × $1.5) | $6,055.5 |
| Frauds missed per month (FN) | 18 |
| Cost of missed frauds (FN × $531) | $9,027 |
| **Monthly cost after model** | **$15,082.5** |
| **Monthly savings** | **$198,379.5 (~93%)** |

Full workings are in `Cost+Benefit+Analysis.xlsx`, and the modelling is in `CapstoneProject.ipynb`.

## Recommendations for the Bank

- **Deploy with second-layer verification.** Low precision is affordable because each verification costs $1.5, compared with an average fraud loss of $531.
- **Reduce false alarms next.** Tune the decision threshold, or try gradient-boosting models, to cut the ~22.7K false flags on the test set without losing recall. This lowers verification cost and customer friction.
- **Prioritise high-value and online transactions.** Transaction amount and online/shopping categories carry the most fraud signal.
- **Monitor for drift.** Retrain periodically, since fraud patterns shift over time and with seasonality (December volumes roughly double).

## Repository Contents

| File | Description |
|---|---|
| `CapstoneProject.ipynb` | Data preparation, modelling, evaluation and cost-benefit calculations |
| `Structured  EDA ML Credit Card Fraud Detection Project .ipynb` | Detailed exploratory data analysis and visualisations |
| `Cost+Benefit+Analysis.xlsx` | Cost-benefit workings |
| `Credit Card Fraud Detection .pdf` | Project presentation |
