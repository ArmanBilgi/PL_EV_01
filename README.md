# PL_EV_01 – TIMES model of home EV charging (step 1)

Learning model built with VEDA Online / TIMES.
One Polish family (4 persons), one battery-electric car, one 3.7 kW home charger.
TIMES chooses the battery size and the hourly charging schedule at the lowest annual cost.

- Year: 2025 (one period), region PL
- Time resolution: 24 hourly timeslices (one typical day)
- Demand: 80,000 passenger-km per year
- Electricity: hourly dynamic household price

Files: SysSettings, VT_PL_TRA_V01 (base year), BY_Trans (hourly price),
SubRES_TMPL/SubRES_EV (+ _Trans) (charger, battery, car).
