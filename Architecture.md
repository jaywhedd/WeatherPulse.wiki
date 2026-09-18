```text
config/cities.yaml
        |
        v
   scheduler.py
        |
        +--> extract.py --> Open-Meteo API --> raw_weather
        +--> transform.py ------------------> fact_weather
        +--> alerts.py ---------------------> weather_alert
```

| Component | Responsibility |
|---|---|
| `extract.py` | Calls the API and stores raw JSON payloads. |
| `transform.py` | Parses raw JSONB and creates structured observations. |
| `load.py` | Manages PostgreSQL connections, transactions, and upserts. |
| `alerts.py` | Compares observations against thresholds. |
| `scheduler.py` | Runs the pipeline on a recurring schedule. |
| `schema.sql` | Defines PostgreSQL tables and constraints. |
| `cities.yaml` | Defines tracked cities and configuration. |
| `analysis.ipynb` | Demonstrates queries and charts. |

## Data Pipeline

### Extract

For every configured city, the pipeline sends a request to Open-Meteo, records the fetch time and response status, and stores the unmodified response in `raw_weather`.

### Transform

The transform stage reads unprocessed raw records and extracts temperature, humidity, wind, precipitation, condition, and observation timestamps into `fact_weather`.

### Load

Database writes use transactions and upserts. A city and observation timestamp should identify one logical observation, preventing duplicates during retries or backfills.

### Alert

New fact rows are evaluated against configured thresholds. Matches are written to `weather_alert` with type, severity, values, and timestamps.

## Database Schema

### `dim_city`

City reference data: `city_id`, name, country, latitude, longitude, and creation timestamp.

### `raw_weather`

Raw ingestion data: `raw_weather_id`, `city_id`, fetch timestamp, HTTP status, JSONB payload, and processing timestamp.

### `fact_weather`

Clean observations: `weather_id`, `city_id`, observed timestamp, temperature, humidity, wind speed, wind direction, precipitation, condition, and source raw record.

### `weather_alert`

Threshold matches: `alert_id`, `weather_id`, `city_id`, alert type, severity, message, triggered value, threshold value, and timestamp.