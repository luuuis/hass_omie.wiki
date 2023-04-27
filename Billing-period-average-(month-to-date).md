![Settings – Home Assistant 2023-04-27 14-27-31](https://user-images.githubusercontent.com/161006/234876557-e62c4e74-5fde-4476-aba6-9847d455aa5f.jpg)

We use the [SQL Integration](https://www.home-assistant.io/integrations/sql/) to calculate the current month's average from Home Assistant's Long Term Statistics.

```yaml
sql:
  - name: omie_spot_pt_month_to_date
    unique_id: omie_spot_pt_month_to_date
    query: >
      SELECT datetime(range.start_billing_ts, 'unixepoch') AS window_start,
             datetime(range.start_of_day_ts, 'unixepoch') AS window_end,
             datetime(min(start_ts), 'unixepoch') AS oldest_measurement,
             datetime(max(start_ts), 'unixepoch') AS newest_measurement,
             count(1) AS measurement_count,
             round(avg(s.mean), 2) AS mean
      FROM   statistics s JOIN statistics_meta m ON s.metadata_id = m.id, (
               SELECT
                 unixepoch(CASE
                   WHEN CAST(strftime('%d', datetime()) AS INTEGER) > billing_offset THEN datetime('now', 'start of month', billing_offset||' days')
                   ELSE datetime('now', 'start of month', '-1 month', billing_offset||' days')
                 END) AS start_billing_ts,
                 unixepoch(datetime('now', 'start of day')) AS start_of_day_ts
               FROM (
                  -- ⚠️ ADJUST HERE AS NECESSARY (e.g. 20 to start billing cycle at midnight on day 21):
                  SELECT 20 AS billing_offset
              ) cfg) range
      WHERE  statistic_id = 'sensor.omie_spot_price_pt'
        AND  start_ts >= range.start_billing_ts
        AND  start_ts < range.start_of_day_ts;
    column: 'mean'
    unit_of_measurement: 'EUR/MWh'
```