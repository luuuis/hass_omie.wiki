### Coopérnico Base - Tarifário Bi-horário - preço horário OMIE
![Settings – Home Assistant 2023-02-25 22-49-02](https://user-images.githubusercontent.com/161006/221383106-a95b47ca-0523-4ec5-a16b-2693494fa93d.jpg)
```yaml
template:
  sensor:
    - unique_id: coopernico_spot_price_bihorario
      unit_of_measurement: 'EUR/MWh'
      state_class: measurement
      state: >
        {% set PM = states('sensor.omie_spot_price_pt')|float -%}
        {% set MAJ = states('sensor.omie_adjustment_price_pt')|float -%}
        {% set CGS = 4 -%}
        {% set k = 10 -%}
        {% set FP = 0.15 -%}
        {% set TAR_vazio = -118.5 -%}
        {% set TAR_fora_vazio = -84.2 -%}
        {% set TAR = TAR_vazio if now().hour < 8 or now().hour > 21 else TAR_fora_vazio -%}

        {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }}
      attributes:
        friendly_name: "Coopérnico €/kWh em bi-horário (hora a hora)"
        formula: "(PM+CGS+K)*(1+FP)+MIBEL+TAR"
        PM: "{{ states('sensor.omie_spot_price_pt')|float }}"
        MIBEL: "{{ states('sensor.omie_adjustment_price_pt')|float }}"
        CGS: "{{ 4 | float }}"
        k: "{{ 10 | float }}"
        FP: "{{ 0.15 | float  }}"
        TAR_vazio: "{{ -118.5 | float }}"
        TAR_fora_vazio: "{{ -84.2 | float }}"
        hourly_prices: >
          {% set CGS = 4 -%}
          {% set k = 10 -%}
          {% set FP = 0.15 -%}
          {% set TAR_vazio = -118.5 -%}
          {% set TAR_fora_vazio = -84.2 -%}
          [
          {% for h in range(0, 24) -%}
            {% set PM = state_attr('sensor.omie_spot_price_pt', 'day_hours')[h]|float -%}
            {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'day_hours')[h]|float -%}
            {% set TAR = TAR_vazio if h < 8 or h > 21 else TAR_fora_vazio -%}
          
            {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }},
          {% endfor -%}
          ]
```
