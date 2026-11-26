# Component and API reference

Reference extracted from the source tree of pyBuildingEnergy 2.2.1. Signatures and descriptions are taken from the source; dictionary-based configuration is documented separately in the [configuration references](configuration.md). Private names are omitted. The linked source is authoritative for validation, accepted values and implementation details.

## `pybuildingenergy.source.DHW`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/DHW.py)

Calculation of DHW energy needs and DHW design sizing according to EN 12831-3.
The aim is to evaluate and demonstrate the calculation proposed by the standard.
This work does not replace the standard; it should be used alongside the EPB standard.

Acknowledgments: The work was developed from the standard and the spreadsheet created by EPB Center.

Authors: Daniele Antonucci, Ulrich Filippi Oberegger

### `DHWDesignSimulationResult`

Container returned by :class:`DHWDesignLoadCalculator`.

``timeseries`` contains the representative design day on a one-minute
basis. ``summary`` contains design storage, reheating power and supply-curve
adequacy indicators.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float &#124; str &#124; bool]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `DHWDesignLoadCalculator`

```python
DHWDesignLoadCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 12831-3:2017 DHW design heat-load and storage sizing calculator.

The calculator implements the summation-curve method described in Clause
6.4.2 and 6.4.3. It converts a representative DHW need day to one-minute
steps, calculates storage switch points, storage/distribution losses,
heat-generator time lag, effective reheating power, and checks whether the
supply curve remains above the needs curve with the required storage margin.

The implementation supports:
- mixed storage systems;
- loading/charging storage systems;
- direct-flow systems without storage.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame | pd.Series)`
- `simulate(self, data: pd.DataFrame | pd.Series)`

### `get_calendar_by_name`

```python
get_calendar_by_name(nation_name: str)
```

Return a Workalendar country instance given a human-readable nation name,
e.g. 'Italy'. Uses the registry when available; falls back to a small map.

### `generate_daily_calendar`

```python
generate_daily_calendar(year: int, month: int, country_calendar)
```

Generates daily status (Holiday, Working, Non-Working) for a given month/year.

### `generate_calendar`

```python
generate_calendar(nation_name: str, year: int)
```

Create a calendar DataFrame for the full year for a given nation name.
Returns columns: ['days' (Timestamp), 'values' in {'Working','Non-Working','Holiday'}].

### `calc_V_w_day_through_V_w_p_day`

```python
calc_V_w_day_through_V_w_p_day(method: Optional[str]=None, building_area: Optional[float]=None, building_type: Optional[str]=None, V_w_p_day: Optional[float]=None)
```

For single-family dwellings and apartment dwellings, V_W_p_day is calculated
from the number of equivalent persons (adults).

:param mode: two methods can be used: 
    1) 'number_of_person' providing the number of person' 
    2) 'building_area': providing the area of the building 
    3) 'number_of_units': providing specific units according to Table B.4
:param method: possible selection: 
    1) 'correlation': using correlation of B.5
    2) 'table': using table of B.5
:param building_area: useful or habitable floor area [m2]
:param building_type:  type of building, possible choice: 'Single_family_house', 'Attached_house', 'Dwelling'
:param num_person: number of person inhabiting the dwelling
:param V_w_f_day: value taken from the dataframe "table_b_5"
:param V_w_p_day: value of liters of DHW per person taken from table b_5 modified

### `get_days`

```python
get_days(year)
```

Calculate the number of days per month for a given year excluding days from adjoining months represented as '0'.

Args:
:param: year (int): The year for which to calculate days per month.

Returns:
    list: A list containing the number of valid days for each month of the specified year.

### `Volume_and_energy_DHW_calculation`

```python
Volume_and_energy_DHW_calculation(n_workdays: int, n_weekends: int, n_holidays: int, sum_fractions: pd.DataFrame, total_days: int, hourly_fractions: pd.DataFrame, theta_W_draw: float, theta_w_c_ref: float, theta_w_h_ref: float, theta_W_cold: float, mode_calc: str, building_type_B3: str, building_area: float, unit_count: int, building_type_B5: str, residential_typology: str, calculation_method: str, year: int, country_calendar: pd.DataFrame)
```

Calculate daily, monthly, yearly and calendar-expanded hourly energy and
volume needs for Domestic Hot Water (DHW) based on the building parameters
and usage.

Param
------
:param: n_workdays (int): Number of workdays in the year.
:param: n_weekends (int): Number of weekend days in the year.
:param: n_holidays (int): Number of holidays in the year.
:param: sum_fractions (DataFrame): Sum of hourly usage fractions.
:param: total_days (int): Total number of days in the year.
:param: hourly_fractions (DataFrame): Hourly usage fractions for different day types.
:param: theta_W_draw: Water temperature of the mixed (cold and hot) water drawn at the tap
:param: theta_w_c_ref:
:param: theta_w_h_ref:
:param: theta_W_cold: cold water temperature
:param: mode (str): calculation mode to be used to get the volume and energy for DHW:
    1. 'Area': using the area of the building
    2. 'number_of_units': number of units according to table B4, B5 
    3. 'volume_type_bui': if the building is 'Single_family_house', 'Attached_house', or 'Dwellings', the calculation
        is based on the number of equivalent persons (adults)
:param: building_type_B3 (str): Building usage type as defined in table B3.
:param: building_area (float): Building area in square meters.
:param: unit_count (int): Number of units (e.g., beds, rooms).
:param: building_type_B5 (str): Building type as defined in table B5.
:param: residential_typology (str): Specific residential typology.
:param: calculation_method (str): Method used for calculations ('correlation', etc.).
:param: year (int): Year for which the calculations are performed.
:param: country_calendar (DataFrame): Calendar with 'values' column providing
    'Working', 'Non-Working', or 'Holiday' labels for each day.

Return
-------
    tuple: Contains detailed DHW needs calculations. The historical tuple
        order is preserved:
        (yearly_cons, V_W_nd_d, monthly_volume, yearly_volume, Q_W_nd_d,
        V_W_nd_h_i, hourly_cons_volume, hourly_cons_energy), where
        V_W_nd_d and Q_W_nd_d are daily needs and hourly_cons_volume /
        hourly_cons_energy are calendar-expanded hourly annual series.

## `pybuildingenergy.source.adaptive_envelope_52016_3`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/adaptive_envelope_52016_3.py)

EN ISO 52016-3:2023 + A1:2025 - adaptive building envelope elements.

Calculation procedures for transparent envelope elements whose thermal, solar
and daylight properties change during the year: dynamic solar shading
(roller blind, venetian blind, shutter) and chromogenic glazing.  The module
adds, on top of the hourly EN ISO 52016-1 balance, the part of the standard
that decides *which state* the element is in at every hour:

* 6.7  environmentally activated chromogenic glazing (Formula 1, hysteresis);
* 6.8  actively controlled elements: the reference control scenarios built
  from the conditions DAY / HC / TINT / RAD / OCC / GLARE / DAYL (Table 22),
  their identification methods (Tables 24-31), the parameter values
  (Table 33, Table C.1) and the 23 states of Annex C (Tables C.2-C.8) with
  the "occupant fraction" correction of 6.8.6 (approach 1);
* 6.10 key performance indicators against a reference element (annual and
  monthly), state statistics and the clause 8 conformity report; the
  adaptive-versus-reference run is in ``adaptive_envelope_workflow_52016_3``.

Scope and assumptions
---------------------
* Simplified adaptive elements only (6.4.3): U_w;st, g_gl;st and tau_V;gl;st are
  pre-calculated inputs for the retracted state and for the extended state
  (venetian blind: one set for each slat position).  Detailed elements
  (6.4.4) and actively ventilated cavities (6.4.3.3) need ISO 15099 /
  ISO 52022-3 and are not modelled; a ventilated-cavity element can be given
  as a simplified element with pre-calculated properties.
* Not worked out in the standard and therefore not implemented: HC-MODE
  method 3, RAD-MODE method AC2, GLARE-MODE methods AC2/AC3, HFLOW-MODE,
  peak shaving, protection against view-in, user-behaviour approaches 2 and
  3, control type CNTRL_INTEGR.
* DAYL-MODE needs a_dayl and b_dayl of Formula (4); Table 33 gives no default
  for them.  Without them the daylight level is taken as "fine" (LN).
* Occupied-sleeping (residential): the occupancy profile cannot tell awake
  from sleeping occupants, so ``sleeping_hours`` (default 23-07) is an input.
* The extended fraction of the element is ``rule + correction`` (Annex C);
  the element properties are the area-weighted mix of the retracted state and
  the extended state (6.8.6.2: a fraction of the element is left unchanged).

### `scenario_rows`

```python
scenario_rows(table_id: str, edition: str='2026')
```

State table of Annex C for the given edition of the standard.

### `identify_state_number`

```python
identify_state_number(day: str, hc: str, tint: str, rad: str, glare: str, dayl: str)
```

Return the state number 1..23 of Annex C for a combination of modes.

``day`` DA/NI, ``hc`` HE/NE/CO, ``tint`` TN/TH/TV, ``rad`` RL/RH,
``glare`` GN/GY, ``dayl`` LN/LL.  Modes that do not influence the state
(e.g. RAD-MODE in heating mode) are ignored.

### `scenario_table_id`

```python
scenario_table_id(element_type: str, position: str, space_category: str)
```

Select the Annex C table for the element, its position and the space.

### `radiation_limits_w_m2`

```python
radiation_limits_w_m2(control: str, space_key: str, hc: str, tint: str)
```

(RL, RH) of Table C.1 as irradiance on the element plane, W/m2.

Returns ``None`` when RAD-MODE does not affect the state (heating mode,
neutral mode with fine operative temperature).

### `OpticalState`

Thermal, solar and daylight properties of one state (Table 7).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `g` | `float` | `Required` |
| `u` | `float` | `Required` |
| `tau_v` | `float` | `float('nan')` |

**Public methods**

- `mixed(self, other: 'OpticalState', fraction: float)` — Area-weighted mix: ``fraction`` of the element in ``other``.

### `AdaptiveElementConfig`

Validated ``adaptive_envelope`` input of a transparent surface.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `name` | `str` | `Required` |
| `element_type` | `str` | `Required` |
| `position` | `str` | `Required` |
| `control` | `str` | `Required` |
| `space_category` | `str` | `Required` |
| `system` | `str` | `Required` |
| `retracted` | `Optional[OpticalState]` | `Required` |
| `extended` | `Tuple[OpticalState, ...]` | `Required` |
| `table_id` | `Optional[str]` | `Required` |
| `annex_c_edition` | `str` | `Required` |
| `hc_method` | `str` | `Required` |
| `day_hours` | `Optional[Tuple[int, int]]` | `Required` |
| `sleeping_hours` | `Tuple[int, int]` | `Required` |
| `daylight` | `Optional[Tuple[float, float, float]]` | `Required` |
| `env_variable` | `str` | `'solar_irradiance'` |
| `env_min` | `Optional[Tuple[float, OpticalState]]` | `None` |
| `env_max` | `Optional[Tuple[float, OpticalState]]` | `None` |
| `env_hysteresis` | `float` | `0.0` |
| `env_discrete` | `Tuple[Tuple[float, OpticalState], ...]` | `()` |
| `glare_limit_lx` | `float` | `GLARE_LIMIT_LX_FORMULA` |
| `lighting` | `Optional[Dict[str, Any]]` | `None` |

**Public methods**

- `daylight_limit_lx(self)` — Minimum daylight on the working plane (DAYL-MODE): Table 33 or the target.
- `is_residential(self)`
- `space_key(self)`

### `parse_adaptive_envelope`

```python
parse_adaptive_envelope(surface: dict)
```

Validate ``surface["adaptive_envelope"]`` (see module docstring).

### `AdaptiveState`

Result of the control scenario for one window and one hour.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `modes` | `str` | `Required` |
| `state_number` | `int` | `Required` |
| `fraction` | `float` | `Required` |
| `ext_state` | `int` | `Required` |
| `held` | `bool` | `Required` |
| `properties` | `OpticalState` | `Required` |
| `irradiance` | `float` | `0.0` |
| `e_v_ext_lx` | `float` | `0.0` |
| `e_day_lx` | `float` | `float('nan')` |
| `e_art_lx` | `float` | `0.0` |
| `p_light_w_m2` | `float` | `0.0` |
| `visual_assessed` | `bool` | `False` |

**Public methods**

- `extended(self)`

### `AdaptiveEnvelopeController`

```python
AdaptiveEnvelopeController(self, cfg: AdaptiveElementConfig)
```

Sequential state machine of one adaptive element (needs hourly order).

**Public methods**

- `state_at(self, ctx: 'AdaptiveEnvelopeContext', tstep: int, irradiance: float)`

### `AdaptiveEnvelopeContext`

```python
AdaptiveEnvelopeContext(self, surfaces, sim_df: pd.DataFrame, occupancy=None, dt_h: float=1.0)
```

Inputs shared by the adaptive elements of one thermal zone.

The hourly solver calls :meth:`record` at the end of every time step with
the operative temperature and the heating(+)/cooling(-) load.  The control
scenario of step t only uses data of earlier steps (6.8.4, Tables 25-26).

**Public methods**

- `record(self, tstep: int, theta_op: float, phi_hc: float)`
- `is_day(self, t: int, fixed_hours: Optional[Tuple[int, int]]=None)`
- `occupied(self, t: int)`
- `sleeping(self, t: int, hours: Tuple[int, int])`
- `tint_mode(self, t: int)` — Table 26 (MM1/AM1): operative temperature of the previous interval.
- `hc_mode(self, t: int, method: str='AM1')` — Table 25: previous day = last completed 24 h period starting 07h00.
- `environment_value(self, variable: str, t: int, irradiance: float)`
- `properties(self, surface: dict, tstep: int, irradiance: float)` — ``(extended, g, u)`` of a window at ``tstep`` (cached per step).
- `to_dataframe(self)` — Hourly state log: one block of columns per adaptive window.

### `has_adaptive_envelope`

```python
has_adaptive_envelope(surface)
```

### `adaptive_envelope_kpis`

```python
adaptive_envelope_kpis(adaptive: pd.DataFrame, reference: pd.DataFrame, useful_floor_area_m2: float, occupancy=None, low_limit_c: float=20.0, high_limit_c: float=25.0, time_step_h: float=1.0)
```

Difference of the thermal zone with the adaptive element vs a reference.

``adaptive`` and ``reference`` are hourly results with the columns ``Q_H``
and ``Q_C`` (W) and ``T_op`` (degC).  Differences are adaptive - reference,
so a negative value is an improvement.  Accumulated over/under-temperature
is counted during occupancy (``occupancy`` > 0, default: all hours).

### `adaptive_envelope_mean_properties`

```python
adaptive_envelope_mean_properties(state_log: pd.DataFrame, window: str, irradiance_w_m2, theta_op, theta_e)
```

Weighted mean U, g and tau_V of one window (Table 6, 6.10).

U is weighted by |theta_int;op - theta_e;a|, g by the incident solar
irradiance and tau_V by the incident illuminance (K_V * irradiance).

### `adaptive_envelope_monthly_report`

```python
adaptive_envelope_monthly_report(adaptive: pd.DataFrame, reference: pd.DataFrame, useful_floor_area_m2: float, occupancy=None, **kpi_kwargs)
```

Monthly and annual key performance indicators of 6.10 (Table 6).

One row per month (1..12) and one row ``"year"``: the differences of the
energy needs and of the accumulated under/over-temperature against the
reference, and for every adaptive window the mean U-value (weighted by
|theta_int;op - theta_e;a|), g-value (weighted by the incident
irradiance) and daylight transmittance (weighted by the incident
illuminance), as columns ``<window>:U_w_mn`` etc.  ``adaptive`` is the
hourly result of the engine with the ``adaptive_<window>_*`` columns.

### `adaptive_lighting_by_state`

```python
adaptive_lighting_by_state(hourly: pd.DataFrame, time_step_h: float=1.0)
```

Daylight and artificial light per adaptive window and per control state.

One row per (window, Annex C state number): hours, hours with the occupants present
and awake, mean outdoor vertical illuminance, mean daylight and artificial
illuminance on the working plane during those hours, share of them in which
daylight alone reaches the target, and lighting energy [kWh/m2].  Needs the window
``lighting`` option (or ``control.daylight`` for the daylight columns only).

### `adaptive_envelope_state_statistics`

```python
adaptive_envelope_state_statistics(hourly: pd.DataFrame)
```

Use of the states per adaptive window (6.10 "statistics", Table 8 of the case study).

``occurrences`` per Annex C state number, ``changes`` = number of hours in
which U, g or tau_V differ from the previous hour, and ``mean_hours_without_change``.

### `adaptive_envelope_conformity_report`

```python
adaptive_envelope_conformity_report(building_object: dict, hourly: Optional[pd.DataFrame]=None)
```

Report of the selected options and methods required by clause 8.

Lists, per adaptive window, the element, control type and every choice of
6.8.1-6.8.4 and Annex A/B that the calculation applied, the not implemented
parts, and (when ``hourly`` is given) the state statistics.

### `format_conformity_report`

```python
format_conformity_report(report: dict)
```

Plain-text rendering of :func:`adaptive_envelope_conformity_report`.

## `pybuildingenergy.source.adaptive_envelope_workflow_52016_3`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/adaptive_envelope_workflow_52016_3.py)

Adaptive element versus reference element (EN ISO 52016-3, 6.10 and clause 8).

### `AdaptiveComparison`

Result of :func:`compare_adaptive_with_reference`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `adaptive_hourly` | `pd.DataFrame` | `Required` |
| `reference_hourly` | `pd.DataFrame` | `Required` |
| `kpis` | `dict` | `Required` |
| `monthly` | `pd.DataFrame` | `Required` |
| `statistics` | `dict` | `Required` |
| `report` | `dict` | `Required` |

### `make_reference_building_object`

```python
make_reference_building_object(building_object: dict)
```

Copy of the building with the adaptive elements replaced by their fixed window.

The window keeps its own ``g_value``/``u_value`` (the normal, static
properties).  To compare with another reference element, pass a different
``reference_building_object`` to :func:`compare_adaptive_with_reference`.

### `compare_adaptive_with_reference`

```python
compare_adaptive_with_reference(building_object: dict, reference_building_object: Optional[dict]=None, occupancy=None, **engine_kwargs)
```

Run the building with and without the adaptive elements and derive the 6.10 indicators.

``engine_kwargs`` go to ``ISO52016.Temperature_and_Energy_needs_calculation``
(``weather_source``, ``path_weather_file``, ...).  ``occupancy`` (hourly,
> 0 = occupied, same length as the result) restricts the accumulated
low/high temperatures to the occupied hours; by default all hours count.

### `MultizoneAdaptiveComparison`

Result of :func:`compare_adaptive_with_reference_multizone`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `adaptive_hourly` | `pd.DataFrame` | `Required` |
| `reference_hourly` | `pd.DataFrame` | `Required` |
| `kpis` | `dict` | `Required` |
| `monthly` | `dict` | `Required` |
| `statistics` | `dict` | `Required` |
| `report` | `dict` | `Required` |
| `comfort_limits` | `dict` | `Required` |

### `compare_adaptive_with_reference_multizone`

```python
compare_adaptive_with_reference_multizone(building_object: dict, reference_building_object: Optional[dict]=None, occupancy=None, comfort_limits: Optional[dict]=None, **engine_kwargs)
```

Multizone version of :func:`compare_adaptive_with_reference` (EN ISO 52016-3, 6.10, 8).

Both buildings run with ``ISO52016.Temperature_and_Energy_needs_calculation_multizone``
(same climate, profiles and zones; the reference replaces every adaptive element by
its fixed window).  The indicators of Table 6 are given per zone, with the windows of
that zone; ``comfort_limits`` maps a zone to ``(low, high)`` [degC] for the accumulated
under/over-temperature (default: the zone heating and cooling set-points).

## `pybuildingenergy.source.ahu_modelica`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ahu_modelica.py)

### `sat_vapor_pressure_pa`

```python
sat_vapor_pressure_pa(T_c)
```

### `humidity_ratio_from_T_RH`

```python
humidity_ratio_from_T_RH(T_c, RH_pct, p_pa: float=P_ATM)
```

### `mass_fraction_from_w`

```python
mass_fraction_from_w(w)
```

### `w_from_mass_fraction`

```python
w_from_mass_fraction(X)
```

### `RH_from_T_X`

```python
RH_from_T_X(T_c, X, p_pa: float=P_ATM)
```

### `moist_air_enthalpy_Jkg`

```python
moist_air_enthalpy_Jkg(T_k, X)
```

### `moist_air_density_kgm3`

```python
moist_air_density_kgm3(T_k, X, p_pa: float=P_ATM)
```

### `dewpoint_C_from_w`

```python
dewpoint_C_from_w(w, p_pa: float=P_ATM)
```

### `WeatherDataResult`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `elevation` | `float` | `Required` |
| `weather_data` | `pd.DataFrame` | `Required` |
| `utc_offset` | `int` | `Required` |
| `latitude` | `float` | `Required` |
| `longitude` | `float` | `Required` |

### `WeatherData`

**Public methods**

- `get_tmy_data_pvgis(cls, building_object)` — PVGIS TMY (JRC) API.
- `get_tmy_data_epw(cls, path_weather_file: str)` — EPW reader.

### `weather_to_ahu_inputs`

```python
weather_to_ahu_inputs(wres: WeatherDataResult, year_out: int=2025, tz_local: str | None=None, drop_leap: bool=True)
```

Converte i dati meteo TMY (PVGIS o EPW) in un dataframe orario per AHU:
  - indice: year_out-01-01 .. year_out-12-31 23:00 (8760)
  - colonne minime AHU: T_oda_C, RH_oda_pct

Mappatura:
  - PVGIS: tipicamente 'T2m' (°C) e 'RH' (%)
  - EPW: già standardizzato su 'T2m' e 'RH'

### `AHUParams`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `enable_recuperator` | `bool` | `True` |
| `enable_umi` | `bool` | `False` |
| `umi_vap` | `bool` | `False` |
| `enable_b_post` | `bool` | `False` |
| `DX_umi_on` | `float` | `0.001` |
| `recuperator_UA` | `float` | `5000.0` |
| `recuperator_cp` | `float` | `1006.0` |
| `calc_UA_rec` | `int` | `1` |
| `calc_Q_sup` | `int` | `2` |
| `Q_sup_fixed_m3h` | `float` | `10000.0` |
| `calc_Q_eta` | `int` | `2` |
| `Q_eta_fixed_m3h` | `float` | `10000.0` |
| `calc_Q_ric` | `int` | `2` |
| `Q_ric_fixed_m3h` | `float` | `0.0` |
| `Q_ric_max_m3h` | `float` | `5000.0` |
| `sig_ric_min_V` | `float` | `0.0` |
| `sig_ric_max_V` | `float` | `10.0` |
| `calc_k_sup` | `int` | `1` |
| `k_sup_fixed` | `float` | `5e-06` |
| `calc_k_eta` | `int` | `1` |
| `k_eta_fixed` | `float` | `4e-06` |
| `calc_eta_v` | `int` | `1` |
| `eta_v_sup_fixed` | `float` | `0.65` |
| `eta_v_eta_fixed` | `float` | `0.65` |
| `eta_umi` | `float` | `0.9` |

### `AHUSim`

```python
AHUSim(self, p: AHUParams)
```

**Public methods**

- `simulate(self, df: pd.DataFrame)`

### `make_ahu_year_from_pvgis`

```python
make_ahu_year_from_pvgis(lat: float, lon: float, year_out: int=2025, tz_local: str | None=None)
```

### `make_ahu_year_from_epw`

```python
make_ahu_year_from_epw(epw_path: str, year_out: int=2025, tz_local: str | None=None)
```

### `save_ambient_power_plots`

```python
save_ambient_power_plots(df: pd.DataFrame, output_dir: str='.', prefix: str='ahu_potenze_ambiente', show: bool=False)
```

Salva grafici dell'andamento delle potenze ambiente.

Richiede una colonna `P_amb_kW`:
  - positiva: potenza verso ambiente in riscaldamento
  - negativa: potenza verso ambiente in raffrescamento

## `pybuildingenergy.source.ahu_moisture_16798_5_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ahu_moisture_16798_5_1.py)

EN 16798-5-1:2017 air handling unit: heat recovery corrections and moisture processes.

Formulae of 6.4.3.2.6 (heat and moisture recovery, Formulae 40-45), 6.4.3.2.9 (cooling and
dehumidification 53-63, humidification 65-66, heating 67-69), 6.4.3.3 (energy 77-84) and
Annex D (rotary heat exchangers, D.1-D.10), with the default values of Tables B.6, B.7 and
B.8 and the constants of Table 27.

All functions are pure; :func:`ventilation_16798_5_1.calculate_sensible_ahu_step` calls them
when the AHU configuration declares the corresponding data.

### `saturation_pressure_pa`

```python
saturation_pressure_pa(theta_c: float)
```

Formula (D.7).

### `saturation_humidity_ratio`

```python
saturation_humidity_ratio(theta_c: float, p_atm: float=P_ATM_PA)
```

Formula (D.6) [kg/kg dry air].

### `coil_surface_humidity_ratio`

```python
coil_surface_humidity_ratio(theta_coil_c: float, cc: Optional[dict]=None)
```

Formula (56)/(63): saturated humidity ratio on the coil surface.

### `coil_temperature_for_humidity_ratio`

```python
coil_temperature_for_humidity_ratio(x_coil: float, cc: Optional[dict]=None)
```

Formula (59): coil surface temperature giving the saturated humidity ratio x_coil.

### `HeatRecoveryData`

Product/design data of the heat recovery (Table A.6 / B.6, Annex D).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `hr_type` | `str` | `Required` |
| `eta_hr_nom` | `Optional[float]` | `None` |
| `v_hr_des_m_s` | `Optional[float]` | `None` |
| `q_sup_hr_nom_m3_h` | `Optional[float]` | `None` |
| `v_hr_nom_m_s` | `float` | `V_HR_NOM_M_S` |
| `C1` | `Optional[float]` | `None` |
| `C2` | `float` | `C2_DEFAULT` |
| `rotor_speed_rpm` | `Optional[float]` | `None` |
| `rotor_speed_max_rpm` | `float` | `20.0` |
| `eta_xr_nom` | `Optional[float]` | `None` |
| `f_xr_other` | `float` | `0.0` |
| `annex_d_version` | `str` | `'amended'` |

**Public methods**

- `nominal_temperature_ratio(self)`

### `effective_velocity`

```python
effective_velocity(data: HeatRecoveryData, q_sup_m3_h: float, f_oda_min: float=1.0)
```

Formula (43); None when the design data are not given.

### `temperature_ratio`

```python
temperature_ratio(data: HeatRecoveryData, q_sup_m3_h: float, q_eta_m3_h: float, f_oda_min: float=1.0)
```

Formula (40) eta_hr = eta_hr;nom * f_q * f_v * f_n with (41), (42), (D.1).

### `moisture_recovery_efficiency`

