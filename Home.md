# OMIE Home Assistant Wiki

This wiki contains **example sensors** to use with the OMIE Home Assistant Integration to help you work out the
price of electricity. There are also **example ApexCharts** showing how to plot the current and next day's electricity
prices.

## Tarifários Portugal

Tabela não-exaustiva dos tarifários indexados em Portugal.

| Comercializador                                                                                                                                                          | Compra de energia                                                                                                                                                          | Venda de excedente                                                      |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| <img style="max-height: 200px" src="https://github.com/luuuis/hass_omie/assets/161006/2f4d7e00-6892-4cb2-a6da-73897ae8c69c" alt="Logotipo Coopérnico" width="300"/>      | Coopérnico Base<br/>[Simples](./Coopérnico-Base-Simples) \| [Bi-horário](./Coopérnico-Base-Bi-horário)                                                                     | [Coopérnico Compra de Excedentes de UPAC](./Coopérnico-excedentes-UPAC) |       
| <img style="max-height: 200px" src="https://github.com/luuuis/hass_omie/assets/161006/42cc1110-9f92-4a9d-ba0f-4e178943cf49" alt="Logotipo Luzboa" width="300"/>          | Luzboa SPOT BTN<br/>[Simples](./Luzboa-SPOT-BTN-Simples) \| [Bi-horário](./Luzboa-SPOT-BTN-Bi-horário)                                                                     | [Luzboa Indexado](./Luzboa-excedente-indexado)                          |
| <img style="max-height: 200px" src="https://github.com/luuuis/hass_omie/assets/161006/f9baecd0-8aa6-42e3-9f63-1f70e33332b6" alt="Logotipo Repsol" width="300"/>          |                                                                                                                                                                            | [Energia Simples Indexado](./Energia-Simples-excedente-indexado)        |
| <img style="max-height: 100px" src="https://github.com/luuuis/hass_omie/assets/161006/01e78eb5-ea2e-44c8-a30c-e2ab1d95bc43" alt="Logotipo Repsol" width="300"/>          | Repsol Leve Sem Mais<br/>[Simples](./Repsol-Leve-sem-Mais-simples) \| [Bi-horário](./Repsol-Leve-sem-Mais-bihorário)<br/><subscript>(aceitam-se contribuições)</subscript> | <subscript>(aceitam-se contribuições)</subscript>                       |
| <img style="max-height: 200px" src="https://github.com/luuuis/hass_omie/assets/161006/0640211c-347a-4d3b-8879-051237a27a80" alt="Logotipo SU ELETRICIDADE" width="300"/> | <subscript>(aceitam-se contribuições)</subscript>                                                                                                                          | <subscript>(aceitam-se contribuições)</subscript>                       |
| <img style="max-height: 100px" src="https://github.com/luuuis/hass_omie/assets/161006/665b3c8b-3158-441d-984b-855ff9929cff" alt="Logotipo Ibelectra" width="300"/>       | Ibelectra Solução Família<br/>[Simples](./Ibelectra-Solução-Família-simples) \| [Bi-horário](./Ibelectra-Solução-Família-bi-horário)                                       |                                                                         |
| <img style="max-height: 100px" src="https://github.com/luuuis/hass_omie/assets/161006/ea2971d1-6a40-453a-9b6f-565e2e16788b" alt="Logotipo Iberdrola" width="300"/>       | Iberdrola <br/>[Simples](./Iberdrola-simples-indexado)                                                                                                      |                                                                         |

## Médias OMIE

* Médias indicativas OMIE
    * [Last 30 days (rolling average)](./Last-30-days-(rolling-average))
    * [Billing period average (month to date)](./Billing-period-average-(month-to-date))

## Graphs

* [ApexCharts examples](./ApexChartsExamples)
    * [Today's hourly values](./ApexChartsTodayHourlyValues)
    * [Today's daily average](./ApexChartsTodayDailyValues)

## Problemas
* [Interpretação OMIE](./Interpretação-OMIE-mercado-diário)
