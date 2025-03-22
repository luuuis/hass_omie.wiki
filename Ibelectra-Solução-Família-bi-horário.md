```yaml
template:
  sensor:
    - unique_id: ibelectra_familia_bihorario
      unit_of_measurement: '€/MWh'
      availability: "{{ state_attr('sensor.omie_spot_price_pt', 'today_average') != None }}"
      state_class: measurement
      state: >
        {% set OMIE = state_attr('sensor.omie_spot_price_pt', 'today_average') -%}
        {% set CGS = state_attr(this.entity_id, 'CGS') -%}
        {% set Perdas = state_attr(this.entity_id, 'Perdas') -%}
        {% set k = state_attr(this.entity_id, 'k') -%}
        {% set TAR = state_attr(this.entity_id, 'TAR') -%}
        {% set FTS = state_attr(this.entity_id, 'FTS') -%}
      
        {% if None in [CGS, Perdas, k, TAR, FTS] %}
          {{ None }}
        {% else %}
          {{ ((OMIE+CGS)*(1+Perdas)+k+TAR+FTS) | round(2) }}
        {% endif %}
      attributes:
        friendly_name: "Ibelectra Solução Familia (tarifário bi-horário)"
        formula: (OMIE+CGS)*(1+Perdas)+k+TAR+FTS
        OMIE: "{{ state_attr('sensor.omie_spot_price_pt', 'today_average') }}"
        CGS: "{{ 7 }}"
        Perdas: "{{ 0.1604 }}"
        k: "{{ 3.5 }}"
        TAR_vazio: "{{ 14.9 if now().date().isoformat() < '2025-06-01' else 14.9 }}"
        TAR_fora_vazio: "{{ 83.0 if now().date().isoformat() < '2025-06-01' else 83.0 }}"
        TAR: "{{ state_attr(this.entity_id, 'TAR_vazio') if now().hour < 8 or now().hour > 21 else state_attr(this.entity_id, 'TAR_fora_vazio') }}"
        FTS: "{{ 0 if now().date().isoformat() < '2024-06-20' else 2.893 }}"
        today_hours: >
          {% set OMIE = state_attr('sensor.omie_spot_price_pt', 'today_average') -%}
          {% set CGS = state_attr(this.entity_id, 'CGS') -%}
          {% set Perdas = state_attr(this.entity_id, 'Perdas') -%}
          {% set k = state_attr(this.entity_id, 'k') -%}
          {% set FTS = state_attr(this.entity_id, 'FTS') -%}
          
          {% set ns = namespace(hourly_data=[]) %}
          {% for h in state_attr('sensor.omie_spot_price_pt', 'today_hours') -%}
            {% set TAR_vazio = 14.9 if h.date().isoformat() < '2025-06-01' else 14.9 %}
            {% set TAR_fora_vazio = 83.0 if h.date().isoformat() < '2025-06-01' else 83.0 %}
            {% set TAR = TAR_vazio if h.hour < 8 or h.hour > 21 else TAR_fora_vazio -%}
            {% set FTS = 0 if h.date().isoformat() < '2024-06-20' else 2.893 -%}
            
            {% if None in [OMIE, CGS, Perdas, k, TAR, FTS] %}
              {% set price = None %}
            {% else %}
              {% set price=((OMIE+CGS)*(1+Perdas)+k+TAR+FTS) | round(2) %}
            {% endif %}
            {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
          {% endfor -%}
          {{ dict(ns.hourly_data) }}
        tomorrow_hours: >
          {% set OMIE = state_attr('sensor.omie_spot_price_pt', 'tomorrow_average') -%}
          {% set CGS = state_attr(this.entity_id, 'CGS') -%}
          {% set Perdas = state_attr(this.entity_id, 'Perdas') -%}
          {% set k = state_attr(this.entity_id, 'k') -%}
          
          {% set ns = namespace(hourly_data=[]) %}
          {% for h in state_attr('sensor.omie_spot_price_pt', 'tomorrow_hours') -%}
            {% set TAR_vazio = 14.9 if h.date().isoformat() < '2025-06-01' else 14.9 %}
            {% set TAR_fora_vazio = 83.0 if h.date().isoformat() < '2025-06-01' else 83.0 %}
            {% set TAR = TAR_vazio if h.hour < 8 or h.hour > 21 else TAR_fora_vazio -%}
            {% set FTS = 0 if h.date().isoformat() < '2024-06-20' else 2.893 -%}
          
            {% if None in [OMIE, CGS, Perdas, k, TAR, FTS] %}
              {% set price=None %}
            {% else %}
              {% set price=((OMIE+CGS)*(1+Perdas)+k+TAR+FTS) | round(2) %}
            {% endif %}
            {% set ns.hourly_data=ns.hourly_data + [(h.isoformat(), price)] %}
          {% endfor -%}
          {{ dict(ns.hourly_data) }}
```