```python
moisture_recovery_efficiency(data: HeatRecoveryData, x_eta_in: float, theta_e_c: float, x_e: float, q_sup_m3_h: float, q_eta_m3_h: float, f_oda_min: float=1.0)
```

Formulae (45a)-(45c) with Annex D (D.5)-(D.10).

### `CoilData`

Cooling coil constants (Table A.8 / B.8).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `CC1` | `float` | `TABLE_B8['CC1']` |
| `CC2` | `float` | `TABLE_B8['CC2']` |
| `CC3` | `float` | `TABLE_B8['CC3']` |
| `f_C_bp` | `float` | `TABLE_B8['f_C_bp']` |

**Public methods**

- `as_dict(self)`

### `cooling_and_dehumidification`

```python
cooling_and_dehumidification(theta_rca: float, x_rca: float, theta_sup_req: float, x_sup_max: Optional[float], coil: CoilData=CoilData())
```

Required state after the cooling coil, Formulae (53b)-(60) and (63).

``theta_rca``/``x_rca``: air entering the coil; ``theta_sup_req``: supply temperature
required by the temperature control; ``x_sup_max``: maximum supply humidity ratio
(None = no dehumidification control).  Returns the temperature and humidity ratio after
the coil, the coil surface temperature and the dehumidification-driven temperature.

### `coil_power_w`

```python
coil_power_w(q_m3_s: float, rho: float, theta_in: float, x_in: float, theta_out: float, x_out: float)
```

Formula (80) as power: (sensible, latent) [W] removed by the cooling coil.

### `limit_cooling_coil`

```python
limit_cooling_coil(theta_rca: float, x_rca: float, theta_c_req: float, q_m3_s: float, rho: float, cap_w: Optional[float], coil: CoilData=CoilData())
```

Outlet state when the total (sensible + latent) coil power is limited to ``cap_w``.

### `humidification`

```python
humidification(x_sup_c: float, x_sup_min: Optional[float], hum_type: str='STEAM')
```

Formulae (65), (66a)/(66b): humidity ratio after the humidifier and temperature drop.

### `hr_leakage_factors`

```python
hr_leakage_factors(hr_type: Optional[str], sup_fan_loc: str, eta_fan_loc: str)
```

Table B.5: (f_lea;hr;SUP, f_lea;hr;ETA, f_ODA;hr) for the fan arrangement.

### `frost_exhaust_limit`

```python
frost_exhaust_limit(building_use: str, hr_type: Optional[str])
```

Table B.14 limit for indirect frost control, or None when the table has no entry.

### `wet_bulb_temperature`

```python
wet_bulb_temperature(theta_c: float, x: float, p_atm: float=P_ATM_PA)
```

Wet-bulb (adiabatic saturation) temperature [°C] of air at theta_c, x [kg/kg].

Solves h(theta, x) = h(theta_wb, x_sat(theta_wb)) by bisection (6.4.3.2.8 asks for a
psychrometric method with iteration).

### `air_density`

```python
air_density(altitude_m: float=0.0)
```

Table 27, note a: rho_a = rho_a;ref * (1 - 0.00651 h_alt / 293)^4.255.

### `GroundExchangerData`

Earth-to-air heat exchanger (Annex C).

``u_w_m2_k`` is U_du; when None it is computed with (C.5)-(C.6) from the duct
conductivity, diameters and air velocity.  ``control``: "no_ctrl" (32a/d) or "bypass"
(GND_PREH_CTRL = BYPASS, (32b/c/e/f)).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `area_m2` | `float` | `Required` |
| `mean_annual_temperature_c` | `float` | `Required` |
| `max_monthly_mean_temperature_c` | `float` | `Required` |
| `depth_m` | `float` | `1.5` |
| `soil` | `str` | `'moist_soil'` |
| `coldest_month` | `int` | `1` |
| `u_w_m2_k` | `Optional[float]` | `None` |
| `duct_conductivity_w_m_k` | `float` | `0.4` |
| `duct_inner_diameter_m` | `float` | `0.2` |
| `duct_outer_diameter_m` | `float` | `0.22` |
| `air_velocity_m_s` | `float` | `2.0` |
| `max_relative_humidity_pct` | `float` | `100.0` |
| `control` | `str` | `'no_ctrl'` |

### `ground_temperature`

```python
ground_temperature(data: GroundExchangerData, hour_of_year: float)
```

(C.2)-(C.4): soil temperature at depth z and hour of the year.

### `ground_exchanger_u`

```python
ground_exchanger_u(data: GroundExchangerData, theta_e_c: float)
```

(C.5)-(C.6) with theta_m = theta_e (as allowed to avoid iteration).

### `ground_preheating`

```python
ground_preheating(data: GroundExchangerData, theta_e_c: float, x_e: Optional[float], hour_of_year: float, q_m3_h: float, rho_cp_j_m3_k: float, p_atm: float=P_ATM_PA)
```

(C.1), (C.7)-(C.10): temperature and moisture change of the outdoor air.

## `pybuildingenergy.source.bacs_52120_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/bacs_52120_1.py)

Building automation and control factors for EN 15232-1/EN ISO 52120-1.

The standard workflow is represented as service-specific control factors. The
defaults are deliberately editable: national annexes, detailed controls and
building-use classes can replace them without changing the engine code.

### `BACSSimulationResult`

Container returned by :class:`BACSControlFactorCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `BACSControlFactorCalculator`

```python
BACSControlFactorCalculator(self, input_data: dict[str, Any] | None=None)
```

Apply service-specific BACS factors to time-series or annual balances.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`
- `run_annual(self, values: dict[str, Any])`
- `factor_for(self, service: str)`

## `pybuildingenergy.source.central_ahu_16798_5_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/central_ahu_16798_5_1.py)

Central air handling unit serving several thermal zones (EN 16798-5-1, 6.4.2, 6.4.3.2.1).

One AHU feeds a duct network to several zones.  Each zone has a terminal unit: constant
volume, or VAV between a minimum and a maximum flow.  Per time step:

1. Zone flow requirement.  A VAV terminal sizes its flow from the zone sensible load of
   the previous step: the load the ideal zone system still covered plus the heat the VAV
   supply gave, divided by the supply-to-zone temperature difference, between the
   minimum and maximum flow.  When the supply cannot cover the load (for example cold
   supply and a heating load) the terminal goes to its minimum flow.  A constant volume
   terminal asks for its maximum flow.
2. AHU flow, AIR_FLOW_CTRL (23a)-(23d) and (24a)-(24d): NO_CTRL, ON_OFF, MULTI_STAGE or
   VARIABLE (with the minimum flow ratio f_q;min), applied to the sum of the zone flows.
3. Zone flows (6)-(7): the AHU flow shared in proportion to the zone requirements.
4. Extract air: flow-weighted mix of the zone air temperatures and moisture contents of
   the previous step.
5. One AHU step (:func:`calculate_sensible_ahu_step`) with distribution, leakage,
   recirculation, frost protection, adiabatic cooling, coils and fans.  The supply leaves
   the network at the same temperature for every zone.  When a zone extract exceeds what
   it receives, the difference enters the zone from outdoors.

Configuration (``building_parameters.central_ahus``, list): the AHU keys of a
``mechanical_supply`` component (supply temperature control, heat recovery, coils, fans,
ducts, recirculation, frost, adiabatic cooling, humidity set-points) plus:

* ``name``;
* ``air_flow_control``: ``no_ctrl``, ``on_off``, ``multi_stage`` or ``variable``
  (default ``variable`` when a zone has a VAV terminal, else ``on_off``);
* ``supply_flow_nominal_m3_h`` (default: sum of the zone maximum flows),
  ``flow_stages_m3_h`` (MULTI_STAGE), ``min_flow_ratio`` (VARIABLE, default 0.3);
* ``operation_schedule``: 24 hourly operating signals f_op;V (default all 1);
* outdoor air: with ``recirculation_control`` "variable" the outdoor air share follows
  (35a), the largest ratio of required outdoor air to zone supply among the zones, so
  every zone gets its ``outdoor_air_flow_m3_h``.  When the flow limits make that
  impossible (zone supply below its requirement, f_ODA;hr < 1, a fixed share or frost
  recirculation) the zone outdoor air falls short: a warning is issued, the hours are
  counted in ``oda_deficit_hours`` and ``q_oda_m3h_<ahu>_<zone>`` reports the outdoor air
  each zone receives;
* ``zones``: list of ``{"zone", "supply_flow_max_m3_h", "supply_flow_min_m3_h",
  "extract_flow_max_m3_h", "outdoor_air_flow_m3_h", "vav"}``.  ``vav`` defaults to True;
  the minimum flow defaults to the outdoor air flow, else 30 % of the maximum; the
  extract defaults to the supply.

### `CentralAHU`

```python
CentralAHU(self, cfg: dict, zone_names)
```

A central AHU with its zone terminals (see module docstring).

**Public methods**

- `zone_names(self)`
- `step(self, hour_of_day, t_out, zone_air_prev, q_hvac_prev, x_ext=None, zone_x_prev=None, hour_of_year=None)` — One time step.

### `central_ahus_from_building`

```python
central_ahus_from_building(building_object, zone_names)
```

Central AHUs declared in ``building_parameters.central_ahus`` (empty list if none).

## `pybuildingenergy.source.check_input`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/check_input.py)

### `check_heating_system_inputs`

```python
check_heating_system_inputs(system_input: dict)
```

Upload and validate the heating system configuration from a dict.

Rules:
- If 'TB14' is present and DataFrame -> use that.
- Otherwise -> use the backup TB14 from global_inputs.py.
- If emitter_type is not an index of the TB14 selected:
    -> auto-set to the first available index and emit a warning message.
- If gen_flow_temp_control_type = Type A, then gen_outdoor_temp_data must be provided as a dataframe.
- If gen_flow_temp_control_type = Type C, if θHW_gen_flw_const is not provided, it is set to 50.

Returns:
    {
        "TB14_used": DataFrame,
        "emitter_type": str,
        "messages": list[str],
        "config": dict  # input normalized with updated emitter_type
    }

### `sanitize_and_validate_BUI`

```python
sanitize_and_validate_BUI(bui: dict, fix: bool=True, eps: float=1e-06, defaults: dict | None=None)
```

Validates and (optionally) sanitizes a BUI, with extra checks:
- Check area OP (NV/EV/SV/WV) of the adjacent zone with respect to the BUI wall 'adjacent';
- Check windows in the same direction of the 'adjacent' wall (windows cannot exceed
  the difference between the area of the BUI 'adjacent' and the area of the OP of the adjacent zone);
- If the adjacent zone covers less area than the BUI 'adjacent', creates a new
  'opaque' element with area equal to the difference and resizes the 'adjacent' wall to the sole area covered.

## `pybuildingenergy.source.cogeneration_15316_4_4`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/cogeneration_15316_4_4.py)

Cogeneration calculation for EN 15316-4-4 workflows.

### `CogenerationSimulationResult`

Container returned by :class:`CogenerationSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `CogenerationSystemCalculator`

```python
CogenerationSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

Thermal-led CHP generator calculator.

The model is intended for the EN 15316-4-4 system boundary. It covers a
thermal-led unit, optional auxiliary/standby electricity, useful electricity
generation, self-consumption and backup heat for capacity shortfalls.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`

## `pybuildingenergy.source.comfort_16798_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/comfort_16798_1.py)

Thermal comfort and capacity-shortage indicators per zone (EN 16798-1:2019, Annex B).

Two methods for the operative temperature:

* ``"adaptive"`` (B.2.2, buildings without mechanical cooling, or for the free-running
  periods): comfort temperature theta_c = 0.33 theta_rm + 18.8, with the running mean of
  the daily mean outdoor temperature theta_rm = (1 - alpha) theta_ed-1 + alpha theta_rm-1,
  alpha = 0.8.  Upper limits theta_c + 2/3/4 K and lower limits theta_c - 3/4/5 K for the
  categories I/II/III.  Outside 10 C <= theta_rm <= 30 C (upper) and 15 C <= theta_rm <= 30 C
  (lower) the limits are not defined; those hours are counted as ``not_applicable``.
* ``"static"`` (B.2.1, Table B.1, mechanically heated and cooled buildings): fixed ranges of
  the operative temperature for the heating and cooling seasons.  The defaults are those
  for residential and office spaces (sedentary activity); pass ``static_limits`` for others.

Each occupied hour is assigned to the best category it satisfies (I, II, III, else IV).
The degree-hours outside category II are also given.

The capacity-shortage indicators use the multizone output: ``cap_limited_<zone>`` (the
emitter or HVAC capacity limited the power in that hour), ``Q_HVAC_req_<zone>`` (ideal
request at the set-point) and ``T_set_H/C_<zone>`` (set-points active in the hour).  With
the capacity in the thermal balance, a shortage shows as a temperature off the set-point
and as the energy not delivered (request - delivered); both are reported.

### `running_mean_outdoor_temperature`

```python
running_mean_outdoor_temperature(t_ext: pd.Series, alpha: float=RUNNING_MEAN_ALPHA)
```

Hourly series of theta_rm (EN 16798-1 B.2.2, Formula B.1) from hourly outdoor data.

theta_rm of a day uses the daily means of the previous days; the first day starts
from its own daily mean.

### `comfort_indicators`

```python
comfort_indicators(hourly: pd.DataFrame, zone: str, method: str='adaptive', occupancy=None, heating_season: Optional[Iterable[bool]]=None, static_limits: Optional[Dict[str, tuple]]=None, time_step_h: float=1.0)
```

Comfort category of each occupied hour and degree-hours outside category II.

``heating_season`` (static method): hourly booleans; by default an hour belongs to the
heating season when the daily mean outdoor temperature is below 15 C.

### `capacity_shortage_indicators`

```python
capacity_shortage_indicators(hourly: pd.DataFrame, zone: str, tolerance_k: float=0.1, time_step_h: float=1.0)
```

Hours, degree-hours and energy of the capacity shortage of one zone.

* ``hours_limited``: hours in which the capacity limited the heating/cooling power;
* ``Kh_below_heating_setpoint`` / ``Kh_above_cooling_setpoint``: operative temperature
  off the active set-point (beyond ``tolerance_k``) in those hours;
* ``Q_H_not_delivered_kWh`` / ``Q_C_not_delivered_kWh``: ideal request at the set-point
  minus the power delivered, in those hours (the theoretical missing demand of the hour;
  it does not include the effect of the lower temperature on the following hours).

### `multizone_comfort_table`

```python
multizone_comfort_table(hourly: pd.DataFrame, zones: Iterable[str], method: str='adaptive', occupancy_by_zone: Optional[Dict[str, Iterable[float]]]=None, **kwargs)
```

One row per zone: comfort categories and capacity-shortage indicators.

## `pybuildingenergy.source.composer`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/composer.py)

Compose a single-zone building with selectable HVAC systems into ONE combined
JSON, then run the pybuildingenergy simulation from that single file.

This is the library-side counterpart of ``examples/compose_single_zone_systems.py``
(which is now a thin CLI wrapper around this module). Any project that does
``pip install pybuildingenergy`` gets this natively - no ``sys.path`` hacks, no
copying example scripts around:

    import pybuildingenergy as pybui
    config = pybui.load_config("example_combined_config.json")
    result = pybui.simulate(config)
    print(result.report())

The catalog of selectable options (used by ``compose_config()`` to build a NEW
combined config from named options) is read from reference JSON files shipped
as package data under ``pybuildingenergy/data/generation_catalog/``:

    emission     <- emission_system_configuration_reference.json
    distribution <- distribution_system_configuration_reference.json
    generation   <- heat_pump_configuration_reference.json (+ a real EN 15316-4-1
                    BoilerGeneratorCalculator config, plus biomass/district/CHP)
    pv           <- pv_system_configuration_reference.json
    ahu          <- ahu_system_configuration_reference.json

Step 1 (compose): building + emission + distribution + generation are merged into
ONE JSON document with top-level keys:

    {
      "building": { ... single-zone BUI, as consumed by ISO 52016 ... },
      "hvac_system": { ... ONE flat dict, the exact shape pybuildingenergy's
                        HeatingSystemCalculator itself consumes (see
                        source/example_inputs.py::get_example_hvac_input) ... },
      "dhw": {...}, "pv": {...} or null
    }

``hvac_system`` merges the emission keys (emitter_type, nominal_power,
selected_emm_cont_circuit, emission_15316_2_config, ...) and the distribution
keys (distribution_calculation_mode, distribution_15316_3_config) at the SAME
flat level HeatingSystemCalculator expects, since that class computes emission +
distribution for SPACE HEATING in one call. Generation is always run
separately, for every kind including the EN 15316-4-1 boiler: the full
generator configuration is namespaced under "external_generation":
{"kind": ..., "config": {...}} so the document stays self-describing.

Why the boiler is NOT run through HeatingSystemCalculator's own
'boiler_15316_4_1' branch: that branch (and compute_step() in general) only
ever receives Q_H - there is no channel for Q_W (DHW), so it cannot couple the
boiler's efficiency curve to DHW load. BoilerGeneratorCalculator - the class
that actually implements EN 15316-4-1 - natively accepts Q_H_gen_out_kWh AND
Q_W_gen_out_kWh in the SAME call: it sizes the loss/efficiency curve on the
COMBINED load and splits the input energy back proportionally to each service
(E_H_gen_in / E_W_gen_in), mirroring the standard's own separate expenditure
factors epsilon_H,gen / epsilon_W,gen (Table 4). simulate() calls it that way.

Step 2 (simulate): ISO 52016 runs the building; HeatingSystemCalculator runs
emission + distribution for space heating; EmissionSystemCalculator /
DistributionSystemCalculator (reusing the SAME config's cooling/dhw blocks)
resolve cooling and DHW; then the chosen generator (from "external_generation")
is run ONCE with heating + DHW (+ cooling, for reversible generators) together.

### `build_catalog`

```python
build_catalog()
```

Read the reference JSON files and normalise every usable example into a spec.

Emission entries keep their RAW flat 'hvac_keys' (emitter_type, nominal_power,
selected_emm_cont_circuit, emission_15316_2_config, ...) so they can be merged
verbatim into the single combined hvac_system dict.

### `print_catalog`

```python
print_catalog(catalog: dict)
```

### `demo_building`

```python
demo_building()
```

100 m2 single-zone dwelling near Milan with a moderately insulated envelope.

### `load_building`

```python
load_building(path: str | None)
```

### `attach_ahu`

```python
attach_ahu(bui: dict[str, Any], component: dict[str, Any], infiltration_ach: float | None=None)
```

Add the AHU to the zone as a ventilation component (infiltration is kept as a constant_ach component).

### `build_hvac_system`

```python
build_hvac_system(catalog: dict, emission_name: str, distribution_name: str, generation_name: str)
```

Merge the chosen emission + distribution + generation options into ONE flat
dict, in the exact shape pybuildingenergy.HeatingSystemCalculator consumes
(see source/example_inputs.py::get_example_hvac_input).

### `compose_config`

```python
compose_config(scenario: dict[str, Any] | None=None, catalog: dict | None=None)
```

Build the SINGLE combined JSON document: {"building", "hvac_system", "dhw", "pv", ...}.

This is the artifact meant to travel between repos: one file that fully
describes the building, the emission system, the distribution system and
the generator, ready to be handed to `simulate()`.

### `save_config`

```python
save_config(config: dict[str, Any], path: str | Path)
```

### `load_config`

```python
load_config(path: str | Path)
```

### `normalize_system_config`

```python
normalize_system_config(config: dict[str, Any])
```

Translate the public modular JSON schema to the established simulator schema.

The public schema keeps independently selectable subsystems under
``systems``.  Only enabled components are passed downstream.  The returned
document is deliberately an internal compatibility representation; callers
should retain the modular document as their source configuration.

### `simulate_config`

```python
simulate_config(config: dict[str, Any], hourly: pd.DataFrame | None=None)
```

Simulate a modular ``systems`` document or a legacy configuration.

### `run_zone`

```python
run_zone(bui: dict[str, Any], weather_source: str, weather_file: str | None, cache_dir: str | None)
```

### `dhw_demand_kwh`

```python
dhw_demand_kwh(index: pd.DatetimeIndex, dhw: dict[str, Any] | None)
```

Simplified DHW demand: V * 0.001163 * dT per day, spread on a fixed hourly profile (not EN 12831-3).

### `CompositionResult`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `config` | `dict[str, Any]` | `Required` |
| `hourly` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `warnings` | `list[str]` | `field(default_factory=list)` |
| `notes` | `list[str]` | `field(default_factory=list)` |

**Public methods**

- `report(self)`

### `simulate`

```python
simulate(config: dict[str, Any], hourly: pd.DataFrame | None=None)
```

Run the pybuildingenergy simulation FROM the single combined JSON produced by compose_config().

### `run_scenario`

```python
run_scenario(scenario: dict[str, Any] | None=None, catalog: dict | None=None, hourly: pd.DataFrame | None=None)
```

Convenience: compose the combined JSON, then simulate it. See compose_config() + simulate().

### `compare_generation`

```python
compare_generation(base: dict[str, Any] | None=None)
```

Run the same building/emission/distribution/PV/AHU with every generation option.

### `save_outputs`

```python
save_outputs(res: CompositionResult, out_dir: str | Path)
```

### `EmissionOnlyResult`

Result of simulate_emission_only(): building need -> emission input, nothing further.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `config` | `dict[str, Any]` | `Required` |
| `hourly` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `emission_inc_method` | `str` | `'recalculate'` |

**Public methods**

- `report(self)`

### `simulate_emission_only`

```python
simulate_emission_only(config: dict[str, Any], emission_inc: str='recalculate')
```

Run ONLY ISO 52016 (building need) -> EmissionSystemCalculator (EN 15316-2).

``config`` is a plain ``{"building": {...}, "weather": {...},
"emission_system_config": {...}}`` document (see
examples/example_building_emission_only.json) - no "hvac_system", no
distribution, no generation, no AHU. EmissionSystemCalculator is used
standalone here, unlike HeatingSystemCalculator (which always bundles
emission + distribution for space heating) or simulate()/compose_config()
(which always require a generator under "external_generation").

``emission_inc`` selects how the emission output at the modified set point
(EN 15316-2 Q_em,out,inc) is obtained:
  * ``"recalculate"`` (default): the building need is recalculated with ISO 52016
    at the equivalent set points, as the standard requires (M2-2);
  * ``"approximate"``: scaled by the temperature ratios. Faster, but the results
    are approximate and a notification is raised.

### `MultizoneResult`

Result of simulate_multizone(): per-zone ISO 52016 energy need, no HVAC/emission step.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `config` | `dict[str, Any]` | `Required` |
| `hourly` | `pd.DataFrame` | `Required` |
| `annual` | `pd.DataFrame` | `Required` |

**Public methods**

- `coupling_report(self)` — Partitioning and input data of the coupled-zone calculation (ISO 52016-1 Annex D).
- `report(self)`

### `simulate_multizone`

```python
simulate_multizone(config: dict[str, Any], **kwargs: Any)
```

Run the multizone ideal-envelope calculation from a combined JSON document.

``config`` has top-level ``"weather"`` / ``"building"`` / ``"simulation"`` keys
(see examples/FH_Poland_DC_multizone_ideal_envelope.json), where
``building["zones"]`` lists two or more heated zones. This is the library-side
counterpart of examples/multizone_ideal_envelope.py: any project that does
``pip install pybuildingenergy`` can call it directly on the parsed JSON.

It calls ``ISO52016.Temperature_and_Energy_needs_calculation_multizone``
directly and does NOT go through the single-zone composer pipeline above
(``normalize_system_config``/``simulate_config``), which only accepts BUI
documents without a ``"zones"`` key.

Extra ``kwargs`` (e.g. ``warmup_hours``, ``hvac_control_variable``) are
forwarded to the underlying calculation.

### `MultizoneEmissionResult`

Multizone need with an EN 15316-2 emission system per zone.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `config` | `dict[str, Any]` | `Required` |
| `hourly` | `pd.DataFrame` | `Required` |
| `hourly_inc` | `pd.DataFrame &#124; None` | `Required` |
| `annual` | `pd.DataFrame` | `Required` |
| `emission` | `dict[str, Any]` | `Required` |
| `delta_theta_K` | `dict[str, tuple]` | `Required` |
| `emission_inc_method` | `str` | `Required` |
| `hydraulic` | `Any` | `None` |
| `applied_capacities` | `dict` | `field(default_factory=dict)` |
| `free_floating_zones` | `list` | `field(default_factory=list)` |

**Public methods**

- `comfort(self, method: str='adaptive', run: str='base', **kwargs)` — EN 16798-1 comfort categories and capacity-shortage indicators per zone.
- `report(self)`

### `simulate_multizone_emission`

```python
simulate_multizone_emission(config: dict[str, Any], emission_by_zone: dict[str, dict[str, Any]], emission_inc: str='recalculate', hydraulic_systems: dict[str, dict[str, Any]] | None=None, couple_emitter_capacity: bool=True, unlisted_zones: str='free_floating', **kwargs: Any)
```

Multizone ISO 52016 need -> EN 15316-2 emission per zone.

``emission_by_zone`` maps a zone name to the ``EmissionSystemCalculator`` input of that
zone (as ``systems.emission.config`` of the single-zone schema).  A zone without an entry
has no emitter (no set-point shift, no emission results).

``emission_inc="recalculate"`` (default, EN 15316-2 / M2-2): a second multizone run with
the set-points of *all* zones moved together by their own equivalent temperature
increase.  With coupled zones the shift of one zone also changes the need of its
neighbours through the partitions, which only this recalculation captures.
``"approximate"``: temperature-ratio approximation of the emission module, zone by zone
(coupling ignored).

``hydraulic_systems`` (optional): ``HeatingSystemCalculator`` inputs per zone, run with
``MultiZoneHeatingSystemCalculator`` (EN 15316-1 Annex C, common node at the highest
required flow temperature).  For a zone with an emitter the circuit is forced to the
EN 15316-2 mode with the same emitter configuration, so it reuses the emission result.

``couple_emitter_capacity=True`` (default): the emitter ``nominal_power_kW`` limits the
zone ``heating_capacity`` / ``cooling_capacity`` in both thermal runs, so a power
shortage shows up as a zone temperature off the set-point, which the adaptive-facade
control then sees.  The shortage is then a temperature deviation, not unmet energy:
the need delivered never exceeds P_n * t.  With ``False`` the capacity is checked only
after the thermal simulation; the emission module reports unmet energy and the zone
temperature is unaffected.  ``result.applied_capacities`` lists the limits used [W].

Limits:

``unlisted_zones`` sets what happens to a zone missing from ``emission_by_zone``:
``"free_floating"`` (default) runs it without heating or cooling (``free_floating: true``,
6.4.2.3), so it does not take an ideal load that no emitter delivers; ``"ideal"`` keeps
the ideal system of the thermal solver (need without emission results).  A zone with an
explicit ``free_floating`` key keeps its own setting.  The zones made free-floating are
in ``result.free_floating_zones``.

Limits:

* a free-floating zone is still coupled to its neighbours through the partitions;
* ``nominal_power_kW = 0`` means no emitter for that service: the whole need is
  backup/unmet energy.

## `pybuildingenergy.source.cooling_16798_9`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/cooling_16798_9.py)

Cooling-system operating conditions according to EN 16798-9:2017.

The module covers the water-based cooling-system hand-off calculations from
EN 16798-9, Modules M4-1 and M4-4. It is intentionally small: emission,
distribution, storage and generation are calculated by their own modules, while
this calculator supplies the required chilled-water temperatures, volume flow
and generation-side cooling request used to connect those modules.

Implemented clauses:

* 6.4.2 / 7.4.2: required generation outlet and distribution flow
  temperatures for constant or outdoor-compensated control;
* 7.4.2.3 and 7.4.2.4: distribution volume flow, flow temperature (23) and
  return temperature (24);
* 7.4.3.1 and 7.4.3.2: cooling request passed towards storage/generation.

Scope and assumptions (one distribution circuit per calculator):

* MAX_TMP (17)/(20): the minimum of the required temperatures of the circuits or
  AHU cooling coils, given as input columns ``theta_C_dis_in_flw_req_C_<i>`` or
  ``theta_C_ahu_in_req_C[_<k>]``, limited to [set_min, set_max]; without them a
  ValueError is raised.
* (23): the flow temperature is the highest of the required one and the actual
  generator / storage outlet temperatures when given (``theta_C_gen_out_C``,
  ``theta_C_sto_out_C``); otherwise the required temperature is assumed reached.
* (21)-(22): the variable flow is limited to the design flow; with constant flow
  the pump is assumed off (flow 0) when there is no demand.
* (26): the storage contribution Q_C;sto;in is not subtracted (the EN 16798-15
  module has no state of charge); the request to the generator is the
  distribution request plus the simplified losses and auxiliary heat.
* Several circuits sharing one generator, priorities and the feedback of the
  energy actually delivered when the capacity is insufficient (7.4.3) are not
  modelled.

### `CoolingSystemSimulationResult`

Container returned by :class:`CoolingSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `CoolingSystemCalculator`

```python
CoolingSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 16798-9:2017 water-based cooling-system connector.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)` — Run the cooling-system operating-condition calculation.

## `pybuildingenergy.source.cooling_generation_16798_13`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/cooling_generation_16798_13.py)

Cooling generation calculation according to EN 16798-13:2017.

The module implements the compression cooling-generator path from EN 16798-13,
Module M4-8. It is intended to be used for the cooling side of reversible heat
pumps or chillers after emission, distribution and optional cooling storage have
calculated the cooling energy to be removed.

Implemented clauses:

* 6.4.2.1: condenser/source and generation outlet temperatures;
* 6.4.2.2: optional free-cooling operating factor;
* 6.4.2.3: available cooling extraction and part-load ratio;
* 6.4.3.1 and 6.4.3.2: cooling removed, rejected heat and compressor
  electricity using EER;
* 6.4.3.5: generator auxiliary electricity.

Scope and assumptions:

* free cooling is all-or-nothing, as in (6a)-(6d): the free-cooling factor is 1
  when the required outlet temperature exceeds the sink temperature (dry bulb
  for DRY, wet bulb for WET and HYBRID, theta_sk for OTHER) by more than
  delta_theta_fc, else 0; a partial contribution is not modelled;
* ``minimum_part_load_ratio`` is f_C;PL;min of (20b): with
  ``part_load_performance_method="en14825"`` the EER below it stays constant; the
  ``simple`` method has no part-load correction and ignores it (warning);
* the optional backup (``cooling_backup_eer``) is a library extension: its cooling
  and its electricity are both counted in the rejected heat Q_C;gen;out;
* absorption and OTHER generators, several generators with priorities (7)-(11)
  and the detailed heat-rejection operation of 6.4.2.4 are not implemented.

Manufacturer or project-specific performance maps are preferred. If a map is
not provided, the fallback uses a nominal EER with the EN 16798-13 nominal-EER
temperature correction form.

### `CoolingGenerationSimulationResult`

Container returned by :class:`CoolingGenerationSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `CoolingGenerationSystemCalculator`

