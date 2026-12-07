# Place Laurier — due-diligence EDA for Marché Nordique Capital

**420-977-VA · AI Development Project · Sprint 1 · Data Analyst**
Student: Carmen Chirila · Instructor: Steve Ataky, Ph.D. · Vanier College

Marché Nordique Capital (MNC) is evaluating an investment in Place Laurier, a Québec online marketplace. The investment committee sent 20 business questions. This repository contains my answers: an audited and cleaned dataset, an order-level fact table, an exploratory analysis, the 20 answers (each with a test and an effect size where two groups are compared), and a synthesis with ranked recommendations.

## What is in this repository

| Deliverable | Where |
|---|---|
| Notebook (audit, cleaning log, fact table, EDA, 20 answers, synthesis) | `notebooks/eda_place_laurier.ipynb` (fully executed, with outputs) |
| Cleaning log (11 defect types) | shown in the notebook appendix and saved in `data/cleaning_log.csv` |
| SQL queries (10 audit queries) | Section 1 of the notebook |
| Executive summary (1 page, PDF) | `docs/executive_summary.pdf` |
| Raw data (7 CSV files) | `data/raw/` |
| Data loading helper (CSV or Neon PostgreSQL) | `src/data_access.py` |

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── raw/                 the 7 raw CSV files (customers, sellers, products, orders, order_items, payments, reviews)
│   └── cleaning_log.csv
├── notebooks/
│   └── eda_place_laurier.ipynb
├── src/                     data_access.py (load_tables, sql), load_to_neon.py (course helper)
├── sql/                     schema.sql and example queries (course material)
├── tests/                   test_data_quality.py (course material)
├── app/                     dashboard.py (course starter, not completed: the Streamlit stretch goal was not attempted)
└── docs/                    sprint brief, deploy guide, executive summary
```

## How to reproduce from a fresh clone

1. **Clone and enter the folder**
   ```powershell
   git clone https://github.com/carmen-chirila/place-laurier-eda.git
   cd place-laurier-eda
   ```
2. **Create the environment and install the packages** (Windows PowerShell; on macOS/Linux use `source .venv/bin/activate`)
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. **Choose the data source**
   - **Default, nothing to do:** the notebook reads the CSV files in `data/raw/`.
   - **Optional, Neon PostgreSQL:** create a file named `.env` in the project root containing one line, `DATABASE_URL=postgresql://...` (the read-only credentials from the course space). `src/data_access.py` then reads the tables from the `laurier_raw` schema instead. Both sources give identical tables, and the notebook shows this check in Section 1. The `.env` file is never committed (it is listed in `.gitignore`).
4. **Run the notebook in order**: open `notebooks/eda_place_laurier.ipynb`, select the `.venv` Python kernel, and use **Run All**. Sections run top to bottom: 1 load the tables and 10 SQL audit queries, 2 data-quality audit and cleaning log, 3 order fact table, 4 exploratory analysis, 5 the 20 questions, 6 synthesis, then the appendix.

## Key definitions

- **GMV** = Σ(unit price × quantity) + freight on non-cancelled orders (Q1–Q8). In Q9–Q10 (categories and sellers) only the product value is used, without freight.
- **Sales orders** exclude canceled, unavailable and still-processing orders.
- **On time** = delivered on or before the estimated delivery date (compared by calendar date); delivery time in Q12 onward is counted in calendar days.
- **Approval delay** = approval time − purchase time, in hours.
- **Repeat buyer** = a customer with at least 2 non-canceled orders.

## Law 25 — personal data

The `customers` table contains personal data (city, postal code area, language preference). I used it only to attach the customer's region and language to each order. All results in the notebook are aggregated (by region, category, month, payment type, and so on), and no customer-level rows are printed or published. The database address is kept out of the repository with `.gitignore`.

## Use of AI assistance

Parts of the notebook were written with the help of an AI assistant (Claude). Every AI-assisted code block is marked with the comment `# AI-assisted (Claude)` at its top. I reviewed these blocks and can explain them line by line.

## Contributions

Individual work.
