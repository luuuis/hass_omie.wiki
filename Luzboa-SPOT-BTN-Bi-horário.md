### Luzboa SPOT BTN - Tarifário Bi-horário (ciclo diário)

```yaml
template:
  sensor:
    - unique_id: luzboa_spot_btn_bihorario
      unit_of_measurement: '€/MWh'
      state_class: measurement
      state: >
        {% set PMD = state_attr(this.entity_id, 'PMD') | float(default=0) -%}
        {% set MIBEL = state_attr(this.entity_id, 'MIBEL') | float(default=0) -%}
        {% set Desvios = state_attr(this.entity_id, 'Desvios') | float(default=0) -%}
        {% set SAJ = state_attr(this.entity_id, 'SAJ') | float(default=0) -%}
        {% set PFC = PMD + MIBEL + Desvios + SAJ -%}
        {% set FA = state_attr(this.entity_id, 'FA') | float(default=0) -%}
        {% set PT = state_attr(this.entity_id, 'PT') | float(default=0) -%}
        {% set CG = state_attr(this.entity_id, 'CG') | float(default=0) -%}
        {% set TEPAi = state_attr(this.entity_id, 'TEPAi') | float(default=0) -%}

        {{ ((PFC*(1+PT))*FA+(CG)+(TEPAi)) | round(2) }}
      attributes:
        friendly_name: "Luzboa SPOT BTN (tarifário bi-horário)"
        formula: (ER*PFC*(1+PT)*FA)+(ER*CG)+(ER*TEPAi)
        PMD: "{{ state_attr('sensor.omie_spot_price_pt', 'today_average') | float(default=0) }}"
        MIBEL: "{{ state_attr('sensor.omie_adjustment_price_pt', 'today_average') | float(default=0) }}"
        Desvios: "{{ 0 }}"
        SAJ: "{{ 4 }}"
        FA: "{{ 1.02 }}"
        PT: "{{ 0.1507 }}"
        CG: "{{ 5 }}"
        TEPAi: "{{ -118.5 if now().hour < 8 or now().hour > 21 else -84.2 }}"
```
