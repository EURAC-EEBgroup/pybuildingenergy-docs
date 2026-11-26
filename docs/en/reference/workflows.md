# Calculation workflow and components

pyBuildingEnergy connects the building's thermal response with the energy required by its technical systems. Each component can also be used independently; availability of a module does not mean that it is automatically enabled in every workflow.

```mermaid
flowchart LR
  W[Weather and solar radiation] --> Z[Thermal zones and envelope]
  P[Use schedules and internal gains] --> Z
  V[Ventilation and air handling] --> Z
  A[Adaptive envelope and daylight] --> Z
  Z -->|Heating and cooling need| E[Emission and controls]
  D[DHW demand and sizing] --> N[Distribution]
  E --> N
  N --> S[Storage]
  S --> G[Heating or cooling generation]
  R[PV and solar thermal] --> G
  G --> B[Delivered and exported energy]
  V --> B
  L[Lighting and auxiliaries] --> B
  B --> PE[Primary energy and CO2]
  PE --> C[Indicators and economics]
```

## Climate and thermal zones

Weather data and solar radiation determine external boundary conditions. A zone brings together geometry, envelope properties, air exchange, setpoints and schedules. The ISO 52016-1 solver calculates temperatures and thermal needs; multizone models also represent heat transfer through shared partitions and assigned air exchange. Declare each common partition once and identify both zones. Unconditioned zones and free-floating zones require different boundary and control assumptions: see the [multizone declaration](multizone_declaration.md).

Adaptive shading and glazing change solar and thermal properties in response to the configured control. Daylight can affect lighting electricity and internal gains; see [daylight and multizone lighting](daylight_lighting_multizone.md). These optional paths require their own input data.

## From room demand to generation

```mermaid
flowchart LR
  Room[Room thermal need] --> Em[Emission: terminal and control losses]
  Em --> Dis[Distribution: pipe losses and pumps]
  Dis --> Store[Storage: losses and charging]
  Store --> Gen[Generator: fuel or electricity]
  Em -. recoverable heat .-> Room
  Dis -. recoverable heat .-> Room
  Store -. recoverable heat .-> Room
```

Emission represents the effect of terminal units and controls on the energy supplied to the room, including auxiliary consumption when modelled. Distribution accounts for the network and its losses. Storage introduces a time-dependent balance between charging, demand and losses. Generation translates the resulting load into carrier use using the selected boiler, heat pump, district supply, cogeneration or cooling model. Recoverable losses are not necessarily recovered in the same timestep or zone: use the selected model's reported quantities and assumptions.

DHW has its own demand profiles, design sizing and distribution/storage requirements. Heat pumps and cooling equipment may use rating conditions and part-load corrections. Solar thermal and photovoltaic production can reduce delivered energy; actual self-consumption and exported energy must be kept separate.

## Ventilation, lighting and accounting

Ventilation may include natural airflow, infiltration, mechanical fans, heat recovery and air handling, depending on the chosen model. Indoor air quality and comfort inputs depend on occupancy and the selected profiles. Lighting calculations use installed power, occupancy and daylight controls. Automation factors and economic calculations are separate options.

The primary-energy calculation weights delivered and exported energy by carrier. Factors are inputs: choose values appropriate to the assessment and applicable national rules. Electricity for fans, pumps, lighting and other auxiliaries must be included only once. Inspect time units, time alignment, energy units and the boundary of each calculation before combining outputs.

## Practical starting points

- [Building inputs](../iso_52016_input.md), [weather](../weather_data.md), and [input checks](../iso_52016_input_check.md).
- [System configuration fields](configuration.md) and [component API](components.md).
- [Standards and scope](standards.md), [implementation audits](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/tree/master/docs) and [examples](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/tree/master/examples).

The component and configuration references describe individual interfaces; source examples show how to connect them. A standard reference does not imply that all clauses or national annexes are implemented.
