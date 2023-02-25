### Coopérnico Base - Tarifário Simples - preço horário OMIE

![Settings – Home Assistant 2023-02-25 22-52-12](https://user-images.githubusercontent.com/161006/221383214-ba810eba-c9c2-47b9-a3c9-017981577690.jpg)

```yaml
template:
  sensor:
    - unique_id: coopernico_spot_price_simples
      unit_of_measurement: 'EUR/MWh'
      state_class: measurement
      state: >
        {% set PM = states('sensor.omie_spot_price_pt')|float -%}
        {% set MAJ = states('sensor.omie_adjustment_price_pt')|float -%}
        {% set CGS = 4 -%}
        {% set k = 10 -%}
        {% set FP = 0.15 -%}
        {% set TAR = -95.8 -%}
        {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }}
      attributes:
        friendly_name: "Coopérnico €/kWh em simples (hora a hora)"
        formula: "(PM+CGS+K)*(1+FP)+MIBEL+TAR"
        PM: "{{ states('sensor.omie_spot_price_pt')|float }}"
        MIBEL: "{{ states('sensor.omie_adjustment_price_pt')|float }}"
        CGS: "{{ 4 | float }}"
        k: "{{ 10 | float }}"
        FP: "{{ 0.15 | float  }}"
        TAR: "{{ -95.8 | float }}"
        hourly_prices: >
          {% set CGS = 4 -%}
          {% set k = 10 -%}
          {% set FP = 0.15 -%}
          {% set TAR = -95.8 -%}
          [
          {% for h in range(0, 24) -%}
            {% set PM = state_attr('sensor.omie_spot_price_pt', 'day_hours')[h]|float -%}
            {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'day_hours')[h]|float -%}
          
            {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }},
          {% endfor -%}
          ]
```
