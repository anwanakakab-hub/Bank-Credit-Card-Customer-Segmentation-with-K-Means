# Bank-Credit-Card-Customer-Segmentation-with-K-Means
K-Means customer segmentation project using Python to analyze credit-card customer behaviour, evaluate k = 2–7, build four CRM-focused customer segments, apply PCA visualization, and translate clustering results into CIBC-oriented product and marketing recommendations.
Bank Credit Card Customer Segmentation with K-Means

About the Project

This project applies K-Means clustering to credit-card customer behaviour to identify four CRM-oriented customer groups and translate the clustering results into practical customer-management opportunities.

The analysis combines data cleaning, Z-score standardization, cluster evaluation, K-Means modeling, customer profiling, PCA visualization, and CRM interpretation.

The main objective is not simply to assign customers to cluster numbers. The project demonstrates how unsupervised machine learning can help a financial-services organization move from a broad customer base toward more differentiated strategies for rewards, retention, credit usage, cross-selling, and customer engagement.

Business Problem

Credit-card customers do not all use their cards in the same way.

Some customers may have high credit limits and strong spending activity, while others may use credit mainly for everyday purchases or revolving balances. Treating all customers with the same marketing or product strategy can reduce campaign relevance and create unnecessary promotional costs.

Customer segmentation can help answer questions such as:

Which customers display similar spending and credit-use behaviour?

How many meaningful customer groups exist in the data?

Which groups represent the largest share of the customer base?

How can customer groups support more relevant CRM strategies?

Which customer segments may align with different Bank credit-card propositions?

Dataset and Data Quality

The original executed notebook contained 8,943 customer records and 14 columns.

The data-quality review identified several important issues:

54 exact duplicate records were found and removed.

The % of full payment paid field contained no usable observations and was removed.

Several variables contained substantial missing data, including:

Balance

Total payments done

Number of purchases

Cash advance

Minimum payments

Installment purchase value

Numeric missing values were treated using the median.

After cleaning, 8,889 customer records remained for clustering.

This step is important because K-Means cannot reliably operate on incomplete data and can be strongly influenced by inconsistent feature scales.

Project Objectives

The project aims to:

Inspect and clean the credit-card customer dataset

Protect the customer identifier from entering the clustering model

Handle missing values and duplicate records

Standardize behavioural variables using Z-scores

Evaluate integer cluster solutions from k = 2 to 7

Compare WCSS and Silhouette Scores

Select a final business-usable clustering solution

Build customer profiles using original business-scale values

Visualize customer separation using PCA

Translate cluster outputs into Bank-oriented CRM customer segments

Export the final segmented customer dataset for further reporting

My Role

For this project, I contributed to the end-to-end clustering workflow, including:

Data loading and inspection

Missing-value analysis

Duplicate detection and removal

Feature preparation

Z-score standardization

K-Means model development

Elbow-method analysis

Silhouette-score evaluation

Cluster profiling

PCA analysis

Customer-segment interpretation

Bank-oriented CRM mapping

Export of the final customer segmentation dataset

Key Skills & Tools

Programming and Analytics

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

Jupyter Notebook

Machine Learning

Unsupervised Learning

K-Means Clustering

StandardScaler

Elbow Method / WCSS

Silhouette Score

Principal Component Analysis (PCA)

Business Analytics

Customer Segmentation

CRM Analytics

Credit-Card Behaviour Analysis

Customer Profiling

Segment Sizing

Product Alignment

Business Interpretation

Methodology

1. Data Inspection

The dataset is reviewed for:

Shape and columns

Data types

Missing values

Duplicate records

Descriptive statistics

Customer ID is retained as an identifier but excluded from the clustering variables.

2. Missing-Value Treatment

Completely empty fields are removed.

The remaining numeric missing values are filled using the median, which is more resistant to extreme observations than the mean.

3. Z-Score Standardization

K-Means is distance-based, so variables with larger numeric scales can dominate the clustering process.

The model therefore standardizes all clustering variables using:

Z = (X - Mean) / Standard Deviation

After transformation, each variable has approximately:

Mean = 0

Standard deviation = 1

4. K-Means Evaluation

The analysis tests:

k = 2

k = 3

k = 4

k = 5

k = 6

k = 7

Two main measures are reviewed:

WCSS / Elbow Method

Silhouette Score

5. Final Cluster Selection

The executed notebook produced the following key results:

k

WCSS

Silhouette Score

2

85,720.65

0.2038

3

79,000.93

0.2106

4

73,196.50

0.1970

5

68,370.26

0.1399

6

63,586.28

0.1615

7

59,779.33

0.1689

The highest Silhouette Score occurs at k = 3.

However, the assignment retains k = 4 as the final solution because it provides a useful four-segment CRM structure while still maintaining a reasonable statistical result.

This distinction is important: the project does not claim that k = 4 has the highest Silhouette Score. Instead, k = 4 is a business-informed model-selection decision based on the combined evidence.

Final Customer Segments

The final four-cluster model contains 8,889 customers.

Cluster

Segment

Customers

Share

1

Value Maximizer

4,287

48.2%

3

Everyday Credit User

2,705

