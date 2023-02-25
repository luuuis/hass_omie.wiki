### Coopérnico Base - Tarifário Simples - média diária OMIE

![Settings – Home Assistant 2023-02-25 22-53-10](https://user-images.githubusercontent.com/161006/221383248-c3011a36-7ea7-48fc-91d7-fdcb22645bf7.jpg)
```yaml
template:
  sensor:
    - unique_id: coopernico_daily_price_simples
      unit_of_measurement: 'EUR/MWh'
      state_class: measurement
      state: >
        {% set PM = state_attr('sensor.omie_spot_price_pt', 'day_average')|float -%}
        {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'day_average')|float -%}
        {% set CGS = 4 -%}
        {% set k = 10 -%}
        {% set FP = 0.15 -%}
        {% set TAR = -95.8 -%}
        {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }}
      attributes:
        friendly_name: "Coopérnico €/kWh em simples (média dia)"
        formula: "(PM+CGS+K)*(1+FP)+MIBEL+TAR"
        PM: "{{ states('sensor.omie_spot_price_pt')|float }}"
        MIBEL: "{{ states('sensor.omie_adjustment_price_pt')|float }}"
        CGS: "{{ 4 | float }}"
        k: "{{ 10 | float }}"
        FP: "{{ 0.15 | float  }}"
        TAR: "{{ -95.8 | float }}"
        hourly_prices: > # for consistency with other sensors
          {% set CGS = 4 -%}
          {% set k = 10 -%}
          {% set FP = 0.15 -%}
          {% set TAR = -95.8 -%}
          {% set PM = state_attr('sensor.omie_spot_price_pt', 'day_average')|float -%}
          {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'day_average')|float -%}
          [
          {% for h in range(0, 24) -%}
            {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }},
          {% endfor -%}
          ]
```