```python
CoolingGenerationSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 16798-13:2017 compression cooling-generation calculator.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)` — Run the hourly cooling-generation calculation.

## `pybuildingenergy.source.cooling_storage_16798_15`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/cooling_storage_16798_15.py)

Cooling storage calculation according to EN 16798-15:2017.

The module implements the hourly chilled-water storage balance for Module M4-7.
It is designed to sit between cooling distribution and cooling generation:
users provide the cooling energy required by the distribution side and the
calculator returns the cooling energy that must be removed by the generator,
including storage heat gains and storage pump auxiliary energy.

Implemented clauses:

* 6.5.2: required storage inlet temperature;
* 6.5.3.4: heat gains from the generator loop, distribution loop and storage
  vessel;
* 6.5.3.6: storage pump auxiliary energy from transferred cooling energy;
* 6.5.3.7: recoverable thermal losses, with the cooling sign convention used by
  EN 16798-15.

Scope: this is a loss and auxiliary model of a chilled-water buffer, not the
full storage simulation of EN 16798-15:

* no state of charge: the volume does not limit the energy stored, and the
  storage temperature does not evolve between time steps, so load shifting,
  available capacity and charge/discharge strategies cannot be assessed;
* STO_TYPE_ICE and STO_TYPE_PCM are calculated as a chilled-water tank (no
  phase change model, 6.5.3.5.2-6.5.3.5.3; warning);
* CLG_STO_CTRL other than CONT (TIME, TEMP, LOAD_PRED) is not applied: the
  storage is always authorised (warning);
* formula (1): the charging branch (Q_C;sto;in < 0) needs the storage state, so
  the required inlet temperature is always the distribution requirement;
* heat gains are counted only when the ambient is warmer than the fluid
  (no heat release to a colder ambient).

### `CoolingStorageSimulationResult`

Container returned by :class:`CoolingStorageSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `CoolingStorageSystemCalculator`

```python
CoolingStorageSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 16798-15:2017 chilled-water storage calculator.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)` — Run the hourly cooling-storage calculation.

## `pybuildingenergy.source.daylight_control`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/daylight_control.py)

Hourly daylight and electric lighting control at a single reference point.

The simplified calculation is an approximation, not an EN 17037 spatial assessment.
External illuminance series may instead be supplied from a detailed simulation.

### `lighting_step`

```python
lighting_step(daylight_lux, occupied, target_lux, design_lux, power_w, mode='continuous', heat_fraction=1.0)
```

Return daylight, electric and total illuminance, power and zone heat gain.

## `pybuildingenergy.source.dhw_profiles`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/dhw_profiles.py)

Reusable EN 12831-3 domestic hot-water load profiles.

### `load_dhw_annex_b_table_b2_profiles`

```python
load_dhw_annex_b_table_b2_profiles()
```

Return raw percentages from EN 12831-3 Annex B Table B.2.

### `dhw_annex_b_table_b2_hourly_fractions`

```python
dhw_annex_b_table_b2_hourly_fractions(profile_key: str='single_family_dwelling')
```

Return a normalized 24-hour profile for workdays, weekends and holidays.

## `pybuildingenergy.source.distribution_15316_3`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/distribution_15316_3.py)

Water-based distribution calculation according to EN 15316-3:2017.

The module implements the hourly distribution calculation for space heating,
water-based space cooling and domestic hot water distribution systems, modules
M3-6, M4-6 and M8-6. It is designed to sit between emission/tapping demand and
generation: users provide the useful thermal output required downstream of the
distribution network and the calculator returns the thermal input that has to
be supplied by the generator, distribution thermal losses and pump auxiliary
electricity.

The implementation follows the EN 15316-3:2017 hourly structure:

* mean water temperature in the distribution system;
* pipe thermal losses from linear thermal transmittance, pipe length,
  surrounding temperature and operation time;
* recoverable thermal losses in conditioned spaces;
* hydraulic design pump power, pump expenditure factor and auxiliary energy;
* recoverable and fluid-recovered auxiliary energy.

### `DistributionSimulationResult`

Container returned by :class:`DistributionSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `DistributionSystemCalculator`

```python
DistributionSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 15316-3:2017 water-based distribution calculator.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)` — Run the hourly distribution calculation.

## `pybuildingenergy.source.district_15316_4_5`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/district_15316_4_5.py)

District heating and cooling calculation for EN 15316-4-5 workflows.

### `DistrictSystemSimulationResult`

Container returned by :class:`DistrictEnergySystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `DistrictEnergySystemCalculator`

```python
DistrictEnergySystemCalculator(self, input_data: dict[str, Any] | None=None)
```

District heating/cooling substation calculator.

The EN 15316-4-5 boundary is represented with delivered thermal loads,
substation/network loss factors and auxiliary electricity. Heating and DHW
are grouped on the district-heating branch; cooling can be calculated on a
district-cooling branch when present.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`

## `pybuildingenergy.source.economics_15459_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/economics_15459_1.py)

EN 15459-1 style economic calculation for EPB renovation options.

### `EconomicSimulationResult`

Container returned by :class:`CostOptimalityCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `CostOptimalityCalculator`

```python
CostOptimalityCalculator(self, input_data: dict[str, Any] | None=None)
```

Global cost and annualised cost calculation.

Components are dictionaries with at least ``investment_EUR``. Optional keys:
``annual_maintenance_EUR``, ``lifetime_years``, ``replacement_cost_EUR`` and
``residual_value_EUR``. Energy flows are annual kWh by carrier.

**Public methods**

- `calculate(self, *, components: list[dict[str, Any]] | None=None, annual_energy: dict[str, float] | None=None, annual_exports: dict[str, float] | None=None)`

## `pybuildingenergy.source.emission_15316_2`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/emission_15316_2.py)

Space emission calculation according to EN 15316-2:2017.

The module implements the hourly calculation path for space-heating and
water-based space-cooling emission systems, modules M3-5 and M4-5. It is meant
to sit between building energy needs and generation: users provide the thermal
output required in the room and, when available, the output recalculated with
the equivalent internal temperature caused by emitter and control effects.

The implementation follows the EN 15316-2:2017 hourly structure:

* equivalent internal temperature variation from stratification, control,
  radiation, hydraulic balancing and room automation;
* optional recalculated heating/cooling output with that equivalent internal
  temperature;
* embedded-emitter losses;
* emission input energy, auxiliary fan/control electricity and annual
  expenditure factors.

### `EmissionSimulationResult`

Container returned by :class:`EmissionSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `EmissionSystemCalculator`

```python
EmissionSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 15316-2:2017 space emission calculator.

Parameters
----------
input_data:
    Dictionary containing service-specific heating/cooling emission
    assumptions. Heating data are read from ``heating`` and cooling data
    from ``cooling``. See the example script for a compact configuration.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)` — Run the hourly emission calculation.
- `temperature_increase_K(self, service: str)` — Return the equivalent internal-temperature variation for a service.
- `equivalent_heating_setpoint_C(self, setpoint_C: float)` — Heating setpoint modified by the EN 15316-2 equivalent temperature.
- `equivalent_cooling_setpoint_C(self, setpoint_C: float)` — Cooling setpoint modified by the EN 15316-2 equivalent temperature.

## `pybuildingenergy.source.example_inputs`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/example_inputs.py)

### `get_example_hvac_input`

```python
get_example_hvac_input()
```

### `get_example_cooling_input`

```python
get_example_cooling_input()
```

## `pybuildingenergy.source.functions`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/functions.py)

### `is_float`

```python
is_float(value)
```

Check if a value is float

### `capitalize_first_letter`

```python
capitalize_first_letter(s)
```

Capitalize first letter of string

### `Equation_of_time`

```python
Equation_of_time(day_of_year: pd.Series)
```

Equation of time according to formula 6.4.1.2 of ISO52010

:param day_of_year: series of days in a year
:return **t_eq**: equation of time

### `Hour_angle_calc`

```python
Hour_angle_calc(solar_time: pd.Series)
```

Equation of time according to formula 6.4.1.5 of ISO52010

:param solar_time: defined by formula 6.4.1.4 of ISO52010

.. note::
    South is 0, East pos; (because of shading sectors: keep between -180 and + 180)

:return **hour_angle_deg** hourly angle degrees

### `Air_mass_calc`

```python
Air_mass_calc(solar_altitude_angle: pd.Series)
```

Calculation of air mass

:param solar_altitude_angle: the angular distance between the rays of Sun and the horizon of the Earth

:return **air_mass**

### `Get_positions`

```python
Get_positions(lst, value)
```

Ger position of a value

### `Filter_list_by_indices`

```python
Filter_list_by_indices(lst, indices)
```

Filter a list by indices

### `Perimeter_from_area`

```python
Perimeter_from_area(area, side)
```

Perimeter from area assuming 10m of side

:param area: gross surface area of the slab on ground floor in [m]
:param side: side of a rectangular shape of the building

### `Area_roof`

```python
Area_roof(leng_small, leng_roof)
```

Calculation of the roof area. According to the following formula:

formula = ((length_small*cos(28)+0.5*cos(28))*(length_roof+(0.5*2)))*2

**where**:

cos(28°) = 0.88

.. note:: 
    The calculation assumes that the building has a rectangular floor plan.

:param leng_small: small length of roof side in [m]
:param leng_roof: length of roof side in [m]

### `Internal_gains`

```python
Internal_gains(bui_type: str, area: float)
```

Calculation of internal gains according to the building typology

:param bui_type: type of building. Possible choice: residential, office, commercial
:param area: gross area of the building

:return: int_gains: value of internal gains in W/m2

.. note::
    Only for residential building the data is avaialble.
    The result is a sum of contribution given by equipments, people heat and lights

### `Power_heating_system`

```python
Power_heating_system(bui_volume, bui_class)
```

Approssimative calculation of generator power, according to the following formula:
p = Voume[m3] * energy needs[kW/m3]

:param bui_class: could be:
    * *'old'*: No or very low insulated building
    * *'new'*: very well insulated building
    * *'average'*:medium insulated building

:return heat_power: power of generator [W]

### `Check_area`

```python
Check_area(elements_area: list)
```

Check the areas of the opaque and transparent components for the same orientation.
If the opaque component is smaller than the transparent one, then the two areas are equalized.
If the area of the floor slab on ground is higher than the area of the roof, that the two areas are equalized.

The check follows the order of entry of the component as per the following reference.
["OP", "OP", "OP", "OP", "GR", "OP", "W", "W", "W", "W"]
['NV', 'SV', 'EV', 'WV', 'HOR', 'HOR', 'NV', 'SV', 'EV', 'WV']

**where**:

* OP: Opaque elements
* GR: Ground Floor
* W: Transaprent elements
* NV: Vertical North
* SV: South Vertical
* EV: East Vertical
* WV: West Vertical
* HOR: Horizontal for ground floor(HOR-GR), Horizontal or Slope for Roof(HOR-OP)

:param elements_area: List of areas for each individual facade element.

:return check_el_area: list of corrected areas

### `Heating_Degree_days`

```python
Heating_Degree_days(out_temp: list, base_temperature: int)
```

Getting heating degree days from daily outdoor temperature


:param base_temperature: outoddor base temperature to be used as limit for calculation of Heating Degree days.
        e.g.  18  in Europe
        e.g   20  in Italy
:return HDD: Heating Degree days

### `check_dict_format`

```python
check_dict_format(**kwargs)
```

### `ePlus_shape_data`

```python
ePlus_shape_data(ep_result: pd.DataFrame, A_use: float)
```

Reshape dataset from energyplus:

:param ep_result: dataframe of energy plus result
:param A_use: net useful area in m2

:return
    * **EnergyPlus_monthly_heating_in_kWh_per_sqm**: Monthly heating consumption of the building in kWh per m2
    * **EnergyPlus_monthly_cooling_in_kWh_per_sqm**: Monthly cooling consumption of the building in kWh per m2
    * **EnergyPlus_annual_heating_in_kWh_per_sqm**: Annual heating consumption of the building in kWh per m2
    * **EnergyPlus_annual_cooling_in_kWh_per_sqm**: Annual cooling consumption of the building in kWh per m2

### `get_buildings_demos`

```python
get_buildings_demos()
```

Get archetypes and demo buildings

### `Simple_regeression`

```python
Simple_regeression(x_data: list, y_data: list, x_data_name: str)
```

### `shading_reduction_factor`

```python
shading_reduction_factor(alpha_sol_t, phi_sol_t, beta_k_t, gamma_k_t, D_k_ovh_q, L_k_ovh_q, elements_shading_type, H_k, W_k, annex_f_shading_objects=None, side_fins=None)
```

Calculation of shading reduction factor
:param alpha_sol_t: solar altitude angle at time t
:param phi_sol_t: solar azimuth angle at time t
:param beta_k_t: window tilt (90 = vertical)
:param gamma_k_t: window azimuth
:param D_k_ovh_q: horizontal overhang depth
:param L_k_ovh_q: setback/clear distance (or vertical element)
:param elements_shading_type: types of shading elements
:param H_k: window height
:param W_k: window width
:param side_fins: side fins of infinite height (ISO 52016-1 Annex F,
    F.3.3.1), ``{"left": {"depth": D, "distance": L}, "right": {...}}``;
    left/right as seen looking outwards from the window, ``depth`` measured
    perpendicular to the façade and ``distance`` the horizontal gap between
    the window edge and the fin, in m. Either side may be omitted.

:return: (F_sh_dir_k_ts, h_k_sun_t)
  * **F_sh_dir_k_ts** in [0..1]: direct-beam shading reduction factor for the window at time t
  * **h_k_sun_t** [m]: remaining 'sunlit' vertical height on the window at time t

Notes on azimuth convention:
  - Overhangs and obstacles are convention-agnostic (geographical
    N=0/E=90/S=180/W=270 or ISO S=0/E=+90/W=-90) as long as `phi_sol_t`
    and `gamma_k_t` use the same convention.
  - Side fins need the geographical (clockwise) convention, so that a sun
    azimuth larger than the window azimuth is on the right-hand side
    looking outwards.
  - In this project pipeline, callers pass geographical azimuth.

### `diffuse_shading_reduction_factors`

```python
diffuse_shading_reduction_factors(beta_k_t, H_k, W_k, D_k_ovh_q=None, L_k_ovh_q=None, side_fins=None, obstruction_angle_deg=0.0, has_overhang=False)
```

Diffuse and reflected shading reduction factors, ISO 52016-1 Annex F
Method 2 as detailed in ISO/TR 52016-2:2017, F.6.3 (eq. F.8-F.18).

The same factor is used for sky-diffuse and horizon-diffuse radiation
(F.6.3).  Of the shading devices present (overhang, side fins) and the
remote skyline, the smallest factor is kept.  Geometry: overhang
``P1 = D/H``, ``P2 = L/H``; side fins ``P1 = D_fin/W``, ``P2 = L_fin/W``
(the two sides are averaged, a missing side counting as no fin).  Window
setbacks are not modelled.

:return: ``(F_sh_dif, F_sh_ref)`` in [0..1] for the sky/horizon-diffuse and
    the ground-reflected irradiance.

### `plot_sankey_building`

```python
plot_sankey_building(sankey_data)
```

Plot sankey graph of the energy balance

:param sankey_data:data set of energy balance
:return: sankey graph

## `pybuildingenergy.source.generate_profile`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/generate_profile.py)

### `get_country_code_from_latlon`

```python
get_country_code_from_latlon(lat, lon, default='IT')
```

Perform a reverse geocode (using e.g. OpenCage or other API) to fetch
the ISO 3166-1 alpha-2 country code for the given lat,lon.
If it fails, returns default.

### `HourlyProfileGenerator`

```python
HourlyProfileGenerator(self, country='IT', num_months=13, start_year=None, working_day_profile=None, holiday_profile=None, category_profiles=None)
```

Generate an hourly DataFrame (13 months by default) with working day and holiday flags
and profile columns for each category: ventilation, heating, cooling,
occupancy, lighting, appliances.

Parameters
----------
country : str
    Country code for national holidays (e.g., 'IT', 'US', 'GB', 'FR', 'DE').
num_months : int
    Number of months to generate (default: 13).
start_year : int | None
    Starting year; if None, starts from December of the previous year to the current year.
working_day_profile : np.array(24) | None
    (Retro-compatibilità) profilo 24h usato se non si forniscono profili per categoria.
holiday_profile : np.array(24) | None
    (Retro-compatibilità) profilo 24h usato se non si forniscono profili per categoria.
category_profiles : dict | None
    Dictionary with keys in categories:
    {'ventilation','heating','cooling','occupancy','lighting','appliances'}.
    Each value can be:
      - np.array/list of 24 values → used for weekdays and holidays
      - tuple/list of two arrays of 24 → (weekday, holiday)
      - dict with keys 'weekday' and 'holiday' (each array of 24)

    Example:
    category_profiles = {
        'ventilation': {'weekday': v_wd, 'holiday': v_hd},
        'heating': (h_wd, h_hd),
        'lighting': L_24h,               # same for weekdays/holidays
    }

**Public methods**

- `generate(self)` — Genera il DataFrame orario con le colonne dei profili per categoria.
- `get_summary(self)` — Print a brief summary.
- `plot_annual_profiles(self, categories=None, freq='H', include_weekend_shading=True, title='Annual Profiles (Hourly/ Daily)')` — Crea un grafico Plotly interattivo dei profili sull'intero periodo generato.

## `pybuildingenergy.source.generation_15316_4_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/generation_15316_4_1.py)

EN 15316-4-1 boiler generation calculator.

This module is the single implementation of EN 15316-4-1:2017 clause 6 (space
heating and DHW generation, combustion systems - gas/oil boilers and biomass)
in this package. It implements the cycle / expenditure-factor method in a
table-driven way: generator-case data (efficiencies, standby losses, auxiliary
powers) are supplied through the input configuration, not hardcoded.

Clause 6 formulas implemented:

* Eq.(37)-(38): generator thermal loss, linearly interpolated between the
  0 %/intermediate/full-load points (P0, Pint, Pn) by the actual load ratio.
* Eq.(41),(43),(45): temperature-corrected efficiency and the resulting
  thermal loss at full/intermediate load, including the Hs/Hi (gross/net
  calorific value) correction factor Eq.(43)/(45) call for. f_hs_hi_pct
  DEFAULTS from fuel_type via Table B.9 (DEFAULT_F_HS_HI_PCT_BY_FUEL_TYPE -
  natural gas 111 %, LPG 109 %, fuel oil 106 %, wood/biomass 108 %,
  electricity/district heat 100 %; an unrecognised fuel_type falls back to
  100 %) rather than a flat 100 % (Hs = Hi) regardless of fuel - no
  combustion fuel in Table B.9 actually has Hs/Hi = 1.00, so a flat 100 %
  understated Eq.(43)/(45)/(75)'s computed loss for every combustion fuel.
  This IS a deliberate default-VALUE change (same precedent as f_aux_rvd's
  default above): an explicit f_hs_hi_pct still always overrides it.
* Tables B.4/B.5: f_corr,Pn and f_corr,Pint are two DISTINCT coefficients
  in the standard (e.g. standard/biomass boilers: f_corr,Pn = 0 %/K,
  f_corr,Pint = 0.04 %/K - NOT the same value). f_corr_pn_pct_per_K/
  f_corr_pint_pct_per_K (both None by default) override the shared
  f_corr_pct_per_K field for the full-load (Eq.41/43) / intermediate-load
  (Eq.44/45) correction respectively when set - unchanged behaviour (one
  shared coefficient) for configs that only ever set f_corr_pct_per_K.
  default_boiler_config() DOES set f_corr_pint_pct_per_K from Table B.5
  for every curated boiler_type (ANNEX_B_DEFAULTS), since that function's
  whole purpose is to reproduce the standard's own default values.
