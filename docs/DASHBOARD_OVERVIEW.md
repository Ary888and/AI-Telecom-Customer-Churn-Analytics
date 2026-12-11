# Power BI Dashboard — Executive Overview

This document records the dashboard content visible in the five screenshots supplied for the project.

## Executive KPIs

| KPI | Displayed value |
|---|---:|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Churn rate | 26.54% |
| Active customers | 5,174 |
| Monthly revenue | $456,116.60 |
| Average monthly charge | $64.76 |
| Revenue at risk | $141,465.30 |

## Report navigation

### 1. Executive Overview
Shows the headline KPIs and comparisons for churn by contract, internet service, and payment method.

### 2. Customer Segmentation
Shows churn by gender and senior-citizen status, churn comparisons by partner and dependents, and customer-tenure distribution.

### 3. Predictive Analytics
Shows a customer risk-band distribution, churn probability distribution, a customer-level table with churn probability and risk score, and recommended actions.

### 4. Retention Strategy
Shows recommended customer-retention actions, revenue at risk, and high-risk customer comparisons by contract and internet service. The visible recommendation text includes focusing on month-to-month contracts, prioritizing fiber-optic service customers for service-quality improvements, using personalized loyalty offers for high-risk customers, and encouraging automatic payment methods.

### 5. Project Overview
Describes the project as an executive business-intelligence solution for telecom customer churn. It lists Power BI, Power Query, DAX, and data modeling, and frames the analysis as descriptive, diagnostic, and predictive.

## Observations visible in the charts

- Month-to-month contracts have the largest churn count in the contract comparison.
- Two-year contracts have very low displayed churn compared with month-to-month contracts.
- Fiber-optic service has the largest churn count among the internet-service groups in the displayed chart.
- Electronic-check payments have a high displayed churn count in the payment-method comparison.
- The segmentation page includes gender, senior-citizen status, partner status, dependents, and tenure.
- The retention page displays a revenue-at-risk KPI of **$141,465.30** and recommended action categories.

## Evidence and limitations

The KPI values and observations in this document are transcribed from the screenshots provided by the project owner. They have not been independently recalculated from the underlying dataset.

The screenshots alone do not provide:
- the source dataset citation or data dictionary;
- the exact DAX definitions for every KPI;
- the train/test split or validation methodology for any predictive model;
- model metrics such as precision, recall, F1-score, ROC-AUC, or calibration;
- evidence that the recommended actions caused a reduction in churn or increased revenue.

Do not describe the predictive view as a validated machine-learning model, or state quantified business impact, until those details are documented and reproducible.
