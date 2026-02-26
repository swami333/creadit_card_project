# Credit Card Report — Power BI Dashboard

A two-page interactive Power BI report providing a comprehensive view of credit card customer demographics and transaction performance.


## Dashboard Overview

### Page 1: Credit Card Customer Report

This page focuses on **who the customers are** — their demographics and distribution across key segments.

**Key Metric:**
- **Total Customers:** 10K

**Visuals Included:**

| Visual | Description |
|--------|-------------|
| Total Customers by Age Group | Horizontal bar chart showing customer distribution across age brackets (18–25, 26–35, 36–45, 46–60, 60+). The 46–60 group is the largest segment. |
| Total Customers by Gender | Donut chart showing Male (58.17% — 6K) vs Female (41.83% — 4K) split. |
| Total Customers by Income Group | Column chart comparing customers across Medium, Low, and High income groups. |

**Filters / Slicers:**
- Gender (F / M)
- Age Group (18–25, 26–35, 36–45, 46–60, 60+)
- Income Group (High / Low / Medium)

---

### Page 2: Credit Card Transaction Report

This page focuses on **revenue and transaction behavior** across card types, gender, and time.

**Key Metrics:**

| Metric | Value |
|--------|-------|
| Total Revenue | 19M |
| Current Week Revenue | 866K |
| Previous Week Revenue | 916K |

**Visuals Included:**

| Visual | Description |
|--------|-------------|
| Revenue by Card Category | Horizontal bar chart. Blue cards dominate (~15M+), followed by Silver, Gold, and Platinum. |
| Revenue by Gender | Donut chart showing Male (M: 10M) vs Female (F: 9M) revenue split. |
| Revenue by Transaction Type | Donut chart comparing Swipe (12M), Chip (6M), and Online (1M) transactions. |
| Revenue by Week | Line chart showing weekly revenue trends across ~50 weeks, with visible peaks around weeks 20–25. |

**Filters / Slicers:**
- Gender (F / M)
- Week Number
- Card Category (Blue / Gold / Silver / Platinum)

---

##

The report uses two data tables:

- **CreditCard** — Transaction-level data including card category, transaction type, and revenue.
- **Customer** — Customer-level data including demographics such as age group, gender, and income group.

---

## Technical Details

- **Tool:** Microsoft Power BI Desktop
- **Pages:** 2 (Customer Report + Transaction Report)
- **Interactivity:** Cross-filtering enabled across all visuals; slicers for Gender, Age Group, Income Group, Week, and Card Category.
- **Drill Through:** Available with "Keep All Filters" enabled.

---

##  How to Use

1. Open the `.pbix` file in **Power BI Desktop**.
2. Navigate between pages using the tabs at the bottom:
   - `Credit_Card_Customer_Report`
   - `Credit_Card_Transaction_Report`
3. Use the slicers (Gender, Age Group, Income Group, Week, Card Category) to filter the visuals interactively.
4. Click on any chart element to cross-filter other visuals on the same page.

---

##  Key Insights

- The **46–60 age group** represents the largest customer segment.
- **Male customers** slightly outnumber female customers (58% vs 42%).
- **Blue card holders** generate the highest revenue by a large margin.
- **Swipe transactions** are the most common payment method (12M), far exceeding Chip and Online.
- Weekly revenue shows significant **peak activity around weeks 20–25**, suggesting seasonal or campaign-driven spikes.
- Current week revenue (866K) is slightly down compared to the previous week (916K), indicating a **~5.5% week-over-week decline**.
