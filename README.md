# Netflix Data Insights

End-to-end lakehouse analytics project for Netflix catalog data using AWS Glue, PySpark, Athena, and Streamlit.

## Project Ownership
I made this project end-to-end, including architecture design, ETL pipelines, data modeling, AWS integration, and dashboard development.

## What This Project Does
This project builds a medallion-style data platform:
- Bronze: raw catalog data in S3 (CSV)
- Silver: cleaned and enriched data in S3 (Parquet)
- Gold: business-ready aggregate tables in S3 (Parquet)
- Consumption: Streamlit dashboards querying Gold via Athena

The pipeline is designed for:
- scalable batch transformation
- data quality monitoring
- low-cost analytics with serverless AWS services
- BI-friendly pre-aggregated outputs

## Architecture
1. Ingest Netflix CSV into S3 raw layer.
2. Run Glue PySpark job (`scripts/netflix-raw-to-processed.py`) to build Silver.
3. Run Glue crawler to catalog Silver tables.
4. Run Glue PySpark job (`scripts/netflix_silver_to_gold_etl.py`) to build Gold aggregates.
5. Run Glue crawler to catalog Gold tables.
6. Query Gold with Athena.
7. Visualize insights in Streamlit (`streamlit_app/`).

## Tech Stack
- AWS S3: data lake storage
- AWS Glue + PySpark: ETL and transformations
- AWS Glue Data Catalog + Crawlers: schema metadata
- Amazon Athena: serverless SQL
- Streamlit + Plotly: dashboards
- Pandas + awswrangler + boto3: app-side data access and manipulation

## Repository Structure
```text
Netflix_Data_Insights/
  assets/
    Netflix_Logo_RGB.png
    Netflix_Symbol_RGB.png
    architecture_diagram.png
  config/
    glue_job_parameters.json
    s3_folder_structure.json
  data/
    netflix_titles.csv
    netflix_bronze_raw.csv
    netflix_silver_processed.csv
    netflix_gold_content_overview.csv
    netflix_gold_genre_analysis.csv
    netflix_gold_geographic_distribution.csv
    netflix_gold_rating_distribution.csv
    netflix_gold_temporal_trends.csv
    netflix_gold_quality_scorecard.csv
    netflix_gold_top_producers.csv
  docs/
    architecture.md
    data_dictionary.md
    glue_workflow.md
    setup_guide.md
  scripts/
    netflix-raw-to-processed.py
    netflix_silver_to_gold_etl.py
    adhoc_pandas_tansformation.py
  streamlit_app/
    Home.py
    config.py
    utils/
      aws_connector.py
      data_loader.py
    pages/
      1_Content_Overview.py
      2_Genre_Analysis.py
      3_Geographic_Insights.py
      4_Rating_Analysis.py
      5_Temporal_Trends.py
      6_Quality_Scorecard.py
      7_Top_Producers.py
  Project_Report_Net.md
  README.md
  pyproject.toml
  requirements.txt
```

## Data Layers
### Bronze
- Raw Netflix CSV source data
- Preserved for lineage and replay

### Silver
- Validation on required fields (`show_id`, `title`)
- Deduplication by `show_id`
- Null standardization for text fields
- Date parsing and duration extraction
- Derived features (`added_year`, `primary_genre`, `primary_country`, etc.)
- Data quality scoring (`0.0` to `1.0`)
- Partitioned by `content_type`

### Gold (7 Tables)
- `netflix_gold_content_overview`
- `netflix_gold_genre_analysis`
- `netflix_gold_geographic_distribution`
- `netflix_gold_temporal_trends`
- `netflix_gold_rating_distribution`
- `netflix_gold_quality_scorecard`
- `netflix_gold_top_producers`

## Local Setup
### Prerequisites
- Python 3.12+
- AWS credentials configured
- Access to Athena, Glue Catalog, and S3 bucket referenced in configs

### Install
```bash
pip install -r requirements.txt
```

### Run Dashboard
```bash
streamlit run streamlit_app/Home.py
```

## AWS Notes
Current code/config is tuned for:
- Region: `ap-south-1`
- Bucket: `netflix-pipeline-khasim-2026`

If you deploy in another account/environment, update:
- `streamlit_app/config.py`
- `config/glue_job_parameters.json`
- Glue jobs, crawlers, and Athena output location

## Documentation
- Architecture: `docs/architecture.md`
- Setup guide: `docs/setup_guide.md`
- Data dictionary: `docs/data_dictionary.md`
- Glue workflow: `docs/glue_workflow.md`
- Full technical audit report: `Project_Report_Net.md`

## License
MIT License (see `LICENSE`).
