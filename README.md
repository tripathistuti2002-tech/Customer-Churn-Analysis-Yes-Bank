#  YES Bank Customer Churn & Retention Analytics Dashboard

An end-to-end **Power BI Data Analytics Project** focused on analyzing customer churn, understanding attrition patterns, and identifying opportunities to improve customer retention at YES Bank.

The project uses an interactive, multi-page Power BI dashboard to transform banking customer data into meaningful business insights, helping management identify high-risk customer segments and develop targeted retention strategies.

---

##  1. Business Problem

Customer churn is a major challenge for banking institutions because losing customers affects revenue, profitability, and long-term customer relationships.

YES Bank needs a centralized analytics solution to understand:

- Why are customers leaving the bank?
- Which geographical regions experience higher customer attrition?
- Which age groups and gender segments have higher churn?
- How does customer activity status relate to customer exits?
- Which high-value customers have left the bank?
- How can the bank improve customer retention?

**Business Goal:** Develop an interactive Power BI dashboard to monitor customer churn, identify potential risk segments, and support data-driven customer retention strategies.

---

##  2. Project Objectives

- Analyze overall customer churn and retention performance.
- Track key performance indicators (KPIs), including total customers, exited customers, churn rate, and retention rate.
- Identify customer attrition patterns across geography, gender, age, and credit card categories.
- Compare average tenure between exited and retained customers.
- Identify high-value exited customers using estimated salary.
- Analyze monthly churn and retention trends.
- Provide actionable recommendations to improve customer retention.

---

##  3. Dataset Overview

The project uses a banking customer churn dataset containing customer demographic, financial, and behavioral information.

### Key Attributes

| Attribute | Description |
|---|---|
| Customer ID | Unique customer identification |
| Credit Score | Customer credit score |
| Geography | Customer location |
| Gender | Customer gender |
| Age | Customer age |
| Tenure | Number of years associated with the bank |
| Balance | Customer account balance |
| Products | Number of bank products owned |
| Credit Card | Credit card ownership status |
| Active Member | Customer activity status |
| Estimated Salary | Estimated annual customer salary |
| Exited | Customer churn status |

**Data Model:** 1 Fact Table and 6 Dimension Tables.

---

##  4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPI development |
| Data Modeling | Star Schema and relationship management |
| Microsoft Excel | Data inspection and validation |

---

##  5. Project Workflow

1. **Data Understanding:** Explored the dataset and identified relevant business attributes.
2. **Data Cleaning:** Handled missing values, duplicates, inconsistent entries, and data types using Power Query.
3. **Data Modeling:** Designed a Star Schema with a central fact table and supporting dimension tables.
4. **DAX Development:** Created measures for customer count, churn percentage, retention percentage, and average tenure.
5. **Dashboard Development:** Built five interactive report pages with charts, KPI cards, slicers, and navigation.
6. **Business Analysis:** Evaluated churn patterns and developed recommendations to improve customer retention.

---

##  6. Data Model

Implemented a Star Schema approach to organize customer information and simplify analytical reporting.

**Fact Table:**
- `Bank_Churn`

**Dimension Tables:**
- `CustomerInfo`
- `Geography`
- `Gender`
- `Credit Card`
- `Category`
- `ActiveCustomer`
- <p align="center">
  <img src="Screenshot%202026-11-22%20142643.png" alt="Data Model Schema" width="750" />
</p>

The model supports customer segmentation, geographical comparisons, and churn analysis.

A dedicated Date table is required for reliable month sorting and time-based analysis; its implementation should be verified in the final model.

---

##  7. Key DAX Measures

Developed DAX measures to calculate important business KPIs.

| DAX Measure | Business Purpose | Key Findings Highlights |
|---|---|---|
| **Total Customers** | Calculates the overall customer base | **10,000** customers (France ~5K, Germany ~2.5K, Spain remaining; ~45% women, ~70% card holders) |
| **Total Exit Customer Count** | Counts customers who exited the bank | **2,037** exits (~0.8K in Germany; ~60% of exits are women; grew from ~400 in 2016 to ~650 in 2019) |
| **Total Retain Customers** | Counts customers retained by the bank | **7,963** retained customers (peaking in mid-30s age group) |
| **Churn Percentage** | Calculates the percentage of exited customers | **20.37%** overall; **32.44%** in Germany vs. **16.15%** (France) & **16.67%** (Spain); **25.07%** female vs. **16.46%** male (**37.55%** for German women) |
| **Retention Percentage** | Calculates the percentage of retained customers | **79.63%** overall; Germany **67.56%**, France **83.85%**, Spain **83.33%** |
| **Average Tenure of Exited Customers** | Measures the average tenure of customers who left | **~4.9 years** (nearly identical to retained customers; tenure alone does not separate leavers from stayers) |
| **Average Tenure of Retained Customers** | Measures the average tenure of retained customers | **~4.9 years** (nearly identical to exited customers) |

### Core KPI Formulas

