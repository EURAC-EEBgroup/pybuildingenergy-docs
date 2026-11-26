# EN 16798 - Ventilation, air flows and air handling units

pyBuildingEnergy (from version 2.2.0) implements three parts of the EN 16798 series for ventilation:

| Standard | Module | Role | Coupled to the hourly ISO 52016-1 engine |
|---|---|---|---|
| **EN 16798-7:2017** (M5-5) | `ventilation_16798_7` | Air flow rates of a zone: leakage, vents, windows (airing), passive ducts and combustion air, solved in one mass balance | Yes, through an `en16798_7` ventilation component (one per zone) |
| **EN 16798-5-1:2017** (Method 1) | `ventilation_16798_5_1`, `ahu_moisture_16798_5_1`, `central_ahu_16798_5_1` | Air handling unit (AHU): heat recovery, frost protection, coils, humidification, fans, leakage, recirculation, ground preheating, central multizone AHU with VAV | Yes, through a `mechanical_supply` component or `building_parameters.central_ahus` |
| **EN 16798-5-2:2017** (Method 2) | `ventilation_16798_5_2` | Monthly, yearly or bin calculation of small packaged ventilation units, including the extract-air heat pump | No: standalone module |

The calculation chain is:

```mermaid
flowchart LR
  Z[ISO 52016-1<br/>zone heat balance] -->|zone air temperature<br/>previous step| AHU
  F[EN 16798-7<br/>required and natural air flows] --> AHU[EN 16798-5-1<br/>AHU and system energy]
  AHU -->|supply flow and temperature<br/>as a ventilation stream| Z
  AHU --> E[Fan electricity, coil and<br/>humidifier energy]
```

!!! note
    The implementation follows the standards and the EPB Center spreadsheets. It does not replace the standards, which should be used alongside it. Known deviations from the printed texts are listed in the [standards errata](reference/standards_errata.md) and in the library CHANGELOG.

---

## How ventilation enters the zone balance

ISO 52016-1 §6.5.10 inserts ventilation in the zone balance as a conductance and a source term. In pyBuildingEnergy every air flow is an additive **ventilation stream** *k*:

```
Q_k  = H_k · (T_source,k − T_zone)        [W]
H_ve = Σ H_k                              [W/K]
S_ve = Σ H_k · T_source,k                 [W]
```

The streams are declared in `building_parameters.ventilation.components`. Each component has a `name`, a `ventilation_type` and an optional `profile` (a column of the hourly profiles that scales the component):

| `ventilation_type` | Description |
|---|---|
| `constant_ach` | Constant air change rate (`air_changes_per_hour`), e.g. infiltration |
| `prescribed` | Fixed `heat_transfer_coefficient_w_k` and `source_temperature_c` |
| `mechanical_supply` | EN 16798-5-1 AHU calculated at every time step |
| `en16798_7` | EN 16798-7 natural air flows (leaks, vents, windows, passive duct) |

A component without a profile is always active (e.g. infiltration); a component with a profile follows the schedule (e.g. the AHU). A misspelled profile of a `mechanical_supply` component raises `ValueError`, unless `"missing_profile_policy": "warn"` is set.

When `components` is not given, the legacy single-stream path (`ventilation_type` = `temp_wind`, `occupancy`, `custom`, `eplus_infiltration_ext_area`, `sherman_grimsrud_like`) is used; see [ISO 52016 - Ventilation](iso_52016_ventilation.md).

---

## EN 16798-7 - air flow rates in buildings

Method 1 (clause 6) calculates the air flows of one ventilation zone. Mechanical, passive duct, combustion, window, vent and envelope leakage flows are combined in a mass balance on the internal reference pressure `p_z;ref` (Formula 67). Air entering the zone is positive, air leaving it negative.

When an `en16798_7` component is declared together with an AHU, the mass balance is solved with the mechanical flows of the same time step: an extract-only or unbalanced system draws its make-up air through leaks, vents, windows and passive ducts. Only the inflow from outdoors becomes a ventilation stream.

```python
{
    "name": "natural",
    "ventilation_type": "en16798_7",
    "profile": "window_opening",            # optional: window opening fraction
    "zone": {                               # fields of ZoneAirflow
        "height_m": 3.0,
        "facade_area_m2": 120.0,
        "roof_area_m2": 80.0,
        "q50_per_m2": 3.0,                  # airtightness index at 50 Pa [m3/(h m2)]
        "a_lea_m2": 200.0,                  # reference area of the index
        "shield": "normal",                 # open | normal | shielded
        "cross_ventilation": False,
        "window_method": "wind_temperature",  # simplified | wind_temperature | pressure
        "windows": [
            {"max_area_m2": 1.2, "height_m": 1.5, "free_area_height_m": 1.0,
             "orientation_deg": 0.0, "opening_ratio": 0.5}
        ],
        # "passive_duct": {"c_atd": 20.0, "height_m": 6.0, ...}
    },
    "outdoor_air_req_m3_h": 0.0,            # simplified airing, Formula (42)
    "combustion_flow_m3_h": 0.0,            # Formula (35)
}
```

