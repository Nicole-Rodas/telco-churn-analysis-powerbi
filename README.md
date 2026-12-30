# Telco Customer Churn Analysis — Power BI Dashboard

Customer churn analysis for a telecommunications company, covering data cleaning and preparation in Python through an interactive executive Power BI dashboard focused on retention decision-making and revenue at risk.

---

## Dashboard Preview

### Page 1: Executive Overview
High-level executive view displaying key KPIs, churn distribution by category, financial exposure by contract type, and a geographic bubble map of lost monthly revenue across California.

![Executive Overview](Pagina-1.png)

### Page 2: City Analysis
Detailed view featuring interactive slicers (`Contract` and `Risk Segment`), a detailed metrics table, and a Top 10 cities ranking by lost monthly revenue and customer lifetime value lost (`CLTV Lost`).

![City Analysis](Pagina-2.png)

---

## Key Metrics (KPIs)

| Metric | Value | Description |
| :--- | :---: | :--- |
| **Total Customers** | `7,043` | Total number of customers analyzed in the dataset |
| **Churn Rate %** | `26.54%` | Percentage of customers who discontinued the service |
| **Lost Monthly Revenue** | `$139.13K` | Monthly recurring revenue lost from churned customers |
| **Revenue at Risk (High Risk)** | `$57.57K` | Monthly revenue at risk within the high-risk customer segment |

---

## Repository Structure

* **`telco_churn_clean.csv`** — Cleaned and processed dataset ready for Power BI.
* **`Telco_Churn_Process.ipynb`** — Python notebook (Google Colab) containing data exploration, cleaning, and transformation steps.
* **`TELCO_CHURN.pbix`** — Editable Power BI Desktop source file for the dashboard.
* **`TELCO_CHURN.pdf`** — Static PDF export of the full two-page report.
* **`Pagina-1.png`** — Screenshot of the *Executive Overview* page.
* **`Pagina-2.png`** — Screenshot of the *City Analysis* page.

---

## Tools and Technologies

* **Python (Google Colab)** — Data cleaning, transformation, and preparation (`pandas`).
* **Power BI Desktop** — Data modeling, **DAX** measures, and interactive data visualization.
* **DAX** — Dynamic KPI calculations (`Total Customers`, `Churn Rate %`, `Lost Monthly Revenue`, `Revenue at Risk (High Risk)`, and `CLTV Lost`), plus formatted display measures for executive KPI cards.

---

## How to View This Project

1. **Quick preview:** Review `Pagina-1.png` and `Pagina-2.png` directly in this repository, or open `TELCO_CHURN.pdf`.
2. **Interactive report:** Download `TELCO_CHURN.pbix` and open it in **Power BI Desktop** to explore the dynamic filters by contract type, risk segment, and city.
3. **Data preparation workflow:** Open `Telco_Churn_Process.ipynb` in Jupyter Notebook or Google Colab to inspect how `telco_churn_clean.csv` was generated.
