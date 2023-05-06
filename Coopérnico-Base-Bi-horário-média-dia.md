### Coopérnico Base - Tarifário Bi-horário - média diária OMIE
![Settings – Home Assistant 2023-02-25 22-50-33](https://user-images.githubusercontent.com/161006/221383167-b37a6d0a-fb8a-4cac-b0a8-f7fb41ddaf5f.jpg)


```yaml
template:
  sensor:
    - unique_id: coopernico_daily_price_bihorario
      unit_of_measurement: '€/MWh'
      state_class: measurement
      state: >
        {% set PM = state_attr('sensor.omie_spot_price_pt', 'today_average') -%}
        {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'today_average') -%}
        {% set CGS = 4 -%}
        {% set k = 10 -%}
        {% set FP = 0.15 -%}
        {% set TAR_vazio = -118.5 -%}
        {% set TAR_fora_vazio = -84.2 -%}
        {% set TAR = TAR_vazio if now().hour < 8 or now().hour > 21 else TAR_fora_vazio -%}
        
        {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }}
      attributes:
        friendly_name: "Coopérnico €/kWh em bi-horário (média dia)"
        formula: "(PM+CGS+K)*(1+FP)+MIBEL+TAR"
        PM: "{{ state_attr('sensor.omie_spot_price_pt', 'today_average') }}"
        MIBEL: "{{ state_attr('sensor.omie_adjustment_price_pt', 'today_average') }}"
        CGS: "{{ 4 | float }}"
        k: "{{ 10 | float }}"
        FP: "{{ 0.15 | float  }}"
        TAR_vazio: "{{ -118.5 | float }}"
        TAR_fora_vazio: "{{ -84.2 | float }}"
        today_hours: >
            {% set PM = state_attr('sensor.omie_spot_price_pt', 'today_average') -%}
            {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'today_average') -%}
            {% set CGS = 4 -%}
            {% set k = 10 -%}
            {% set FP = 0.15 -%}
            {% set TAR_vazio = -118.5 -%}
            {% set TAR_fora_vazio = -84.2 -%}
            
            {% set ns = namespace(hourly_data=[]) %}
            {% for h, PM_h in state_attr('sensor.omie_spot_price_pt', 'today_hours').items() -%}
              {% set TAR = TAR_vazio if h.hour < 8 or h.hour > 21 else TAR_fora_vazio -%}
              {% if PM_h == None %}
                {% set price=PM_h %}
              {% else %}
                {% set price=((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) %}
              {% endif %}
              {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
            {% endfor -%}
            {{ dict(ns.hourly_data) }}
        tomorrow_hours: >
            {% set PM = state_attr('sensor.omie_spot_price_pt', 'tomorrow_average') -%}
            {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'tomorrow_average') -%}
            {% set CGS = 4 -%}
            {% set k = 10 -%}
            {% set FP = 0.15 -%}
            {% set TAR_vazio = -118.5 -%}
            {% set TAR_fora_vazio = -84.2 -%}

            {% set ns = namespace(hourly_data=[]) %}
            {% for h, PM_h in state_attr('sensor.omie_spot_price_pt', 'tomorrow_hours').items() -%}
              {% set TAR = TAR_vazio if h.hour < 8 or h.hour > 21 else TAR_fora_vazio -%}
              {% if PM_h == None  %}
                {% set price=PM_h %}
              {% else %}
                {% set price=((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) %}
              {% endif %}
              {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
            {% endfor -%}
            {{ dict(ns.hourly_data) }}
```
