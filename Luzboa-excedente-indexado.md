### Luzboa Excedente (Indexado)

![Screenshot: Luzboa Excedente Indexado](https://github.com/luuuis/hass_omie/assets/161006/3c6d33fc-e69a-4ae9-9549-1222fe7371a6)


```yaml
template:
  sensor:
    - unique_id: luzboa_excedente_indexado
      unit_of_measurement: '€/MWh'
      state_class: measurement
      state: >
          {% set CG = 0.20 -%}
          {% set PM = state_attr('sensor.omie_spot_price_pt', 'today_average') -%}
          {{ (PM*(1-CG)) | round(2) }}
      attributes:
        friendly_name: "Luzboa excedente (indexado)"
        formula: "PM * (1 – CG)"
        PM: "{{ state_attr('sensor.omie_spot_price_pt', 'today_average') }}"
        CG: "{{ 0.20 | float }}"
        today_hours: >
            {% set CG = 0.20 -%}
            {% set PM = state_attr('sensor.omie_spot_price_pt', 'today_average') -%}

            {% set ns = namespace(hourly_data=[]) %}
            {% for h, _ in state_attr('sensor.omie_spot_price_pt', 'today_hours').items() -%}
              {% if PM == None or MAJ == None %}
                {% set price=PM %}
              {% else %}
                {% set price=(PM*(1-CG)) | round(2) %}
              {% endif %}
              {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
            {% endfor -%}
            {{ dict(ns.hourly_data) }}
        tomorrow_hours: >
            {% set CG = 0.20 -%}
            {% set PM = state_attr('sensor.omie_spot_price_pt', 'tomorrow_average') -%}

            {% set ns = namespace(hourly_data=[]) %}
            {% for h, _ in state_attr('sensor.omie_spot_price_pt', 'tomorrow_hours').items() -%}
              {% if PM == None or MAJ == None %}
                {% set price=PM %}
              {% else %}
                {% set price=(PM*(1-CG)) | round(2) %}
              {% endif %}
              {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
            {% endfor -%}
            {{ dict(ns.hourly_data) }}
```