* Eq.(40): opt-in (BoilerConfig.dhw_trace_band, False by default) DHW
  trace-band full-load efficiency correction, REPLACING Eq.(41) for
  eta_Pn only (not Eq.(44)'s eta_Pint), per the standard's own instruction
  ("insert eta_gen;Pn;traceband instead of eta_gen;Pn;corr in Formula
  (43)"). False keeps Eq.(41)'s circulation-loop formula - unchanged
  pre-existing behaviour.
* Eq.(46): opt-in (BoilerConfig.apply_p0_temp_correction, False by
  default) temperature correction of the 0 %-load (stand-by) generator
  loss P0, by the actual circuit/installation-room temperature difference
  versus Table B.3's test reference (theta_test_P0_C, 70 degC default) -
  see _loss_powers_kW(). False keeps P_gen_ls_P0_W as a flat, temperature-
  independent constant - unchanged pre-existing behaviour. Separately,
  Eq.(46) AT TEST CONDITIONS (bracket = 1) is also what
  generator_standby_loss_default_W() now implements for Eq.(5)'s default
  P0: (Pn/eta_Pn) * f_gen,ls,P0 * f_Hs/Hi, via its eta_Pn_pct/f_hs_hi_pct
  parameters (both default 100.0, reducing to the OLD, incomplete f_gen,
  ls,P0 * Pn form for direct callers who don't pass them - unchanged
  behaviour there). default_boiler_config() DOES pass the generator's own
  computed eta_Pn and Table B.9's f_hs_hi_pct, so its P_gen_ls_P0_W is no
  longer understated for a real (eta_Pn < 100 %) generator - a deliberate
  default-VALUE change there, same precedent as f_aux_rvd/f_hs_hi_pct
  above.
* Eq.(42): full-load efficiency of a condensing boiler, as the standard
  itself defines it - linear interpolation/extrapolation between efficiency
  measured at 60 degC and at 30 degC average return temperature - used
  whenever the case data gives both ("eta_Pn_test_60_pct"/"eta_Pn_test_30_pct"
  in the efficiency_table case; measured data, so preferred over either of
  the two condensing-gain methods below when available).
* Eq.(15)-(24) (clause 5.7.3's flue-gas/condensation chemistry - flue gas
  temperature, dry gas composition, combustion-air/flue-gas humidity,
  condensing water mass, latent heat of condensation): implemented as the
  standalone condensing_gain_fraction() function, using Table B.10a/B.12/
  B.13/B.14's curated defaults (natural gas/propane/butane/light_oil_EL -
  the standard's own "condensing boiler (oil/gas)" fuel set). Opt-in via
  BoilerConfig.combustion_fuel_key (None by default - see below); Eq.(25)-
  (26) (chimney loss from a flue-gas O2 measurement, an ALTERNATIVE way to
  derive the loss used for eta_Pn_test_pct itself, not a step in the
  condensing-gain chain) is exposed separately as
  chimney_loss_pct_from_flue_gas_analysis(), a standalone helper NOT wired
  into compute_step().
* Without eta_Pn_test_60_pct/eta_Pn_test_30_pct AND without
  combustion_fuel_key, a simplified condensing-gain correction (return
  temperature vs dew_point_C/condensing_gain_pct) is used instead - the
  pre-existing, still-default behaviour, kept for configs that supply
  neither of the two more rigorous Eq.(42)/Eq.(15)-(24) inputs.
* Clause 5.7.1/5.7.2, Eq.(7)-(14) ("measured values" - deriving boiler
  efficiency from a measured fuel flow rate, chimney-on/chimney-off/
  envelope loss fractions, instead of starting from a product-certificate
  eta_Pn_test_pct or an Annex B correlation): implemented as the standalone
  fuel_power_input_kW() (Eq.13), split_standby_loss_pct() (Eq.9, inverted -
  see its own docstring), boiler_efficiency_from_measured_values() (Eq.7-
  (8)/(10)-(12)) and rated_power_from_measured_efficiency_kW() (Eq.14)
  functions, reusing chimney_loss_pct_from_flue_gas_analysis() (Eq.25-26)
  and Table B.7's f_gen,env split ratio (DEFAULT_F_JACKET_BY_BOILER_TYPE).
  Eq.(27) (envelope loss from measured surface areas/temperatures via
  Figure B.1's heat-transfer-coefficient GRAPH, not a table) is NOT
  implemented - split_standby_loss_pct() derives the envelope/chimney-off
  split from Table B.7's ratio instead, sidestepping the need to digitise
  that graph. None of this is wired into BoilerConfig/compute_step(); feed
  the results into eta_Pn_test_pct/P_gen_ls_P0_W by hand, same as the other
  standalone helpers above.
* Eq.(50): recoverable envelope (jacket) loss, from the standby loss RATE
  over the whole period of use - not from the combined on+off loss, which
  would wrongly include flue-gas losses that cannot leave through the jacket.
* Eq.(34): fuel input also credits auxiliary energy recovered into the
  fluid (Q_gen,aux,rvd) and any Q_gen,ren.
* Eq.(51)-(54): recoverable/recovered auxiliary energy, with f_aux,rbl and
  f_aux,rvd kept as Eq.(51) complements by default (not two independent
  inputs that could double-count the same auxiliary energy). A caller MAY
  still override f_aux_rvd explicitly to decouple the two (e.g.
  independently measured values) - _load_parameters() warns (UserWarning,
  does not refuse) whenever an explicit f_aux_rvd + f_aux_recoverable
  doesn't sum to 1, since that risks double-counting (sum > 1) or losing
  (sum < 1) recoverable auxiliary energy. Eq.(53)'s (1-f_brm) factor
  (Table B.8) is the SAME f_location Eq.(50) already uses for the envelope
  loss (f_location = 1-f_brm: 1.0 inside the heated space, 0.0 outdoors).
* Table B.7/B.8-derived defaults for f_jacket and f_location from
  boiler_type/boiler_location when not given explicitly (see
  DEFAULT_F_JACKET_BY_BOILER_TYPE / DEFAULT_F_LOCATION_BY_LOCATION), and
  Eq.(1),(4)-(6) (generator_efficiency_pn_default_pct and friends) plus a
  curated Annex B default dataset (ANNEX_B_DEFAULTS, default_boiler_config())
  for when product/test data for efficiency_table/loss_table/P_aux/f_corr is
  not available - see that function's docstring for exactly what subset of
  Annex B it covers. Table B.1's full construction-year matrix (ONE Table
  B.1 row per boiler_type, every build-year band the standard gives for
  that row) is available via ANNEX_B_YEAR_BANDS/default_boiler_config()'s
  build_year_band parameter; Table B.3 (stand-by loss) and Table B.6
  (auxiliary power) still only cover one representative value per
  boiler_type (they use a different categorisation than Table B.1's), and
  Table B.2's separate EN 303-5 class-based method is not covered at all.
* Eq.(55)-(57): auxiliary power, linearly interpolated between P0/Pint/Pn by
  load ratio, the same way as the thermal loss - not a flat on/off value.
* Eq.(58): generator thermal output = f_ctrl,ls * heating demand + DHW
  demand (Table B.16's control-strategy factor, 1.00-1.06, inflates ONLY
  the heating duty the generator must produce - not what gets reported as
  served to distribution, see compute_step()). 1.00 (no penalty) by
  default; set f_ctrl_ls or control_type to use a different value.
* Eq.(59)-(67) (clause 6.10, separate per-service operating time/load
  factor): "proportional" (BoilerConfig.priority_mode, the default and the
  UNCHANGED pre-existing behaviour) still costs heating and DHW as ONE
  combined load per time step (one beta, one loss/efficiency evaluation),
  splitting the resulting fuel back to each service by its share of the
  combined demand. Setting priority_mode="dhw_priority" switches to a
  DHW-priority sequential-operation implementation of clause 6.10 (see
  _compute_step_dhw_priority()): DHW is served first out of the step's
  capacity, heating gets whatever capacity/time remains, and each service
  gets its own load ratio (beta_H/beta_W) instead of one blended beta.
  This is a REINTERPRETATION of Eq.(63)-(66), not a literal transcription -
  as printed, their denominator (Pn * t_X, with t_X from Eq.(59)-(62))
  makes beta_X algebraically identically 1 for any demand, which cannot be
  what was intended; see docs/standards_errata.md for the full derivation
  and the correction this module applies instead. Simultaneous (not
  priority-ordered) parallel operation and cooling/ventilation services
  (Eq.(60)-(61), beta_C/beta_V) are out of scope - this calculator only
  ever serves heating and DHW. Eq.(68) (beta_Pint = Pint/Pn) IS captured,
  structurally, as intermediate_load_fraction, in both modes.

Clause 6.11/6.12 (direct-heated DHW appliances):

* Eq.(69): instantaneous electrical water heater (boiler_type=
  "electric_instantaneous") - negligible thermal losses, no auxiliary
  energy, E_gen,in = f_tr,ls * Q_gen,out. f_tr,ls defaults from Table B.17
  by installation_era ("before_1980"=1.1, "since_1980"=1.0, the default).
* 6.11.1's instantaneous GAS water heater ("shall be calculated as low
  temperature combination boilers") needs no dedicated code: pass
  boiler_type="low_temperature" (or the "gas_instantaneous" alias, resolved
  to "low_temperature") and use the existing full boiler method above.
* Eq.(70),(74)-(76) + Formula (B.1)/(B.2): gas-fired domestic storage water
  heater (boiler_type="gas_storage_water_heater") - a stand-by storage loss
  (Eq.70, from the EN 89-measured or Annex-B-default q_B,S) plus a
  combustion loss at the FIXED EN 89 reference efficiency eta_100% (84 %
  default, Eq.74/75 - not load-interpolated between P0/Pint/Pn like the
  full boiler method). Rated output defaults from storage volume via
  Eq.(76) when not given directly. Auxiliary energy is set to zero, per the
  standard's own explicit simplification for this appliance.
* Eq.(77)-(82): the 24 h tapping-cycle test method (clause 6.12) is
  implemented as the standalone dhw_tapping_cycle_energy_kWh() function -
  a DAILY method driven by EN 13203-2 test-cycle data points, structurally
  different from compute_step()/run_timeseries()'s hourly loss-curve
  stepping. boiler_type="dhw_tapping_cycle_appliance"
  (SIMPLE_DHW_GENERATOR_TYPES) IS wired into run_timeseries(): it groups
  the input by calendar day (the df index must be a DatetimeIndex),
  calls dhw_tapping_cycle_energy_kWh() once per day with that day's total
  demand, and distributes the day's fuel/auxiliary energy back across its
  hours proportionally to each hour's own share. compute_step() on this
  boiler_type raises NotImplementedError (no single-hour meaning) -
  dhw_tapping_cycle_energy_kWh() itself remains the right tool for a
  single day's total, called directly.

Capacity is capped at rated_power_kW: demand beyond that is reported as
unmet (Q_H_gen_unmet_kWh / Q_W_gen_unmet_kWh), consistent with the other
generation modules (heat pump, district, cogeneration) in this package.

### `saturation_humidity_kg_per_m3`

```python
saturation_humidity_kg_per_m3(theta_C: float)
```

Table B.12: saturation humidity of air or flue gas [kg water vapour
per m3 of dry gas], as a function of temperature, at 1,01325 bar.

### `condensing_gain_fraction`

```python
condensing_gain_fraction(fuel_key: str, theta_return_C: float, theta_brm_C: float, delta_theta_wfg_K: float=10.0, x_air_pct: float=DEFAULT_X_AIR_PCT, x_fg_pct: float=DEFAULT_X_FG_PCT, X_O2_fg_dry_pct: float=DEFAULT_X_O2_FG_DRY_PCT)
```

Eq.(15)-(24): the recoverable latent-heat-of-condensation fraction
Q_cond/H_s [-] for a condensing boiler, from first-principles combustion
chemistry (flue gas temperature, dry gas composition, humidity of
combustion air/flue gas, condensing water mass, latent heat), instead of
the flat condensing_gain_pct/dew_point_C approximation this module falls
back to when combustion data is not available (see BoilerConfig.
combustion_fuel_key and _eta_corrected_pct()).

Returns 0.0 when Eq.(20)'s m_H2O;cond comes out negative - the
standard's own "no condensation at this return temperature" rule.

### `chimney_loss_pct_from_flue_gas_analysis`

```python
chimney_loss_pct_from_flue_gas_analysis(fuel_key: str, theta_fg_C: float, theta_brm_C: float, X_O2_measured_pct: float, theta_gen_ref_C: Optional[float]=None, theta_gen_meas_C: Optional[float]=None, f_corr_ch_on_pct_per_K: float=0.045)
```

Eq.(25)-(26): thermal loss through the chimney with the burner ON
[%], from a flue gas O2 analysis and the Siegert constants (Table
B.10a) - an ALTERNATIVE source for the full-load loss, from a site
measurement, instead of product/Annex-B test efficiency data. Not wired
into compute_step() (which always derives losses from eta_Pn_test_pct/
Eq.(1)-(4) correlations); provided as a standalone helper for callers
who have flue-gas-analysis measurements and want to derive f_ch,on
themselves to feed in as eta_Pn_test_pct = 100 - f_ch,on - f_gen,env.

Optionally corrected from measured to reference water temperature
conditions via Eq.(26) (0,045 %/K default correction factor) when both
theta_gen_ref_C and theta_gen_meas_C are given.

### `fuel_power_input_kW`

```python
fuel_power_input_kW(fuel_flow_rate_per_h: float, Hi_kWh_per_unit: float)
```

Eq.(13): average fuel power input P_gen,del [kW], from a measured
fuel flow rate (mass or volume per hour - matching Hi's own unit, see
FUEL_COMBUSTION_PROPERTIES_B13/Table B.13) and the fuel's net calorific
value Hi [kWh per unit]. Eq.(13)'s own kJ-to-kWh conversion (its
"[kWh/3600kJ]" bracket) is absorbed here by working directly in kWh
units throughout, the same way FUEL_COMBUSTION_PROPERTIES_B13 already
does for Hs/Hi.

### `split_standby_loss_pct`

```python
split_standby_loss_pct(f_gen_ls_P0_pct: float, f_gen_env_fraction: float)
```

Splits a TOTAL stand-by loss fraction f_gen,ls,P0 [%] (Eq.(5), or an
independently measured P0 test) into its chimney-off and envelope
shares, using Table B.7's f_gen,env - the SAME 0-1 fraction this module
already uses as f_jacket (DEFAULT_F_JACKET_BY_BOILER_TYPE): f_gen,env
[%] = f_gen,ls,P0 [%] * f_gen_env_fraction; f_ch,off [%] = the
remainder.

This is the inverse of how Eq.(9) (f_gen,ls,P0 = f_ch,off + f_gen,env)
is phrased, which assumes both terms are already independently
measured. Clause 5.7.5's own wording for Table B.7 ("part of stand-by
heat losses attributed to... the generator envelope") is a SPLIT
RATIO, so this function uses it to derive both Eq.(9) components from
the already-known total instead - sidestepping Eq.(27)'s graph-based
(Figure B.1 heat transfer coefficient) direct envelope-loss
measurement, which this module does not implement.

Returns (f_ch_off_pct, f_gen_env_pct).

### `boiler_efficiency_from_measured_values`

```python
boiler_efficiency_from_measured_values(P_gen_del_kW: float, f_ch_on_pct: float, f_ch_off_pct: float, f_gen_env_pct: float, beta_Pint: Optional[float]=None, P_cond_kW: float=0.0)
```

Clause 5.7.1/5.7.2, Eq.(7)-(12): derives boiler efficiency (and the
underlying loss powers) from measured/derived loss FRACTIONS -
f_ch,on [%] (Eq.(25)-(26), chimney_loss_pct_from_flue_gas_analysis()),
f_ch,off [%] and f_gen,env [%] (Table B.11's default, or
split_standby_loss_pct()) - and the measured fuel power input
P_gen,del [kW] (Eq.(13), fuel_power_input_kW()). This is clause 5.7's
"measured values" pathway: an ALTERNATIVE to supplying eta_Pn_test_pct/
P_gen_ls_P0_W directly from a product certificate, or deriving them
from Eq.(1)-(6)'s Annex B correlations (default_boiler_config()). Not
wired into BoilerConfig/compute_step() - feed the returned eta_Pn_pct/
eta_Pint_pct/P_gen_ls_ch_off_kW+P_gen_ls_env_kW (summed, for
P_gen_ls_P0_W) into a config by hand, the same way
chimney_loss_pct_from_flue_gas_analysis()'s result would be.

eta_Pint_pct (Eq.(8)) is only returned when beta_Pint (Eq.(68),
Pint/Pn, the load factor/duty cycle at intermediate load) is given;
P_cond_kW (Eq.(24), condensing_gain_fraction()*P_gen_del_kW) only
matters for condensing boilers and defaults to 0.

### `rated_power_from_measured_efficiency_kW`

```python
rated_power_from_measured_efficiency_kW(eta_gen_Pn_pct: float, P_gen_del_kW: float)
```

Eq.(14): Pn = eta_gen,Pn * P_gen,del - the generator's rated output,
from measured full-load efficiency and the measured fuel power input,
for use when Pn is not otherwise known.

### `BoilerConfig`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `boiler_type` | `str` | `Required` |
| `fuel_type` | `str` | `Required` |
| `rated_power_kW` | `float` | `Required` |
| `intermediate_load_fraction` | `float` | `Required` |
| `eta_Pn_test_pct` | `float` | `Required` |
| `eta_Pint_test_pct` | `float` | `Required` |
| `theta_test_Pn_C` | `float` | `Required` |
| `theta_test_Pint_C` | `float` | `Required` |
| `f_corr_pct_per_K` | `float` | `Required` |
| `P_gen_ls_P0_W` | `float` | `Required` |
| `P_aux_Pn_W` | `float` | `Required` |
| `P_aux_Pint_W` | `float` | `Required` |
| `P_aux_P0_W` | `float` | `Required` |
| `f_jacket` | `float` | `Required` |
| `f_location` | `float` | `Required` |
| `f_aux_recoverable` | `float` | `Required` |
| `dew_point_C` | `float` | `Required` |
| `condensing_gain_pct` | `float` | `Required` |
| `f_hs_hi_pct` | `float` | `100.0` |
| `f_aux_rvd` | `float` | `0.0` |
| `Q_gen_ren_kWh` | `float` | `0.0` |
| `f_ctrl_ls` | `float` | `1.0` |
| `f_tr_ls` | `float` | `1.0` |
| `storage_volume_L` | `Optional[float]` | `None` |
| `q_B_S_kWh_per_day` | `Optional[float]` | `None` |
| `eta_100_pct` | `float` | `84.0` |
| `priority_mode` | `str` | `'proportional'` |
| `combustion_fuel_key` | `Optional[str]` | `None` |
| `theta_brm_C` | `float` | `20.0` |
| `x_air_pct` | `float` | `DEFAULT_X_AIR_PCT` |
| `x_fg_pct` | `float` | `DEFAULT_X_FG_PCT` |
| `X_O2_fg_dry_pct` | `float` | `DEFAULT_X_O2_FG_DRY_PCT` |
| `delta_theta_wfg_K` | `float` | `10.0` |
| `dhw_trace_band` | `bool` | `False` |
| `apply_p0_temp_correction` | `bool` | `False` |
| `theta_test_P0_C` | `float` | `70.0` |
| `tapping_cycle_test_points` | `Optional[list[dict[str, float]]]` | `None` |
| `tapping_cycle_standby_point` | `Optional[dict[str, float]]` | `None` |
| `f_corr_pn_pct_per_K` | `Optional[float]` | `None` |
| `f_corr_pint_pct_per_K` | `Optional[float]` | `None` |

### `BoilerGeneratorSimulationResult`

Container returned by :class:`BoilerGeneratorCalculator.run_timeseries`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `BoilerGeneratorCalculator`

```python
BoilerGeneratorCalculator(self, input_data: Optional[dict[str, Any]]=None)
```

EN 15316-4-1 boiler generator calculator (gas/oil and biomass).

**Public methods**

- `compute_step(self, Q_gen_out_kWh: float, t_use_h: float=1.0, theta_avg_C: float=45.0, theta_return_C: Optional[float]=None, Q_H_gen_out_kWh: Optional[float]=None, Q_W_gen_out_kWh: Optional[float]=None)`
- `run_timeseries(self, df: pd.DataFrame, column_map: Optional[dict[str, str]]=None)`

### `generator_efficiency_default_pct`

```python
generator_efficiency_default_pct(c1: float, c2: float, rated_power_kW: float)
```

Eq.(1)/(2)/(3)/(4): default generator efficiency [%] from the rated
power output, using the Annex A/B c1,c2 (or c3,c4 for intermediate load,
or the condensing-specific 60/30 degC pairs) coefficients. Pn is capped
at 400 kW, per the standard's own note under Eq.(1)-(4).

### `generator_standby_loss_default_W`

```python
generator_standby_loss_default_W(c5: float, c6: float, rated_power_kW: float, eta_Pn_pct: float=100.0, f_hs_hi_pct: float=100.0)
```

Eq.(5)+(46 at test conditions): default stand-by heat loss [W] from
the rated power output.

Eq.(5) only defines f_gen,ls,P0 ITSELF (a fraction of Pn, from c5/c6) -
turning that fraction into an actual loss POWER is Eq.(46):
P_H;gen;ls;P0;corr = (Pn/eta_gen;Pn) * f_gen;ls;P0 * f_Hs/Hi *
[(theta_Hc;mn-theta_brm)/(theta_gen;test;P0-20)]^1.25, which at TEST
conditions (bracket = 1, the nameplate/default value this function
returns) reduces to (Pn/eta_gen;Pn) * f_gen;ls;P0 * f_Hs/Hi - NOT the
plain f_gen;ls;P0 * Pn this function used to return (missing BOTH the
1/eta_gen;Pn factor and the f_Hs/Hi factor, understating P0 whenever
eta_gen;Pn < 100 % - i.e. always, for a real generator).

eta_Pn_pct/f_hs_hi_pct default to 100.0 each, which makes this reduce
EXACTLY to the previous (incomplete) formula - unchanged behaviour for
direct callers who do not pass them. default_boiler_config() DOES pass
the generator's own computed eta_Pn and Table B.9's f_hs_hi_pct, since
its whole purpose is to reproduce the standard's defaults correctly.

### `auxiliary_power_default_W`

```python
auxiliary_power_default_W(c7: float, c8: float, n: float, rated_power_kW: float)
```

Eq.(6): default auxiliary power [W] from the rated power output (c7,
c8 are already in W, per Annex B's own table column headers).

### `gas_storage_water_heater_standby_loss_default_kWh_per_day`

```python
gas_storage_water_heater_standby_loss_default_kWh_per_day(storage_volume_L: float, installed_before_1985: bool=False)
```

Formula (B.1)/(B.2): default daily stand-by thermal loss q_B,S
[kWh/day] for a gas-fired domestic storage water heater (clause 6.11.3),
when it has not been measured per EN 89 (45 K average temperature
difference between the storage water and the installation space). This
corresponds to 80 % of EN 89's minimum volume-related nominal heat input
(0,07 kW/l). Formula (B.2) (the same expression x1,4) applies instead for
appliances installed before 1985.

### `direct_dhw_generator_rated_power_default_kW`

```python
direct_dhw_generator_rated_power_default_kW(storage_volume_L: float)
```

Eq.(76): default rated output [kW] for a direct-fired gas storage
water heater, from the storage volume, when no product data is
available for Pn.

### `dhw_tapping_cycle_energy_kWh`

```python
dhw_tapping_cycle_energy_kWh(Q_w_b_d_kWh: float, test_points: Sequence[dict[str, float]], standby_point: dict[str, float])
```

Clause 6.12, Eq.(77)-(82): daily fuel and auxiliary energy for a DHW
appliance characterised by one or more 24 h tapping-cycle tests (EN
13203-2), input data from Table 6 of the standard.

This is a DAILY method (one data point per calendar day), structurally
different from compute_step()'s hourly P0/Pint/Pn loss-curve stepping -
it is NOT wired into run_timeseries(); call it once per day with that
day's DHW energy need.

Parameters
----------
Q_w_b_d_kWh:
    Daily energy need for domestic hot water, Q_w;b;d.
test_points:
    One dict per available tapping-cycle test (at least one required),
    each with "Q_W_test_kWh" (total delivered daily energy for that
    cycle, Q_W;test,i - EN 13203-2's Q_tot(i)), "E_W_gen_in_test_kWh"
    (daily fuel consumption, NCV - Q_gas;p(i)) and "W_W_gen_test_kWh"
    (daily auxiliary energy incl. stand-by use - E_eleco(i)). Sorted
    internally by Q_W_test_kWh; need not be pre-sorted by the caller.
standby_point:
    Stand-by-only daily values, {"E_W_gen_in_test_stb_kWh": ...,
    "W_W_gen_test_stb_kWh": ...} (EN 13203-2's Q_gas;stb / E_eleco;stb),
    used when Q_w_b_d_kWh is below the lowest test point (Eq.79/82).

Returns
-------
dict with "E_W_gen_in_kWh" (Eq.(77)-(79)) and "W_W_gen_kWh" (Eq.(80)-(82)).

### `default_boiler_config`

```python
default_boiler_config(boiler_type: str, fuel_type: str, rated_power_kW: float, boiler_location: str='inside_heated', build_year_band: Optional[str]=None, **overrides: Any)
```

Build a full BoilerGeneratorCalculator config from Eq.(1),(4)-(6) and
the curated ANNEX_B_DEFAULTS table above, so a caller without product/
test data can run from just boiler_type + rated_power_kW instead of
supplying efficiency_table/loss_table/P_aux_*/f_corr_pct_per_K directly.

build_year_band selects Table B.1's construction-year band for the
Eq.(1)-(4) efficiency coefficients (c1/c2/c3/c4/theta_test_*_C/
[c1_30/c2_30]) - see ANNEX_B_YEAR_BANDS for exactly which bands are
available per boiler_type (ANNEX_B_YEAR_BANDS[boiler_type]). None (the
default) keeps using ANNEX_B_DEFAULTS[boiler_type]'s own top-level
values, i.e. the "after_1994" band - UNCHANGED pre-existing behaviour.

Limitations (see ANNEX_B_YEAR_BANDS/ANNEX_B_DEFAULTS' own comments for
what this covers):
- build_year_band only varies Table B.1 (efficiency). Table B.3 (c5/c6,
  stand-by loss) and Table B.6 (auxiliary power) use a DIFFERENT
  categorisation than Table B.1's and are not curated per build year
  here - every build_year_band for a given boiler_type shares the same
  c5/c6/aux_*/f_corr_pct_per_K. Pass P_gen_ls_P0_W=.../P_aux_*_W=... in
  **overrides for another band's stand-by/auxiliary values.
- Still not Annex B's full matrix: Table B.2 (the separate EN 303-5
  class-based method) is not covered at all.
- Condensing boilers DO use Eq.(42)'s 60/30 degC interpolation (not the
  dew-point approximation) whenever the selected band has a c1_30/c2_30
  pair (every band except "before_1987", which the table itself gives
  no secondary 30b row for - that band falls back to the dew-point/
  combustion-chemistry approximation automatically).
- dew_point_C, condensing_gain_pct and intermediate_load_fraction are not
  in the Annex B tables transcribed here; they keep this module's
  existing defaults (overridable as usual).
- f_aux_recoverable defaults to Eq.(51)'s complement of B.1.3's stated
  f_aux,rvd default (0.75), i.e. 0.25.

Any key BoilerConfig/BoilerGeneratorCalculator accepts can be overridden
via **overrides, e.g. default_boiler_config("standard", "natural_gas",
18.0, f_corr_pct_per_K=0.02).

## `pybuildingenergy.source.graphs`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/graphs.py)

### `line_and_bar`

```python
line_and_bar(theme_type: str, x_data: list, y_bar_plot: list, y_name: list, y_title: str, y1_data_line: list, y1_name: list, frequency: str, y_unit: str='W', y2_data_line: list=None, y2_name: list=None, y2_title: str='Relative humidity')
```

bar(Y-axis) and line(Y-axis-1) chart together, with an optional third axis
(Y-axis-2, 0-100%) for a humidity-like series:

:param **theme_type**: chart theme. Possible options:
        * themeType.LIGHT
        * themeType.DARK
        * themeType.CHALK
        * themeType.ESSOS
        * themeType.INFOGRAPHIC
        * themeType.MACARONS
        * themeType.PURPLE_PASSION
        * themeType.ROMA
        * themeType.ROMANTIC
        * themeType.SHINE
        * themeType.VINTAGE
        * themeType.WALDEN
        * themeType.WESTEROS
        * themeType.WONDERLAND
:param **x_data**: data for x-axis as str-list
:param **y_bar_plot**: data for bar_chart. -> list of lists, e.g.[[1,2,3,4],[4,5,6,7]]
:param **y_name**: name of the data to be visualize as bars. same length of y_bar_plot. -> list of lists, e.g [['Q_H, 'Q_HC]]
:param **y_title**: title of the y_axes
:param **y1_data_line**: data for line_chart. -> list of lists, e.g.[[1,2,3,4],[4,5,6,7]]
:param **y1_name**: name of the data to be visualize as lines. same length of y_bar_plot. -> list of lists, e.g [['Q_H, 'Q_HC]]
:param **frequency**: data frequency to be used in the graph title. e.g. daily, hourly, etc.
:param **y_unit**: unit shown on the bar y-axis labels (e.g. "W", "kWh"). Default: "W" (legacy default).
:param **y2_data_line**: optional data for a third axis (0-100%), e.g. relative humidity. -> list of lists.
:param **y2_name**: name of the series in y2_data_line. same length of y2_data_line.
:param **y2_title**: title of the third axis. Default: "Relative humidity".

:return: chart in html format

### `bar_chart_single`

```python
bar_chart_single(y_name: list, y_data_plot: list, theme_type: str)
```

Simple bar chart

:param y_name: name of the parameters to be plot
:param y_data_plot: list of data for each single parameter
:param theme_type: chart theme, possible values are desribed in the parmeters of ``line_and_bar`` function

:return: simple html bar chart

### `energy_gauge_chart`

```python
energy_gauge_chart(name_series: str, value: float, unit: str, maxLimit: float=500, title_graph: str='energy need')
```

Visualize energy need as gauge chart with different levels of performance,
according to national energy labels

:param name_series: name of the variable to be shown
:param value: variable value to be visualized
:param unit_: unit of measurement
:param maxLimit: max limit of energy need, according to national rank. e.g 500 kWh/m2 (last category F)
:param title_graph: title of the graph. Default: "energy need"

:return: gauge chart in html format

### `Scatter_with_regression`

```python
Scatter_with_regression(x_data: list, y_data: list, colorPoints: list, colorRegression: list, chart_title: str, seriesName: list, name_y_axes: str='', graphName: str='regressionScatter.html', subtitle_eq: str='')
```

scatter plot with regression line

:param x_data: list of data
:param y_data: list of lists. IE [[1,2,3],[4,5,6]]
:param colorPoints: list  in which length is equal to number of lists in y_data. I.E. ['red','yellow','green']
:param colorRegression: list of color for the regression lines
:param seriesName: list of name for each regression
:param graphName: Name of the graph
:param subtitle_eq: equation of regression line

:return: scatter plot with regression line in html format

### `Graphs_and_report`

```python
Graphs_and_report(self, df, season: str, building_area: float)
```

**Public methods**

- `single_variable_plot(self, folder_directory: str, name_file: str)` — Create and save in html format the bart chart of heating, cooliing or heating and cooling consumption
- `variables_plot(self, month_selected: bool=False, _month: int=1, _frequency: str='hourly', energy_var: str='heating', folder_directory: str='', name_file: str='energy_profile')` — Visualize data as a combination of barchart and linechart
- `annual_charts(self, folder_directory: str='', name_file: str='Yearly_eNeed_gauge')` — visualize result as gauge chart. Useful for yearly energy
- `energy_signature(self, _frequency: str='daily', clean_data: bool=True, folder_directory: str='', name_file: str='energy_signature')` — Plotting energy signature between heating consumption and HDD
- `bui_analysis_page(self, folder_directory: str, name_file: str)` — Create a simple report with building performance graphs:

### `thermal_html_report`

```python
thermal_html_report(thermal_need_kWh: dict, t_op_C: dict, t_ext_C, rh_ext_pct=None, frequencies=('hourly', 'daily', 'monthly'), folder_directory: str='', name_file: str='thermal_report')
```

Build ONE html report (hourly + daily + monthly, stacked) with thermal
energy need as bars and operative/outdoor temperature (+ optional outdoor
relative humidity) as lines -- for a single zone or for several zones at
once.

Unlike ``Graphs_and_report`` (built around one single-zone dataframe with
fixed column names), this function takes already-extracted series keyed by
whatever label should appear in the chart legend, so the SAME function
serves both the single-zone engine (one label, e.g. "Q_H") and the
multizone engine (one label per zone, e.g. "Z_ground", "Z_first").

:param thermal_need_kWh: {label: pd.Series} thermal energy per timestep [kWh], plotted as bars (one series per label, e.g. per zone or per Q_H/Q_C).
:param t_op_C: {label: pd.Series} operative temperature [degC], plotted as lines on the same axis as t_ext_C (one line per label, e.g. per zone).
:param t_ext_C: pd.Series, outdoor temperature [degC], plotted alongside t_op_C.
:param rh_ext_pct: optional pd.Series, outdoor relative humidity [%], plotted on its own 0-100% axis. Indoor humidity is not modelled by ISO 52016, so only the outdoor value is available here.
:param frequencies: which resampling frequencies to stack in the report, each as its own chart. Values: "hourly", "daily", "monthly", "yearly". Default: all three.
:param folder_directory: directory where the html file is saved.
:param name_file: name of the html file (without extension). Default: "thermal_report".

:return: path of the saved html report.

## `pybuildingenergy.source.heat_pump_15316_4_2`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/heat_pump_15316_4_2.py)

Heat-pump generation according to EN 15316-4-2:2017, Method A (hourly/bin).

This module implements EN 15316-4-2:2017's Method A (clause 6, "Generation
with heat pump systems - Energy calculation (hourly, bin)"), REPLACING the
EN 15316-4-2:2008 bin-method part-load treatment this module previously
used. The 2017 edition still steps through hourly/bin time steps (clause
3.7's "bin" - a statistical outdoor-temperature class - and clause 6.4's
"hourly (or lower)"/"bin" time steps are both still core concepts of the
2017 edition; Method A keeps the hourly/bin stepping this module already
used), but the PART-LOAD performance calculation at each step is now the
2017 edition's own Eq.(14)-(30) (clause 6.7.2.6/6.7.2.7), not the 2008
edition's bin-ratio approach.

It is intended to sit after the building/distribution calculations: users
provide the thermal energy requirements for space heating, domestic hot
water and, for reversible heat pumps, space cooling. Product performance
data are supplied as COP/EER and capacity maps as a function of source
(evaporator inlet) and sink (condenser outlet) temperatures - clause
6.7.2's "Path A" (EN 14511 series), whose Table 11/12 bidirectional
temperature-correction matrix (Eq.(3)-(9)) is, by construction, the SAME
bilinear interpolation over a source/sink temperature grid this module
already implements (_interpolate_performance()/_bilinear_or_linear()) -
reused unchanged for full-load COP/capacity.

Formulas implemented from EN 15316-4-2:2017, clause 6:

* Eq.(1): generation sub-system energy balance (E_HW,gen,in x COP_HW,gen
  = Q_HW,gen,out + Q_HW,gen,ls,tot - Q_HW,gen,in - f_gen,auxls,rvd x
  W_HW,gen,aux).
* Eq.(3)-(9) (clause 6.7.2.2/6.7.2.3, Path A): full-load COP/capacity from
  the EN 14511-series rated points, bidirectionally interpolated over
  inlet (evaporator)/outlet (condenser) temperature - reuses this module's
  existing bilinear interpolation over heating_performance_map/
  dhw_performance_map/cooling_performance_map.
* Eq.(10)-(13) (clause 6.7.2.5): energy delivered and operating time at
  full load, compared against the demand.
* Eq.(14)-(24) (clause 6.7.2.6/6.7.2.7.1): part-load ratio LR and COP at
  part load for CONTINUOUSLY-MODULATING (inverter) compressors - net COP
  (auxiliary power P_gen,aux stripped out, Eq.(18)-(20)), then corrected
  for part load between LR_cont,min and 1 (Eq.(21)).
* Eq.(25)-(30) (clause 6.7.2.7.2): part-load COP/energy for ON/OFF
  compressors (or an inverter compressor below its own LR_cont,min), using
  the cycling-inertia parameters tau_eq (product-specific, Table B default)
  and tau_out,em,type (Table 13, by emitter inertia category).
* Eq.(31)-(32): zero-demand step - standby_power_W only accrues while the
  generator is POWERED (Eq.31); the input "powered"/"hp_powered"/
  "operating_season" column (default: always powered, 1.0 - unchanged
  pre-existing behaviour) lets a caller mark specific steps as outside the
  unit's operating season for Eq.(32)'s zero-energy treatment instead.
* Eq.(44) (clause 6.8): auxiliary energy, Eq.(45) (clause 6.9): energy used
  from the heat source, Eq.(46) (clause 6.10): back-up heater energy.

NOT implemented from the 2017 edition (documented gaps, not silently
dropped):

* Clause 6.7.3, "Path B" (EN 14825-series exergetic-efficiency approach,
  Eq.(33)-(40), Annex D) - an ALTERNATIVE way to get COP/capacity from
  EN 14825 A/B/C/D rating points via a Carnot-COP x exergetic-efficiency
  construction, instead of Path A's direct bidirectional interpolation.
  This module's pre-existing, simpler en14825_part_load_factor()-based
  degradation correction (performance_14511_14825.py) remains available
  as the part_load_performance_method="en14825" option, but it is NOT a
  faithful implementation of Path B/Annex D.
* Clause 6.7.4 (absorption/adsorption, combustion-engine-driven heat
  pumps, Eq.(41)-(43), Table B.10/B.11) - this module only implements the
  electrically-driven compressor path (Eq.(14)-(30)).
* Clause 7 (Method B, monthly/annual) - a different time resolution,
  requiring different input/output wiring than this module's hourly/bin
  stepping; not implemented (see docs/standards_errata.md-style scoping
  notes in this module's own tests if this changes).
* Annex A's normative input-data TEMPLATE and Annex B's full default-value
  tables are not transcribed in full; a curated, documented subset of
  defaults is used where the formulas need one (tau_out,em,type from
  Table 13 is transcribed in full - only 5 rows).
* Clause 5.9's genuine SIMULTANEOUS operation (heating + DHW covered AT
  THE SAME TIME) needs its OWN dedicated test data (capacity/COP measured
  specifically for the combined mode - "these test results have to be
  available"), which this module has no input for.
  combined_operation="independent" instead runs the SAME performance map
  for both services, each initially allocated against the full step
  duration independently, then caps their COMBINED runtime at the step
  duration (see _cap_combined_independent_runtime()) so one compressor
  cannot appear to deliver output twice over - a safety cap against
  double-counting, NOT a faithful clause 5.9 calculation.
  combined_operation="alternative" (the default) is the more literally
  faithful mode (clause 3.1's "alternate operation": a diverter switches
  the SAME generator between the two services, never both at once).
* Performance maps are interpolated as given, without checking they
  actually contain EN 14511/14825's own mandatory rating points (see
  _warn_about_performance_map_quality() for the sanity-check warnings
  this module DOES apply - not an EN 14511 conformance check). Conformance
  of the input data remains the caller's responsibility.
* Storage losses (heating_storage_loss_kWh_per_day/
  dhw_storage_loss_kWh_per_day) are modelled as a single normalised daily
  loss value, temperature-corrected (_storage_loss()) - not EN 15316-5's
  own full storage-subsystem model (StorageSystemCalculator). Use that
  calculator upstream/downstream for a full storage-subsystem calculation.

The cooling mode is treated as a reversible heat-pump extension using the
same temperature-bin and product-map structure; EN 15316-4-2 itself is a
heating/DHW generation standard, so cooling is NOT part of the 2017 Method
A formulas above - the pre-existing, simplified cooling treatment is kept
unchanged.

### `hp_part_load_cop_continuous`

```python
hp_part_load_cop_continuous(cop_full_load: float, phi_full_load_kW: float, load_ratio: float, lr_cont_min: float, p_gen_aux_kW: float=0.0)
```

EN 15316-4-2:2017 Eq.(18)-(21): COP at part load for a continuously-
modulating (inverter) compressor operating between LR_cont,min and 1.

cop_full_load/phi_full_load_kW are the COP/thermal capacity AT FULL
LOAD for this step's inlet/outlet temperature (i.e. the already
temperature-interpolated Eq.(3)-(9) "Path A" values). Returns
cop_full_load unchanged at load_ratio>=1 (Eq.(21)'s own blend factor
is 1 there) and when p_gen_aux_kW<=0 (Eq.(18)'s net-COP correction is
then a no-op, matching Table B.9's f_gen,Pn,aux,int=0 default for
electrically-driven heat pumps).

### `hp_part_load_cop_on_off`

```python
hp_part_load_cop_on_off(cop_full_load: float, phi_full_load_kW: float, load_ratio: float, lr_cont_min: float, tau_eq_s: float=DEFAULT_TAU_EQ_S, tau_out_em_type_s: float=TAU_OUT_EM_TYPE_H_S_BY_CATEGORY['heavy_embedded'], p_gen_aux_kW: float=0.0)
```

EN 15316-4-2:2017 Eq.(25)-(30): COP at part load for an ON/OFF
compressor, or an inverter compressor cycling below its own
LR_cont,min (load_ratio < lr_cont_min). Includes the cycling-inertia
power penalty Eq.(28) (zero at load_ratio=0 and at load_ratio=
lr_cont_min, maximum around the midpoint - the classic ON/OFF
start/stop loss shape).

Returns NaN at load_ratio<=0 (no energy delivered, so no meaningful
COP - see Eq.(31)-(32) for the zero-demand step instead).

### `HeatPumpSimulationResult`

Container returned by :class:`HeatPumpSystemCalculator`.

Attributes
----------
bins:
    One row per outdoor-temperature bin with service loads, operating
    temperatures, product-map values and energy balances.
summary:
    Aggregated annual or period totals and seasonal performance factors.
inputs:
    Normalized configuration used by the calculator.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `bins` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `HeatPumpSystemCalculator`

```python
HeatPumpSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

Case-specific heat-pump generation calculator.

The implementation follows the EN 15316-4-2 detailed/bin-method sequence:

1. Create temperature bins from hourly or sub-hourly outdoor/source data.
2. Allocate heating and DHW thermal requirements to each bin.
3. Interpolate heat-pump capacity and COP/EER for source/sink conditions.
4. Check runtime, operating-temperature and backup limits.
5. Calculate heat-pump input energy, auxiliary energy, losses and SPF.

Parameters
----------
input_data:
    Dictionary with product maps, operating temperatures and system options.
    See ``Readme.md`` for a compact example.

**Public methods**

- `simulate(self, data: pd.DataFrame)` — Run the bin-method simulation for a time-series input table.
- `run_timeseries(self, data: pd.DataFrame)` — Alias for :meth:`simulate`, matching the package naming style.

## `pybuildingenergy.source.hvac_html_reports`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/hvac_html_reports.py)

## `pybuildingenergy.source.hvac_quality_checks`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/hvac_quality_checks.py)

### `validate_hvac_input_coherence`

```python
validate_hvac_input_coherence(input_system_hvac: dict)
```

Validate HVAC input coherence across emission, distribution and generation.

The function raises the same ValueError conditions that were previously
embedded in examples/new_building.py and returns a small summary of the
evaluated values for optional logging.

## `pybuildingenergy.source.hvac_sankey_reports`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/hvac_sankey_reports.py)

## `pybuildingenergy.source.iso_15316_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/iso_15316_1.py)

### `HeatingSystemCalculator`

```python
HeatingSystemCalculator(self, input_data)
```

Heating system calculator following ISO 15316-1.
Supports 4 emitter circuit types (C.2, C.3, C.4, C.5).

**Public methods**

- `load_csv_data(self, csv_path_or_df)` — Load time-series inputs from CSV or DataFrame.
- `calculate_common_emission_parameters(self, heating_needs_kWh, θint)` — Compute common parameters for all emission circuit types (C.2–C.5):
- `calculate_type_C2(self, common_params, θint)` — C.2 — CONSTANT mass flow rate and VARIABLE temperature.
- `calculate_type_C3(self, common_params, θint)` — C.3 — VARYING mass flow rate and CONSTANT emitter temperature.
- `calculate_type_C4(self, common_params, θint)` — C.4 — INTERMITTENT flow rate (ON-OFF control).
- `calculate_type_C5(self, common_params, θint)` — C.5 — CONSTANT mass flow and VARIABLE heat exchange (bypass behavior).
- `calculate_circuit_node_temperature(self, θext, emission_results)` — Compute the secondary node (circuit) supply temperature θH_nod_out according to the
- `calculate_operating_conditions(self, emission_results, common_params, θint, θH_nod_out)` — Compute full operating conditions depending on the selected circuit type:
- `calculate_distribution(self, θH_dis_flw, θH_dis_ret, θint, QH_em_i_in)` — Compute distribution-side quantities (from terminal to manifold):
- `calculate_distribution_simplified(self, θH_dis_flw, θH_dis_ret, θint, QH_em_i_in)` — Simplified distribution model kept for backward compatibility.
- `calculate_distribution_analytical(self, θH_dis_flw, θH_dis_ret, θint, QH_em_i_in)` — Analytical distribution model — fast scalar implementation that
- `calculate_generation(self, θH_dis_flw, θH_dis_ret, V_H_dis, QH_dis_i_in)`
- `calculate_generation_boiler(self, θH_dis_flw, θH_dis_ret, V_H_dis, QH_dis_i_in)` — EN 15316-4-1 boiler generation branch. Computes the primary-side
- `compute_step(self, q_h_kWh, θint, θext, θH_nod_out_override=None)` — Execute the full computation for a single time-step:
- `run_timeseries(self, df=None)` — Run the full computation across the loaded time series.

### `MultiZoneHeatingSystemCalculator`

```python
MultiZoneHeatingSystemCalculator(self, zone_systems)
```

Coordinate several EN 15316-1 emission circuits on one hydraulic node.

``zone_systems`` maps a thermal-zone name to the input dictionary accepted
by :class:`HeatingSystemCalculator`.  At every time step the coordinator
first calculates each circuit's minimum required flow temperature, then
applies EN 15316-1:2017, Annex C.1, equation (C.1): the common node supply
temperature is the maximum required by its connected circuits.  The four
Annex C emission modules (C.2--C.5) are therefore evaluated independently
for each zone but against the same node temperature.

Distribution and generation results in each zone output remain local to
that zone configuration.  A shared generator dispatch is outside Annex C
and must be coordinated under Annex D by the calling application.

**Public methods**

- `compute_step(self, zone_inputs)` — Calculate one time step for all zones connected to the common node.
- `run_timeseries(self, zone_timeseries)` — Run aligned zone DataFrames and return system and per-zone results.

## `pybuildingenergy.source.lighting_15193_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/lighting_15193_1.py)

EN 15193-1 style lighting energy calculation.

This module calculates lighting electricity and associated internal gains from
installed power, operation schedules and optional daylight/occupancy controls.
It is intentionally data-driven so national annex values and project-specific
LENI parameters can be supplied by the caller.

### `LightingSimulationResult`

Container returned by :class:`LightingSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `LightingSystemCalculator`

```python
LightingSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

Lighting electricity, parasitic energy and heat gains.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`

## `pybuildingenergy.source.multizone_52016_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/multizone_52016_1.py)

