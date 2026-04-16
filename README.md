# Understanding the Machine Learning Workflow

## 1. The Complete Workflow

### Raw Data
Original, unprocessed input data that hasn't been transformed or cleaned. It's the starting point for any ML project.

### Feature Engineering
Transforming raw data into meaningful features - structured input variables that a model can effectively learn from. This includes cleaning, normalization, encoding, and creating new derived variables.

### Model Training
Feeding the engineered features into a model algorithm. The model learns patterns by adjusting its internal parameters to minimize prediction error on the training data.

### Prediction
Using the trained model on new, unseen data to generate outputs (e.g., classification labels, numerical values).

### Supporting Stages

#### Evaluation
Testing model performance on a separate test dataset to assess how well it generalizes to unseen data.

#### Monitoring
Tracking model performance over time after deployment to ensure it continues to work effectively as real-world data changes.

---

## 2. Real-World Example: Credit Card Fraud Detection

### What is the raw data?
- Transaction logs including: timestamp, transaction amount, merchant ID, customer ID, location, card type, and previous transaction history.

### What are the features?
- Transaction amount (normalized)
- Time since last transaction
- Number of transactions in past hour
- Distance from customer's usual location
- Merchant risk score
- Whether transaction is in a different country

### What does the model learn?
Patterns that distinguish legitimate transactions from fraudulent ones, such as unusual spending amounts, sudden location changes, or transactions with high-risk merchants.

### What does the prediction represent?
A probability score (0-1) indicating how likely the transaction is to be fraudulent. Transactions above a certain threshold are flagged for review.

---

## 3. Failure Scenario: Data Leakage

### What could go wrong?
Data leakage occurs when information from the future or test set inadvertently leaks into the training process.

### Example:
Suppose in fraud detection, you accidentally include a feature like "transaction was later disputed" in your training data. This feature is only known after the transaction occurs, so the model learns to use this perfect indicator, making it seem extremely accurate during training.

### Why it fails:
When deployed in the real world, this "future" information isn't available yet, so the model's performance drops drastically and it can't actually detect fraud effectively.
