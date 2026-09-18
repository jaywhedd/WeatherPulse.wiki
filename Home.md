# WeatherPulse Project Wiki

## Home

### WeatherPulse - Weather ETL Pipeline:

A solo data engineering project that builds an end-to-end ETL pipeline for weather data using Python and PostgreSQL.

WeatherPulse extracts observations from the Open-Meteo API, preserves raw responses as JSON, transforms them into normalized relational data, and detects severe weather using configurable thresholds.

### Goals

- Extract weather data for configured cities.
- Preserve raw API responses for traceability.
- Transform JSON into normalized PostgreSQL tables.
- Detect severe weather with threshold-based alerts.
- Schedule recurring pipeline runs.
- Support backfill, trend analysis, and demonstrations.

### Pipeline Overview

```text
Open-Meteo API -> Extract -> raw_weather -> Transform -> fact_weather
                                                        |
                                                        +-> Analysis
                                                        +-> Alert checks -> weather_alert
```

### TechStack

- Python
- PostgreSQL
- Open-Meteo API
- `requests`, `psycopg2`, `APScheduler`, `python-dotenv`, `PyYAML`
- Jupyter Notebook, pandas, and matplotlib

## Wiki Pages
- **[[Overview]]** - (description)
- **[[Architecture]]** - (data pipeline + database schema)
- **[[Setup and Usage]]** - (tools, config, commands, build steps)
- **[[Alerting and Analysis]]**
- **[[Planning]]** - (Miro link)
- **[[Diary Log]]**