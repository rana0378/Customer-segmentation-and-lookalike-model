
# Customer Segmentation and Lookalike Recommendation Model

## Project Overview

This project applies data science and unsupervised
machine learning techniques to e-commerce customer
and transaction data.

The objective is to understand customer purchasing
behaviour, identify meaningful customer segments,
and recommend similar customers using behavioural
and transactional features.

## Project Components

### 1. Exploratory Data Analysis (EDA)

- Integration of customer, product and transaction data
- Regional sales analysis
- Product category performance analysis
- Customer purchasing behaviour analysis
- Transaction frequency and spending analysis
- Data visualisation and business insights

[EDA Notebook](Rana_Nandy_EDA.ipynb)

[EDA Report](Rana_Nandy_EDA.pdf)

### 2. Customer Lookalike Recommendation Model

A similarity-based recommendation model that identifies
customers with comparable purchasing behaviour.

Methodology:

- Customer profile generation
- Transaction-based feature extraction
- Product category preference analysis
- Feature standardisation using StandardScaler
- Cosine similarity calculation
- Top-three similar customer recommendations

The current implementation evaluates similarity
among the first 20 customers in the dataset.

[Lookalike Model Notebook](Rana_Nandy_Lookalike.ipynb)

[Recommendation Results](Lookalike.csv)

### 3. Customer Segmentation

An unsupervised machine learning approach using
K-Means clustering to group customers according
to purchasing behaviour.

Features used:

- Customer lifetime
- Transaction count
- Total spending
- Average transaction value
- Purchase frequency
- Average basket size

The model evaluates cluster configurations from
2 to 10 clusters using the Davies-Bouldin Index,
Silhouette Score and inertia.

The final configuration is selected based on the
lowest Davies-Bouldin Index.

[Clustering Notebook](Rana_Nandy_Clustering.ipynb)

[Clustering Report](Rana_Nandy_Clustering.pdf)

## Experimental Results

| Metric | Result |
|---|---|
| Customers clustered | 199 |
| Clustering algorithm | K-Means |
| Selected clusters | 10 |
| Davies-Bouldin Index | 1.090 |
| Silhouette Score | 0.261 |
| Similarity metric | Cosine Similarity |
| Lookalike recommendations | Top 3 |

### Interpretation of Results

The selected K-Means configuration contains
10 customer clusters.

The Silhouette Score of 0.261 indicates relatively
weak separation between clusters, suggesting that
some customer segments overlap.

The lookalike model demonstrates similarity-based
customer recommendations using cosine similarity.

Further experiments with alternative features,
cluster configurations and recommendation methods
may improve the quality of the results.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The project requires three input datasets:

- Customers.csv
- Products.csv
- Transactions.csv

These datasets contain customer information,
product categories and purchasing transactions.

## Business Applications

- Customer segmentation
- Personalised marketing
- Customer behaviour analysis
- Targeted promotional campaigns
- Similar-customer identification
- Data-driven business decisions

## Limitations and Future Improvements

- Extend the lookalike model to all customers
- Compare alternative clustering algorithms
- Improve cluster separation
- Evaluate recommendation quality
- Explore additional behavioural features
- Develop an interactive customer analytics dashboard

## Author

Rana Nandy

B.Tech in Computer Science and Engineering
SRM Institute of Science and Technology (SRMIST)

GitHub: https://github.com/rana0378
