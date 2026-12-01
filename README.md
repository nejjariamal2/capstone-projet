# Capstone Project — Build Your Own End-to-End Pipeline

This is the final project: reproduce, **with a data source of your own choosing**, the same
end-to-end architecture built and explained in class. Picking a new source is the point — the
goal is to prove you can run the whole pattern yourself, not replay a dataset you already know.

## 1. The architecture you must reproduce

```mermaid
flowchart LR
    subgraph TF ["Infra as code -- one terraform apply"]
      subgraph collect ["PART 1 - COLLECT"]
        S["Your data source<br/>(API / site / open data)"] --> F["Ingestion job<br/>(Cloud Run function, script...)"]
        F -->|"raw file per run"| G[("Cloud Storage<br/>landing bucket")]
        G -->|"load job"| L[("Warehouse (BigQuery)<br/>raw / landing table")]
      end
      subgraph transform ["PART 2 - TRANSFORM"]
        O["Orchestrator<br/>(Airflow / Composer)"] -->|"1. trigger collect"| F
        O -->|"2. dbt build"| D["dbt"]
        L --> D
        D --> C[("curated layer")]
        D --> SN[("SCD2 snapshot<br/>(history)")]
        D --> M[("star schema<br/>dim_* + fct_*<br/>+ business-question views")]
      end
    end
```

This is the exact shape of the pipeline built together in class (a public e-commerce test shop,
scraped with an LLM, landed in BigQuery, transformed with dbt into a tested star schema with an
SCD2 snapshot, orchestrated by Airflow/Cloud Composer, every piece of infrastructure provisioned
by Terraform). Ask your instructor if you want to revisit that walkthrough in detail — this
README generalizes it into a spec you implement against your own source.

## 2. Choosing your data source

Pick something **nobody has already used** in a lesson or exercise (not BIM retail sales, not
InDrive rides, not the webscraper.io test shop, not World Bank indicators — ask if unsure
whether your idea overlaps). Good sources share these traits:

- **Legal and polite to collect.** Check `robots.txt` and the site's terms before scraping
  anything; prefer a public API, an open-data portal, or a site explicitly meant to be scraped
  (test/training sites, sandboxes). Never scrape a source whose terms forbid it.
- **Stable.** A lab that works today should still work next month — avoid sources that change
  their markup or shut down without notice.
- **Rich enough to model.** You need several related entities (e.g. products + categories +
  reviews, or trips + drivers + zones) to build a real star schema — a single flat table won't
  give you a fact table and dimensions to join.
- **Changes over time, even a little.** Your SCD2 snapshot only means something if a tracked
  value (price, status, rating...) can actually change between runs.

Examples of where to look: public REST APIs with a free tier (no scraping needed), open data
portals (government stats, NGOs, World Bank/INSEE-style sources — pick a *different* dataset
than one already used), a scraping-friendly demo/training site, or a Kaggle dataset re-served
through a small API you write yourself so the pipeline still "collects" rather than just reads
a static file.

## 3. Required deliverables

**Part 1 — Collect**
- An ingestion job (script, Cloud Function, scraper...) that pulls from your source.
- Landing: raw output written to object storage (one file per run = your history), then loaded
  into a warehouse raw/landing table.
- Idempotent / incremental: re-running shouldn't duplicate data or waste work on unchanged
  records (e.g. hash-and-compare, `WRITE_TRUNCATE` + partitioning, upserts — your call).

**Part 2 — Transform (dbt)**
- A curated layer: typed columns, cleaned values, enum/range guards.
- A star schema: one fact table (clear grain) + at least 3 dimension tables.
- An SCD Type 2 snapshot on at least one entity that can change over time.
- Tests: `unique`/`not_null` on every key, `relationships` from fact to each dimension,
  `accepted_values` where relevant, at least one singular SQL test, and a `dbt source freshness`
  check.
- 3–5 business questions answered as models or views, with the question stated in a comment or
  doc block.

**Orchestration**
- A DAG (Airflow/Cloud Composer, or another scheduler) that triggers collect, then transform, in
  that order.

**Infrastructure as code**
- Every cloud resource provisioned by Terraform (or an equivalent IaC tool) — nothing clicked by
  hand except what genuinely can't be automated (e.g. adding a real secret value after
  `apply`, the way the in-class project handles its API key).
- Nothing hardcoded: project/region/names come from variables or config files that both the
  infra and the application code read.

**Documentation**
- A README: what your source is and why you chose it, an architecture diagram, how to deploy and
  run it, and your honest limitations (e.g. a proxy metric standing in for data you don't
  actually have, same as the in-class project's price × reviews revenue proxy).

**Security & cost**
- No secrets, `.env`, `terraform.tfvars`, or `*.tfstate` ever committed — `.gitignore` them.
- If you spin up something billed while idle (e.g. Cloud Composer), say so in your README and
  `terraform destroy` it once you're done demoing.

## 4. Suggested repo layout

```
your_capstone/
├── README.md
├── terraform/              one root, deploys both collect and transform
│   ├── versions.tf / variables.tf / outputs.tf
│   ├── collect.tf            bucket, landing dataset+table, ingestion job, its service account
│   └── transformation.tf     dbt datasets, orchestrator, DAG + dbt upload
├── collect/                PART 1 source code
│   ├── main.py / scraper.py / ...
│   ├── requirements.txt / .env.example
│   └── config/                YAML describing bucket/dataset/table — read by both Terraform and code
└── transformation/         PART 2
    ├── dags/your_pipeline_dag.py
    └── dbt/
        ├── dbt_project.yml / profiles.yml
        ├── models/curated/ , models/marts/ , models/analyses/
        ├── snapshots/
        └── tests/
```

## 5. How to submit

Build your project in **your own GitHub repository** — this is infra-heavy work (Terraform
state, cloud credentials, generated data) that doesn't belong committed into this teaching repo.

In [`livrables/`](livrables/), create a folder named after you (or your team) containing just:

- A link to your GitHub repo.
- A short write-up: your data source and why you picked it, your architecture diagram, the
  business questions you answered, and a screenshot of the pipeline running end-to-end (e.g. a
  green DAG run, or your marts populated in the warehouse).

Never commit your actual `.env`, API keys, or Terraform state here or in your own repo.
