# GenAI-Powered Customer Lifetime Value (CLV) Intelligence Platform

An AI-powered customer analytics platform that combines RFM segmentation, probabilistic CLV modelling, machine learning and Google's Gemini API to transform historical transaction data into predictive customer insights and actionable marketing strategies.

---

## 1. Project Overview

Businesses often rely on historical sales and broad customer categories to make marketing decisions. However, historical spending alone does not reveal which customers are likely to purchase again, which high-value customers may become inactive, or where retention investments should be prioritised.

This project develops a predictive customer intelligence framework to address that challenge.

By integrating **RFM analysis, BG/NBD, Gamma-Gamma probabilistic models, Random Forest algorithms and Generative AI**, the platform evaluates customer behaviour, estimates future purchasing activity, forecasts 12-month Customer Lifetime Value and translates analytical outputs into marketing recommendations.

The project is designed to help marketing teams make more informed decisions about customer retention, loyalty programmes, customer prioritisation and acquisition spending.

## 2. Key Features

- **RFM Customer Segmentation:** Classifies customers into five behavioural segments using Recency, Frequency and Monetary scores.
- **Historical CLV Analysis:** Evaluates customer spending patterns and historical value.
- **Probabilistic CLV Forecasting:** Uses BG/NBD and Gamma-Gamma models to estimate future purchase frequency and average transaction value.
- **Machine Learning Predictions:** Applies Random Forest classification and regression to predict customer segments and estimated CLV.
- **GenAI Marketing Assistant:** Integrates Google's Gemini API to interpret customer-level metrics and generate contextual marketing recommendations.
- **Interactive Customer Analysis:** Supports customer-level lookup and natural-language questions about customer behaviour and predicted value.
- **Marketing Decision Support:** Translates model outputs into actionable strategies for retention, loyalty and acquisition.

## 3. Dataset

The project uses the **Customer Segmentation Dataset**, sourced from Kaggle.