Multi-zone support for EN ISO 52016-1:2017 (6.4.2, 6.4.6, 6.4.7, Annex D).

* :func:`parse_interzone_airflows` - Annex D.2 (1) / D.4: air flow between thermal zones
* :func:`validate_multizone_input` - structural checks of a multizone building object
* :func:`check_zoning_rules` - the quantitative zoning criteria of 6.4.2 (steps 2, 3, 5, 9, 10)
* :func:`spatial_setpoint_reduction` - 6.4.6 Option B (Formulae 7-8)
* :func:`annual_with_total` - building total row for the per-zone annual results
* :func:`multizone_report` / :func:`format_multizone_report` - description of the partitioning
  and of the input data, required by Annex D ("shall be described in the report")

Air flow between zones (``building_object["interzone_airflows"]``)
------------------------------------------------------------------
Each entry describes the *net* air flow from zone ``from`` to zone ``to`` (D.4)::

    {"from": "Z_ground", "to": "Z_first", "q_v_m3_h": 120.0}      # or q_v_m3_s / ach_from_zone
    {"from": "A", "to": "B", "q_v_m3_h": 80.0, "makeup_from_outdoor": true,
     "follow_ventilation_profile": true}

``H_ve,z->y = rho_a c_a q_V,z->y`` (D.2).  The receiving zone ``y`` sees air at the
temperature of the source zone ``z`` (Annex D.2 1).  The air leaving ``z`` is replaced by
the zone's own ventilation inputs, unless ``makeup_from_outdoor`` is true, in which case an
equal outdoor air flow is added to ``z``.  An air flow in both directions between two zones
is not allowed: the standard treats such zones as a single zone (D.2, NOTE 1).

### `Issue`

A finding of the input validation.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `level` | `str` | `Required` |
| `path` | `str` | `Required` |
| `message` | `str` | `Required` |

### `parse_interzone_airflows`

```python
parse_interzone_airflows(building_object: dict)
```

Normalised list of inter-zone air flows (Annex D.2 1, D.4).

Each result has ``from``, ``to``, ``q_v_m3_s`` (base value), ``makeup_from_outdoor`` and
``follow_ventilation_profile``.  Raises ``ValueError`` for invalid input, including an
air flow in both directions between the same two zones.

### `interzone_coupling`

```python
interzone_coupling(flows: Sequence[Dict[str, Any]], zone_index: Dict[str, int], n_zones: int, t_out: float, profile_value=None)
```

Air-node coupling terms of the inter-zone flows for one time step.

Returns ``(Hmat, s)`` such that the heat balance of zone ``i`` gets
``+ sum_j Hmat[i, j] * theta_air[j] - s[i]`` on the left-hand side (same convention as
the ventilation term ``H_ve * theta - S_ve``).

Receiving zone ``y`` of a flow ``z -> y``:  ``Hmat[y, y] += H`` and ``Hmat[y, z] -= H``.
Source zone with ``makeup_from_outdoor``:  ``Hmat[z, z] += H`` and ``s[z] += H * t_out``.

### `validate_multizone_input`

```python
validate_multizone_input(building_object: dict)
```

Structural validation of a multizone building object (before the calculation).

### `raise_on_errors`

```python
raise_on_errors(issues: Iterable[Issue])
```

### `check_zoning_rules`

```python
check_zoning_rules(building_object: dict)
```

Quantitative zoning criteria of ISO 52016-1, 6.4.2 (advisory, never raises).

* step 2: a highly ventilated zone (>= 3 dm3/s per m2) is thermally unconditioned
* step 3: permanent large openings (>= 0.003 m2 per m2) -> one thermal zone
* step 5: adjacent zones with similar conditions of use (settings within 4 K,
  daily operation periods within 3 h) may be combined
* steps 9, 10: zones below 5 % / 1 % of the total useful floor area may be combined

### `emit_zoning_warnings`

```python
emit_zoning_warnings(issues: Iterable[Issue], stacklevel: int=3)
```

### `spatial_setpoint_reduction`

```python
spatial_setpoint_reduction(h_tr: float, h_ve: float, a_use: float, theta_set_h: float, theta_e: float, f_mod_t: float=0.8, f_mod_sp: float=0.5, h_int_spec: float=2.0)
```

Decrease of the heating set-point for moderately conditioned spaces (Formulae 7-8).

``H_e,spec = (H_tr + H_ve) / A_use`` (8) in W/(m2 K) and::

    d_theta = (f_mod,t f_mod,sp) (f_mod,sp H_e,spec) (theta_set - theta_e)
              / (f_mod,sp H_e,spec + H_int,spec)                          (7)

Defaults are those of Table B.6 (f_mod,t = 0.8, f_mod,sp = 0.5, H_int,spec = 2.0 W/(m2 K)).
The result is never negative: when the outdoor temperature exceeds the set-point no
reduction applies.

### `annual_with_total`

```python
annual_with_total(annual: pd.DataFrame, zones: Optional[Sequence[dict]]=None)
```

Append a ``zone == "TOTAL"`` row (sum of the zones; specific values over the total area).

### `multizone_report`

```python
multizone_report(building_object: dict, hourly: Optional[pd.DataFrame]=None, annual: Optional[pd.DataFrame]=None)
```

Description of the partitioning into zones and of the input data (Annex D, D.2/D.3).

### `format_multizone_report`

```python
format_multizone_report(report: Dict[str, Any])
```

Plain-text rendering of :func:`multizone_report`.

## `pybuildingenergy.source.multizone_system`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/multizone_system.py)

System topologies for a multizone building: emission per zone -> distribution -> generation.

Three topologies (``system["topology"]``):

``"central"``
    one generator and one distribution system; one emission system per zone (EN 15316-2,
    ``emission_by_zone``).  The emitter inputs of the zones are summed at the
    distribution (EN 15316-1 Annex C: one common circuit) and the distribution input feeds
    the generator.

``"per_zone"``
    for every zone its own emission, distribution and generator
    (``system["zones"][zone] = {"distribution": ..., "generation": ...}``).  The results
    are summed for the building.

``"combined"``
    one system for space heating, space cooling and domestic hot water: one emission type
    for all the zones (``system["emission"]``, e.g. radiant floor), one distribution with
    heating/cooling/DHW blocks, one generator and a DHW storage tank.  The generator
    serves one service at a time inside the hour (time share), so the DHW tank charging
    competes with the space heating and cooling demand: see :func:`dispatch_combined`.

Space heating and cooling come from :func:`simulate_multizone_emission` (equivalent
set-points, emitter capacity in the thermal balance).  Distribution uses
``DistributionSystemCalculator`` (EN 15316-3) and generation the calculator of the
generator kind (``heat_pump`` EN 15316-4-2, ``boiler_15316_4_1``, ``district``
EN 15316-4-5, or ``ideal`` with constant efficiencies).

Generator capacity (``couple_generator_capacity=True``): the declared generator power
(``capacity_heating_kW`` / ``capacity_cooling_kW`` on the generation, or the dispatch
capacities of ``combined``) limits the zones in the thermal balance, so a shortage changes
the zone temperatures and the adaptive-facade control.

* shared generator (``central``, ``combined``), ``system["capacity_allocation"]``:
  ``"dynamic"`` (default) - every hour, inside the thermal solver, the generator power is
  shared among the zones in proportion to their request of that hour (building
  ``generator_groups``); heating and cooling requested together share the generator time
  in the order ``space_priority``.  ``"static"`` - fixed share by emitter nominal power
  (or net floor area).
* ``per_zone``: each zone is limited by its own generator.

Not in the thermal balance (post-processed: unmet energy, displaced energy): the
distribution losses between generator and emitters, and the generator time taken by the
DHW tank in ``combined``.

``combined``: one emission type for all the zones (``system["emission"]``) or terminals per
zone (``emission_by_zone``) on the one generator.  The tank dispatch is recalculated on the
generator production (hourly for the models with hourly results, by the annual delivered
share for the bin method of the heat pump).

### `dispatch_combined`

```python
dispatch_combined(q_h: pd.Series, q_c: pd.Series, q_w_draw: pd.Series, dt: float, storage: dict, dispatch: dict)
```

Hourly time share of ONE generator between space heating, space cooling and the
charging of a DHW storage tank (single-volume tank, energy above the cold water).

The generator serves one service at a time: inside the hour the services share the
time, in this order:

1. DHW charging, when the tank is below ``min_temperature_C`` and ``dhw_priority``;
2. the space services in the order ``space_priority``: ``"heating"`` (default),
   ``"cooling"``, or ``"larger"`` (the larger demand of the hour first).  Heating and
   cooling requested in the same hour (different zones) are both served by time
   share if the capacity allows; what does not fit is unmet and reported as
   displaced by the other service - it never disappears from the balance;
3. DHW charging with the time left, when the tank is below the reload threshold.

Inputs are the energies required at the generator outlet [kWh]: ``q_h``/``q_c`` space
heating/cooling (after distribution), ``q_w_draw`` DHW drawn from the tank (DHW
distribution included).

``storage``: ``volume_l``, ``set_temperature_C`` (default 55), ``min_temperature_C``
(45), ``cold_water_C`` (10), ``ambient_C`` (20), ``H_sto_ls_W_K`` (default EN 15316-5
Annex B for the volume), ``initial_fraction`` (1).

