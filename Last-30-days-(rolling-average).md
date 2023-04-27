![Settings – Home Assistant 2023-04-27 14-48-57](https://user-images.githubusercontent.com/161006/234882504-1bf40db8-aeda-48b4-a8da-fdf501d2e212.jpg)

We can use the [SQL Integration](https://www.home-assistant.io/integrations/sql/) to calculate a rolling average over the last 30 days (or any period we like) from Home Assistant's Long Term Statistics.

```yaml
sql:
  - name: omie_spot_pt_30d
    unique_id: omie_spot_pt_30_day_rolling_average
    query: >
      SELECT datetime(range.thirty_days, 'unixepoch') AS window_start,
             datetime(range.start_of_day, 'unixepoch') AS window_end,
             datetime(min(start_ts), 'unixepoch') AS oldest_measurement,
             datetime(max(start_ts), 'unixepoch') AS newest_measurement,
             count(1) AS measurement_count,
             round(avg(s.mean), 2) AS mean
      FROM   statistics s JOIN statistics_meta m ON s.metadata_id = m.id, (
             SELECT
               unixepoch(datetime('now', 'start of day', '-30 days')) AS thirty_days,
               unixepoch(datetime('now', 'start of day')) start_of_day
             ) range
      WHERE  statistic_id = 'sensor.omie_spot_price_pt'
        AND  start_ts >= range.thirty_days
        AND  start_ts < range.start_of_day
    column: 'mean'
    unit_of_measurement: 'EUR/MWh'
```

