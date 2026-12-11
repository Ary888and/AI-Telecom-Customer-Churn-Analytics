# AI Telecom Customer Churn Analytics

A Power BI business-intelligence project focused on telecom customer churn analysis and customer-retention strategy.

> **Project scope:** The repository description identifies Power BI, Power Query, DAX, and business-analysis documentation as the core of this project. This README documents that stated scope without inventing dataset details, model performance, or business results.

## Project overview

Customer churn is an important business question for telecom providers. This project is intended to support analysis of customer churn and inform customer-retention discussions through business intelligence and reporting.

## Objectives

- Organize telecom customer churn information for business analysis.
- Use Power BI to communicate relevant patterns and findings.
- Use Power Query for data preparation and transformation.
- Use DAX for analytical measures and reporting logic.
- Document findings in a way that can support customer-retention strategy.

## Tools and methods

| Tool | Role in the project |
|---|---|
| Power BI | Business-intelligence reporting and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures and analytical calculations |
| Business analysis | Interpretation of churn and retention questions |

## Suggested analysis workflow

1. **Understand the source data** — document the dataset, fields, time period, and any data-quality limitations.
2. **Prepare the data** — record cleaning and transformation steps completed in Power Query.
3. **Define measures** — document each DAX measure, its business meaning, and calculation.
4. **Build the report** — present the analysis in Power BI with clear labels and useful context.
5. **Interpret findings** — explain only patterns supported by the actual report and data.
6. **Discuss retention implications** — connect supported findings to possible business actions, noting assumptions and limitations.

## Repository contents

The repository is the source of truth for the project files. Add or update this section as the deliverables are organized.

| Deliverable | Location |
|---|---|
| Power BI report | Add the actual `.pbix` file path here, if included |
| Source dataset | Add the permitted dataset path and source/attribution here |
| Screenshots | Add report screenshots under `docs/images/` |
| Analysis documentation | Add the relevant documentation paths here |

## How to review

- Open the Power BI report file in Power BI Desktop, if a `.pbix` file is included.
- Review the data preparation and DAX documentation alongside the report.
- Check dataset licensing and privacy requirements before redistributing source data.

## Dashboard preview and verified metrics

The submitted Power BI screenshots show five report views: **Executive Overview**, **Customer Segmentation**, **Predictive Analytics**, **Retention Strategy**, and a project overview page.

### Executive overview

| KPI | Value shown in the dashboard |
|---|---:|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Churn rate | 26.54% |
| Active customers | 5,174 |
| Monthly revenue | $456,116.60 |
| Average monthly charge | $64.76 |
| Revenue at risk | $141,465.30 |

### Findings visible in the report

- **Contract:** Month-to-month customers are the largest churn segment in the contract comparison. Two-year contracts show very little churn in the displayed chart.
- **Internet service:** Fiber-optic customers show the largest churn count among the internet-service groups in the displayed comparison.
- **Payment method:** Electronic-check customers show a high churn count in the payment comparison.
- **Customer segmentation:** The report compares churn across gender, senior-citizen status, partner status, dependents, and customer tenure.
- **Risk and retention:** The predictive-analytics and retention views display churn-probability and risk-band fields, recommended retention actions, and a revenue-at-risk KPI.

### Report pages

1. **Executive Overview** — headline KPIs, contract churn, internet-service churn, and payment-method churn.
2. **Customer Segmentation** — churn by gender, senior-citizen status, partner status, dependents, and tenure distribution.
3. **Predictive Analytics** — risk-band distribution, churn probability, risk scores, and customer-level recommended actions.
4. **Retention Strategy** — recommended retention actions, revenue at risk, and high-risk customer comparisons by contract and internet service.
5. **Project Overview** — business objectives, tools, dataset size, and key business questions.

> **Interpretation note:** Values above are transcribed from the supplied dashboard screenshots. The screenshots do not establish model-validation methodology, predictive accuracy, or causal impact of the recommended actions. Those claims should only be added when supported by the underlying model evaluation and analysis.

## Limitations and responsible use

- Interpret findings in the context of the dataset and its collection period.
- Avoid exposing personal or confidential customer information.
- Distinguish descriptive churn analysis from any predictive model. A predictive model should only be claimed if its training, evaluation method, and results are documented.

## Author

**Aryan Dhawan**  
[GitHub profile](https://github.com/Ary888and) · [LinkedIn](https://www.linkedin.com/in/info-aryan-dhawan/)

---

*Built to communicate business questions clearly and support data-informed retention discussions.*

## Dashboard Screenshots

The report screenshots below are already stored in the repository under `Images/`.

### Executive Overview
![Executive Overview](Images/Executive_Overview.png.png)

### Customer Segmentation
![Customer Segmentation](Images/Customer_Segmentation.png.png)

### Predictive Analytics
![Predictive Analytics](Images/Predictive_Analytics.png.png)

### Retention Strategy
![Retention Strategy](Images/Retention_Strategy.png.png)

### Project Home
![Project Home](Images/Home.png)
