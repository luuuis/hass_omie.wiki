# Tarifários de compra de energia

Sensores de Home Assistant que ajudam a calcular o preço de energia para clientes com tarifários indexados ao valor do
OMIE.

### Coopérnico Base - Tarifário Simples - média diária OMIE

<details><summary>configuration.yaml</summary>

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
</details>

### Coopérnico Base - Tarifário Bi-horário - média diária OMIE

<details><summary>configuration.yaml</summary>

```yaml
template:
  sensor:
    - unique_id: coopernico_daily_price_bihorario
      unit_of_measurement: 'EUR/MWh'
      state_class: measurement
      state: >
        {% set PM = state_attr('sensor.omie_spot_price_pt', 'day_average')|float -%}
        {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'day_average')|float -%}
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
        PM: "{{ state_attr('sensor.omie_spot_price_pt', 'day_average')|float }}"
        MIBEL: "{{ state_attr('sensor.omie_adjustment_price_pt', 'day_average')|float }}"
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
          {% set PM = state_attr('sensor.omie_spot_price_pt', 'day_average') -%}
          {% set MAJ = state_attr('sensor.omie_adjustment_price_pt', 'day_average') -%}
          
          [
          {% for h in range(0, 24) -%}
            {% set TAR = TAR_vazio if h < 8 or h > 21 else TAR_fora_vazio -%}
          
            {{((PM + CGS + k)*(1 + FP) + MAJ + TAR) | round(2) }},
          {% endfor -%}
          ]
```
</details>

### Coopérnico Base - Tarifário Simples - preço horário OMIE

<details><summary>configuration.yaml</summary>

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
</details>

### Coopérnico Base - Tarifário Bi-horário - preço horário OMIE

<details><summary>configuration.yaml</summary>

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
</details>
