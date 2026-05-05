# Utility rates ETL

A Colab notebook that pulls residential utility rates from the OpenEI public API, lands the raw response in GCS, and then flattens the nested JSON into per-state CSVs. There's a `manifest/<date>.json` written at the end of each run summarising counts and any rows that couldn't be parsed.

The bucket has a bronze/silver split. Raw API responses live at `raw/<date>/utility_rates_raw.json`; the flattened CSVs land at `processed/<date>/rates_<state>.csv`. Re-running the processing step reads from `raw/<date>/...`, not the API — so you can iterate on the flattening logic without burning through OpenEI quota or worrying about the API returning slightly different data the second time.

To run: copy `.env.example` to `.env` and fill in `PROJECT_ID`, `BUCKET`, and `OPENEI_API_KEY`. Get the key from openei.org. On Colab, upload the `.env` (file panel or `files.upload()`) before running the first cell.