**Churn Rate:**

$$\text{Churn Rate} = \left(\frac{\text{Exited Customers}}{\text{Total Customers}}\right) \times 100$$

**Retention Rate:**

$$\text{Retention Rate} = \left(\frac{\text{Retained Customers}}{\text{Total Customers}}\right) \times 100$$

---

##  8. Dashboard Pages & Visualizations

The Power BI report consists of five interactive pages.

### Page 1: Home Dashboard
- YES Bank-inspired landing page.
- Project title and dashboard navigation.
- Navigation buttons to access different analytical pages.

### Page 2: Customer Churn Overview

**Purpose:** Provides an executive-level overview of customer attrition and retention performance.

**KPIs & Takeaways:**
- **Total Customers:** **10,000** customers (France ~5K, Germany ~2.5K, Spain remaining; ~45% women, ~70% card holders).
- **Total Exited Customers:** **2,037** customers (~0.8K in Germany; ~60% of exits are women; yearly exits rose from ~400 in 2016 to ~650 in 2019).
- **Churn Percentage:** **20.37%** overall—highest in **Germany (32.44%)**, **women (25.07%)**, and **ages 40+**.
- **Retention Percentage:** **79.63%** overall—**83.85%** in France, **83.33%** in Spain, and **67.56%** in Germany.
- **Average Tenure of Exited Customers:** **~4.9 years**—nearly identical to retained customers (~4.9 years), so tenure alone does not separate churners from stayers.

**Visualizations & Findings:**
- **Monthly Churn Rate Trend – Line Chart:** Stays in a narrow **17.9%–21.4%** band with no strong seasonality (lows in **Feb at 17.90%** and **Jul at 18.03%**; highs in **Jan at 21.37%** and **Nov at 21.36%**), indicating a structural retention issue.
- **Customers by Geography and Active/Inactive Status – Bar Chart:** France has roughly twice as many customers as Germany (~5K vs. ~2.5K) yet both see ~0.8K exits, making **Germany** the single biggest lever to reduce churn.
- **Churn Rate by Gender – Pie Chart:** **Female churn (25.07%)** exceeds **male churn (16.46%)** across every region (women are ~45% of customers but ~60% of exits; **German women** hit **37.55%**).

**Filters:** Year, Month.

### Page 3: Customer Demographics

**Purpose:** Analyzes customer distribution and demographic patterns.

**Visualizations & Findings:**
- **Exited Customers by Credit Card Category – Clustered Bar Chart:** Card holders account for **~70% of exits**, matching their **~70% share** of total customers—showing card ownership alone does not drive churn, even as yearly exits rose from **~400 (2016) to ~650 (2019)**.
- **Customers by Geography and Credit Card Category – Stacked Bar Chart:** Breaks down the **10,000** customer base and **~70%** card penetration across **France (~5K)**, **Germany (~2.5K)**, and **Spain**.
- **Customer Distribution by Gender – Pie Chart:** Women make up **~45%** of customers but account for **~60% of exits** (**25.07%** female churn vs. **16.46%** male churn; **German women** reach **37.55%**).

**Filters:** Geography, Gender.

### Page 4: Churn Factors Analysis

**Purpose:** Identifies customer segments and factors associated with higher attrition.

**Visualizations & Findings:**
- **Churn Rate by Geography and Gender – Matrix:** **Female churn is 25.07%** vs. **16.46% for men** across all regions, with **German women** highest at **37.55%** and **German men** at **27.81%**; overall churn is **32.44% in Germany** vs. **16.15%** (France) and **16.67%** (Spain).
- **Exited vs. Retained Customers by Geography – Clustered Column Chart:** Out of **10,000** customers (**2,037 exited**, **7,963 retained**), **Germany** has roughly half of **France's** customer base (~2.5K vs. ~5K) but loses a similar count (~0.8K each), with retention at **67.56%** in Germany vs. **83.85%** (France) and **83.33%** (Spain).
- **Exited vs. Retained Customers by Age – Line Chart:** Exits peak among customers in their **mid-40s to 50s** (with **40+** carrying heavy attrition), whereas retained customers peak in their **mid-30s**.
- **Average Tenure of Exited vs. Retained Customers – Bar Chart:** Average tenure is **~4.9 years** for both exited and retained customers, showing tenure alone does not separate leavers from stayers.
- **Top 10 Exited Customers by Estimated Salary – Table:** Top 10 salary-based exits all earn near **~199K**, and **9 of 10 held only one product**, highlighting a cross-sell and engagement gap.

**Filters:** Credit Card Category, Gender.

### Page 5: Retention Analysis

**Purpose:** Evaluates customer retention performance and customer loyalty patterns.

**KPIs & Findings:**
- **Retention Percentage:** **79.63%** overall across **10,000** customers—**83.85%** in France, **83.33%** in Spain, and **67.56%** in Germany.
- **Total Retained Customers:** **7,963** customers retained overall, peaking in the **mid-30s** age group (while exits peak in the **mid-40s to 50s**).

