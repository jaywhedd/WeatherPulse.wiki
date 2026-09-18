## Build Steps

1. Create the PostgreSQL database.
2. Configure environment variables.
3. Add cities to `config/cities.yaml`.
4. Apply `sql/schema.sql`.
5. Implement and test extraction.
6. Implement transformation and validation.
7. Add PostgreSQL loading and upserts.
8. Implement threshold checks.
9. Add one-time and scheduled execution.
10. Add backfill, analysis, tests, and the demo video.

## Commands

```bash
python -m venv .venv
.venv\\Scripts\\activate             # Windows
source .venv/bin/activate              # macOS/Linux
pip install -r weather-etl-pipeline/requirements.txt
psql -U postgres -d weatherpulse -f weather-etl-pipeline/sql/schema.sql
python weather-etl-pipeline/src/extract.py
python weather-etl-pipeline/src/transform.py
python weather-etl-pipeline/src/alerts.py
python weather-etl-pipeline/src/scheduler.py --run-once
python weather-etl-pipeline/src/scheduler.py
jupyter notebook weather-etl-pipeline/notebooks/analysis.ipynb
```

## Tools and Setup

- Python 3.10+
- PostgreSQL 14+
- Git, pip, and Jupyter Notebook

Example `.env` configuration:

```env
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=weatherpulse
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
```

Keep `.env` uncommitted.

## Configuration

`config/cities.yaml` should contain the name, country, latitude, and longitude of each tracked city. It may also contain scheduler settings and alert thresholds.

```yaml
alerts:
  temperature_max_c: 40
  temperature_min_c: -10
  wind_speed_max_kmh: 60
  precipitation_max_mm: 25
```