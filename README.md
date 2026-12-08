# 🤖 Enterprise Sales Intelligence Agent – Databricks Gold Layer + Genie AI

Business users should be able to ask a sales question in plain English — *"Show me revenue by region across months"* — and get a correct answer and chart in seconds, without writing SQL or waiting for an analyst.

This project builds that on **Databricks**:
a small **Gold layer** (star schema) in **Unity Catalog**, with rich table and column descriptions, and a **Genie AI agent** that turns questions into SQL.

> **Data:** sample sales data created in the script (3 regions, 3 product categories, Jan–Mar 2026). Not real company data.

---

## 🏗️ Architecture

```
create_gold_tables.py (PySpark)
        │
        ▼
Unity Catalog: enterprise_catalog.gold_layer
   ├── gold_sales_performance   (fact: revenue, cost, transactions by region / category / channel / month)
   └── dim_regions              (dimension: region manager, HQ, description)
        │   join: gold_sales_performance.region = dim_regions.region_code
        ▼
Genie Space: GlobalSales-Intelligence-Agent
   ├── Table & column comments  → tell Genie what each field means
   ├── General instructions     → correct joins and sums
   └── Trusted Q&A examples     → tested SQL for common questions
```

## 🧠 What I Did to Make Genie Answer Correctly

An AI agent is only as good as the context it gets. Three things made the answers reliable:

1. **Table and column comments** — every column explains its meaning, units and valid values (e.g., *"Total gross revenue in USD"*, *"Valid values: EMEA, AMER, APAC. Foreign key to dim_regions.region_code"*).
2. **General instructions** — always join the fact table to `dim_regions` on `region = region_code`, and use `SUM` for revenue, cost and transactions.
3. **Trusted Q&A examples** — tested SQL for the most common questions, so Genie reuses a correct pattern instead of guessing.

## 💬 Genie in Action

**Question:** *"Show me revenue by region across months"*

<img width="1705" alt="Genie agent screenshot 1" src="https://github.com/user-attachments/assets/598317d7-6f98-490e-b283-be5f734c912c" />
<img width="1711" alt="Genie agent screenshot 2" src="https://github.com/user-attachments/assets/87905769-58e0-4289-998b-ac499ba2019c" />

Trusted SQL behind the answer:

```sql
SELECT
    r.region_code,
    r.manager_name,
    r.hq_location,
    SUM(s.total_revenue)      AS total_revenue,
    SUM(s.total_cost)         AS total_cost,
    SUM(s.total_transactions) AS total_transactions
FROM enterprise_catalog.gold_layer.gold_sales_performance s
JOIN enterprise_catalog.gold_layer.dim_regions r
    ON s.region = r.region_code
GROUP BY r.region_code, r.manager_name, r.hq_location
ORDER BY total_revenue DESC;
```

**More questions the agent answers:**

| Question | What it checks |
|----------|----------------|
| What is the monthly total revenue trend? | Revenue by `report_date` |
| Which region has the best profit margin? | `1 – SUM(cost) / SUM(revenue)` by region |
| Which manager brings the most revenue per transaction? | Revenue ÷ transactions, joined to `dim_regions` |
| How does Direct compare to Partner? | Revenue and margin by `sales_channel` |

---

## 🔑 Key Insights (Jan–Mar 2026 sample data)

| # | Insight |
|---|---------|
| 1 | **Revenue grows every month:** $9.5M → $10.5M → $11.8M (+10%, then +12%). |
| 2 | **AMER brings 59% of revenue** ($18.7M of $31.7M). EMEA: $7.0M, APAC: $6.0M. |
| 3 | **EMEA has the best margin (62.4%)** and the highest revenue per transaction ($4.5K), even though it is half the size of AMER. |
| 4 | **APAC dipped in February** (–13%), then recovered in March to its best month ($2.35M). |
| 5 | **Cloud has the lowest margin (54.5% vs. 64.2% for Software).** It is 34% of revenue, so its cost structure matters. |

## 💡 Recommendations

- **Look into Cloud costs** — a few points of margin on Cloud would add more profit than growing a small region.
- **Copy EMEA's deal size** — find why EMEA sells more per transaction, and test it in APAC.
- **Track APAC monthly** — one weak month already happened; add a Genie alert-style question ("Which region dropped vs. last month?").

> Note: in this sample, all Software sales are Direct and all Cloud and Hardware sales are via Partners, so channel and category can't be separated yet. More data would fix that.

---

## 📂 Repository

| File | What it does |
|------|--------------|
| `create_gold_tables.py` | Creates the catalog and schema, builds the fact and dimension tables, and adds table and column comments. |

## ▶️ How to Run

1. Open a Databricks workspace with **Unity Catalog** enabled.
2. Import `create_gold_tables.py` into a notebook and run it (it uses the built-in `spark` session).
3. Create a **Genie Space**, add the two tables from `enterprise_catalog.gold_layer`, paste the general instructions and trusted Q&A examples from above.
4. Ask a question in plain English.

## 🧰 Tools

Databricks · Unity Catalog · PySpark · Spark SQL · Genie (Text-to-SQL) · Star schema · Metadata governance
