![Home – Home Assistant 2023-04-24 23-04-39](https://user-images.githubusercontent.com/161006/234126679-45363f9d-1ea2-4316-8f13-8ae09d9b50a4.jpg)

We can use the [SQL Integration](https://www.home-assistant.io/integrations/sql/) to calculate a rolling average over the last 30 days (or any period we like) from Home Assistant's Long Term Statistics.

```yaml
sql:
  - name: omie_spot_pt_30d
    unique_id: omie_spot_pt_30_day_rolling_average
    query: >
      SELECT datetime(min(start_ts), 'unixepoch') AS start,
             datetime(max(start_ts), 'unixepoch') AS end,
             count(1) AS measurement_count,
             round(avg(s.mean), 2) AS mean
      FROM   statistics s JOIN statistics_meta m ON s.metadata_id = m.id
      WHERE  statistic_id = 'sensor.omie_spot_price_pt'
        AND  start_ts >= unixepoch(datetime('now', 'start of day', '-30 days'))
        AND  start_ts < unixepoch(datetime('now', 'start of day'));
    column: 'mean'
    unit_of_measurement: 'EUR/MWh'
```

