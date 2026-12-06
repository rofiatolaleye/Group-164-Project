# Group-164- Capstone Project
A Power BI project focused on financial data analysis, performance reporting and interactive dashboard development to generate actionable business insights.
## PROJECT TOPIC 
Financial Performance Analysis and Profitability Dashboard of FinSight Distribution & Consumer Products Ltd. (2024–2025).
## PROJECT OVERVIEW
This project focuses on analyzing the financial performance of FinSight Distribution & Consumer Products Ltd., a Nigerian FMCG distribution company, over the 2024–2025 financial years. Despite significant revenue growth, the company experienced declining profit margins and relatively flat or declining profit before tax. The project aims to identify the key factors driving this performance gap through an interactive Power BI financial reporting solution.
The analysis covers revenue and expense trends, profitability, year-on-year performance, and branch and departmental cost efficiency. It also provides actionable recommendations to support management decision-making.
## PROJECT OBJECTIVE
The key objectives of this project are to:
- Analyse revenue and expenditure trends over the reporting period.
- Evaluate gross profit, operating expenses and profit before tax.
- Measure profitability using relevant financial ratios and KPIs.
- Compare year-on-year financial performance.
- Examine financial performance across branches and departments.
- Identify major cost drivers affecting profitability.
- Develop an interactive Power BI dashboard for financial reporting.
- Provide actionable recommendations to improve cost management and profitability.
## DATA SOURCE
The project uses a provided financial analytics case study dataset for FinSight Distribution & Consumer Products Ltd. The dataset contains approximately 4,500 financial transaction records covering 1 January 2024 to 31 December 2025. The data model consists of the following tables:
- FactFinancialTransactions – Financial transaction records.
- DimAccount – Chart of accounts.
- DimDepartment – Corporate departments.
- DimBranch – Geographical branches.
- DimCostCentre – Functional cost pools.

A dynamic Date Table is also created in Power BI using DAX.
## TOOLS AND TECHNIQUES USED
  - Microsoft Power BI: Data visualisation, financial reporting and dashboard development.
  - Power Query: Data cleaning and transformation.
  - DAX: Calculated measures, financial metrics and time intelligence.
  - Data Modelling: Star schema design and relationship management.
  - Microsoft Excel: Data inspection and preliminary analysis, where applicable.
## DATA MODELLING
A star schema data model was implemented to organiZe the financial transaction data and its related dimension tables. The model includes one central fact table (FactFinancialTransactions) connected to the relevant dimension tables. A separate DimDate table was created using DAX to support time-based analysis and year-on-year comparisons.
## KEY PERFORMANCE INDICATORS
The analysis focuses on the following financial performance indicators:
- Total Revenue
- Cost of Sales
- Gross Profit
- Gross Profit Margin
- Operating Expenses
- Other Income and Expenses
- Profit Before Tax (PBT)
- Net Profit Margin
- Year-on-Year Revenue Growth
- Expense Growth
## KEY BUSINESS INSIGHTS
The analysis revealed several important financial performance trends:
1. Revenue Growth: Revenue increased by approximately 52.63% in 2025 compared with 2024.
2. Gross Profit Performance: Gross profit increased by only 6.41%, indicating that gross profit did not grow proportionately with revenue.
3. Declining Gross Profit Margin: Gross profit margin declined from 16.73% in 2024 to 11.67% in 2025.
4. Rising Operating Expenses: Operating expenses increased by approximately 78.01%, putting additional pressure on profitability.
5. Deteriorating Profit Before Tax: The company's PBT loss increased from approximately ₦691.10 million in 2024 to ₦1.375 billion in 2025.
6. Cost Pressures: Major cost areas requiring management attention include cost of sales, diesel expenses, importation and customs costs, inbound and outbound freight, and salaries.
7. Branch Performance: All branches recorded negative combined profit-before-tax performance during the period analysed.
## MANAGEMENT RECOMMENDATIONS
Based on the findings, the following areas require management attention:
- Strengthen diesel consumption monitoring and implement measures to reduce energy costs.
- Review pricing and procurement strategies to protect gross profit margins from rising importation costs.
- Review logistics, freight and delivery expenses to improve cost efficiency.
- Introduce branch-level profitability monitoring and accountability.
- Strengthen budget monitoring, cost allocation and expenditure controls.
- Monitor gross profit margins and profitability alongside revenue growth when evaluating business performance.
## PROJECT OUTCOME
The project demonstrates how Power BI can be applied to financial data analysis, data modelling and interactive business intelligence reporting. It provides a structured view of the company's financial performance and highlights the cost and profitability challenges that require management intervention. The project also demonstrates practical application of Power Query, DAX, financial KPI development, star schema modelling and data visualiZation.

_

<img width="578" height="334" alt="Executive Summary" src="https://github.com/user-attachments/assets/34fd067f-c9fe-4345-92aa-23f548b91b04" />


_

<img width="595" height="313" alt="Executive Dashboard " src="https://github.com/user-attachments/assets/0b10c5eb-e0ee-4665-9c29-c3541774575e" />

_

<img width="605" height="344" alt="Expenses Breakdown" src="https://github.com/user-attachments/assets/e78a0453-a278-443d-b630-21b9fe7e8e8e" />

_

<img width="605" height="339" alt="Time intelligence" src="https://github.com/user-attachments/assets/6450d6f0-29aa-4da9-88f1-56bb95dcf326" />

_

<img width="608" height="344" alt="Branch   Depart  Analysis" src="https://github.com/user-attachments/assets/daa97d2f-db99-4dbb-a8b0-e841cf5244e8" />
