# Weather ETL with Apache Airflow and PostgreSQL

A small learning project that schedules a daily weather-data pipeline with Apache Airflow. The DAG requests current conditions from the Open-Meteo API, reshapes the response, and writes the selected fields to PostgreSQL.

## Pipeline

```text
Open-Meteo API
    |
    v
extract_weather_data
    |
    v
transform_weather_data
    |
    v
load_weather_data
    |
    v
PostgreSQL: weather_data
```

The implementation is in `dags/etlweather.py`. The current example is configured for London (latitude 51.5074, longitude -0.1278).

## Data written

Each run inserts a row containing:

- Latitude and longitude
- Temperature
- Wind speed and direction
- Weather code
- Database-generated ingestion timestamp

The table is created if it does not already exist. This is an append-only example; it does not currently deduplicate repeated API responses or maintain a separate observation-time key.

## Local environment

The project uses the Astronomer Airflow runtime declared in the Dockerfile and a PostgreSQL service in `docker-compose.yml`.

1. Install the Astronomer CLI and Docker.
2. Start the local Airflow environment from the repository root:

   ```bash
   astro dev start
   ```

3. The local Postgres service uses `POSTGRES_PASSWORD` from your environment (default: `local_dev_only`). Set a stronger value before sharing the environment. Configure these Airflow connections in the local Airflow UI:
   - `open_meteo_api`: HTTP connection for `https://api.open-meteo.com`
   - `postgres_default`: PostgreSQL connection to host `postgres`, port `5432`, database `postgres`, user `postgres`, and the same password configured by `POSTGRES_PASSWORD`
4. Enable `weather_etl_pipeline` in the Airflow UI and trigger a run.
5. Query the `weather_data` table to inspect inserted records.

Do not reuse the example database password outside a local development environment. For shared environments, supply credentials through secrets or environment-specific Airflow connections.

## Current scope and limitations

- One hard-coded location (London)
- Current weather only; no historical backfill
- No retries or explicit API timeout policy in the DAG
- No idempotency or duplicate-run protection
- No automated tests or CI workflow yet

Those are useful next improvements before treating this as a production ingestion pipeline.

## Repository notes

`dags/exampledag.py` is the default Astronomer astronaut example and is not part of the weather pipeline.

## License

See [LICENSE](LICENSE).
