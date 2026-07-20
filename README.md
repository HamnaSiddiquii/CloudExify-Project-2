# Customer Segmentation Analysis
### CloudExify Summer Internship (2026) - Project 2

This repository contains the workflow and data to segment customers based on purchasing behaviors using RFM modeling and K-Means unsupervised machine learning.

## Project Directory Structure
- `customer_segmentation.ipynb`: Jupyter notebook containing the complete python workflow.
- `sample_data/customer_transactions.csv`: Input database of customer transactions.
- `README.md`: This file.

## Segment Summaries & Strategy
- **High-Value (VIPs)**: Low Recency (shopped recently), High Frequency (purchases often), High Monetary (spends heavily).
  * *Strategic Action*: Priority support, exclusive rewards, early access to new collections.
- **Mid-Value**: Moderate levels across all three metrics.
  * *Strategic Action*: Up-sell campaigns, customized loyalty perks to drive migration to high-value.
- **Low-Value**: High Recency (has not shopped in a long time), Low Frequency, Low Monetary.
  * *Strategic Action*: Automated win-back discounts and re-engagement questionnaires.