``dispatch``: ``capacity_heating_kW``, ``capacity_cooling_kW``, ``capacity_dhw_kW``
(charging power at DHW temperature, default the heating capacity), ``dhw_priority``
(True), ``space_priority``, ``reload_deadband`` (0.1), ``cooling_dhw``
(``"time_share"``, or ``"heat_recovery"``: condenser heat recovery charges the tank
while cooling, up to ``heat_recovery_ratio`` (1.25) times the cooling served, without
using generator time).

Unmet space energy is not shifted to the following hours.

### `MultizoneSystemResult`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `topology` | `str` | `Required` |
| `emission` | `Any` | `Required` |
| `hourly` | `pd.DataFrame` | `Required` |
| `annual` | `pd.DataFrame` | `Required` |
| `generators` | `Dict[str, Any]` | `Required` |
| `dispatch` | `Optional[pd.DataFrame]` | `None` |
| `notes` | `list` | `field(default_factory=list)` |

**Public methods**

- `dhw_dispatch_summary(self)` — Combined topology: how the tank charging interacts with heating and cooling.

### `simulate_multizone_system`

```python
simulate_multizone_system(config: dict, system: dict, emission_by_zone: Optional[dict]=None, dhw: Optional[dict]=None, couple_generator_capacity: bool=True, **emission_kwargs)
```

Multizone building with its heating/cooling(/DHW) system, see the module docstring.

``dhw``: demand spec of ``composer.dhw_demand_kwh`` (``daily_volume_l``,
``draw_temperature_C``, ``cold_water_temperature_C``) or an hourly series
``{"Q_W_kWh": series}``; used by the ``central`` (DHW on the same generator, no tank)
and ``combined`` (DHW tank) topologies.

## `pybuildingenergy.source.performance_14511_14825`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/performance_14511_14825.py)

Heat-pump product rating data according to EN 14511 and EN 14825.

The module normalizes manufacturer or example rating data into the capacity and
COP/EER maps used by the generation calculators. It also exposes the EN 14825
part-load degradation factor used by water-based heat pumps and chillers.

### `HeatPumpPerformanceDataResult`

Normalized product-performance data for heat-pump calculations.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `rating_points` | `pd.DataFrame` | `Required` |
| `heating_map` | `pd.DataFrame` | `Required` |
| `cooling_map` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `HeatPumpPerformanceDataCalculator`

```python
HeatPumpPerformanceDataCalculator(self, input_data: dict[str, Any] | None=None)
```

Prepare EN 14511 rating and EN 14825 part-load performance data.

Parameters
----------
input_data:
    Dictionary with ``heating_rating_points`` and/or
    ``cooling_rating_points``. Rating points can provide either
    ``capacity_kW`` plus ``cop``/``eer`` or ``capacity_kW`` plus
    ``input_power_kW``. Optional ``part_load_ratio`` and design-load values
    are used to calculate EN 14825 ``COPbin``/``EERbin`` inspection values.

**Public methods**

- `run(self)` — Return normalized rating points, maps and an aggregate summary.

### `en14825_part_load_factor`

```python
en14825_part_load_factor(capacity_ratio: float, degradation_coefficient: float=0.9, unit_type: str='air-to-water')
```

Return the EN 14825 part-load correction multiplier.

For air-to-water, water-to-water and DX-to-water systems this implements the
water-based formula used in EN 14825:2022, 5.7.2.2 and 7.7.2.2. For air-to-air
style systems the linear formula of 5.7.2.1 and 7.7.2.1 is available by
passing ``unit_type="air-to-air"``.

## `pybuildingenergy.source.primary_energy_52000_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/primary_energy_52000_1.py)

EN ISO 52000-1 weighted energy balance (primary energy, CO2, RER).

The calculator keeps the balance explicit at carrier level and follows the structure of
EN ISO 52000-1:2017:

* Formula (2): E_we = E_we;del - E_we;exp, with delivered energy weighted per carrier
  (Formulas 19 and 39) and the contribution of the on-site renewable sources (Table B.30).
* Formulas (20)-(28): exported energy weighted with the resources used to produce it
  (Step A) and with the resources avoided by the grid (Step B):
  ``E_we;exp = E_A + k_exp * (E_B - E_A)``.  ``k_exp`` (Table B.17, default 1) controls how much of
  the export is credited; with ``k_exp = 0`` the export has no effect on the performance.
* Formulae (21)-(22): the exported energy not valorised in the performance, ``(1 - k_exp)``, and the
  resources used to produce it (Step A) are reported as ``E_exp_avl_*`` and ``PE_exp_avl_*``.
* Formula (17): renewable energy ratio RER, for the perimeters of Table B.24.
* 9.6.3: greenhouse gas emissions with the same balance.

Weighting factors are input data (a national annex), not hard-coded: a carrier without a factor is
rejected (``MissingWeightingFactors``).  The default set keeps the
factors of the STREPIN examples, ``factor_set="iso_52000_1_b16"`` selects the informative
Table B.16 values. Time-dependent delivered and Step-B export factors can be supplied in the
input time series. The matching factor of Table B.32 is not separately approximated: the
composer uses actual hourly self-consumption before aggregating a monthly balance.

### `MissingWeightingFactors`

An energy carrier of the balance has no weighting factor (Table A.16 is input data).

### `PrimaryEnergyAccountingResult`

Container returned by :class:`PrimaryEnergyAccountingCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `PrimaryEnergyAccountingCalculator`

```python
PrimaryEnergyAccountingCalculator(self, input_data: dict[str, Any] | None=None)
```

Weighted delivered/exported energy balance of EN ISO 52000-1.

Options (``input_data``): ``carriers``, ``factor_set`` ('default' | 'iso_52000_1_b16'),
``primary_energy_factors`` / ``export_primary_energy_factors`` (per carrier, keys
``nonrenewable``, ``renewable``, ``co2`` or ``nren``, ``ren``), ``k_exp`` (Table B.17),
``export_credit_method`` ('symmetric' | 'none'; 'none' is ``k_exp = 0``), ``allow_negative``
(default True: Formula 2 is an annual balance and a negative result is valid, ISO/TR 52000-2
11.6.2.3; False floors the total of the balance at 0, never the single intervals),
``perimeters`` (carrier -> onsite|nearby|distant), ``rer_perimeters_ren`` and
``rer_perimeters_tot`` (Table B.24 defaults), ``carrier_aliases``, ``export_aliases`` and
``onsite_aliases`` for the input column names. Time-varying factors are optional input
columns ``f_delivered_<carrier>_<nonren|ren|co2>`` and
``f_exported_<carrier>_<nonren|ren|co2>``; ``fD_`` and ``fB_`` are accepted aliases.

Input columns: delivered energy per carrier, exported electricity, and optionally the
on-site production ``E_onsite_pv_kWh``, ``E_onsite_wind_kWh``, ``E_onsite_solar_thermal_kWh``,
``E_onsite_environment_heat_kWh``.  The on-site production is counted as delivered
renewable energy (Table B.30); the Step A weighting of the export cancels the part that
leaves the building.  Without on-site production columns the Step A weighting is 0 and the
export credit is ``k_exp`` times the Step B weighting.  Per-row Step A factors can be given
with the columns ``fA_<carrier>_nonren``, ``fA_<carrier>_ren`` and ``fA_<carrier>_co2``
(Formula 8 average over the generators, for example a cogenerator, Formula 4).
``E_exported_electricity_to_non_epb_kWh`` records electricity produced on-site and
used by non-EPB services; it is reported separately but receives the same Step A/B
treatment as grid export unless different per-row Step-B factors are supplied.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`
- `run_annual(self, values: dict[str, Any])` — Run the same accounting on a one-row annual balance.
- `factors(self, carrier: str, *, exported: bool=False)` — Weighting factors (nonrenewable, renewable, co2) of a delivered or exported carrier.

## `pybuildingenergy.source.renewables_15316_4_3_4_6`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/renewables_15316_4_3_4_6.py)

Solar thermal and PV calculation for EN 15316-4-3:2017 workflows.

Status against the standard
---------------------------
* Method 3 (solar thermal, hourly, 6.1.3): implemented, ``solar_thermal.method =
  "method_3"``. Eq. (49)-(61) and the Table 14 outputs (``Q_sol_gen_kWh``,
  ``Q_sol_col_out_kWh``, ``Q_sol_loop_out_kWh``, ``Q_sol_loop_out_req_kWh``,
  ``Q_sto_sol_in_kWh``, ``Q_sol_loop_ls_kWh``, ``Q_sol_loop_ls_rbl_kWh``,
  ``E_sol_aux_kWh``, ``N_sol_it``, ``SOL_FINAL``). With a ``storage_response`` the
  collector/storage iteration of 6.1.3.4.2 runs (4 passes by default); without it
  the mean collector temperature is the fixed ``mean_temperature_C`` and
  ``N_sol_it`` is 0. ``Q_sol_loop_out_kWh`` is the
  proposed loop output (eq. 57); ``Q_sol_loop_out_req_kWh`` the request of the final
  storage call, capped at what the previous pass placed; ``Q_sto_sol_in_kWh`` the
  heat the storage accepted. The legacy column ``Q_solar_thermal_collector_kWh`` is the
  collector *output* ``Q_sol_col_out_kWh`` (eq. 55), not the absorber heat
  ``Q_sol_gen_kWh`` (eq. 54). Irradiance must be on the collector plane: pass it
  as ``I_sol_collector_plane_W_m2`` or give DNI/DHI plus the site and orientation
  (EN ISO 52010-1); a horizontal ``GHI`` fallback warns.
* Eq. (60) as printed adds the pump to the controller consumption when
  ``Q_sol;loop;out = 0``. That reads as a typo (a pump idles when nothing is
  delivered), so by default the pump is counted while the loop delivers heat.
  ``solar_thermal.aux_literal_eq60 = True`` applies the printed text. No
  corrigendum or interpretation has been obtained from CEN; treat the default as
  a documented deviation.
* Eq. (56) loop losses are floored at zero by default (``loop_loss_clip``);
  ``False`` applies the formula literally.
* Eq. (61): recoverable loop losses equal the loop losses only in hours with a
  space-heating demand.
* ``solar_thermal.method = "annual_yield"`` (the default) is NOT Method 1 or 2 of
  the standard: it scales ``area * annual_yield * efficiency * (1 - losses)`` over
  a daylight profile. It uses no EN 12976/12977 system test data, no monthly
  f-chart and no Annex correlation coefficients. Methods 1 and 2 are not
  implemented.
* PV Method 4 (``pv.method = "method_4"``, eq. 62-64), Method 5 (``"method_5"``,
  eq. 65-67, monthly) and Method 6 (``"method_6"``/``"hourly"``, eq. 68), with the
  Table 25 outputs (``E_el_pv_out_kWh`` and zero thermal output, losses,
  recoverable losses, auxiliary and energy input). Method 6 needs the irradiation
  on the module plane (``E_sol_pv_kWh_m2`` or ``G_pv_W_m2``) or DNI/DHI with the
  site and orientation; otherwise it warns and uses the horizontal-irradiance
  profile scaled to the annual yield, which is not the standard's "solar module".
  ``pv.method = "annual_yield"`` is the project's own annual estimate, valid when
  ``annual_yield_kWh_kWp`` already refers to the module plane and contains the
  losses. Self-consumption, battery and export are additions beyond the standard.
* Not available: a comparison with numerical examples of the standard (the
  document has none), and shading of the PV/collector plane inside this module
  (supply a shaded irradiance).

### `RenewableEnergySimulationResult`

Container returned by :class:`RenewableEnergySystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `RenewableEnergySystemCalculator`

```python
RenewableEnergySystemCalculator(self, input_data: dict[str, Any] | None=None, storage_response: Callable[[int, float, bool], tuple[float, float]] | None=None)
```

Solar thermal and PV pre/post-generator calculator.

Solar thermal useful heat is allocated to DHW first by default and reduces
the downstream generator heat request. PV generation is calculated on the
same time axis and self-consumed against any supplied site electricity load.
If irradiance columns are unavailable, the annual yield inputs are
distributed with a deterministic daylight/month profile.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`

### `MixedSolarTank`

```python
MixedSolarTank(self, volume_l: float, initial_temperature_C: float=20.0, max_temperature_C: float=90.0, loss_W_K: float=0.0, ambient_C: float=20.0, step_hours: float=1.0, draw_kWh: Any=None)
```

Fully mixed single-volume tank usable as ``storage_response`` for Method 3.

A simple stand-in for the EN 15316-5 storage module (which does not yet expose
the bottom-volume temperature): one node at uniform temperature, heated by the
collector loop up to ``max_temperature_C``, drawn down by ``draw_kWh`` per step
and losing ``loss_W_K * (T - ambient)``.

## `pybuildingenergy.source.storage_15316_5`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/storage_15316_5.py)

Heating and DHW storage calculation according to EN 15316-5:2017.

The module implements the single-volume Method B calculation for space-heating
and domestic hot water storage systems, modules M3-7 and M8-7. It is designed to
sit between distribution and generation: users provide the thermal energy
required downstream of the storage and the calculator returns the thermal input
that has to be supplied by the generator, storage standing losses, recoverable
losses and storage pump auxiliary energy.

The implementation follows EN 15316-5:2017 for storage systems controlled at a
constant set temperature during the calculation step:

* storage thermal losses from H_sto_ls, setpoint, ambient temperature and time;
* optional derivation of H_sto_ls from a declared daily standby loss;
* auxiliary pump operation time from transferred heat, water flow and
  generator temperature difference;
* recoverable and medium-recovered auxiliary energy.

### `StorageSimulationResult`

Container returned by :class:`StorageSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `StorageSystemCalculator`

```python
StorageSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

EN 15316-5:2017 heating and DHW storage calculator.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)` — Run the hourly storage calculation.

### `LayeredStorage`

```python
LayeredStorage(self, layer_volumes_l, set_point_C: float=60.0, cold_water_C: float=10.0, ambient_C: float=20.0, loss_W_K: float=0.0, connection_loss_factor: float=1.0, additional_loss_W_K=0.0, heater_power_kW: float=0.0, heater_layer: int | None=None, heater_set_point_C: float | None=None, space_heating_layer: int | None=None, dhw_min_out_C: float=40.0, heating_min_out_C: float=30.0, max_temperature_C: float=95.0, solar_exchanger_W_K: float | None=None, solar_mass_flow_kg_s: float | None=None, initial_temperatures_C=None, step_hours: float=1.0, dhw_demand_kWh=None, circulation_kWh=None, space_heating_kWh=None, ambient_series_C=None, rearrange_after_losses: bool=False)
```

Hot-water storage with N layers of arbitrary volume, EN 15316-5 Method A.

Layers are numbered from the bottom (1) to the top (N). Per calculation step
(hour) it applies the 8 steps of 6.4.3: draw-off for domestic hot water
(eq. 9-22), circulation (23-24), space heating (25-31), solar input on layer 1
(32), back-up heater on layer ``heater_layer`` (33-37), re-arranging of the
temperatures (38) and thermal losses (39-42).

The instance is callable as ``storage(i, q_req_kWh, commit)`` and so can be
passed as ``storage_response`` to
:class:`~pybuildingenergy.source.renewables_15316_4_3_4_6.RenewableEnergySystemCalculator`
(EN 15316-4-3 Method 3). The solar loop heat ``q_req_kWh`` enters on layer 1;
the loop inlet temperature follows eq. 44. A trial call (``commit=False``) never
changes the state; the committing call runs the whole step and stores its
results in ``history``. Call ``storage(i, 0.0, True)`` for steps without solar.

Assumptions where the draft gives no number: ``heater_layer`` defaults to
N-1 (the heater sits just below the top layer), ``space_heating_layer`` to N-1
(note 1 of 6.4.3.6: 3 of 4), the minimum draw-off temperatures to 40 / 30 degC,
and the maximum temperature that bounds the accepted solar heat to 95 degC.
Pump auxiliary energy and heat-exchanger limits on the load side are not
modelled; the solar-loop heat exchanger is (``solar_exchanger_W_K``).

**Public methods**

- `stored_energy_kWh(self, reference_C: float | None=None)`

## `pybuildingenergy.source.table_iso_16798_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/table_iso_16798_1.py)

## `pybuildingenergy.source.unconditioned_zone_52016_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/unconditioned_zone_52016_1.py)

Thermally unconditioned adjacent zones according to EN ISO 52016-1:2017.

Implemented clauses
-------------------
* 6.4.5.1  two zone types: *external* (``ztue``, default) and *internal* (``ztui``)
* 6.4.5.4  adjustment factor ``b_ztu`` (Formulae 2-3), distribution factor
  ``F_ztc;ztu`` (Formulae 4-5), ``H_ztu;e`` with the default contribution of
  ventilation (Formula 6, Table B.5: ``c_ztu;ve = 0.5``)
* 6.4.5.5  default ``b_ztu`` values (Table A.4); the gains are then set to zero (E.3.1)
* 6.5.8.4  corrected thermal resistance for ``ztui`` (Formulae 54-56)
* 6.5.9    hourly temperature of an external ``ztu`` (Formulae 58-60, Table B.16)
* 6.5.10   ventilation from the ``ztu``: supply temperature (external type) or
  ``H_ve = b * rho * c * q`` (internal type, Formula 62)
* 6.5.12.1 / 6.5.13.1  gains attributed to the conditioned zone (Formulae 65, 68):
  only for the internal type
* E.3      internal and solar gains of the ``ztu`` itself (Formulae E.5-E.6)

Input (one entry of ``building_object["adjacent_zones"]``)
----------------------------------------------------------
Required (as before): ``name``, ``orientation_zone.azimuth``, ``area_facade_elements``,
``typology_elements``, ``transmittance_U_elements``, ``orientation_elements``,
``volume``, ``building_type_class``, ``a_use``.

Optional:

``type`` / ``ztu_type``
    ``"external"`` (default) or ``"internal"``.
``b_ztu``
    Default adjustment factor (Table A.4). Overrides the calculated value and, as
    required by E.3.1, the gains of the ``ztu`` are set to zero.
``c_ztu_ve``
    Coefficient of Formula 6 (default 0.5, Table B.5).
``n_ue``
    Only for the legacy ISO 13789 ventilation term ``0.33 * V * n_ue``. When given,
    Formula 6 is not used.
``c_ztu_h_max``
    Coefficient of Formula 59 (default 1.0, Table B.16).  ``None`` disables the limit.
    NOTE: ISO/TR 52016-2, 6.5.9, says that ``c = 0`` means "no maximum", but with Formula 59
    ``c = 0`` caps the temperature at the outdoor temperature.  The formula is followed for
    numbers; use ``None`` for "no maximum".
``g_value`` / ``g_value_elements``
    Total solar energy transmittance of the glazing of the external partition
    (``typology_elements == "W"``); default 0.6 (flagged in ``notes``).
``absorbing_surfaces``
    List of ``{"area", "orientation", "absorptance"}`` of the opaque surfaces inside the
    ``ztu`` (Formula E.6). Default: the opaque elements shared with the conditioned
    zone, absorptance 0.6 (Table B.15, category 2).
``obstacle_shading_factor``
    ``F_sh;obst`` of E.6 (default 1.0).

### `UnconditionedZoneCoefficients`

Time-independent coefficients of one thermally unconditioned adjacent zone.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `name` | `str` | `Required` |
| `ztu_type` | `str` | `Required` |
| `orientation` | `str` | `Required` |
| `H_tr_ue` | `float` | `Required` |
| `H_ve_ue` | `float` | `Required` |
| `H_ue` | `float` | `Required` |
| `H_iu` | `float` | `Required` |
| `H_tot` | `float` | `Required` |
| `b` | `float` | `Required` |
| `F` | `float` | `Required` |
| `default_b_used` | `bool` | `False` |
| `c_ztu_h_max` | `Optional[float]` | `DEFAULT_C_ZTU_H_MAX` |
| `f_sol_ue` | `float` | `0.0` |
| `absorbing` | `List[Dict[str, Any]]` | `field(default_factory=list)` |
| `obstacle_shading_factor` | `float` | `1.0` |
| `internal_gain_class` | `Optional[str]` | `None` |
| `internal_gain_area` | `float` | `0.0` |
| `notes` | `List[str]` | `field(default_factory=list)` |

### `compute_zone_coefficients`

```python
compute_zone_coefficients(adj_zone: dict, n_ue: Optional[float]=None, qui: float=0.0, c_ztu_ve: Optional[float]=None, other_conditioned_H_iu: Sequence[float]=())
```

Coefficients of an adjacent thermally unconditioned zone (6.4.5).

``H_ztu;e`` follows Formula 6, ``(1 + c_ztu;ve) * H_tr;ue`` (default
``c_ztu;ve = 0.5``), unless ``n_ue`` is given: then the ISO 13789 expression
``H_tr;ue + 0.33 * V * n_ue`` is used (legacy behaviour).

``other_conditioned_H_iu`` lists the ``H_ztc;ztu`` of any further conditioned zone
adjacent to the same ``ztu``; it is used for ``H_ztu;tot`` and ``F_ztc;ztu``.

### `corrected_thermal_resistance`

```python
corrected_thermal_resistance(r_c: float, b: float, h_si: float, h_se: float)
```

Formula 54: R_c corrected for an internal unconditioned zone (6.5.8.4).

``h_si`` and ``h_se`` are the total (convective + radiative) surface coefficients.

### `ztu_theta_external`

```python
ztu_theta_external(theta_op_prev: float, theta_e: float, b: float, phi_gn_dir: float, h_tot: float, c_h_max: Optional[float]=DEFAULT_C_ZTU_H_MAX)
```

Hourly temperature of an external ztu: Formulae 58 and 59 (``c_h_max=None``: no limit).

### `UnconditionedZoneSet`

```python
UnconditionedZoneSet(self, building_object: dict)
```

All the thermally unconditioned adjacent zones of a single-zone building.

**Public methods**

- `index_of(self, name: Optional[str])` — Index of a zone by name; a single zone is the fallback for unnamed surfaces.
- `coefficients_for(self, name: Optional[str])`
- `init_history(self, n_steps: int)`
- `theta_history(self)`
- `gains_direct(self, internal_gain_fn, solar_series: Optional[Dict[str, Dict[str, float]]])` — Phi_int;dir;ztu and Phi_sol;dir;ztu of every zone for one hour.
- `step(self, t: int, theta_op_prev, theta_e: float, gains: List[Dict[str, float]])` — State of every zone at hour ``t``: temperature, boundary temperature, b, gains.
- `attributed_gains(states: List[Dict[str, Any]])` — Gains of internal-type zones attributed to the conditioned zone.
- `ventilation_state(states: List[Dict[str, Any]])` — State dictionary understood by the ventilation boundary resolver.
- `describe(self)`

### `legacy_iso13789_coefficients`

```python
legacy_iso13789_coefficients(adj_zone: dict, n_ue: Optional[float]=None, qui: float=0.0)
```

Backward-compatible ``(H_ztu_tot, b_ztu, F_ztc_ztu)`` tuple.

## `pybuildingenergy.source.utils`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/utils.py)

### `WeatherDataResult`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `elevation` | `float` | `Required` |
| `weather_data` | `pd.DataFrame` | `Required` |
| `utc_offset` | `int` | `Required` |
| `latitude` | `float` | `Required` |
| `longitude` | `float` | `Required` |

### `Solar_irradiance`

Hourly solar irradiance
Output of `Solar_irradiance_calculation`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `solar_irradiance` | `pd.DataFrame` | `Required` |

### `Shading_Reduction_factor_window`

Hourly shading reduction factor calculated as Annex F

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `shading_reduction_factor_window` | `pd.DataFrame` | `Required` |

### `simdf_52010`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `sim_df` | `pd.DataFrame` | `Required` |

### `numb_nodes_facade_elements`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `Rn` | `int` | `Required` |
| `Pln` | `np.array` | `Required` |
| `PlnSum` | `np.array` | `Required` |

### `conductance_elements`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `h_pli_eli` | `np.array` | `Required` |

### `solar_absorption_elements`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `a_sol_pli_eli` | `np.array` | `Required` |

### `aeral_heat_capacity`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `kappa_pli_eli` | `np.array` | `Required` |

### `simulation_df`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `simulation_df` | `pd.DataFrame` | `Required` |

### `temp_ground`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `R_gr_ve` | `float` | `Required` |
| `Theta_gr_ve` | `np.array` | `Required` |
| `thermal_bridge_heat` | `float` | `Required` |
| `ground_contact_area` | `float` | `0.0` |

### `h_vent_and_int_gains`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `H_ve` | `pd.Series` | `Required` |
| `sim_df_update` | `pd.DataFrame` | `Required` |

### `h_natural_vent`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `H_ve_nat` | `np.array` | `Required` |

### `h_ci_tarp`

```python
h_ci_tarp(T_air_C: float | np.ndarray, T_surf_C: float | np.ndarray, tilt_deg: float, h_min: float=0.1)
```

Internal natural convection coefficient using TARP/Walton (EnergyPlus default).

Base law: h = C * |T_air - T_surf|^(1/3), where C depends on tilt and buoyancy stability.
Inputs in degC, output in W/(m2 K).

### `h_re_sky`

```python
h_re_sky(T_surf_C: float | np.ndarray, T_sky_C: float | np.ndarray, epsilon: float=0.9)
```

Dynamic linearized external long-wave radiative coefficient.

h_re = epsilon * sigma * (Ts^2 + Tref^2) * (Ts + Tref)  [W/(m2 K)]
with temperatures in Kelvin.

### `T_sky_berdahl_fromberg`

```python
T_sky_berdahl_fromberg(T_air_C: float | np.ndarray, T_dew_C: float | np.ndarray)
```

Equivalent sky temperature from Berdahl & Fromberg (1982).

### `T_sky_swinbank`

```python
T_sky_swinbank(T_air_C: float | np.ndarray)
```

Equivalent sky temperature from Swinbank (1963), clear-sky correlation.

### `q_re_surface`

```python
q_re_surface(T_surf_C: float | np.ndarray, T_sky_C: float | np.ndarray, T_air_C: float | np.ndarray, tilt_deg: float, epsilon: float=0.9, T_gnd_C: float | np.ndarray | None=None)
```

Net external long-wave radiative heat flux [W/m2], positive as heat loss from surface.

### `ISO52010`

```python
ISO52010(self)
```

**Public methods**

- `get_tmy_data_pvgis(cls, building_object)`
- `get_tmy_data_climatedataforbuildings(cls, building_object, dataset='EU', period='1991-2020', data_type='tmy', out_dir=None, in_memory=True)` — Get Weather data from climatedataforbuildings.eu and save to an EPW file.
- `get_tmy_data_epw(cls, path_weather_file)`
- `Shading_reduction_factor_window(cls, solar_altitude_angle, solar_azimuth_angle, I_dir_tot, I_dif_tot, calendar, n_timesteps, orientation, building_object, I_ref_tot=None)` — Calculates the shading reduction factor for each window.
- `Solar_irradiance_calculation(cls, latitude_deg, longitude_deg, timezone, beta_ic_deg, gamma_ic_deg, DHI, DNI, ground_solar_reflectivity, calendar, n_timesteps, n_days, building_object, return_ground_reflected=False)` — ISO 52010-1:2017 specifies a calculation procedure for the conversion of climatic data for energy calculations.

