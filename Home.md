# OMIE Home Assistant Wiki

This wiki contains **example sensors** to use with the OMIE Home Assistant Integration to help you work out the
price of electricity. There are also **example ApexCharts** showing how to plot the current and next day's electricity
prices.

## Tarifários Portugal

Tabela não-exaustiva dos tarifários indexados em Portugal.

| Comercializador                                                                                                                                | Compra de energia                                                                                      | Venda de excedente                             |
|------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------|
| <img src="https://github.com/luuuis/hass_omie/assets/161006/0640211c-347a-4d3b-8879-051237a27a80" alt="Logotipo SU ELETRICIDADE" width="300"/> |                                                                                                        |                                                |
| <img src="https://github.com/luuuis/hass_omie/assets/161006/42cc1110-9f92-4a9d-ba0f-4e178943cf49" alt="Logotipo Luzboa" width="300"/>          | Luzboa SPOT BTN<br/>[Simples](./Luzboa-SPOT-BTN-Simples) \| [Bi-horário](./Luzboa-SPOT-BTN-Bi-horário) | [Luzboa Indexado](./Luzboa-excedente-indexado) |
| <img src="https://github.com/luuuis/hass_omie/assets/161006/01e78eb5-ea2e-44c8-a30c-e2ab1d95bc43" alt="Logotipo Repsol" width="300"/>          | Repsol Leve Sem Mais<br/>Simples \| Bi-horário<br/><subscript>(aceitam-se contribuições)</subscript>   |                                                |

## Médias OMIE

* Médias indicativas OMIE
    * [Last 30 days (rolling average)](./Last-30-days-(rolling-average))
    * [Billing period average (month to date)](./Billing-period-average-(month-to-date))

## Graphs

* [ApexCharts examples](./ApexChartsExamples)
    * [Today's hourly values](./ApexChartsTodayHourlyValues)
    * [Today's daily average](./ApexChartsTodayDailyValues)
