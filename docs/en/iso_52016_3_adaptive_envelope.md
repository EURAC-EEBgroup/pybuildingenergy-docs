# EN ISO 52016-3 - Adaptive building envelope elements

EN ISO 52016-3:2023 + A1:2025 gives the calculation procedures for **transparent envelope elements whose thermal, solar and daylight properties change during the year**:

- dynamic solar shading: **roller blind**, **venetian blind**, **shutter**;
- **chromogenic glazing** (e.g. electrochromic, thermochromic, photochromic).

The hourly EN ISO 52016-1 balance stays the same. The module `adaptive_envelope_52016_3` adds the part of the standard that decides **which state the element is in at every hour**. The window then uses the U-value, g-value and visible transmittance of that state.

```mermaid
flowchart LR
  P[Previous steps:<br/>operative temperature,<br/>heating/cooling load] --> C
  W[Weather: irradiance<br/>on the window plane] --> C
  O[Occupancy and<br/>day/night] --> C
  C[Control scenario<br/>Annex C, 23 states] --> S[State and<br/>extended fraction]
  S --> M[U, g, tau_V of the window<br/>area-weighted mix]
  M --> B[ISO 52016-1<br/>hourly balance]
  B --> P
```

---

## What is implemented

| Clause | Content |
|---|---|
| 6.7 | Environmentally activated chromogenic glazing (Formula 1, with hysteresis), continuous or discrete change of states |
| 6.8 | Actively controlled elements: reference control scenarios built from the conditions DAY / HC / TINT / RAD / OCC / GLARE / DAYL (Table 22), their identification methods (Tables 24-31), parameter values (Table 33, Table C.1) and the 23 states of Annex C (Tables C.2-C.8), with the "occupant fraction" correction of 6.8.6 (approach 1) |
| 6.10 | Key performance indicators against a reference element (annual and monthly), mean U, g and tau_V, state statistics |
| 8 | Conformity report: selected options and methods, parts not implemented |

The control scenario of hour *t* only uses data of earlier steps (6.8.4, Tables 25-26): the controller runs sequentially inside the hourly solver, in single-zone and multizone simulations.

### Scope and assumptions

- **Simplified adaptive elements only** (6.4.3): U, g and tau_V are pre-calculated inputs for the retracted and the extended state (venetian blind: one set for each slat position). Detailed elements (6.4.4) and actively ventilated cavities (6.4.3.3) require ISO 15099 / ISO 52022-3 and are not modelled. A ventilated-cavity element can be given as a simplified element with pre-calculated properties.
- **Not worked out in the standard, therefore not implemented**: HC-MODE method 3, RAD-MODE method AC2, GLARE-MODE methods AC2/AC3, HFLOW-MODE, peak shaving, protection against view-in, user-behaviour approaches 2 and 3, control type CNTRL_INTEGR.
- **DAYL-MODE** needs `a_dayl` and `b_dayl` of Formula (4), for which Table 33 gives no default. Without them the daylight level is taken as sufficient (LN).
- **Sleeping hours** (residential): the occupancy profile cannot distinguish awake from sleeping occupants, so `sleeping_hours` (default 23-07) is an input.
- The extended fraction of the element is `rule + correction` (Annex C). The element properties are the area-weighted mix of the retracted and the extended state (6.8.6.2).

---

## Input

An adaptive element is a transparent surface of the building object with an `adaptive_envelope` object. The window keeps its own `u_value` and `g_value`: they are the static properties used for the reference element.

### Actively controlled shading (manual, motorized, automated)

```python
{
    "name": "South window",
    "type": "transparent",
    "area": 6.0,
    "u_value": 1.3,
    "g_value": 0.6,
    # ...
    "adaptive_envelope": {
        "type": "roller_blind",            # roller_blind | venetian_blind | shutter | chromogenic
        "position": "external",            # external | internal | integrated
        "control_type": "automated",       # manual | motorized | automated
        "space_category": "office",        # residential | office
        "system": "heating_cooling",       # heating | heating_cooling
        "states": {
            "retracted": {"g_value": 0.60, "u_value": 1.30, "tau_v": 0.70},
            "extended":  {"g_value": 0.10, "u_value": 1.10, "tau_v": 0.05},
        },
        "control": {                       # all optional
            "annex_c_edition": "2026",     # 2023 | 2026 (A1:2025)
            "hc_method": "AM1",            # AM1 | AM2 (Table 25)
            "daytime_hours": [7, 19],      # default: DAY-MODE MM1, solar irradiance above a low value
            "sleeping_hours": [23, 7],
            "glare_policy": "formula",     # formula | table_33_note
            # "glare_limit_lx": 3000,
            # "daylight": {"a_dayl": ..., "b_dayl": ..., "H_gl_1m": ...},   # Formula (4), DAYL-MODE
            # "lighting": {"target_lx": 300, "power_W_m2": 8, "control": "dimming"},
        },
    },
}
```