| Detail | Information |
|---|---|
| Dataset | Customer Segmentation |
| Platform | Kaggle |
| Author | Sergey Medvedev |
| File used | `customer_segmentation.csv` |
| Source | [Kaggle – Customer Segmentation Dataset](https://www.kaggle.com/datasets/sergeymedvedev/customer_segmentation) |

The transaction-level data is used to derive customer purchase behaviour, calculate RFM metrics and develop predictive CLV models.

### Data Preprocessing

The following preprocessing steps were performed:

- Removed transactions with zero or negative quantities and unit prices.
- Converted invoice dates into datetime format.
- Calculated transaction revenue using `Quantity × UnitPrice`.
- Excluded records with missing customer identifiers from customer-level modelling.
- Aggregated transaction records at the customer level.
- Calculated purchase frequency, recency, monetary value, customer lifespan and Average Order Value (AOV).

Following preprocessing and customer-level aggregation, the analysis covered **4,338 unique customers**.

## 4. Methodology and Modelling Framework

The project follows a four-stage analytical framework.

### A. RFM Customer Segmentation

Customers are evaluated across three dimensions:

| Metric | Meaning |
|---|---|
| Recency | How recently a customer made a purchase |
| Frequency | How frequently a customer purchases |
| Monetary | How much a customer spends |

Quintile-based scoring is used to classify customers into five segments:

- **Champions:** High-value, frequent and recently active customers.
- **Loyal Customers:** Customers demonstrating consistent purchasing behaviour.
- **Recent / New Customers:** Customers who have recently started purchasing.
- **At Risk:** Previously valuable customers showing signs of inactivity.
- **Lost Customers:** Customers with low recent engagement and limited purchasing activity.

### B. Probabilistic CLV Modelling

Two probabilistic models are combined to estimate future customer value.

**BG/NBD Model**

- Estimates expected future purchase frequency over a 12-month horizon.
- Calculates the probability that a customer remains active.
- Helps identify customers with higher future purchasing potential.

**Gamma-Gamma Model**

- Estimates the expected average monetary value per transaction.
- Captures differences in customer spending behaviour.

**Combined 12-Month CLV**

The two models are combined to estimate future customer value, incorporating a monthly discount rate of 1%.

### C. Machine Learning

Two Random Forest models are developed:

**Random Forest Classifier**
- Predicts customer segments using Recency, Frequency and Monetary features.
- Evaluates the model's ability to classify customers into behavioural groups.

**Random Forest Regressor**
- Predicts 12-month CLV using RFM-derived features.
- Learns to reproduce CLV estimates generated by the probabilistic modelling framework.

**Model Training and Optimisation**

- 80:20 training and testing split.
- Fixed random state of 42.
- Stratified sampling by customer segment.
- GridSearchCV with three-fold cross-validation.
- Hyperparameter optimisation for tree count, maximum depth and minimum samples required for splitting.

### D. Generative AI – Gemini Marketing Assistant

Google's Gemini API is integrated to provide a conversational layer over the analytical outputs.

The assistant uses structured project-level summaries and customer-level information to:

- Explain customer segments and their behavioural characteristics.
- Interpret predicted CLV and purchase frequency.
- Identify retention and customer engagement opportunities.
- Recommend differentiated marketing strategies.
- Answer natural-language questions about project findings.

The assistant is designed to distinguish historical metrics, probabilistic estimates and machine learning predictions rather than presenting forecasts as guaranteed outcomes.

## 5. Model Performance

The models were evaluated on a held-out test dataset.

| Model | Version | Performance |
|---|---|---|
| Random Forest Classifier | Baseline | 88.53% accuracy |
| Random Forest Classifier | Tuned | 88.35% accuracy |
| Random Forest Regressor | Baseline | R²: 78.56% |
| Random Forest Regressor | Tuned | R²: 79.07% |

**Regression error comparison:**

| Metric | Baseline | Tuned |
|---|---:|---:|
| R² | 78.56% | 79.07% |
| MAE | $680.96 | $680.39 |

The tuned Random Forest Regressor demonstrated a marginal improvement in explanatory performance and a reduction in prediction error.

**Important evaluation consideration:** The classifier's performance is uneven across customer segments. Recall for Lost Customers and Recent / New Customers was particularly low (6% and 7%, respectively). Therefore, overall accuracy alone is not sufficient to assess its suitability.

The regression model predicts probabilistic model-generated CLV estimates, not independently observed future revenue. Its R² should be interpreted accordingly.

## 6. Key Business Insights

The analysis highlights several opportunities for customer-focused marketing decisions.

### Champions – Protect and Grow High-Value Customers

- Represent approximately 40.8% of the active customer base.
- Contribute around 66% of predicted 12-month future customer value.
- Account for more than $2.14 million of the projected $3.2 million pipeline.
- Average predicted CLV: $5,204.32.

**Marketing implication:** Prioritise VIP loyalty programmes, early product access, premium customer support and referral initiatives rather than relying on blanket discounts.

### At Risk – Prioritise Retention

- Identifies 643 historically high-value customers who have become less recently active.
- Provides an opportunity to intervene before further customer disengagement.

**Marketing implication:** Deploy personalised re-engagement campaigns, product recommendations, time-bound incentives and customer feedback surveys.

### Acquisition – Maintain Cost Discipline

Revenue-based CLV does not directly measure profitability.

**Marketing implication:** Adjust predicted CLV for gross margin, acquisition costs and servicing expenses before establishing customer acquisition cost (CAC) limits.

## 7. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Probabilistic Modelling | Lifetimes (BG/NBD, Gamma-Gamma) |
| Generative AI | Google Gemini API |
| Web Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Development Environment | Google Colab / Python |

## 8. Project Workflow

```text
Kaggle Customer Segmentation Dataset
                |
                v
       Data Preprocessing
                |
                v
       Exploratory Analysis
                |
                v
          RFM Analysis
                |
                v
      Customer Segmentation
                |
                v
       Probabilistic Models
         /           \
        v             v
     BG/NBD       Gamma-Gamma
        \             /
         v           v
       12-Month CLV Estimation
                |
                v
       Random Forest Models
         /           \
        v             v
   Segment           CLV
 Classification   Regression
         \           /
          v         v
       Structured Project
             Context
                |
                v
       Gemini Marketing
           Assistant
                |
                v
       Customer Insights
       & Marketing Actions
```

## 9. Responsible AI and Model Limitations

The platform is intended as a decision-support tool rather than an automated decision-making system.

Key limitations include:

- **Revenue vs. Profit:** CLV is revenue-based. Cost of goods sold, acquisition costs, fulfilment, returns and customer servicing expenses are not deducted.
- **Model-Generated Targets:** The Random Forest Regressor is trained on CLV estimates generated by the probabilistic framework rather than realised future revenue.
- **Classification Limitations:** The Random Forest Classifier predicts RFM-derived labels using the same RFM features. It does not independently establish customer behaviour.
- **Uneven Segment Performance:** Low recall for certain customer segments can lead to missed customer identification.
- **Forecast Uncertainty:** Probabilistic estimates are not guarantees of future purchasing behaviour.
- **Customer Privacy:** Customer-level purchase histories should be handled responsibly, with appropriate access controls and protection of identifiable information.

## 10. Future Improvements

Potential extensions include:

- Integrating customer acquisition costs, product margins and servicing expenses to estimate net CLV.
- Validating predictions against subsequently observed customer transactions.
- Improving classification recall for underrepresented customer segments.
- Incorporating marketing campaign and channel attribution data.
- Developing a more comprehensive interactive dashboard.
- Measuring the incremental impact of retention campaigns through controlled experiments.

## 11. Repository Structure

```text
GenAI-Customer-Lifetime-Value-Intelligence/
│
├── CLV_with_GenAI_Marketing_Assistant.ipynb
│
├── customer_segmentation.csv
│
├── README.md
│
└── requirements.txt
```

*The structure above is a suggested organisation. Add the dashboard source files and any additional assets if they are included in the repository.*

## 12. Getting Started

### Prerequisites

- Python 3.10 or later
- Google Colab or a local Python environment
- Kaggle account to access the dataset
- Google Gemini API key

### Installation

Clone the repository:

```bash
git clone https://github.com/your-username/GenAI-Customer-Lifetime-Value-Intelligence.git

cd GenAI-Customer-Lifetime-Value-Intelligence
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lifetimes flask google-genai ipywidgets
```

### Dataset Setup

1. Download the Customer Segmentation Dataset from [Kaggle](https://www.kaggle.com/datasets/sergeymedvedev/customer_segmentation).
2. Place the CSV file in the project directory.
3. Ensure the filename and file path match the notebook's data-loading configuration.

### Gemini API Configuration

Create a Gemini API key through [Google AI Studio](https://aistudio.google.com/).

For Google Colab:
1. Open the notebook.
2. Navigate to Secrets.
3. Add a secret named `GEMINI_API_KEY`.
4. Enable notebook access to the secret.

The API key should never be committed to GitHub or hardcoded into publicly accessible source files.

### Run the Project

Open the notebook in Google Colab or Jupyter Notebook and execute the cells sequentially, beginning with data loading and preprocessing.

Run the modelling sections before using the Gemini Marketing Assistant.

## 13. Business Applications

The framework demonstrates how predictive analytics and Generative AI can support:

- Customer lifetime value estimation.
- Customer retention and churn prevention.
- Behaviour-based customer segmentation.
- Loyalty programme design.
- Personalised marketing strategies.
- Customer prioritisation and acquisition planning.
- Data-driven marketing budget allocation.

## 14. Author and Acknowledgements

**Project:** GenAI-Powered Customer Lifetime Value Intelligence Platform

**Dataset:** [Customer Segmentation Dataset – Kaggle](https://www.kaggle.com/datasets/sergeymedvedev/customer_segmentation)

**Generative AI:** Google Gemini API

**Core Areas:** Customer Analytics | Predictive Modelling | Machine Learning | Marketing Intelligence | Generative AI

---

*This project demonstrates the application of data science and Generative AI to customer-centric marketing decisions, bridging predictive analytics with practical business strategy.*
