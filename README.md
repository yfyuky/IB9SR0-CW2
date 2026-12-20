# IB9SR0-CW2

# Community Library Analytics Pipeline (IB9SRO CW2)

**Student ID:** `5765367`  
**Layout Variant:** `D` (`loans.csv` stores branch names in `branch` instead of `branch_id`; joined to `branches.csv` on trimmed, lowercase `branch_name`).

## Pipeline Architecture
- **Bronze (`data/bronze/`):** Raw CSV exports loaded as strings (`dtype=str`) to prevent silent type coercion.
- **Silver (`data/silver/`):** Cleaned, standardised, and deduplicated tables with anomaly flags (`flag_return_before_loan`, `flag_negative_fine`, `flag_outlier_fine`, `flag_orphan_member`, `flag_orphan_item`).
- **Gold (`data/gold/`):** Analytics-ready tables (`gold_branch_monthly.csv`, `gold_category_summary.csv`) feeding the Tableau dashboard.
- **Audit (`audit/dq_audit_report.csv`):** Logged counts of every data quality issue detected and the action taken.

## Configuration & Re-run Safety
All paths, standardisation maps, and validation thresholds are stored in `config.py`, separate from transformation logic in `notebooks/02_library_pipeline.ipynb`. The pipeline is idempotent: it never mutates Bronze files and overwrites Silver, Gold, and Audit outputs cleanly on every run.

## How to Run
1. Open `notebooks/02_library_pipeline.ipynb` in Google Colab.
2. Ensure the raw CSVs for student ID `5765367` are in `data/bronze/` (or run `notebooks/01_generate_data.ipynb` first).
3. Run all cells in order (`Runtime → Run all`).
4. Inspect `audit/dq_audit_report.csv` and connect Tableau to the CSVs in `data/gold/`.