- A **venetian blind** needs one extended state per slat position: `"extended": {"slats_open": {...}, "slats_half_open": {...}, "slats_closed": {...}}`.
- Every state requires `g_value` (0-1) and `u_value` (> 0); `tau_v` is optional but needed for glare, daylight and lighting.
- The Annex C table is selected from element type, position and space category.
- Table C.1 gives no manual-control limits for an office with heating and cooling: use motorized or automated control.
- `lighting` couples the element to the artificial lighting (dimming or on/off) and requires `control.daylight` or `lighting.daylight_coefficient`. See also [daylight and lighting](reference/daylight_lighting_multizone.md).

### Environmentally activated chromogenic glazing

```python
"adaptive_envelope": {
    "type": "chromogenic",
    "control_type": "environmental",
    "control": {
        "environment_variable": "solar_irradiance",   # solar_irradiance | outdoor_air_temperature | indoor_operative_temperature
        "hysteresis": 150.0,                           # default 150 W/m2 (irradiance) or 30 K (temperatures), 6.4.3.2.1
    },
    "states": {
        # continuous change between two states (x = value of the environmental variable)
        "state_min": {"x": 100.0, "g_value": 0.45, "u_value": 1.1, "tau_v": 0.60},
        "state_max": {"x": 600.0, "g_value": 0.12, "u_value": 1.1, "tau_v": 0.05},
        # or a discrete change: "discrete": [{"x": ..., "g_value": ..., "u_value": ...}, ...]
    },
}
```

Environmental control is allowed for chromogenic glazing only. With `discrete`, at least two states with strictly ascending `x` are required.

---

## Running the calculation

The adaptive elements are recognised automatically by `ISO52016.Temperature_and_Energy_needs_calculation` and by the multizone engine. The hourly result contains, for every adaptive window, the state log columns (`adaptive_<window>_state`, `adaptive_<window>_I_sol`, ...).

### Adaptive versus reference element (6.10)

`adaptive_envelope_workflow_52016_3` runs the building twice, with the adaptive elements and with their fixed windows, and derives the indicators of Table 6:

```python
from pybuildingenergy.source.adaptive_envelope_workflow_52016_3 import (
    compare_adaptive_with_reference,
)
from pybuildingenergy.source.adaptive_envelope_52016_3 import format_conformity_report

cmp = compare_adaptive_with_reference(
    building_object,
    weather_source="epw",
    path_weather_file="climate.epw",
    # occupancy=hourly_occupancy,   # restricts the over/under-temperature to occupied hours
)

cmp.kpis       # dQ_H_nd_kWh_m2, dQ_C_nd_kWh_m2, dQ_H_nd_pct, dQ_C_nd_pct, dT_low_Kh, dT_high_Kh, ...
cmp.monthly    # rows 1..12 and "year"; mean U, g, tau_V per window ("<window>:g_gl_mn", ...)
cmp.statistics # state occurrences, number of changes, mean hours without change
print(format_conformity_report(cmp.report))   # clause 8 report
```

Differences are **adaptive - reference**: a negative value is an improvement.

- `make_reference_building_object` builds the reference (each adaptive element replaced by its fixed window). A different reference can be passed as `reference_building_object`.
- `compare_adaptive_with_reference_multizone` is the multizone version: indicators per zone, with `comfort_limits` per zone (default: the zone heating and cooling set-points).

### Other functions

| Function | Output |
|---|---|
| `adaptive_envelope_kpis` | Annual differences of energy needs and accumulated under/over-temperature |
| `adaptive_envelope_monthly_report` | Monthly and annual indicators of Table 6 |
| `adaptive_envelope_mean_properties` | Weighted mean U (by \|θ_op − θ_e\|), g (by irradiance) and tau_V (by illuminance) of one window |
| `adaptive_envelope_state_statistics` | Occurrences per Annex C state, changes, mean hours without change |
| `adaptive_lighting_by_state` | Daylight and artificial light per window and per state |
| `adaptive_envelope_conformity_report` / `format_conformity_report` | Clause 8 report |
| `identify_state_number`, `scenario_table_id`, `radiation_limits_w_m2` | Annex C state, table and Table C.1 limits |

Full signatures are in the [component reference](reference/components.md).

---

## Validation and notes

- The implementation is tested against the EPB Center case study of EN ISO 52016-3 (2023-09-30) and with an ASHRAE 140 case fitted with an automated external roller blind.
- Differences between the printed standard, the A1:2025 amendment and the case study (e.g. Annex C tables) are documented in the [standards errata](reference/standards_errata.md).
