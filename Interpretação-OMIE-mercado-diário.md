O mercado diário ocorre diariamente e regula (juntamente com outros mercados) o preço da energia para as 24 horas do dia
seguinte. No entanto, importa compreender que quando falamos das 24 horas do dia seguinte estamos-nos a referir às 24
horas de uma determinada data no fuso Central European Time (CET).

Em Portugal continental observa-se o fuso horário Western European Time (WET), o que por vezes dá azo a alguma
confusão na interpretação dos resultados do mercado diário. Nesta página tentamos de alguma forma desmistificar os
resultados do mercado diário para evitar desentendimentos.

### Interpretação dos gráficos OMIE

Os resultados do mercado diário, aqui representados num gráfico, associam a um período (período 1, período 2, período 3,
e por aí fora até ao período 24) o preço da energia em €/MWh para Portugal e Espanha.

<img alt="Preço horário do mercado diário | OMIE 2023-11-08 09-49-16" width="640" src="https://github.com/luuuis/hass_omie/assets/161006/ce3ef869-bb7d-4dfd-b3ed-7bc51f61c186"/>
<br/>
<img alt="Preço horário do mercado diário | OMIE 2023-11-08 10-31-36" width="640" src="https://github.com/luuuis/hass_omie/assets/161006/8d95f5aa-67a7-49c8-ad99-b10cf6072e8f"/>

Por causa de Portugal usar um fuso horário diferente o dia está desfasado em 1 hora em relação ao fuso CET, o que leva
ao seguinte mapeamento entre os períodos do mercado diário e o dia em Portugal continental.

| Período OMIE | Espanha         | Portugal (continente)          |
|--------------|-----------------|--------------------------------|
| 1            | 00:00-00:59 CET | 23:00-23:59 WET (dia anterior) |
| 2            | 01:00-01:59 CET | 00:00-00:59 WET                |
| 3            | 02:00-02:59 CET | 01:00-01:59 WET                |
| ...          | ...             | ...                            |
| 22           | 21:00-21:59 CET | 20:00-20:59 WET                |
| 23           | 22:00-22:59 CET | 21:00-21:59 WET                |
| 24           | 23:00-23:59 CET | 22:00-22:59 WET                |

### Consequências práticas

Há algumas consequências práticas que resultam da diferença horária:

1. Em Portugal só é conhecido o custo da energia no período das 23:00-23:59 por volta das 12:30 desse mesmo dia, ou
   seja, depois de terminar o mercado diário para o dia seguinte em Espanha.

2. Pela mesma razão, o valor médio do dia para Portugal que é disponibilizado no atributo `today_average` pode sofrer um
   pequeno ajuste no momento em que termina o mercado diário. Para quem não se importa com esta diferença a integração
   disponibiliza ainda o `OMIE_today_average` que segue o fuso CET e cujo valor muda às 23:00 em Portugal.
   <br/><img alt="Atributos sensor OMIE" width="400" src="https://github.com/luuuis/hass_omie/assets/161006/c2577020-5cd0-4173-acd0-3e6f707f149d"/>