### `Calculation_ISO_52010`

```python
Calculation_ISO_52010(building_object, path_weather_file, weather_source='pvgis')
```

Calculation procedure for the conversion of climatic data for energy calculation.
The main element in ISO 52010-1:2017 is the calculation of solar irradiance on a surface with arbitrary orientation and tilt


:param building_object:  Building object create according to the method ``Building``or ``Buildings_from_dictionary``
:param path_weather_file: path of the .epw weather file. (e.g (../User/documents/epw/athens.epw))

:return: **sim_df**: climatic data for energy simulation (type: **pd.DataFrame**)

### `ISO52016`

```python
ISO52016(self)
```

**Public methods**

- `Number_of_nodes_element(cls, building_object)` — Calculation of the number of nodes for each element.
- `Conductance_node_of_element(cls, building_object, lambda_gr=2.0)` — Calculation of the conductance between node "pli" and node "pli-1", as determined per type of construction
- `Solar_absorption_of_element(cls, building_object)` — Calculation of solar absorption for each single elements
- `Areal_heat_capacity_of_element(cls, building_object)` — Calculation of the areal heat capacity of the node "pli" and node "pli-1" as
- `Temp_calculation_of_ground(cls, building_object, lambda_gr=2.0, R_si=0.17, R_se=0.04, psi_k=0.05, **kwargs)` — Virtual ground temperature calculation of ground according to ISO 13370-1:2017
- `Weather_data_bui(cls, building_object, path_weather_file, weather_source='pvgis')` — Get weather data for the building object.
- `transmission_heat_transfer_coefficient_ISO13789(cls, adj_zone, n_ue=None, qui=0)` — Adjustment factor of a thermally unconditioned adjacent zone (ISO 52016-1, 6.4.5.4).
- `generate_category_profile(cls, building_object, occupants_schedule_workdays, occupants_schedule_weekend, appliances_schedule_workdays, appliances_schedule_weekend, lighting_schedule_workdays, lighting_schedule_weekend)` — Generate category_profiles using the profiles defined in the BUI if present.
- `simulate_envelope_multizone_free_floating(cls, building_object: dict, path_weather_file=None, weather_source='epw', include_solar=True, delta_Theta_er=11.0, dt_s=3600.0, warmup_hours=744, f_int_c=0.4, f_sol_c=0.1, use_profiles=True, include_internal_gains=True, include_ventilation=True, include_thermal_bridges=True, occupants_schedule_workdays=None, occupants_schedule_weekend=None, appliances_schedule_workdays=None, appliances_schedule_weekend=None, lighting_schedule_workdays=None, lighting_schedule_weekend=None, hvac_control_variable='operative', internal_convection_model=None, external_convection_model=None, external_convection_h_min=None, external_radiation_model=None, sky_temperature_model=None, external_emissivity_default=None, progress_log_every_steps=None, progress_logger=None, c_int_per_A_us=10000.0, validate=True, latent_options=None)` — Multizone envelope simulation with coupled internal partitions and ideal HVAC.
- `Temperature_and_Energy_needs_calculation_multizone(cls, building_object, path_weather_file=None, weather_source='epw', include_solar=True, warmup_hours=744, include_total=True, include_latent=True, **kwargs)` — Multizone hourly/annual energy-need calculation.
- `compute_internal_partition_coupling_from_zone_temperatures(cls, building_object: dict, zone_temperature_df: pd.DataFrame, path_weather_file=None, weather_source='epw', include_solar=True, delta_Theta_er=11.0, dt_s=3600.0, internal_convection_model=None, external_convection_model=None, external_convection_h_min=None, external_radiation_model=None, sky_temperature_model=None, external_emissivity_default=None)` — Compute INTERNAL partition heat exchange by clamping zone air temperatures and
- `Temperature_and_Energy_needs_calculation_multizone_hybrid(cls, building_object, path_weather_file=None, weather_source='epw', include_solar=True, max_iterations=6, tolerance_w=10.0, relaxation=0.6, occupants_schedule_workdays=None, occupants_schedule_weekend=None, appliances_schedule_workdays=None, appliances_schedule_weekend=None, lighting_schedule_workdays=None, lighting_schedule_weekend=None, **kwargs)` — Hybrid iterative multizone:
- `compare_multizone_methods(cls, building_object, path_weather_file=None, weather_source='epw', include_solar=True, warmup_hours=744, hybrid_max_iterations=6, hybrid_tolerance_w=10.0, hybrid_relaxation=0.6, occupants_schedule_workdays=None, occupants_schedule_weekend=None, appliances_schedule_workdays=None, appliances_schedule_weekend=None, lighting_schedule_workdays=None, lighting_schedule_weekend=None, **kwargs)` — Run and compare:
- `Temperature_and_Energy_needs_calculation(cls, building_object, nrHCmodes=2, c_int_per_A_us=10000, f_int_c=0.4, f_sol_c=0.1, f_H_c=1, f_C_c=1, delta_Theta_er=11, **kwargs)` — Hourly ISO 52016-1 single-zone calculation of the sensible and latent

## `pybuildingenergy.source.ventilation`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ventilation.py)

Ventilation heat-transfer coefficient and affine boundary for ISO 52016-1 §6.5.10.

Methods implemented:
- Natural ventilation through windows (EN 16798-7 wind/temperature-difference method)
- Occupancy-based simplified method
- Custom, EnergyPlus infiltration, and Sherman-Grimsrud infiltration models
- Affine ventilation boundary: additive VentilationStream objects and VentilationBoundary

Affine boundary
---------------
ISO 52016-1 §6.5.10 inserts ventilation into the zone energy balance as:

    A_air,air += H_ve
    B_air     += S_ve

where:

    H_ve = sum_k(H_k)                 [W/K]  aggregate conductance
    S_ve = sum_k(H_k * T_source,k)    [W]    weighted source term

The zone sensible ventilation heat flow (positive = heat leaving the zone) is:

    Q_ve = H_ve * T_zone - S_ve

No additional matrix temperature node is required.  T_supply_equivalent may be
reported as S_ve / H_ve when H_ve > 0, but the solver must retain the pair
(H_ve, S_ve) rather than reducing it to a single temperature or a
state-dependent effective conductance.

Existing five ventilation_type configurations resolve to one outdoor-air stream
(backward-compatible).  The optional ``components`` configuration enables
independent streams with per-component operation schedules.

To integrate (deferred):
- Detailed leakage and duct networks
- Cross-ventilation and inter-zone airflow
- Latent AHU processes, recirculation, duct losses, and unbalanced flow

### `h_natural_vent`

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `H_ve_nat` | `np.ndarray` | `Required` |

### `VentilationStream`

Single additive airflow element for the ISO 52016-1 §6.5.10 ventilation term.

Sensible heat delivered to the zone from this stream (positive = heat into zone):
    Q_k = H_k * (T_source,k - T_zone)

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `name` | `str` | `Required` |
| `heat_transfer_coefficient_w_k` | `float` | `Required` |
| `source_temperature_c` | `float` | `Required` |
| `category` | `str` | `'outdoor_air'` |

### `VentilationBoundary`

Aggregate affine ventilation boundary for one ISO 52016-1 zone at one timestep.

ISO 52016-1 §6.5.10 zone-air matrix assembly:
    A_air,air += H_ve          (= sum of all stream H_k)
    B_air     += S_ve          (= sum of H_k * T_source,k across all streams)

Zone sensible ventilation heat flow, positive = heat leaving the zone:
    Q_ve = H_ve * T_zone - S_ve

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `streams` | `tuple` | `Required` |

**Public methods**

- `heat_transfer_coefficient_w_k(self)` — Aggregate H_ve = sum(H_k) [W/K].
- `source_term_w(self)` — Aggregate S_ve = sum(H_k * T_source,k) [W].
- `equivalent_supply_temperature_c(self)` — Flow-weighted equivalent source temperature S_ve / H_ve [°C], or None when H_ve = 0.
- `sensible_heat_flow_w(self, zone_temperature_c: float)` — Zone ventilation heat flow [W]; positive = heat leaving the zone.

### `VentilationInternalGains`

```python
VentilationInternalGains(self, building_object)
```

**Public methods**

- `heat_transfer_coefficient_by_ventilation(building_object, Tz, Te, u_site, Rw_arg_i=None, c_air=1006, rho_air=1.204, C_wnd=0.001, C_st=0.0035, rho_a_ref=1.204, altitude=None, type_ventilation='temp_wind', flowrate_per_area=1.4, custom_Hve_k_t=3, flowrate_person=None)` — Calculate the heat transfer coefficient by ventilation  for air flow element K, Hve_k_t.
- `internal_gains(self, building_type_class, a_use, unconditioned_zones_nearby=False, list_adj_zones=None, Fztc_ztu_m: float=1, b_ztu: float=1, h_occup: float=1, h_app: float=1, h_light: float=1, h_dhw: float=1, h_hvac: float=1, h_proc: float=1, ztu_contributions=None, use_overrides: bool=True)` — Calculation of internal gains (6.5.12.1 Overall internal heat gains into thermally conditioned zone )

### `resolve_ventilation_boundary`

```python
resolve_ventilation_boundary(building_object, zone_temperature_c: float, outdoor_temperature_c: float, wind_speed_m_s: float, profile_multiplier: float=1.0, component_multipliers: dict=None, zone_volume_m3=None, altitude_m=None, extra_streams=(), c_air: float=1006.0, rho_air: float=1.204, ahu_outputs_collector: dict=None, adjacent_zone_state: dict=None, moisture_state: dict=None, hour_of_year: float=None, load_state: dict=None)
```

Resolve building/zone configuration into an ISO 52016-1 VentilationBoundary.

When the ventilation configuration contains a 'components' list, each entry
becomes an independent VentilationStream with its own source temperature.

When no 'components' key is present, the legacy scalar ventilation_type path
is used, producing a single outdoor-air stream scaled by profile_multiplier.
All five existing ventilation_type calculations (temp_wind, occupancy, custom,
eplus_infiltration_ext_area, sherman_grimsrud_like) are supported via this path.

profile_multiplier: operation fraction applied to the legacy single stream.
component_multipliers: optional dict mapping component name -> float.
  For 'mechanical_supply' components: a continuous flow fraction (not duty-cycle);
  values outside [0, 1] raise ValueError.
  For other component types: scales H_k linearly and is not restricted to
  [0, 1]. The resulting H_k must still be finite and non-negative.
  Components not in the dict default to 1.0 (full capacity), so infiltration
  components remain active independently of the mechanical ventilation schedule.
  Pass {"ahu_supply": 0.0} to turn off the AHU while infiltration runs
  unaffected. When None, all components run at 1.0.
extra_streams: additional pre-built VentilationStream objects added by the caller
(e.g. a summer night purge stream resolved by the timestep loop).

Raises RuntimeError or ValueError on invalid configuration; does not silently
substitute zero for invalid H_k or non-finite temperatures.

### `transmission_heat_transfer_coefficient_ISO13789`

```python
transmission_heat_transfer_coefficient_ISO13789(adj_zone, n_ue=None, qui=0)
```

Adjustment factor of an adjacent thermally unconditioned zone (ISO 52016-1, 6.4.5.4).

Returns ``(H_ztu_tot, b_ztu, F_ztc_ztu)``; see
:mod:`pybuildingenergy.source.unconditioned_zone_52016_1`.

## `pybuildingenergy.source.ventilation_16798_5_1`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ventilation_16798_5_1.py)

Sensible air-handling calculations based on EN 16798-5-1.

The aim is to evaluate and demonstrate the calculation proposed by the standard.
This work does not replace the standard; it should be used alongside the EPB standard.

Acknowledgments: The work was developed from the standard and the spreadsheet created by EPB Center.

The module is intentionally independent of the ISO 52016 zone solver. Supply
temperature control is resolved before the EN 16798-5-1 thermodynamic
calculation so that fixed, scheduled, outdoor-compensated, and
extract-compensated supervisory controls share one explicit and testable
interface.

Standards note on extract-compensated control
----------------------------------------------
The EXTRACT_COMPENSATED controller computes a requested supply-temperature
setpoint as a piecewise-linear function of zone (extract) air temperature.
This is a supervisory strategy supported by the architecture of EN 16798-5-1
but is NOT enumerated as one of the core controller modes in EN 16798-5-1
Table B.2 (which covers fixed, outdoor-compensated, and load-compensated
strategies). It is implemented here as a generic piecewise-linear controller
that produces the required supply-air temperature for the AHU calculation.

Physical constants
------------------
Standard air at sea level, approximately 20 °C:
  rho = 1.204 kg/m³,  cp = 1006 J/(kg·K)  →  rho*cp = 1211.224 J/(m³·K)

Fan heat placement
------------------
The configured extract-fan heat fraction is added to extract air before the
heat exchanger. Set ``extract_fan_heat_fraction_to_air=0`` for an extract fan
located downstream of heat recovery or whose heat is otherwise not returned to
the HR inlet. The configured supply-fan heat fraction is added after the heat
exchanger and heating coil, just before delivery.

### `SupplyTemperatureControlMode`

Available supply-air temperature setpoint strategies.

### `CompensationPoint`

One point on a supply-temperature compensation curve.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `reference_temperature_c` | `float` | `Required` |
| `supply_temperature_c` | `float` | `Required` |

### `SupplyTemperatureControl`

Configuration for a requested AHU supply-temperature setpoint.

Compensation curves are sorted by reference temperature and use
piecewise-linear interpolation. Values outside the curve are clamped to
the nearest endpoint.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `mode` | `SupplyTemperatureControlMode` | `Required` |
| `setpoint_c` | `float &#124; None` | `None` |
| `points` | `tuple[CompensationPoint, ...]` | `()` |
| `minimum_c` | `float &#124; None` | `None` |
| `maximum_c` | `float &#124; None` | `None` |
| `extrapolation` | `str` | `'clamp'` |
| `slope` | `float &#124; None` | `None` |
| `offset_c` | `float &#124; None` | `None` |

### `resolve_supply_temperature_setpoint`

```python
resolve_supply_temperature_setpoint(control: SupplyTemperatureControl, outdoor_temperature_c: float, extract_temperature_c: float, scheduled_setpoint_c: float | None=None)
```

Return the requested AHU supply-air temperature in degrees Celsius.

The requested setpoint is distinct from the actual delivered supply
temperature. Heat recovery, coil capacity, frost control, and disabled
cooling can make the requested condition unattainable.

### `HeatRecoveryControl`

Available heat-recovery control strategies.

### `FrostControlMode`

Available frost-protection strategies.

NONE         — no frost protection; HR efficiency is not reduced.
EXHAUST_LIMIT — directly reduces the effective HR efficiency so the
               exhaust leaving the HR core stays at or above
               ``frost_exhaust_limit_c``.  The continuous exhaust-
               temperature-limit formulation follows the direct
               frost-protection approach in EN 16798-5-1 formula (46):
               heat-recovery efficiency is reduced when frost risk is
               present.  It does not implement the indirect treatment
               in formulas (47b) through (49), which calculates
               frost-protected outdoor-air and limited heat-recovery
               supply temperatures.  The physical defrost mechanism
               (bypass, preheat, or recirculation) is a separate
               configuration dimension not modelled here.

### `RecirculationControl`

EN 16798-5-1 RCA_CTRL (6.4.3.2.5, Table 21).

### `FanPerformanceModel`

Fan power and temperature-rise calculation method.

EN16798_5_1 applies the EN 16798-5-1 single-zone no-control fan
relations: pressure varies with the square of the flow ratio and fan
efficiency follows the product-data square-root correction.

CONSTANT_SFP applies the constant-SFP relation P = q * SFP at every flow.

### `SensibleAHUConfig`

Configuration for the sensible EN 16798-5-1 AHU timestep model.

Covers balanced or unbalanced airflow, heat recovery (with the Annex D
corrections when ``heat_recovery_data`` is given), frost protection (exhaust
limit, direct, indirect bypass / preheat / recirculation), modulating-bypass
economizer, recirculation (fixed or variable outdoor air share), adiabatic
cooling on the extract side, duct and AHU leakage, duct heat losses, cooling
with dehumidification, humidification and heating coils.  Set
``cooling_coil_enabled=True`` to deliver
mechanical cooling, optionally capped by ``cooling_coil_max_power_w``.
When the cooling coil is disabled, any cooling load is still reported
in ``required_cooling_coil_power_w`` as an unmet shortfall.

Fan model:
  ``supply_fan_specific_power_w_per_m3_s`` and
  ``extract_fan_specific_power_w_per_m3_s`` are the **nominal** SFP values
  at design flow. The default ``en16798_5_1`` model derives design pressure
  from nominal SFP and nominal fan efficiency unless an explicit design
  pressure is supplied. At part load it applies the EN 16798-5-1
  single-zone no-control pressure relation and product-data efficiency
  correction:

  ``delta_p = delta_p_design * (q / q_design)**2``
  ``eta = eta_ref * sqrt(q / q_ref)``

  ``constant_sfp`` applies ``P = q * SFP`` at every flow.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `sensible_heat_recovery_efficiency` | `float` | `Required` |
| `supply_temperature_control` | `SupplyTemperatureControl` | `Required` |
| `heat_recovery_control` | `HeatRecoveryControl &#124; str` | `Required` |
| `frost_control` | `FrostControlMode &#124; str` | `Required` |
| `heating_coil_max_power_w` | `float &#124; None` | `Required` |
| `cooling_coil_enabled` | `bool` | `Required` |
| `supply_fan_specific_power_w_per_m3_s` | `float` | `Required` |
| `extract_fan_specific_power_w_per_m3_s` | `float` | `Required` |
| `supply_fan_heat_fraction_to_air` | `float` | `Required` |
| `extract_fan_heat_fraction_to_air` | `float` | `Required` |
| `cooling_coil_max_power_w` | `float &#124; None` | `None` |
| `frost_exhaust_limit_c` | `float` | `-5.0` |
| `fan_performance_model` | `FanPerformanceModel &#124; str` | `FanPerformanceModel.EN16798_5_1` |
| `supply_fan_design_pressure_pa` | `float &#124; None` | `None` |
| `extract_fan_design_pressure_pa` | `float &#124; None` | `None` |
| `supply_fan_nominal_efficiency` | `float` | `0.72` |
| `extract_fan_nominal_efficiency` | `float` | `0.78` |
| `supply_fan_reference_flow_m3_h` | `float &#124; None` | `None` |
| `extract_fan_reference_flow_m3_h` | `float &#124; None` | `None` |
| `supply_fan_reference_efficiency` | `float &#124; None` | `None` |
| `extract_fan_reference_efficiency` | `float &#124; None` | `None` |
| `heat_recovery_data` | `'_mx.HeatRecoveryData &#124; None'` | `None` |
| `coil_data` | `'_mx.CoilData'` | `_mx.CoilData()` |
| `supply_humidity_max_kg_kg` | `float &#124; None` | `None` |
| `supply_humidity_min_kg_kg` | `float &#124; None` | `None` |
| `humidifier_type` | `str` | `'STEAM'` |
| `duct_leakage_factor_supply` | `float` | `1.0` |
| `duct_leakage_factor_extract` | `float` | `1.0` |
| `duct_leakage_to_zone` | `bool` | `True` |
| `ahu_leakage_factor_supply` | `float` | `1.0` |
| `ahu_leakage_factor_extract` | `float` | `1.0` |
| `hr_leakage_factor_supply` | `float` | `1.0` |
| `hr_leakage_factor_extract` | `float` | `1.0` |
| `outdoor_air_fraction_hr` | `float` | `1.0` |
| `duct_supply_h_unconditioned_w_k` | `float` | `0.0` |
| `duct_supply_h_zone_w_k` | `float` | `0.0` |
| `duct_extract_h_unconditioned_w_k` | `float` | `0.0` |
| `duct_surrounding_temperature_c` | `float &#124; None` | `None` |
| `recirculation_control` | `RecirculationControl &#124; str` | `RecirculationControl.NONE` |
| `outdoor_air_fraction_min` | `float &#124; None` | `None` |
| `frost_direct_ratio_minus15` | `float &#124; None` | `None` |
| `frost_direct_ratio_minus7` | `float &#124; None` | `None` |
| `frost_direct_t_lim1_c` | `float` | `_mx.FROST_DIRECT_T_LIM1_C` |
| `frost_direct_t_lim2_c` | `float` | `_mx.FROST_DIRECT_T_LIM2_C` |
| `adiabatic_cooling` | `bool` | `False` |
| `adiabatic_cooling_efficiency` | `float` | `_mx.ETA_HU_AC_DEFAULT` |
| `altitude_m` | `float` | `0.0` |
| `fan_control` | `str` | `'direct'` |
| `supply_fan_pressure_curve` | `tuple &#124; None` | `None` |
| `extract_fan_pressure_curve` | `tuple &#124; None` | `None` |
| `supply_fan_efficiency_curve` | `tuple &#124; None` | `None` |
| `extract_fan_efficiency_curve` | `tuple &#124; None` | `None` |
| `supply_fan_pressure_control_fraction` | `float` | `0.4` |
| `extract_fan_pressure_control_fraction` | `float` | `0.67` |
| `cooling_coil_efficiency` | `float` | `_mx.TABLE_B8['eta_coil_C']` |
| `heating_coil_efficiency` | `float` | `_mx.TABLE_B8['eta_coil_H']` |
| `ahu_location` | `str` | `'unconditioned'` |
| `ahu_supply_casing_au_w_k` | `float` | `0.0` |
| `ahu_extract_casing_au_w_k` | `float` | `0.0` |
| `rotor_drive_power_max_w` | `float` | `120.0` |
| `rotor_speed_max_rpm` | `float` | `20.0` |
| `pump_specific_power_max_wh_m3` | `float` | `0.03` |
| `heat_recovery_power_max_w` | `float` | `500.0` |
| `heat_recovery_part_load_min` | `float` | `0.5` |
| `heat_recovery_design_pressure_drop_pa` | `float &#124; None` | `None` |
| `controls_power_w` | `float` | `0.0` |
| `controls_fan_power_fraction` | `float &#124; None` | `None` |
| `national_data` | `str` | `'IT'` |
| `controls_operation_factor` | `float` | `1.0` |
| `humidifier_pump_specific_power_wh_m3` | `float` | `0.0` |
| `humidifier_design_flow_m3_h` | `float &#124; None` | `None` |
| `humidifier_design_water_kg_h` | `float &#124; None` | `None` |
| `humidifier_control` | `str` | `'on_off'` |
| `ground_exchanger` | `'_mx.GroundExchangerData &#124; None'` | `None` |
| `duct_outdoor_h_w_k` | `float` | `0.0` |
| `supply_fan_location` | `str` | `'DOWN_HR'` |
| `extract_fan_location` | `str` | `'UP_HR'` |

### `AHUStepInputs`

Time-varying inputs for one AHU timestep.

``operation_fraction`` is the fraction of the timestep for which the AHU
operates. ``flow_fraction`` is the continuous operating-flow ratio relative
to the required/design flow. Keeping these separate distinguishes ON/OFF
duty averaging from true fan-speed reduction. The ISO 52016 component
adapter maps schedules only to ``flow_fraction`` and fixes
``operation_fraction`` at 1.0. Direct users of this standalone API may
supply a duty fraction explicitly.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `outdoor_temperature_c` | `float` | `Required` |
| `extract_temperature_c` | `float` | `Required` |
| `required_supply_flow_m3_h` | `float` | `Required` |
| `required_extract_flow_m3_h` | `float` | `Required` |
| `operation_fraction` | `float` | `1.0` |
| `scheduled_setpoint_c` | `float &#124; None` | `None` |
| `flow_fraction` | `float` | `1.0` |
| `outdoor_humidity_ratio` | `float &#124; None` | `None` |
| `extract_humidity_ratio` | `float &#124; None` | `None` |
| `required_outdoor_air_flow_m3_h` | `float &#124; None` | `None` |
| `required_supply_temperature_c` | `float &#124; None` | `None` |
| `cooling_coil_medium_temperature_c` | `float &#124; None` | `None` |
| `cooling_coil_output_w` | `float &#124; None` | `None` |
| `heating_coil_input_w` | `float &#124; None` | `None` |
| `hour_of_year` | `float &#124; None` | `None` |
| `max_zone_flow_ratio` | `float &#124; None` | `None` |

### `AHUStepOutputs`

Computed outputs for one AHU timestep.

Power quantities are in watts, averaged over the timestep. The caller is
responsible for converting power to energy using its timestep duration.

requested_supply_temperature_c: setpoint from the supply-temperature controller,
                                or None when the AHU is off (flow = 0).
actual_supply_temperature_c:    delivered supply temperature including fan heat.
heat_recovery_power_w:          rho*cp*q*(T_hr_outlet − T_outdoor).  Equals the
                                EN 16798-5-1 formula (77) heat-recovery term only
                                when all of the following hold:
                                balanced flow, no recirculation, no ODA preheating, and
                                frost correction inactive.  During active EXHAUST_LIMIT
                                frost control, the total supply heating relative to
                                outdoor air may differ from preheat-based defrost
                                configurations because the effective HR outlet temperature
                                is determined by a different algorithm.
                                Positive in heating mode; negative in economizer mode.
required_heating_coil_power_w:  heating coil power needed to reach setpoint.
actual_heating_coil_power_w:    heating coil power actually delivered (≤ required).
required_cooling_coil_power_w:  sensible cooling coil power needed to pull the
                                post-HR/bypass supply air down to the setpoint.
                                Non-zero when the requested supply temperature is
                                below the minimum achievable by bypass alone.
                                Placed before the heating coil in the air path,
                                per EN 16798-5-1.
actual_cooling_coil_power_w:    cooling coil power actually delivered (≤ required).
                                Zero when cooling_coil_enabled is False — the
                                required value then reports the unmet shortfall.
                                Capacity-limited by cooling_coil_max_power_w.
fan_electric_power_w:           total fan electrical power (separate from thermal).
bypass_fraction:                effective fraction of the HR bypassed, derived from
                                actual vs nominal recovery [0, 1].  Reflects efficiency
                                reduction rather than a physical bypass damper position.
frost_protection_required:      True when exhaust temperature would fall below
                                frost_exhaust_limit_c at nominal HR efficiency.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `requested_supply_temperature_c` | `float &#124; None` | `Required` |
