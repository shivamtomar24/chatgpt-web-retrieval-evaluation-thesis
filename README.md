# ChatGPT Web Retrieval Evaluation Thesis

> Empirical thesis comparing `gpt-4o` and `gpt-4o-mini` against SERP results across query categories—evaluating success vs. hallucination, SERP overlap, domain tiers, structured data, and response quality.

- **Official Title:** [Your Full Thesis Title]
- **Author:** [Your Name]
- **Institution / Department:** [University Name / Department]
- **Supervisor(s):** [Advisor Name(s)]
- **Date:** [Month Year]

---

## Overview

This repository contains the analysis notebooks, SERP reference snapshots, structured experiment outputs, summary tables, and visualizations for evaluating web-retrieval behavior across `gpt-4o` and `gpt-4o-mini`.

The evaluation spans multiple query categories (including `company`, `product`, `informational`, and `news` sample queries) and examines:

- **Success vs. hallucination** rates
- **SERP overlap** between model outputs and search engine results
- **Domain tier distribution** and top cited domains
- **Structured data** extraction and presence
- **Quality score distributions** and category-level performance
- **Statistical comparisons** across models (`output/raw/statistical_tests.json`)

---

## Repository Structure

```text
.
├── Thesis.ipynb                        # Main thesis analysis notebook
├── gpt_comparison_analysis.ipynb       # Cross-model comparison notebook (GPT-4o vs. GPT-4o-mini)
├── pilot_queries.csv                   # Pilot query set
├── serp_json/                          # Reference SERP JSON snapshots (serp_q_*.json)
├── serp_q1_company.json                # Sample query snapshot (company)
├── serp_q26_product.json               # Sample query snapshot (product)
├── serp_q51_informational.json         # Sample query snapshot (informational)
├── serp_q76_news.json                  # Sample query snapshot (news)
├── thesis_tables/
│   ├── thesis_table1_cross_model_30queries.csv
│   └── thesis_table2_summary_30queries.csv
├── output/
│   ├── raw/
│   │   ├── aggregated_results.csv
│   │   ├── category_metrics.csv
│   │   └── statistical_tests.json
│   └── visualizations/
│       ├── category_performance_heatmap.png
│       ├── domain_tier_distribution.png
│       ├── quality_score_distribution.png
│       ├── serp_overlap_comparison.png
│       ├── structured_data_comparison.png
│       └── success_vs_hallucination.png
├── pilot_output/
│   ├── master_summary.csv
│   ├── cross_model/
│   │   ├── cross_model_results.csv
│   │   ├── cross_model_results.json
│   │   ├── thesis_table1_cross_model.csv
│   │   └── thesis_table2_summary.csv
│   ├── gpt-4o/
│   │   ├── pilot_results.csv
│   │   ├── raw_outputs/
│   │   └── serp_json/
│   └── gpt-4o-mini/
│       ├── pilot_results.csv
│       ├── batch_analysis_summary.txt
│       ├── raw_outputs/
│       └── visualizations/             # Features, HTTP statuses, top domains, word counts
└── pilot_output_one/
    ├── pilot_results.csv
    ├── Contact_page_for_Siemens_Germany_gpt-4o-mini_combined.json
    └── raw/
```

*(Note: `.env`, `.DS_Store`, `*.log`, Jupyter checkpoints, and raw HTML folders are excluded via `.gitignore`.)*

---

## Key Visualizations

| Success vs. Hallucination | SERP Overlap Comparison |
| --- | --- |
| ![Success vs. Hallucination](output/visualizations/success_vs_hallucination.png) | ![SERP Overlap Comparison](output/visualizations/serp_overlap_comparison.png) |

| Quality Score Distribution | Category Performance Heatmap |
| --- | --- |
| ![Quality Score Distribution](output/visualizations/quality_score_distribution.png) | ![Category Performance Heatmap](output/visualizations/category_performance_heatmap.png) |

| Domain Tier Distribution | Structured Data Comparison |
| --- | --- |
| ![Domain Tier Distribution](output/visualizations/domain_tier_distribution.png) | ![Structured Data Comparison](output/visualizations/structured_data_comparison.png) |

Additional run-specific charts for `gpt-4o-mini
