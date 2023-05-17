# ApexChart: Today's daily average
Plot the mean value for an entire day using the `today_average` attribute of the sensor.

![Graph showing day's average values](https://user-images.githubusercontent.com/161006/220597743-a6739437-7b52-4472-b577-69693e32dbd4.jpg)


```yaml
type: custom:apexcharts-card
update_interval: 30m
now:
  show: true
span:
  start: day
graph_span: 1d
all_series_config:
  stroke_width: 1
  type: line
  curve: stepline
  group_by:
    func: avg
    duration: 1h
series:
  - entity: sensor.omie_spot_price_pt
    attribute: today_average
    name: Daily price
  - entity: sensor.omie_adjustment_price_pt
    attribute: today_average
    name: Daily adjustment
yaxis:
  - id: price
    align_to: 10
```