| `actual_supply_temperature_c` | `float` | `Required` |
| `actual_supply_flow_m3_h` | `float` | `Required` |
| `actual_extract_flow_m3_h` | `float` | `Required` |
| `required_heating_coil_power_w` | `float` | `Required` |
| `actual_heating_coil_power_w` | `float` | `Required` |
| `required_cooling_coil_power_w` | `float` | `Required` |
| `actual_cooling_coil_power_w` | `float` | `Required` |
| `fan_electric_power_w` | `float` | `Required` |
| `heat_recovery_power_w` | `float` | `Required` |
| `bypass_fraction` | `float` | `Required` |
| `frost_protection_required` | `bool` | `Required` |
| `supply_humidity_ratio` | `float &#124; None` | `None` |
| `latent_cooling_coil_power_w` | `float` | `0.0` |
| `humidification_power_w` | `float` | `0.0` |
| `humidification_water_kg_h` | `float` | `0.0` |
| `heat_recovery_temperature_ratio` | `float &#124; None` | `None` |
| `moisture_recovery_efficiency` | `float &#124; None` | `None` |
| `makeup_outdoor_air_flow_m3_h` | `float` | `0.0` |
| `supply_fan_flow_m3_h` | `float` | `0.0` |
| `extract_fan_flow_m3_h` | `float` | `0.0` |
| `outdoor_air_fraction` | `float` | `1.0` |
| `recirculation_power_w` | `float` | `0.0` |
| `frost_preheat_power_w` | `float` | `0.0` |
| `duct_heat_loss_w` | `float` | `0.0` |
| `duct_heat_loss_recoverable_w` | `float` | `0.0` |
| `ahu_outlet_temperature_c` | `float &#124; None` | `None` |
| `duct_outlet_temperature_c` | `float &#124; None` | `None` |
| `exhaust_temperature_c` | `float &#124; None` | `None` |
| `adiabatic_cooling_active` | `bool` | `False` |
| `adiabatic_cooling_water_kg_h` | `float` | `0.0` |
| `cooling_coil_medium_temperature_required_c` | `float &#124; None` | `None` |
| `heating_coil_medium_temperature_required_c` | `float &#124; None` | `None` |
| `cooling_coil_temperature_c` | `float &#124; None` | `None` |
| `dehumidification_power_required_w` | `float` | `0.0` |
| `ground_heat_transfer_w` | `float` | `0.0` |
| `ahu_heat_loss_w` | `float` | `0.0` |
| `ahu_heat_loss_recoverable_w` | `float` | `0.0` |
| `auxiliary_power_w` | `float` | `0.0` |
| `auxiliary_heat_recovery_w` | `float` | `0.0` |
| `fan_power_heat_recovery_w` | `float` | `0.0` |
| `auxiliary_controls_w` | `float` | `0.0` |
| `humidifier_auxiliary_w` | `float` | `0.0` |
| `rotor_speed_rpm` | `float &#124; None` | `None` |
| `air_density_kg_m3` | `float` | `_RHO_AIR_KG_M3` |

### `calculate_sensible_ahu_step`

```python
calculate_sensible_ahu_step(config: SensibleAHUConfig, inputs: AHUStepInputs)
```

Calculate one timestep of the EN 16798-5-1 AHU model.

Air path (Figure 1): extract duct (18)-(20) -> extract fan heat -> frost protection
(46)-(49) or adiabatic cooling (50)-(52) -> heat recovery (39)-(45) -> recirculation
(34)-(38) -> cooling/dehumidification (53)-(63) -> humidification (65)-(66) ->
heating coil -> supply fan heat -> supply duct (12)-(17).  Flows follow (4a)-(10) and
(25)-(28): ``required_supply_flow_m3_h`` / ``required_extract_flow_m3_h`` are the
flows required by the zone; the AHU moves them increased by the duct, AHU and heat
recovery leakage factors.  The coil target is pre-compensated for the supply-fan heat
and the supply duct losses (12), so the delivered temperature meets the requested
setpoint when capacity allows.

With the default configuration (no leakage, no duct losses, no recirculation,
balanced flow) this reduces to the sensible single-zone model.

Deviations from the printed formulae, chosen for energy consistency:
  * (18)/(20): the extract duct loss lowers the extract temperature (printed ``+``)
    and the leakage air is mixed by flow, ``(x_zv + (f-1) x_sur) / f``;
  * (47b)/(48c): the allowed supply-side temperature rise is the exhaust drop times
    ``q_exhaust,hr / q_outdoor,hr`` (printed ratio inverted; equal for balanced flow);
  * (50): with adiabatic cooling the supply after recovery is the recovered
    temperature, never colder than the requirement given by (51a).

Power outputs are timestep averages (scaled by operation_fraction); temperature
outputs describe the operating airstream.  When operation_fraction, flow_fraction,
or required supply flow is zero, all flow and energy outputs are zero and the actual
supply temperature equals outdoor.

### `ahu_declares_moisture`

```python
ahu_declares_moisture(component: dict)
```

True when a ``mechanical_supply`` component needs the EN 16798-5-1 moisture path.

Active when the component declares moisture data (``supply_humidity_max_kg_kg``,
``supply_humidity_min_kg_kg``, ``heat_recovery_type``) or an enabled cooling coil,
which can condense whenever the coil surface falls below the dew point.

### `sensible_ahu_config_from_dict`

```python
sensible_ahu_config_from_dict(d: dict)
```

Build a SensibleAHUConfig from a ventilation component dict.

Required keys:
  ``sensible_heat_recovery_efficiency`` — float in [0, 1]

Supply temperature control — ``supply_temperature_mode`` selects one mode:
  "fixed" (default):        ``supply_temperature_setpoint_c`` [°C]
  "outdoor_compensated" /
  "extract_compensated":    ``supply_temperature_points`` — list of
                            [T_reference, T_supply] pairs, e.g.
                            [[-20, 19], [15, 17]]
  All modes accept optional ``supply_temperature_minimum_c`` and
  ``supply_temperature_maximum_c`` clamps [°C].

Optional keys and their defaults:
  ``heat_recovery_control``             — "modulating_bypass"
  ``frost_control``                     — "exhaust_limit"
  ``frost_exhaust_limit_c``             — -5.0 [°C]
  ``heating_coil_max_power_w``          — None (unlimited)
  ``cooling_coil_enabled``              — False
  ``cooling_coil_max_power_w``          — None (unlimited; ignored when disabled)
  ``supply_fan_specific_power_w_per_m3_s`` — 0.0  (nominal SFP at design flow)
  ``extract_fan_specific_power_w_per_m3_s`` — 0.0  (nominal SFP at design flow)
  ``supply_fan_heat_fraction_to_air``   — 0.90
  ``extract_fan_heat_fraction_to_air``  — 0.90
  ``fan_performance_model``              — "en16798_5_1" (see FanPerformanceModel)
  ``supply_fan_design_pressure_pa``      — derived from nominal SFP and efficiency
  ``extract_fan_design_pressure_pa``     — derived from nominal SFP and efficiency
  ``supply_fan_nominal_efficiency``      — 0.72
  ``extract_fan_nominal_efficiency``     — 0.78
  ``*_fan_reference_flow_m3_h``          — required/design flow for the timestep
  ``*_fan_reference_efficiency``         — corresponding nominal efficiency

See docs/ventilation_ahu_audit.html for the full key reference and the
discussion of the defaulted fan product data.

### `ahu_outputs_to_ventilation_stream`

```python
ahu_outputs_to_ventilation_stream(outputs: AHUStepOutputs, name: str='mechanical_supply')
```

Convert AHU step outputs into a VentilationStream for ISO 52016-1 §6.5.10.

The stream conductance and source temperature couple the AHU into the
zone affine ventilation boundary:

    H_k = rho_air * cp_air * actual_supply_flow [W/K]
    T_source,k = actual_supply_temperature [°C]

When the AHU is off (zero flow), H_k = 0 so the stream contributes
nothing to the zone balance regardless of source temperature.

## `pybuildingenergy.source.ventilation_16798_5_2`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ventilation_16798_5_2.py)

EN 16798-5-2:2017 - Ventilation systems, Method 2: distribution and generation.

Monthly, yearly or bin calculation of small packaged ventilation units (typically
residential), with ventilation stages ``k``, heat recovery or recirculation, preheating /
precooling (frost protection, ground heat exchanger, solar air panel), reheating, duct and
casing losses, fan and auxiliary energy, and the extract air heat pump for domestic hot
water, space heating and space cooling.  Humidification, dehumidification and the fan
temperature rise are outside the scope of the method (Clause 1, 6.4.2.2 NOTE 7).

Units: flows in m3/h, temperatures in degC, times in h, energies in kWh, powers in kW
(as in the standard); ``(rho c)_a`` in kWh/(m3 K).

Deviation from the printed text (as in EN 16798-5-1 (18)): in (20) the extract duct heat
loss lowers the extract air temperature (printed ``+``); otherwise a duct crossing a cold
attic would warm the extract air.

Main entry points: :func:`calculate_interval` (one month, year or bin) and
:func:`monthly_from_hourly` (intervals built from an hourly EN ISO 52016-1 result).

### `air_density`

```python
air_density(altitude_m: float=0.0)
```

Table 9, note a: rho_a = rho_a;sea (1 - 0.00651 h / 288)^4.255.

### `insulation_factor`

```python
insulation_factor(r_cas_m2k_w: float)
```

Table B.6: AHU insulation factor f_ins;ahu from the casing thermal resistance.

### `correction_extract_temperature`

```python
correction_extract_temperature(theta_eta_c: float)
```

Table B.16, f_dtheta-ETA (interpolated, clamped to 19-26 degC).

### `correction_flow`

```python
correction_flow(q_mean_over_q_max: float)
```

Table B.16, f_V (interpolated, clamped to 0.3-4.0 q_v,max).

### `HeatPumpData`

Extract air heat pump (B.3.1 defaults); ``None`` disables a service.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `p_W_kw_per_m3h` | `Optional[float]` | `None` |
| `COP_W` | `float` | `HP_DEFAULTS['COP_W']` |
| `p_H_kw_per_m3h` | `Optional[float]` | `None` |
| `COP_H` | `float` | `HP_DEFAULTS['COP_H']` |
| `p_C_kw_per_m3h` | `Optional[float]` | `None` |
| `EER` | `float` | `HP_DEFAULTS['EER']` |
| `f_dtheta_h` | `float` | `HP_DEFAULTS['f_h']` |
| `f_gen_hp` | `float` | `0.0` |
| `f_gen_cu` | `float` | `0.0` |
| `deduct_dhw_energy_46` | `bool` | `True` |

### `Unit52Config`

Product and system data of the ventilation unit (Tables 6, 7, Annex B).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `duct_leakage_factor` | `float` | `1.0` |
| `ahu_leakage_factor` | `float` | `1.0` |
| `ahu_insulation_factor` | `float` | `0.0` |
| `heat_recovery` | `str` | `'plate'` |
| `h_du_sup_nc_kw_k` | `float` | `0.0` |
| `h_du_sup_cnd_kw_k` | `float` | `0.0` |
| `h_du_eta_nc_kw_k` | `Optional[float]` | `None` |
| `ahu_au_kw_k` | `float` | `0.0` |
| `ahu_in_conditioned_zone` | `bool` | `True` |
| `spi_kw_per_m3h` | `Optional[Sequence[float]]` | `None` |
| `spi_single_kw_per_m3h` | `Optional[float]` | `None` |
| `q_sup_max_m3h` | `Optional[float]` | `None` |
| `flow_control_factor` | `float` | `1.0` |
| `motor_exponent` | `float` | `1.0` |
| `fan_efficiency` | `float` | `TABLE_B13_ETA_FAN['ec_backward']` |
| `dp_defrost_pa` | `float` | `0.0` |
| `rotor_power_max_kw` | `float` | `0.0` |
| `rotor_speed_max_rpm` | `float` | `20.0` |
| `controls_power_kw` | `float` | `0.0` |
| `defrost_control_factor` | `float` | `1.0` |
| `preheating_limit_c` | `float` | `TABLE_B17_LIMITS['preheating']` |
| `precooling_limit_c` | `float` | `TABLE_B17_LIMITS['precooling']` |
| `altitude_m` | `float` | `0.0` |
| `heat_pump` | `Optional[HeatPumpData]` | `None` |
| `extract_duct_sign_as_printed` | `bool` | `False` |

**Public methods**

- `rho_c(self)` — (rho c)_a in kWh/(m3 K).

### `Stage`

Ventilation stage ``k`` in the interval (Table 8).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `q_sup_req_m3h` | `float` | `Required` |
| `q_eta_req_m3h` | `float` | `Required` |
| `hours` | `float` | `Required` |
| `eta_hr` | `float` | `0.0` |
| `q_rca_m3h` | `float` | `0.0` |
| `theta_eta_c` | `Optional[float]` | `None` |
| `d_theta_preh_k` | `float` | `0.0` |
| `d_theta_prec_k` | `float` | `0.0` |
| `hours_hr` | `Optional[float]` | `None` |
| `hours_preh` | `Optional[float]` | `None` |
| `hours_prec` | `Optional[float]` | `None` |
| `rotor_speed_rpm` | `Optional[float]` | `None` |

### `IntervalInputs`

Operating conditions of the interval (month, year or bin; Table 8).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `total_hours` | `float` | `Required` |
| `theta_e_c` | `float` | `Required` |
| `theta_i_c` | `float` | `Required` |
| `stages` | `Sequence[Stage]` | `Required` |
| `theta_sur_c` | `Optional[float]` | `None` |
| `q_h_v_in_kwh` | `Optional[float]` | `None` |
| `supply_temperature_setpoint_c` | `Optional[float]` | `None` |
| `defrost_hours` | `float` | `0.0` |
| `defrost_dt_k` | `float` | `0.0` |
| `q_w_hp_req_kwh` | `float` | `0.0` |
| `q_h_hp_req_kwh` | `float` | `0.0` |
| `q_c_hp_req_kwh` | `float` | `0.0` |

### `calculate_interval`

```python
calculate_interval(cfg: Unit52Config, inp: IntervalInputs)
```

EN 16798-5-2 for one calculation interval; returns the Table 5 outputs and the
intermediate values (per stage under ``"stages"``).

### `combine_by_area`

```python
combine_by_area(results: Sequence[dict], areas_m2: Sequence[float], floor_area_m2: float)
```

(24): energies of several ventilation systems of one zone weighted by area.

### `defrost_defaults`

```python
defrost_defaults(climate: str='average')
```

Tables B.7 / B.8 (defrost set-point -4 degC): (t_defrost [h/a], Delta T_defrost [K]).

### `monthly_from_hourly`

```python
monthly_from_hourly(hourly, cfg: Unit52Config, stage_template: Stage, defrost_climate: Optional[str]=None, heating_coil_col: Optional[str]=None)
```

Monthly intervals from an hourly result (columns ``T_ext`` and ``T_air``, e.g. the
single-zone EN ISO 52016-1 output) and :func:`calculate_interval` for each month.

``stage_template`` gives the flows and ratios; its ``hours`` is the daily operating
time (24 for continuous operation) and is scaled to the days of each month.  The
annual defrost hours of Table B.7 are shared among the months in proportion to the
hours below the defrost set-point (-4 degC), per calendar year (scaled to the data length
when the year is incomplete).  Months of different years are separate intervals.
Returns a list of ``((year, month), result)``.

## `pybuildingenergy.source.ventilation_16798_5_7`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ventilation_16798_5_7.py)

EN 16798-5/7 style ventilation and heat-recovery calculation.

### `VentilationSystemSimulationResult`

Container returned by :class:`VentilationSystemCalculator`.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `timeseries` | `pd.DataFrame` | `Required` |
| `summary` | `dict[str, float]` | `Required` |
| `inputs` | `dict[str, Any]` | `Required` |

### `VentilationSystemCalculator`

```python
VentilationSystemCalculator(self, input_data: dict[str, Any] | None=None)
```

Mechanical/natural ventilation balance with heat recovery and fans.

**Public methods**

- `run_timeseries(self, data: pd.DataFrame)`
- `effective_heat_transfer_coefficient_W_K(self)` — Return the nominal ventilation heat-transfer coefficient after HRV.

## `pybuildingenergy.source.ventilation_16798_7`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/source/ventilation_16798_7.py)

EN 16798-7:2017 (module M5-5) - air flow rates in buildings including infiltration.

Method 1 (clause 6): air flow rates of one ventilation zone from the building
characteristics.  Mechanical, passive duct, combustion, window (airing), vent and envelope
leakage flows are combined in a mass balance on the internal reference pressure
``p_z;ref`` (67).  Air entering the zone is positive, air leaving it negative.  Flows in
m3/h, pressures in Pa, temperatures in degC (K where the standard uses K), heat in kWh.

Method 2 (clause 7) is a national statistical approach with no default data (Table A.14,
B.4): only the totals ``q_V;tot;in`` / ``q_V;tot;out`` are exchanged, see :func:`method2_totals`.

Main entry points:

* :func:`mechanical_flows` - required flows at the air terminal devices (9)-(24);
* :func:`required_supply_temperature` - LOAD_COMP supply temperature (7)-(8);
* :class:`ZoneAirflow` - the zone, with :meth:`ZoneAirflow.solve` for (1)-(6), (25)-(69);
* :func:`ahu_inputs` - the outputs in the form needed by the EN 16798-5-1 AHU model.

Notes on the printed text:

* (47)/(48): the scanned formula is cut at the right edge; the stack term is taken with the
  exponent 0.5 as in (45)/(46).
* Table 7 gives the airtightness index ``q_V;dPlea;ref`` in m3/h; (A.1)/(B.4) multiply it by
  the reference area ``A_lea``, so it is used per m2 of ``A_lea``.  For a total leakage in
  m3/h give ``a_lea_m2 = 1``.
* Table B.7 has no values for High facades with Normal/Shielded exposure: the Medium values
  are used.
* (30): with a wind term two roots can exist (hysteresis of the sign); the one with the
  smaller flow is taken.

### `f_ctrl`

```python
f_ctrl(sensor: str, building: str='non_residential')
```

Table B.4.

### `f_sys`

```python
f_sys(system: str)
```

Table B.5.

### `cp_table`

```python
cp_table(height_m: float, shield: str, kind: str, cross: bool=True, roof_slope_deg: float=0.0)
```

Wind pressure coefficient (Tables B.7/B.8).  ``kind``: windward, leeward, roof.

### `d_c_cowl_height`

```python
d_c_cowl_height(height_above_roof_m: float)
```

Table B.9.

### `air_density_ref`

```python
air_density_ref(altitude_m: float=0.0)
```

Table 11, note a: rho_a;ref adjusted to the altitude.

### `air_density`

```python
air_density(t_c: float, rho_ref: float=RHO_A_REF)
```

(1): rho_T = T_ref / T * rho_a;ref.

### `wind_speed_site`

```python
wind_speed_site(u10: float, c_rgh_site=1.0, c_top_site=1.0, c_rgh_met=1.0, c_top_met=1.0)
```

(2): wind speed at zone level.

### `wind_speed_10_site`

```python
wind_speed_10_site(u10: float, c_rgh_10_site=1.0, c_top_10_site=1.0, c_rgh_met=1.0, c_top_met=1.0)
```

(3): wind speed at 10 m at the site.

### `path_pressure_difference`

```python
path_pressure_difference(cp: float, h_path: float, u_site: float, t_e_c: float, t_z_c: float, p_z_ref: float, rho_ref: float=RHO_A_REF)
```

(4)-(6): pressure difference outside - inside of an air flow path at height h_path.

### `required_supply_temperature`

```python
required_supply_temperature(theta_zt_c: float, q_h_req_kwh: float, q_c_req_kwh: float, q_sup_dis_m3h: float, t_ci_h: float, d_theta_ctr_syst_k: float=0.0, theta_e_comb_c: Optional[float]=None, rho_a: float=RHO_A_REF)
```

(7)-(8): supply air temperature for SUP_AIR_TEMP_CTRL = LOAD_COMP.

Either the heating or the cooling energy is 0 (NOTE 2); the thermal and ventilation zone
must coincide (NOTE 3).

### `required_outdoor_air`

```python
required_outdoor_air(q_oda_des_m3h: float, f_ctrl_: float=1.0, f_sys_: float=1.0, eps_v: float=1.0)
```

(9): q_V;ODA;req = f_ctrl f_sys / eps_V q_V;ODA;req;des.

### `terminal_required_flows`

```python
terminal_required_flows(vent_sys_op: str, q_oda_req_m3h: float)
```

(10)-(17): (q_V;SUP;req, q_V;ETA;req) at the air terminal devices; extract negative.

### `mechanical_flows`

```python
mechanical_flows(vent_sys_op: str, q_oda_req_m3h: float, f_op_v: float=1.0, flow_control: str='ODA', q_h_req_kwh: float=0.0, q_c_req_kwh: float=0.0, q_h_em_ls_kwh: float=0.0, q_c_em_ls_kwh: float=0.0, theta_sup_out_c: Optional[float]=None, t_z_c: Optional[float]=None, t_ci_h: float=1.0, rho_a: float=RHO_A_REF, q_sup_max_m3h: Optional[float]=None)
```

(18)-(22): mechanical flows through the air terminal devices.

``flow_control`` "ODA": ``f_op;V`` times the outdoor air requirement.  "LOAD": the flow
that covers the heating or cooling need at the supply temperature ``theta_sup_out_c``,
at least the outdoor air flow; VENT_SYS_OP must be BALANCED_OP or SUPPLY_OP.

### `design_supply_flow`

```python
design_supply_flow(q_h_des_kwh: float, q_c_des_kwh: float, theta_sup_out_c: float, t_z_c: float, q_oda_req_des_m3h: float, t_ci_h: float=1.0, rho_a: float=RHO_A_REF)
```

(23): maximum design supply flow to the zone.

### `supply_outdoor_air_flow`

```python
supply_outdoor_air_flow(f_oda: float, q_sup_dis_m3h: float)
```

(24): q_V;ODA;dis = f_ODA q_V;SUP;dis.

### `atd_coefficient`

```python
atd_coefficient(a_atd_cm2: float, c_d: float=0.6, dp_ref_pa: float=10.0, n: float=0.5, rho_ref: float=RHO_A_REF)
```

(26): C_ATD from the equivalent area.

### `vent_coefficient`

```python
vent_coefficient(a_vent_cm2: float, c_d: float=0.6, dp_ref_pa: float=10.0, n: float=0.5, rho_ref: float=RHO_A_REF)
```

(59): C_vent;i from the equivalent area.

### `combustion_air_flow`

```python
combustion_air_flow(f_op_comb: float, f_as: float, f_ff: float, p_h_fi_kw: float)
```

(35): q_V;comb = 3.6 f_op;comb f_as f_ff P_h;fi (f_ff in l/(s kW)).

### `sgn`

```python
sgn(x: float)
```

### `PassiveDuct`

Passive or hybrid duct (6.4.3.3).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `c_atd` | `float` | `Required` |
| `n_atd` | `float` | `B_DEFAULTS['n_ATD']` |
| `height_m` | `float` | `3.0` |
| `zone_height_m` | `float` | `3.0` |
| `levels_exchange_air` | `bool` | `False` |
| `cross_section_m2` | `float` | `0.01` |
| `zeta_cowl` | `float` | `0.0` |
| `c_cowl` | `float` | `0.0` |
| `cp_cowl_roof` | `float` | `B_DEFAULTS['Cp_cowl_roof']` |
| `d_c_cowl_height` | `float` | `0.0` |
| `duct_dp_pa` | `float` | `0.0` |
| `duct_q_ref_m3h` | `float` | `100.0` |

**Public methods**

- `h_stack(self)` — (B.1)/(B.2): useful height for the stack effect.

### `passive_duct_flow`

```python
passive_duct_flow(pdu: PassiveDuct, p_z_ref: float, u_site: float, t_e_c: float, t_z_c: float, rho_ref: float=RHO_A_REF)
```

(30): flow through the passive duct for a given reference pressure (positive in).

### `WindowData`

A window for the airing calculation (Table 7).

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `max_area_m2` | `float` | `Required` |
| `height_m` | `float` | `1.5` |
| `free_area_height_m` | `float` | `1.0` |
| `orientation_deg` | `float` | `0.0` |
| `tilt_deg` | `float` | `90.0` |
| `opening_ratio` | `float` | `1.0` |
| `facade` | `str` | `'windward'` |
| `cp` | `Optional[float]` | `None` |

### `ZoneAirflow`

A ventilation zone (6.4.3.1) with its air flow paths.

**Declared fields**

| Field | Type | Default |
| --- | --- | --- |
| `height_m` | `float` | `3.0` |
| `facade_area_m2` | `float` | `100.0` |
| `roof_area_m2` | `float` | `0.0` |
| `q50_per_m2` | `float` | `0.0` |
| `a_lea_m2` | `float` | `1.0` |
| `n_lea` | `float` | `B_DEFAULTS['n_lea']` |
| `c_vent_total` | `float` | `0.0` |
| `n_vent` | `float` | `B_DEFAULTS['n_vent']` |
| `shield` | `str` | `'normal'` |
| `cross_ventilation` | `bool` | `False` |
| `roof_slope_deg` | `float` | `0.0` |
| `windows` | `Sequence[WindowData]` | `field(default_factory=tuple)` |
| `window_method` | `str` | `'wind_temperature'` |
| `c_d_w` | `float` | `B_DEFAULTS['C_D_w']` |
| `n_w` | `float` | `B_DEFAULTS['n_w']` |
| `n_w_div` | `int` | `B_DEFAULTS['n_w_div']` |
| `f_arg` | `float` | `B_DEFAULTS['f_arg']` |
| `d_cp` | `float` | `B_DEFAULTS['dCp']` |
| `u10_site_max` | `float` | `B_DEFAULTS['u10_site_max']` |
| `passive_duct` | `Optional[PassiveDuct]` | `None` |
| `altitude_m` | `float` | `0.0` |
| `c_rgh_site` | `float` | `1.0` |
| `c_top_site` | `float` | `1.0` |
| `c_rgh_10_site` | `float` | `1.0` |
| `c_top_10_site` | `float` | `1.0` |
| `c_rgh_met` | `float` | `1.0` |
| `c_top_met` | `float` | `1.0` |

**Public methods**

- `c_lea(self)` — (B.4): leakage coefficient of the zone.
- `window_stack_height(self)` — (44): useful height for the stack effect for airing.
- `cross_window_area(self)` — (49)-(52): equivalent window area for cross ventilation.
- `solve(self, t_e_c: float, t_z_c: float, u10: float=0.0, q_sup_dis: float=0.0, q_eta_dis: float=0.0, q_oda_req: float=0.0, windows_open: bool=True, combustion_flow: float=0.0, tol: float=1e-09)` — Air flow rates of the zone for one state of operation (6.4.1).

### `method2_totals`

```python
method2_totals(q_tot_in_m3h: float, q_tot_out_m3h: float)
```

Method 2 (clause 7): the national statistical approach only delivers the totals.

### `ahu_inputs`

```python
ahu_inputs(zone_result: dict, q_oda_req_m3h: Optional[float]=None, theta_sup_req_c: Optional[float]=None)
```

Mechanical outputs as input of the EN 16798-5-1 AHU model
(:class:`AHUStepInputs`: required supply / extract flow, outdoor air, LOAD_COMP temperature).

## `pybuildingenergy.global_inputs`

[Source code](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/src/pybuildingenergy/global_inputs.py)