Rules and notes:

- Only one `en16798_7` component per zone: all air paths of a zone are solved together.
- The component profile is used as the window opening fraction.
- Table 7 gives the airtightness index in m³/h; it is applied per m² of `a_lea_m2`. For a total leakage in m³/h set `a_lea_m2 = 1`.
- Formulae (47)/(48) are cut in the printed scan; the stack term uses exponent 0.5 as in (45)/(46).

Main functions for standalone use: `mechanical_flows` (Formulae 9-24), `required_supply_temperature` (LOAD_COMP, 7-8), `ZoneAirflow.solve` (1-6, 25-69), `method2_totals` (Method 2, national data) and `ahu_inputs` (outputs in the form required by the EN 16798-5-1 AHU).

---

## EN 16798-5-1 - air handling units

### Single-zone AHU: `mechanical_supply`

The AHU is calculated at every time step and enters the zone only as one stream with `H_k = ρ·c_p·q_supply` and `T_source,k` equal to the delivered supply temperature.

```python
{
    "name": "ahu",
    "ventilation_type": "mechanical_supply",
    "profile": "ventilation_profile",
    "supply_flow_m3_h": 3600.0,                   # extract defaults to supply
    "sensible_heat_recovery_efficiency": 0.78,    # in [0, 1]
    "supply_temperature_mode": "fixed",           # see the list below
    "supply_temperature_setpoint_c": 18.0,
    # heat recovery and frost protection
    "heat_recovery_type": "PLATE_CROSS",          # PLATE_CROSS | PLATE_COUNTER | ROT_NH | ROT_HYG | ROT_SORP | PUMP_CIRC | OTHER
    "heat_recovery_control": "modulating_bypass",
    "frost_control": "exhaust_limit",
    "frost_exhaust_limit_c": -5.0,
    # coils and humidity
    "heating_coil_max_power_w": None,
    "cooling_coil_enabled": True,
    "supply_humidity_min_kg_kg": 0.006,           # humidification
    "supply_humidity_max_kg_kg": 0.010,           # dehumidification
    "humidifier_type": "STEAM",                   # STEAM | ADIABATIC | CONTACT | ROT_SPRAY | HI_PRES | HYBRID | OTHER
    # fans
    "supply_fan_specific_power_w_per_m3_s": 1000.0,
    "extract_fan_specific_power_w_per_m3_s": 800.0,
    "fan_performance_model": "en16798_5_1",
    # data sets
    "national_data": "IT",                        # IT (default) | EN
    "annex_d_version": "amended",                 # rotary exchangers: "amended" (EPB Center, default) | "2017" (printed text)
}
```

The complete list of keys, defaults and units is in the [configuration reference](reference/configuration.md) and in the module source. Additional groups of keys cover duct and AHU leakage (`duct_leakage_class`, `ahu_leakage_class`, `duct_location`), recirculation (`recirculation_control`: `none`, `fix`, `variable`), adiabatic cooling (`adiabatic_cooling`), the ground heat exchanger of Annex C (`ground_exchanger`) and fan positions and efficiencies.

Implemented parts of EN 16798-5-1:

- **Supply temperature control** (`supply_temperature_mode`): `fixed`, `scheduled`, `outdoor_compensated`, `extract_compensated`, and the EN 16798-5-1 SUP_AIR_TEMP_CTRL modes `none` (NO_CTRL), `oda_compensated` (ODA_COMP, 29b) and `load_compensated` (LOAD_COMP, 29c). The extract-compensated controller is not listed in Table B.2 and is provided as a generic piecewise-linear controller.
- **Heat and moisture recovery** (6.4.3.2.6, Formulae 40-45) with the corrections for leakage and frost; rotary heat exchangers according to Annex D (EPB Center spreadsheet version `"amended"` by default, `"2017"` for the printed text).
- **Frost protection** by exhaust temperature limit or effectiveness reduction (Formula 46).
- **Cooling and dehumidification** (53-63), **humidification** (65-66) and **heating** (67-69), with coil capacity limits.
- **Fans and auxiliary energy**: specific fan power or EN 16798-5-1 part-load relations, fan heat to the air stream.
- **Ground preheating** (Annex C), **unbalanced flows** and **recirculation**.
- Default values of Tables B.6, B.7, B.8 and constants of Table 27; national data sets `EN` and `IT`.

