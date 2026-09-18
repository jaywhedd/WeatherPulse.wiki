WeatherPulse demonstrates a complete weather workflow from API extraction through database storage, transformation, alerting, scheduling, 

### Description
WeatherPulse is a data engineering pipeline that ingests live weather data from a public API, processes it through a structured ETL flow, and stores it in a PostgreSQL database designed around staging and fact tables. The pipeline also includes a lightweight alerting layer that flags severe weather conditions based on configurable thresholds.

Built entirely in Python, it demonstrates core data engineering concepts extraction from an external API, staged vs. structured data storage, idempotent transformation logic, scheduled/automated execution, and downstream analytical querying in a focused, well-scoped system.

### Scope
Check **[[Planning]]** to find my miroboard!!

Version one uses one weather source and a small configured city list. It does not include multi-source integration, streaming infrastructure, a web dashboard, machine-learning forecasting, or cloud deployment.
