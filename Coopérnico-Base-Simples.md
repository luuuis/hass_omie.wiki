### Coopérnico Base - Tarifário Simples

![Screenshot: Coopérnico Base Simples](https://github.com/luuuis/hass_omie/assets/161006/65d93e89-3bb0-4d5e-b874-4b0b9d570432)

```yaml
template:
  sensor:
    - unique_id: coopernico_spot_price_simples
      unit_of_measurement: '€/MWh'
      availability: "{{ has_value('sensor.omie_spot_price_pt') and has_value('sensor.omie_adjustment_price_pt') }}"
      state_class: measurement
      state: >
        {% set PM = states('sensor.omie_spot_price_pt')|float -%}
        {% set MAJ = states('sensor.omie_adjustment_price_pt')|float -%}
        {% set CGS = 4 -%}
        {% set k = 10 -%}
        {% set FP = 0.15 -%}
        {% set TAR = -12.1 if now().date().isoformat() < '2024-01-01' else 36.5 -%}
        
        {{ ((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }}
      attributes:
        friendly_name: "Coopérnico Base (tarifário simples)"
        formula: "(PM+CGS+K)*(1+FP)+MIBEL+TAR"
        PM: "{{ states('sensor.omie_spot_price_pt')|float }}"
        MIBEL: "{{ states('sensor.omie_adjustment_price_pt')|float }}"
        CGS: "{{ 4 }}"
        k: "{{ 10 }}"
        FP: "{{ 0.15 }}"
        TAR: "{{ -12.1 if now().date().isoformat() < '2024-01-01' else 36.5 }}"
        today_hours: >
          {% set CGS = 4 -%}
          {% set k = 10 -%}
          {% set FP = 0.15 -%}
          {% set TAR = -12.1 if now().date().isoformat() < '2024-01-01' else 36.5 -%}
          
          {% set ns = namespace(hourly_data=[]) %}
          {% for h, PM in state_attr('sensor.omie_spot_price_pt', 'today_hours').items() -%}
            {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'today_hours')[h] -%}
          
            {% if PM == None or MAJ == None %}
              {% set price=PM %}
            {% else %}
              {% set price=((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) %}
            {% endif %}
            {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
          {% endfor -%}
          {{ dict(ns.hourly_data) }}
        tomorrow_hours: >
          {% set CGS = 4 -%}
          {% set k = 10 -%}
          {% set FP = 0.15 -%}
          {% set TAR = -12.1 if now().date().isoformat() < '2023-12-31' else 36.5 -%}

          {% set ns = namespace(hourly_data=[]) %}
          {% for h, PM in state_attr('sensor.omie_spot_price_pt', 'tomorrow_hours').items() -%}
            {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'tomorrow_hours')[h] | float(0) -%}

            {% if PM == None or MAJ == None %}
              {% set price=PM %}
            {% else %}
              {% set price=((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) %}
            {% endif %}
            {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
          {% endfor -%}
          {{ dict(ns.hourly_data) }}
```
