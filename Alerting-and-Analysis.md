## Alerting

Suggested alert types:

- `EXTREME_HEAT`
- `EXTREME_COLD`
- `HIGH_WIND`
- `HEAVY_PRECIPITATION`

The demonstration should show at least one record in `weather_alert`. A lower temporary demonstration threshold may be used if documented.

## Backfill and Analysis

Backfill creates enough observations to demonstrate trends, city comparisons, and alert behavior. The notebook should include row counts, sample records, average temperature by city, daily temperature trends, precipitation totals, alert summaries, and charts.

```sql
SELECT c.name, DATE(f.observed_at) AS observation_date,
       AVG(f.temperature_c) AS average_temperature
FROM fact_weather f
JOIN dim_city c ON c.city_id = f.city_id
GROUP BY c.name, DATE(f.observed_at)
ORDER BY observation_date;
```