30.4%

2

Elite Spender

1,193

13.4%

0

Essential Revolver

704

7.9%

A particularly useful CRM insight is that Value Maximizers and Everyday Credit Users together represent approximately 78.6% of the customer base.

This means most customers fall into two broad operational groups, while the smaller Elite Spender and Essential Revolver segments can support more specialized treatment.

Bank-Oriented CRM Mapping

The assignment maps the four clusters to the following Bank-oriented propositions:

Elite Spender

Bank Aventura / Aeroplan Visa Infinite

Potential CRM focus:

Premium rewards

Travel benefits

High-value retention

Relationship deepening

Value Maximizer

Bank Dividend Platinum Visa

Potential CRM focus:

Cashback value

Everyday rewards

Merchant offers

Cross-selling opportunities

Everyday Credit User

Bank Classic Visa

Potential CRM focus:

Simple everyday credit usage

Digital engagement

Relevant basic product offers

Gradual relationship growth

Essential Revolver

Bank Select Visa

Potential CRM focus:

Lower-cost credit solutions

Responsible credit management

Retention

Support aligned with revolving-credit needs

These product mappings are part of the assignment analysis. Product eligibility, fees, benefits, and bank policy should be reviewed before applying them to real customers.

PCA Insights

The project uses PCA to visualize the multi-dimensional customer clusters.

Global PCA

Using all standardized clustering variables:

PC1 explains 25.31%

PC2 explains 12.10%

PC1 + PC2 explain 37.40% of total customer-behaviour variation

This means the two-dimensional global PCA plot is useful as a visual summary, but it does not represent all information in the clustering dataset.

Targeted PCA

A targeted PCA using:

Balance

Credit Limit

Purchase Frequency

Number of Transactions

produced 68.69% explained variance across the first two components.

This makes the targeted PCA view substantially more informative for visualizing the selected financial and spending behaviours than the global two-component view.

Why the Analysis Is Useful

This project illustrates an important business analytics principle:

The statistically strongest solution is not always automatically the most useful business solution.

The k = 3 model produced the highest Silhouette Score, but the four-cluster structure offers a more detailed CRM framework.

The correct approach is therefore to report both facts transparently and validate whether the extra segment creates enough business value to justify the slightly lower statistical separation.

Repository Structure

bank-credit-card-customer-segmentation/
│
├── Bank_Customer_Segmentation_KMeans_GitHub.ipynb
│   └── Main Jupyter Notebook
│
├── creditcards.csv
│   └── Input dataset, where sharing is permitted
│
├── outputs/
│   ├── creditcards_cleaned.csv
│   └── creditcards_segmented_k4.csv
│
└── README.md
    └── Project documentation

How to Run the Project

1. Clone the Repository

git clone https://github.com/yourusername/bank-credit-card-customer-segmentation.git

2. Open the Repository

cd bank-credit-card-customer-segmentation

3. Install the Required Packages

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

4. Add the Dataset

Place:

creditcards.csv

in the same folder as the notebook.

5. Start Jupyter Notebook

jupyter notebook

6. Open

Bank_Customer_Segmentation_KMeans_GitHub.ipynb

Run the notebook from top to bottom.

Key Learning Outcomes

This project demonstrates that a reliable clustering analysis requires more than fitting K-Means.

The workflow shows the importance of:

Cleaning the data before modeling

Excluding identifiers from clustering

Standardizing variables before distance-based analysis

Testing multiple integer values of k

Reporting statistical results transparently

Profiling clusters using original business-scale values

Connecting segments to business actions

Recognizing the limitations of 2D PCA visualizations

Limitations

The k = 4 Silhouette Score of 0.1970 indicates only moderate cluster separation.

The k = 3 model has a slightly stronger Silhouette Score and should remain a legitimate comparison model.

Some variables originally contained substantial missing data and were median-imputed.

K-Means results depend on feature selection, preprocessing, and scaling.

Business segment names are applied after clustering and should be validated against actual cluster profiles.

PCA is a visualization tool here and does not replace the full clustering feature space.

Credit-card product recommendations should be validated against current Bank product rules before real-world use.

Future Improvements

Potential next steps include:

Compare k = 3 and k = 4 cluster profiles side by side

Add cluster stability testing across multiple random seeds

Compare K-Means with hierarchical clustering

Add customer lifetime value or profitability measures

Measure response to marketing campaigns by segment

Monitor customer movement between segments over time

Build an interactive Power BI segmentation dashboard

Develop segment-level retention and cross-sell KPIs

Privacy / Data Note

This repository is intended for educational and portfolio purposes.

Customer data should be anonymized before public sharing. Personally identifiable information, confidential bank data, or sensitive customer information should not be published unless explicitly permitted.

Conclusion

This project transforms credit-card customer behaviour into four CRM-oriented customer groups using K-Means clustering.

The analysis is especially valuable because it distinguishes between statistical model quality and business usefulness. While k = 3 produced the strongest Silhouette Score, the final k = 4 solution was selected to support a more detailed CRM segmentation framework.

The result demonstrates how machine learning can support more targeted customer strategies while still requiring careful interpretation, validation, and transparent reporting.