**Visualizations & Findings:**
- **Monthly Retention Rate Trend – Area Chart:** Reflects steady monthly performance with no strong seasonality (matching monthly churn of **17.9%–21.4%**, with lows in **Feb at 17.90%** and **Jul at 18.03%** and highs in **Jan at 21.37%** and **Nov at 21.36%**).
- **Retained Customers and Retention Rate by Geography and Gender – Combo Chart:** Highlights **67.56%** retention in **Germany** vs. **83.85%** (France) and **83.33%** (Spain), plus the gender gap across all regions (**25.07%** female vs. **16.46%** male churn; **37.55%** for German women and **27.81%** for German men).
- **Retained Customers by Gender – Doughnut Chart:** Reflects higher retention among men (**16.46%** male churn vs. **25.07%** female churn, where women are **~45%** of customers but **~60%** of exits).
- **Exits by Credit Card Category – Doughnut Chart:** Shows card holders represent **~70%** of exits matching their **~70%** share of customers, while yearly exits climbed from **~400 (2016) to ~650 (2019)**.

**Filters:** Year, Gender.
---

## 9. Key Business Questions Answered

The dashboard answers the core business questions as follows:

1. **What is the overall customer churn rate?**
2. **20.37%** overall across **10,000** customers (**79.63%** retention).
3. **How many customers have exited compared to retained customers?**
4. **2,037 exited** vs. **7,963 retained** out of **10,000** customers.
5. **Which geographical region has the highest customer attrition?**
6. **Germany** at **32.44%**—roughly double **France (16.15%)** and **Spain (16.67%)**—losing ~0.8K customers despite having roughly half of France's customer base (~2.5K vs. ~5K), with **67.56%** retention in Germany vs. **83.85%** (France) and **83.33%** (Spain).
7. **Which gender segment experiences higher churn?**
8. **Female customers** at **25.07%** vs. **16.46%** for men; women represent **~45%** of customers but **~60%** of exits across all regions, highest among **German women (37.55%)** (with German men at **27.81%**).
9. **Which age groups contribute most to customer exits?**
10.  Exits peak in the **mid-40s to 50s** (with **ages 40+** driving heavy exits), while retained customers peak in their **mid-30s**.
11. **How does customer tenure differ between exited and retained customers?**
12.  Average tenure is **~4.9 years** for both exited and retained customers, so tenure alone does not separate churners from stayers.
13. **Which credit card category has the highest number of exits?**
14. Credit card holders account for **~70%** of exits, matching their **~70%** share of all customers (indicating card ownership alone does not drive churn), while annual exits rose from **~400 in 2016 to ~650 in 2019**.
15. **How does customer activity status relate to churn?**
16. Tracked alongside geography on the **Churn Overview** page while overall churn stays concentrated in **Germany, women, and ages 40+**.
17. **What are the monthly churn and retention trends?**
18.  Monthly churn stays steady between **17.9% and 21.4%** with no strong seasonality—lowest in **February (17.90%)** and **July (18.03%)** and highest in **January (21.37%)** and **November (21.36%)**, indicating a structural pattern.
19. **Who are the top 10 high-value customers who exited the bank?**
20. The top 10 exited customers by estimated salary all earn around **~199K**, and **9 of 10 held only one product**, pointing to a cross-sell and engagement opportunity.
---

##  10. Business Recommendations

Based on the analytical framework, the following strategies can support customer retention:

- **Targeted Retention Campaigns:** Focus on customer segments and geographical regions with higher churn rates.
- **High-Value Customer Recovery:** Prioritize personalized win-back campaigns for high-value exited customers.
- **Early Engagement:** Identify tenure patterns associated with customer exits and introduce proactive engagement.
- **Customer Re-engagement:** Develop targeted campaigns for inactive customers.
- **Performance Monitoring:** Track monthly churn and retention KPIs to evaluate the effectiveness of retention initiatives.
- **Customer Segmentation:** Design personalized banking offers based on customer demographics and product categories.

---

##  11. Skills Demonstrated

- Power BI Dashboard Development
- Data Cleaning & Transformation
- Power Query
- DAX Calculations & Measures
- Star Schema Data Modeling
- Data Visualization
- KPI Development
- Customer Segmentation
- Business Intelligence
- Exploratory Data Analysis
- Business Problem Solving
- Data-Driven Decision Making

---


##  12. Project Outcome

Developed a multi-page interactive Power BI dashboard that brings customer churn and retention analytics into a centralized reporting solution.

The project demonstrates how Power BI, DAX, Power Query, and data modeling can be combined to analyze customer behavior, monitor business KPIs, identify customer attrition patterns, and support strategic retention decisions.

---

**Project Category:** Business Intelligence & Data Analytics  
**Domain:** Banking & Financial Services  
**Primary Tool:** Microsoft Power BI  
**Author:** Stuti Tripathi

