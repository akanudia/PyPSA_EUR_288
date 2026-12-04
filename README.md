# PyPSA-Eur in TIMES (PyPSA_EU_288)

A TIMES model **derived directly from a PyPSA-Eur model**. Every node, link, line, store and load of a
PyPSA-Eur sector-coupled network is translated, row by row, into TIMES processes, commodities and
parameters by a Python connector. The aim is interoperability: one energy system, seen through two
modelling frameworks, so that each can be checked against the other and the TIMES side can be extended
where it is strong (perfect foresight over many periods, vintaging, user constraints, trade, reporting).

**Status: demonstration model.** It builds, syncs and solves. Its results have not yet been compared
with a PyPSA-Eur solve of the same network, so read them as a test of the translation, not as a study.

## Source

| | |
|---|---|
| Source model | [PyPSA-Eur](https://github.com/PyPSA/pypsa-eur) v2026.11.1, sector-coupled, `overnight` foresight |
| Networks | `composed_<year>.nc` for 2025, 2030, 2040 and 2050 (built, not solved) |
| Spatial | 49 clustered nodes in 34 countries, plus a copper-plate EU hub |
| Weather and demand year | 2013, hourly |
| Licences | PyPSA-Eur code MIT; its input data mostly CC-BY-4.0 (each data row carries a provenance id; see `provenance.csv`) |
| Connector | `pypsa_connector/` in the VerveStacks repository (extract, map, write Veda tables) |

## Model structure

- **Regions**: the 34 countries (ISO3 codes), each holding its PyPSA nodes as node commodities
  (`e_DEU_03` for electricity at node DEU_03), plus `EU` for PyPSA's copper-plate buses (oil, methanol,
  ammonia).
- **Periods**: 2025 (base year), 2030, 2040, 2050. Each period takes its data from the PyPSA-Eur network
  of that year.
- **Timeslices**: 288 = 12 months x 24 hours (a representative day per month), aggregated from PyPSA's
  8,760 hours. Annual totals (demand, hydro inflow, renewable output) are preserved exactly.
- **Units**: GW, TWh, Mt CO2, MEUR (EUR2020).

## What was migrated

| PyPSA-Eur | TIMES |
|---|---|
| Buses | Node commodities (electricity, heat, H2, gas, CO2, biomass, ...) in the node's country region |
| Generators (wind, solar, hydro, conventional) | Processes; hourly `p_max_pu` averaged per timeslice as `NCAP_AF` |
| Existing power plants (powerplantmatching) | Existing capacity (`NCAP_PASTI`) by vintage |
| Links (power plants, CHP, electrolysis, heat pumps, boilers, Fischer-Tropsch, methanation, DAC, ...) | Processes. Activity = the bus0 flow, so capacity equals PyPSA's `p_nom`; every other port is a fixed flow ratio on activity, by timeslice where PyPSA's efficiency varies over time |
| Stores (H2, gas, home batteries, EV batteries, water tanks and pits) | Storage processes with PyPSA's efficiencies and standing losses; H2, gas and pits seasonal, the rest daily; EV state-of-charge floor kept |
| Hydro reservoirs | Generators whose monthly availability follows PyPSA's inflow |
| Pumped hydro | Daily storage (energy capped at 24 hours of output) |
| AC lines and DC links | Bidirectional trade links between nodes, with existing capacity, expansion cost and limits |
| AC line reactance | TIMES native DC power flow (`PRC_REACT`), so AC flows obey Kirchhoff's voltage law as in PyPSA |
| Gas, H2 and CO2 pipelines | Bidirectional trade links per node pair |
| Loads (electricity, heat, transport, industry, agriculture, ...) | Demand commodities with PyPSA's annual totals and timeslice shapes |
| Capital costs, lifetimes, efficiencies | `NCAP_COST` (overnight cost recovered from PyPSA's annualised cost at PyPSA's 7% rate), `NCAP_TLIFE`, flow ratios |
| Gas entry capacities, biogas and biomass potentials, CO2 sequestration potential | Capacity and activity bounds; the EU-wide biomass limit as a user constraint |
| EU-wide CO2 limit per year (`CO2Limit`) | User constraint on net CO2 (emissions minus removals) over all regions |

Links inside one country (power and pipelines) are declared as distribution links (`DISTR`), so TIMES does
not count their flows twice against capacity.

## What was not migrated, or was changed

- **Time resolution and storage.** 288 timeslices instead of 8,760 hours. Seasonal stores (H2, gas and
  district-heating pits) carry energy from month to month. All other stores (batteries, EV batteries,
  water tanks, pumped hydro) cycle within each month's representative day. Storage across a few days, such
  as a windless week, is lost. Hydro reservoirs keep their seasonal shape through monthly availability.
- **Foresight.** PyPSA-Eur was set up as separate (overnight) runs per year. TIMES solves all four periods
  together with perfect foresight and carries capacity from one period to the next.
- **Existing fleet efficiencies and lifetimes** come from VerveStacks assumptions by technology and vintage,
  not from PyPSA-Eur's single efficiency per technology.
- **CO2 price in 2025 and 2030** (EU ETS, about 58 and 83 EUR2020/t) is an added assumption.
- **Pipeline compressor electricity** is not represented.
- **Hub-level stores** for oil, methanol and ammonia, and PyPSA's intermediate CO2 buffer, are dropped:
  those commodities balance over the year in TIMES.
- **PyPSA's reversed link copies** (zero-cost copies that make links two-way) are dropped: TIMES trade
  links are two-way already.
- **Heat vents** (PyPSA lets surplus heat go) become free disposal processes.

## Scenarios

Select in this order: `Scen_PyPSA_power`, `Scen_PyPSA_CO2`, `Scen_PyPSA_sectors`, plus the trade file.
`Scen_PyPSA_sectors` switches off the power model's simple fuel imports and electricity demands, and replaces
the power-only CO2 cap with PyPSA-Eur's economy-wide limit.

## Possible next steps

- Solve the same network in PyPSA-Eur and compare the two solutions.
- Add data from Open-TYNDP (ENTSO-E's market model data) where it is more specific.
- Use TIMES features PyPSA lacks: vintaged efficiencies, build-rate limits, myopic or stochastic runs,
  macro links.
