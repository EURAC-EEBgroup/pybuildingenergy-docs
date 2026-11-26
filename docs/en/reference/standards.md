# Standards and scope

The following standards are cited by the library source and its README. A reference indicates an implemented calculation path or a supporting data source, not full implementation or certification of the complete standard. Consult the individual modules, audits and tests for coverage, assumptions and exclusions.

### Building energy needs, climate and validation

- EN ISO 52000-1:2017 - Energy performance of buildings: overarching EPB assessment (delivered/exported and primary energy)
- EN ISO 52010-1:2017 - External climatic conditions: conversion of climatic data for energy calculations
- EN ISO 52016-1:2017 - Energy needs for heating and cooling, internal temperatures and sensible and latent heat loads (hourly method, Annex F shading, Annex G dynamic transparent elements, Section 7.2 verification cases)
- EN ISO 52016-3:2023 + A1:2025 - Calculation procedures regarding adaptive building envelope elements (dynamic solar shading and chromogenic glazing: reference control scenarios of Annex C, environmentally activated glazing, adaptive-versus-reference indicators)
- CEN ISO/TR 52016-2:2017 - Explanation and justification of ISO 52016-1 and ISO 52017-1
- ISO 13370:2017 - Heat transfer via the ground (ground model of the ISO 52016-1 engine)
- ISO 13789:2017 - Transmission and ventilation heat transfer coefficients (surface heat-transfer coefficients)
- ANSI/ASHRAE Standard 140-2023 - Method of Test for Evaluating Building Performance Simulation Software (Section 7 test cases; Annex A3 acceptance criteria, introduced by Addendum b to ANSI/ASHRAE Standard 140-2020)

### Domestic hot water

- EN 12831-3:2017 - Domestic hot water systems heat load and characterization of needs
- EN 806-3, EN 12897 and EN 13203-2 - referenced as optional input-data sources for DHW design and product data
- EN 89 - referenced for gas-fired storage water-heater standby losses in the EN 15316-4-1 generator

### System energy requirements - EN 15316 series

- EN 15316-1:2017 - System energy requirements and system efficiencies: general and expression of energy performance
- EN 15316-2:2017 - Space emission systems (heating and cooling)
- EN 15316-3:2017 - Space distribution systems (DHW, heating and cooling)
- EN 15316-4-1:2017 - Space heating and DHW generation systems, combustion systems (boilers, biomass)
- EN 15316-4-2:2017 - Space heating generation systems, heat-pump systems (Method A, clause 6)
- EN 15316-4-3 / EN 15316-4-6 - Thermal solar systems and photovoltaic systems
- EN 15316-4-4:2007/2008 - Cogeneration systems
- EN 15316-4-5:2017 - District heating and cooling
- EN 15316-5:2017 - Space heating and DHW storage systems

### Cooling, ventilation and indoor environment - EN 16798 series

- EN 16798-1:2019 - Indoor environmental input parameters (occupancy, lighting, appliance and setpoint profiles, Annex A)
- EN 16798-5-1:2017 - Calculation methods for energy requirements of ventilation and air-conditioning systems (air-handling unit model)
- EN 16798-5-2:2017 - Calculation methods for energy requirements of ventilation systems, Method 2: distribution and generation (monthly/yearly/bin method for packaged ventilation units, including the exhaust-air heat pump; standalone module, not called by the simulation engine)
- EN 16798-7:2017 - Calculation methods for the determination of air flow rates in buildings including infiltration (natural ventilation)
- EN 16798-9:2017 - Calculation methods for energy requirements of cooling systems
- EN 16798-13:2017 - Calculation of cooling systems: generation
- EN 16798-15:2017 - Calculation of cooling systems: storage

### Heat-pump and chiller product performance

- EN 14511-1:2022 - Air conditioners, liquid chilling packages and heat pumps: terms and definitions
- EN 14511-2:2022 - Air conditioners, liquid chilling packages and heat pumps: test conditions
- EN 14825:2022 - Seasonal performance and part-load conditions for air conditioners, chillers and heat pumps

### Lighting, building automation and economics

- EN 15193-1:2017 - Energy requirements for lighting
- EN 15232-1:2017 / EN ISO 52120-1 - Impact of building automation, controls and building management (BACS factors)
- EN 15459-1:2017 - Economic evaluation procedure for energy systems in buildings (global cost)


See also [implementation audits](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/tree/master/docs), [standard errata](standards_errata.md) and [component reference](components.md).