Conventions:

1. The extract air entering heat recovery is the zone air temperature of the **previous time step** (no algebraic loop in the solver).
2. Fractional profile values are **flow fractions** (reduced fan speed), not ON/OFF duty cycles. Values outside [0, 1] raise `ValueError`.
3. Coil, humidifier and fan energy are **system results**, exported as hourly columns (`Q_ahu_coil*`, `Q_ahu_cool*`, `Q_ahu_hr`, `P_ahu_fan`, `T_ahu_sup*`, `q_sup_m3h`, `q_ext_m3h`, `ahu_bypass`, `ahu_frost`). They are not added to the zone balance, because the zone already receives the conditioned supply air.
4. When the extract flow exceeds the supply, the difference enters the zone from outdoors (or through the EN 16798-7 paths, if declared).

Default AHU configurations give the same results as version 2.1.7.

### Central multizone AHU: `central_ahus`

In a multizone building one AHU can serve several zones through a duct network (6.4.2, 6.4.3.2.1). Each zone has a constant-volume or VAV terminal unit. At every step:

1. Each VAV terminal sizes its flow from the zone sensible load of the previous step, between its minimum and maximum flow.
2. The AHU flow follows `air_flow_control` (Formulae 23-24): `no_ctrl`, `on_off`, `multi_stage` or `variable`.
3. The AHU flow is shared among the zones in proportion to their requirement (Formulae 6-7).
4. The extract air is the flow-weighted mix of the zone air of the previous step.
5. One AHU step is calculated; the supply reaches every zone at the same temperature.

```python
"central_ahus": [
    {
        "name": "AHU-1",
        "air_flow_control": "variable",
        "min_flow_ratio": 0.3,
        "sensible_heat_recovery_efficiency": 0.75,
        "supply_temperature_setpoint_c": 16.0,
        "recirculation_control": "variable",
        "operation_schedule": [0]*7 + [1]*12 + [0]*5,   # 24 hourly values
        "zones": [
            {"zone": "office_N", "supply_flow_max_m3_h": 1200, "outdoor_air_flow_m3_h": 400, "vav": True},
            {"zone": "office_S", "supply_flow_max_m3_h": 1500, "outdoor_air_flow_m3_h": 500, "vav": True},
        ],
    }
]
```

With variable recirculation the outdoor-air share is set so that every zone receives its `outdoor_air_flow_m3_h` (Formula 35a). When the flow limits make this impossible, a warning is issued, the hours are counted in `oda_deficit_hours`, and `q_oda_m3h_<ahu>_<zone>` reports the outdoor air actually received.

---

## EN 16798-5-2 - packaged ventilation units (Method 2)

`ventilation_16798_5_2` implements the monthly, yearly or bin method for small packaged ventilation units (typically residential):

- ventilation stages `k`, heat recovery or recirculation;
- preheating and precooling (frost protection, ground heat exchanger, solar air panel), reheating;
- duct and casing losses, fan and auxiliary energy;
- the **extract-air heat pump** for domestic hot water, space heating and space cooling.

Humidification, dehumidification and the fan temperature rise are outside the scope of the method.

The module is **not called by the simulation engine**: it is used after an hourly run or on its own.

```python
from pybuildingenergy.source import ventilation_16798_5_2 as v52

cfg = v52.Unit52Config(...)            # unit, heat recovery, ducts, heat pump (HeatPumpData)
stage = v52.Stage(...)                 # ventilation stage template

# one interval (month, year or bin)
result = v52.calculate_interval(cfg, v52.IntervalInputs(...))

# monthly intervals built from an hourly ISO 52016-1 result
monthly = v52.monthly_from_hourly(hourly_df, cfg, stage)
```

Units follow the standard: flows in m³/h, temperatures in °C, times in h, energies in kWh, powers in kW.

Deviations from the printed text:

- In Formula (20) the extract duct heat loss lowers the extract air temperature (printed `+`), as in EN 16798-5-1 (18).
- Formula (46) deducts the domestic hot water energy twice, as printed. `HeatPumpData(deduct_dhw_energy_46=False)` removes the double deduction.

---

## Validation and references

- ASHRAE 140-2023 Section 11 air-side tests (fan-coil AE100 and single-zone AE200 series) are used to check the EN 16798-5-1 AHU (from version 2.2.1; reference results are not distributed).
- [Ventilation and AHU implementation audit](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/docs/ventilation_ahu_audit.html)
- [AHU configuration reference](reference/configuration.md)
- API: `ventilation_16798_7`, `ventilation_16798_5_1`, `ahu_moisture_16798_5_1`, `central_ahu_16798_5_1` and `ventilation_16798_5_2` in the [component reference](reference/components.md).
