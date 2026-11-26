# Configuration fields

These field references are maintained in the library repository. They describe accepted keys, defaults, units, dependencies and examples. Their metadata records the library version against which each was prepared; check the current implementation where it differs.

## Air handling unit (AHU) configuration reference - sensible EN 16798-5-1 model

[Original JSON reference](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/docs/ahu_system_configuration_reference.json)

```json
{
  "meta": {
    "library": "pybuildingenergy",
    "version": "2.0.3",
    "topic": "Air handling unit (AHU) configuration reference - sensible EN 16798-5-1 model",
    "derived_from": [
      "src/pybuildingenergy/source/ventilation_16798_5_1.py (SensibleAHUConfig, sensible_ahu_config_from_dict, calculate_sensible_ahu_step)",
      "src/pybuildingenergy/source/ventilation.py (_resolve_component_streams, resolve_ventilation_boundary)",
      "src/pybuildingenergy/source/utils.py (component profile resolution, AHU diagnostic columns)",
      "docs/ventilation_ahu_audit.html (implementation audit shipped with the repository)"
    ],
    "reference_standards": {
      "chain": "ISO 52016-1 (zone heat balance) -> EN 16798-7 (required zone airflow) -> EN 16798-5-1 (AHU and system energy)",
      "EN_16798_5_1": {
        "title": "Energy performance of buildings - Ventilation for buildings - Part 5-1: Calculation methods for energy requirements of ventilation and air conditioning systems (Methods M5-6, M5-8, M6-5, M6-8, M7-5, M7-8) - Method 1: Distribution and generation",
        "role": "Thermodynamic AHU calculation: sensible heat recovery, frost limit, bypass, coils, fans and fan heat.",
        "clauses_cited_in_code_and_audit": [
          "Table B.2 (supply-temperature controller strategies: fixed, outdoor-compensated, load-compensated)",
          "formula (46) (direct frost protection by effectiveness reduction)",
          "formula (77) (heat-recovery bookkeeping, valid only for balanced flow, no recirculation, no ODA preheating, frost correction inactive)"
        ],
        "not_implemented": "formulas (47b)-(49) (indirect frost treatment)"
      },
      "ISO_52016_1": {
        "role": "Zone coupling: the AHU supply enters the zone balance as one additive stream of the affine ventilation boundary, section 6.5.10, with H_k = rho_air * cp_air * q_supply and source temperature = delivered supply temperature."
      },
      "EN_16798_7": {
        "role": "Upstream source of the required airflow (the AHU receives the required flow; the legacy ventilation_type values temp_wind / occupancy / custom implement EN 16798-7 style airflow calculations)."
      },
      "reference_implementation": "Fan part-load pressure and efficiency relations follow the EPB Center EN 16798-5-1 reference implementation/spreadsheet (acknowledged in the module docstring).",
      "important_caveats": [
        "The module evaluates and demonstrates the calculation approach for a sensible, balanced-airflow subset. It does not replace the standard, which must be consulted alongside it.",
        "supply_temperature_mode 'extract_compensated' is NOT one of the controller modes of Table B.2: it is a generic piecewise-linear extension.",
        "Defaults for fan efficiencies (0.72 / 0.78), fan heat fractions (0.90) and frost limit (-5 degC) are placeholders for product/design data."
      ]
    },
    "not_included": [
      "Latent cooling / dehumidification, humidity recovery, humidification (the model is sensible only)",
      "Recirculation",
      "Airflow leakage, AHU casing and duct losses",
      "Ground preheating (earth-to-air heat exchangers)",
      "Unbalanced supply/extract flow (rejected with an error)",
      "Multi-zone air distribution and detailed VAV control (one AHU component serves the zone it is configured in)",
      "Indirect frost treatment and explicit defrost equipment (preheater, recirculation defrost)",
      "Altitude-corrected air density: rho = 1.204 kg/m3, cp = 1006 J/(kg K), rho*cp = 1211.224 J/(m3 K)"
    ],
    "three_levels_of_ventilation_modelling": {
      "simple_default": "legacy ventilation_type values or 'constant_ach' components: outdoor-air stream, no AHU calculation.",
      "prescribed": "'prescribed' component: you supply H_k and the supply temperature (computed elsewhere).",
      "detailed_ahu": "'mechanical_supply' component: this reference."
    },
    "related_but_different": {
      "VentilationSystemCalculator": "source/ventilation_16798_5_7.py - simple bilancio with heat-recovery efficiency and fans; no coils, no supply-temperature control, not coupled to the ISO 52016 solver.",
      "ahu_modelica.py": "untracked, psychrometric (humidity) prototype needing an EPW reader; not part of the packaged AHU model."
    }
  },
  "where_to_put_it": {
    "single_zone": "building_parameters.ventilation.components  (list)",
    "multizone": "zones[i].ventilation.components  (per zone); if a zone has none, the global building_parameters.ventilation.components list is used",
    "rules": [
      "Each component needs a unique, non-empty 'name'; duplicates raise ValueError.",
      "When a 'components' list is present it REPLACES the legacy scalar ventilation_type path for that zone: add a 'constant_ach' component if you also want infiltration.",
      "Components without a 'profile' key run at 1.0 (always on), so infiltration stays active when the AHU schedule is off.",
      "constant_ach needs a positive zone volume: building.zone_volume_m3 (aliases zone_volume, volume) in single zone; zone volume keys in multizone."
    ],
    "component_types": {
      "mechanical_supply": "the AHU (this file)",
      "constant_ach": {
        "keys": {
          "air_changes_per_hour": "required [1/h]",
          "source_temperature": "'outdoor' (default) or a number [degC]"
        },
        "meaning": "infiltration / natural ventilation"
      },
      "prescribed": {
        "keys": {
          "heat_transfer_coefficient_w_k": "required [W/K]",
          "source_temperature_c": "required [degC]",
          "category": "optional, default 'supply'"
        },
        "meaning": "externally computed supply stream"
      }
    }
  },
  "mechanical_supply_component": {
    "required": {
      "name": {
        "type": "string"
      },
      "ventilation_type": {
        "type": "string",
        "value": "mechanical_supply"
      },
      "supply_flow_m3_h": {
        "type": "number",
        "unit": "m3/h",
        "description": "Design/required balanced airflow."
      },
      "sensible_heat_recovery_efficiency": {
        "type": "number",
        "range": [
          0,
          1
        ],
        "description": "Sensible temperature efficiency (0 = no heat recovery)."
      },
      "supply_temperature_setpoint_c": {
        "type": "number",
        "unit": "degC",
        "required_when": "supply_temperature_mode == 'fixed' (default mode); missing -> KeyError"
      }
    },
    "airflow": {
      "extract_flow_m3_h": {
        "type": "number",
        "unit": "m3/h",
        "default": "supply_flow_m3_h",
        "description": "Must equal the supply flow (relative difference > 1e-6 raises ValueError: unbalanced flow is out of scope)."
      }
    },
    "supply_temperature_control": {
      "supply_temperature_mode": {
        "type": "string",
        "default": "fixed",
        "allowed": [
          "fixed",
          "outdoor_compensated",
          "extract_compensated"
        ],
        "description": {
          "fixed": "Constant requested supply temperature (supply_temperature_setpoint_c).",
          "outdoor_compensated": "Piecewise-linear curve on the OUTDOOR temperature (Table B.2 strategy).",
          "extract_compensated": "Piecewise-linear curve on the EXTRACT (lagged zone air) temperature. Extension beyond Table B.2."
        },
        "note": "A 'scheduled' mode exists in the Python API (SupplyTemperatureControlMode.SCHEDULED + scheduled_setpoint_c) but is NOT reachable through the dict/JSON component: any other string raises ValueError."
      },
      "supply_temperature_points": {
        "type": "list[[reference_C, supply_C]]",
        "required_when": "compensated modes",
        "constraints": "at least 2 pairs; unique reference temperatures (sorted automatically); values outside the curve are clamped to the end points",
        "example": [
          [
            -10,
            21
          ],
          [
            15,
            18
          ]
        ]
      },
      "supply_temperature_minimum_c": {
        "type": "number|null",
        "default": null,
        "unit": "degC",
        "description": "Lower clamp of the requested setpoint (all modes)."
      },
      "supply_temperature_maximum_c": {
        "type": "number|null",
        "default": null,
        "unit": "degC",
        "description": "Upper clamp; minimum must be <= maximum."
      }
    },
    "heat_recovery": {
      "heat_recovery_control": {
        "type": "string",
        "default": "modulating_bypass",
        "allowed": [
          "modulating_bypass",
          "always_on"
        ],
        "description": {
          "modulating_bypass": "Mixes outdoor air with heat-recovery outlet air to track the supply setpoint; modulates continuously also in economizer conditions (outdoor warmer than extract).",
          "always_on": "No modulation: the recovery core always operates."
        }
      },
      "frost_control": {
        "type": "string",
        "default": "exhaust_limit",
        "allowed": [
          "exhaust_limit",
          "none"
        ],
        "description": {
          "exhaust_limit": "Reduces the effective efficiency so that the exhaust leaving the core stays at or above frost_exhaust_limit_c (direct approach, formula (46)).",
          "none": "No frost protection."
        }
      },
      "frost_exhaust_limit_c": {
        "type": "number",
        "default": -5.0,
        "unit": "degC"
      }
    },
    "coils": {
      "heating_coil_max_power_w": {
        "type": "number|null",
        "default": null,
        "unit": "W",
        "constraint": ">= 0",
        "description": "null = unlimited. Delivered power is capped; the shortfall is reported in required_heating_coil_power_w."
      },
      "cooling_coil_enabled": {
        "type": "boolean",
        "default": false,
        "description": "Accepts true/false, 1/0, yes/no, on/off (also as strings). When false the required cooling power is only REPORTED as unmet."
      },
      "cooling_coil_max_power_w": {
        "type": "number|null",
        "default": null,
        "unit": "W",
        "constraint": ">= 0",
        "description": "Ignored when the coil is disabled. Sensible cooling only."
      }
    },
    "fans": {
      "supply_fan_specific_power_w_per_m3_s": {
        "type": "number",
        "default": 0.0,
        "unit": "W/(m3/s)",
        "constraint": ">= 0",
        "description": "NOMINAL specific fan power at design flow (SFP). Default 0 = NO fan electricity and no fan heat."
      },
      "extract_fan_specific_power_w_per_m3_s": {
        "type": "number",
        "default": 0.0,
        "unit": "W/(m3/s)",
        "constraint": ">= 0"
      },
      "supply_fan_heat_fraction_to_air": {
        "type": "fraction",
        "default": 0.9,
        "description": "Share of the supply-fan power that heats the supply air (added after the coils; the coil target compensates for it)."
      },
      "extract_fan_heat_fraction_to_air": {
        "type": "fraction",
        "default": 0.9,
        "description": "Share of the extract-fan power that heats the extract air BEFORE the heat exchanger. Set 0 for a fan downstream of the heat recovery."
      },
      "fan_performance_model": {
        "type": "string",
        "default": "en16798_5_1",
        "allowed": [
          "en16798_5_1",
          "constant_sfp"
        ],
        "description": {
          "en16798_5_1": "Design pressure derived from nominal SFP and efficiency (unless given); part load: delta_p = delta_p_design * (q/q_design)^2 and efficiency = eta_ref * sqrt(q/q_ref).",
          "constant_sfp": "P = q * SFP at every flow."
        }
      },
      "supply_fan_design_pressure_pa": {
        "type": "number|null",
        "default": "SFP * nominal_efficiency",
        "unit": "Pa",
        "constraint": "> 0"
      },
      "extract_fan_design_pressure_pa": {
        "type": "number|null",
        "default": "SFP * nominal_efficiency",
        "unit": "Pa",
        "constraint": "> 0"
      },
      "supply_fan_nominal_efficiency": {
        "type": "number",
        "default": 0.72,
        "range": "(0, 1]"
      },
      "extract_fan_nominal_efficiency": {
        "type": "number",
        "default": 0.78,
        "range": "(0, 1]"
      },
      "supply_fan_reference_flow_m3_h": {
        "type": "number|null",
        "default": "design flow of the step",
        "unit": "m3/h",
        "constraint": "> 0",
        "description": "Product-data reference flow for the part-load efficiency correction."
      },
      "extract_fan_reference_flow_m3_h": {
        "type": "number|null",
        "default": "design flow of the step",
        "unit": "m3/h",
        "constraint": "> 0"
      },
      "supply_fan_reference_efficiency": {
        "type": "number|null",
        "default": "nominal efficiency",
        "range": "(0, 1]"
      },
      "extract_fan_reference_efficiency": {
        "type": "number|null",
        "default": "nominal efficiency",
        "range": "(0, 1]"
      }
    },
    "schedule": {
      "profile": {
        "type": "string|null",
        "default": null,
        "allowed": [
          "occupancy_profile",
          "appliances_profile",
          "lighting_profile",
          "heating_profile",
          "cooling_profile",
          "ventilation_profile"
        ],
        "description": "Name of the profile column giving the CONTINUOUS flow fraction in [0, 1] relative to the design flow (reduced fan speed, not ON/OFF duty cycle). Values outside [0, 1] raise ValueError. null = always 1.0."
      },
      "missing_profile_policy": {
        "type": "string",
        "default": "error",
        "allowed": [
          "error",
          "warn"
        ],
        "aliases": {
          "error": [
            "raise",
            "strict"
          ],
          "warn": [
            "warning",
            "use_default",
            "default",
            "fallback"
          ]
        },
        "description": "What to do when 'profile' names a column that is not available. For mechanical_supply the default is 'error' (a misspelt schedule would silently run the AHU at 100%); for the other component types the default is 'warn' (uses 1.0)."
      }
    }
  },
  "air_path_and_formulas": {
    "order": "outdoor air -> sensible heat recovery (frost-limited, modulating bypass) -> cooling coil -> heating coil -> supply fan heat -> supply stream. Extract: zone air -> extract fan heat -> heat-recovery exhaust side -> exhaust (frost check).",
    "extract_temperature": "PREVIOUS-timestep zone air-node temperature (not operative): explicit lag that avoids the T_zone -> T_extract -> T_supply -> T_zone algebraic loop.",
    "steps": [
      "requested supply setpoint from the controller (clamped by min/max)",
      "fan power and fan temperature rise: dT_fan = P_fan * heat_fraction / (rho*cp*q)",
      "T_extract_at_HR = T_extract + dT_extract_fan ; dT = T_extract_at_HR - T_outdoor",
      "frost: if T_EHA = T_extract_at_HR - eta*dT < limit then eta_eff = (T_extract_at_HR - limit) / dT (clamped to [0, eta])",
      "T_after_HR = T_outdoor + eta_eff*dT ; modulating bypass mixes outdoor air to reach T_target = T_setpoint - dT_supply_fan",
      "cooling coil = rho*cp*q*max(0, T_after_HR - T_target) (only delivered if enabled, capped by max power)",
      "heating coil = rho*cp*q*max(0, T_target - T_after_cooling) (capped by max power)",
      "T_supply = T_after_coils + dT_supply_fan"
    ],
    "zone_coupling": "H_k = 1211.224 * supply_flow_m3_h / 3600 [W/K], source temperature = delivered supply temperature; zero flow -> zero conductance."
  },
  "outputs": {
    "diagnostic_hourly_columns": {
      "naming": "single-zone: <prefix>_<component_name>; multizone: <prefix>_<component_name>_<zone_name>",
      "columns": {
        "Q_ahu_coil": "delivered heating-coil power [W], timestep average",
        "Q_ahu_coil_req": "required heating-coil power [W]",
        "Q_ahu_cool": "delivered sensible cooling-coil power [W]",
        "Q_ahu_cool_req": "required sensible cooling-coil power [W] (exposes unmet demand when the coil is disabled or capped)",
        "Q_ahu_hr": "heat-recovery power [W] (negative in economizer operation)",
        "P_ahu_fan": "total fan electric power [W]",
        "T_ahu_sup": "delivered supply temperature [degC]",
        "T_ahu_sup_req": "requested supply temperature [degC] (NaN when the AHU is off)",
        "q_sup_m3h": "actual supply flow [m3/h]",
        "q_ext_m3h": "actual extract flow [m3/h]",
        "ahu_bypass": "effective bypass fraction (frost + modulation), not a damper position",
        "ahu_frost": "frost protection active (0/1)"
      },
      "stream_columns_seen_in_single_zone_output": [
        "H_ve_<component>",
        "T_ve_source_<component>",
        "Q_ve_<component>"
      ],
      "energy_bookkeeping": "Coil energy is a SYSTEM-side diagnostic and is deliberately NOT added to the zone energy balance/Sankey (the zone ventilation term already uses the conditioned supply temperature: adding it would double count). Convert W to kWh yourself (multiply by the time step). P_ahu_fan is an electric load that can be added to E_site_el_load_kWh for the PV calculator."
    },
    "standalone_api": {
      "usage": [
        "from pybuildingenergy.source.ventilation_16798_5_1 import sensible_ahu_config_from_dict, calculate_sensible_ahu_step, AHUStepInputs",
        "cfg = sensible_ahu_config_from_dict(component_dict)",
        "out = calculate_sensible_ahu_step(cfg, AHUStepInputs(outdoor_temperature_c=..., extract_temperature_c=..., required_supply_flow_m3_h=..., required_extract_flow_m3_h=..., operation_fraction=1.0, flow_fraction=1.0))"
      ],
      "AHUStepInputs_extra": {
        "operation_fraction": "ON/OFF duty fraction [0, 1] (only in the standalone API; the solver fixes it at 1.0)",
        "flow_fraction": "continuous flow ratio [0, 1] (the solver maps the component profile to it)",
        "scheduled_setpoint_c": "only for the API-level 'scheduled' mode"
      },
      "AHUStepOutputs_fields": [
        "requested_supply_temperature_c",
        "actual_supply_temperature_c",
        "actual_supply_flow_m3_h",
        "actual_extract_flow_m3_h",
        "required_heating_coil_power_w",
        "actual_heating_coil_power_w",
        "required_cooling_coil_power_w",
        "actual_cooling_coil_power_w",
        "fan_electric_power_w",
        "heat_recovery_power_w",
        "bypass_fraction",
        "frost_protection_required"
      ]
    }
  },
  "example_configurations": {
    "ahu_fixed_supply_basic": {
      "description": "Balanced AHU 600 m3/h, 75% heat recovery, fixed 19 degC supply, no cooling.",
      "component": {
        "name": "ahu_supply",
        "ventilation_type": "mechanical_supply",
        "supply_flow_m3_h": 600.0,
        "sensible_heat_recovery_efficiency": 0.75,
        "supply_temperature_mode": "fixed",
        "supply_temperature_setpoint_c": 19.0,
        "supply_fan_specific_power_w_per_m3_s": 1200.0,
        "extract_fan_specific_power_w_per_m3_s": 900.0,
        "profile": "ventilation_profile"
      }
    },
    "ahu_outdoor_compensated_with_cooling_coil": {
      "description": "Weather-compensated supply (21 degC at -10 degC outdoor, 18 degC at 15 degC), capped coils, cooling coil enabled.",
      "component": {
        "name": "ahu_supply",
        "ventilation_type": "mechanical_supply",
        "supply_flow_m3_h": 600.0,
        "sensible_heat_recovery_efficiency": 0.75,
        "supply_temperature_mode": "outdoor_compensated",
        "supply_temperature_points": [
          [
            -10,
            21
          ],
          [
            15,
            18
          ]
        ],
        "supply_temperature_minimum_c": 16.0,
        "supply_temperature_maximum_c": 22.0,
        "heat_recovery_control": "modulating_bypass",
        "frost_control": "exhaust_limit",
        "frost_exhaust_limit_c": -3.0,
        "heating_coil_max_power_w": 4000.0,
        "cooling_coil_enabled": true,
        "cooling_coil_max_power_w": 3000.0,
        "supply_fan_specific_power_w_per_m3_s": 1200.0,
        "extract_fan_specific_power_w_per_m3_s": 900.0,
        "profile": "ventilation_profile"
      }
    },
    "ahu_extract_compensated": {
      "description": "Supply temperature reduced as the room warms (extension beyond EN 16798-5-1 Table B.2): 21 degC supply at 20 degC extract, 17 degC at 26 degC.",
      "component": {
        "name": "ahu_supply",
        "ventilation_type": "mechanical_supply",
        "supply_flow_m3_h": 800.0,
        "sensible_heat_recovery_efficiency": 0.7,
        "supply_temperature_mode": "extract_compensated",
        "supply_temperature_points": [
          [
            20,
            21
          ],
          [
            26,
            17
          ]
        ],
        "cooling_coil_enabled": true,
        "supply_fan_specific_power_w_per_m3_s": 1100.0,
        "extract_fan_specific_power_w_per_m3_s": 1000.0
      }
    },
    "ahu_with_manufacturer_fan_data": {
      "description": "Fans described by product data: design pressure, efficiencies and reference flow for the part-load correction; extract fan downstream of the heat recovery (no extract-fan heat).",
      "component": {
        "name": "ahu_supply",
        "ventilation_type": "mechanical_supply",
        "supply_flow_m3_h": 1000.0,
        "sensible_heat_recovery_efficiency": 0.8,
        "supply_temperature_setpoint_c": 20.0,
        "fan_performance_model": "en16798_5_1",
        "supply_fan_specific_power_w_per_m3_s": 1500.0,
        "extract_fan_specific_power_w_per_m3_s": 1300.0,
        "supply_fan_design_pressure_pa": 700.0,
        "extract_fan_design_pressure_pa": 600.0,
        "supply_fan_nominal_efficiency": 0.65,
        "extract_fan_nominal_efficiency": 0.65,
        "supply_fan_reference_flow_m3_h": 1000.0,
        "supply_fan_reference_efficiency": 0.65,
        "supply_fan_heat_fraction_to_air": 0.85,
        "extract_fan_heat_fraction_to_air": 0.0,
        "profile": "ventilation_profile"
      }
    },
    "ahu_simple_no_frost_no_bypass": {
      "description": "Simplest hardware: recovery always on, no frost control, constant-SFP fans, unlimited heating coil.",
      "component": {
        "name": "ahu_supply",
        "ventilation_type": "mechanical_supply",
        "supply_flow_m3_h": 400.0,
        "sensible_heat_recovery_efficiency": 0.6,
        "supply_temperature_setpoint_c": 18.0,
        "heat_recovery_control": "always_on",
        "frost_control": "none",
        "fan_performance_model": "constant_sfp",
        "supply_fan_specific_power_w_per_m3_s": 1000.0,
        "extract_fan_specific_power_w_per_m3_s": 1000.0
      }
    },
    "prescribed_supply_alternative": {
      "description": "When the supply condition is computed elsewhere: fixed conductance and supply temperature (no AHU physics).",
      "component": {
        "name": "external_ahu",
        "ventilation_type": "prescribed",
        "heat_transfer_coefficient_w_k": 200.0,
        "source_temperature_c": 19.0,
        "category": "supply"
      }
    },
    "single_zone_building_snippet": {
      "description": "Where the AHU sits in a single-zone building JSON, together with infiltration (always on).",
      "building": {
        "zone_volume_m3": 300.0
      },
      "building_parameters": {
        "ventilation": {
          "components": [
            {
              "name": "infiltration",
              "ventilation_type": "constant_ach",
              "air_changes_per_hour": 0.15,
              "source_temperature": "outdoor"
            },
            {
              "name": "ahu_supply",
              "ventilation_type": "mechanical_supply",
              "supply_flow_m3_h": 600.0,
              "sensible_heat_recovery_efficiency": 0.75,
              "supply_temperature_mode": "fixed",
              "supply_temperature_setpoint_c": 19.0,
              "supply_fan_specific_power_w_per_m3_s": 1200.0,
              "extract_fan_specific_power_w_per_m3_s": 900.0,
              "profile": "ventilation_profile"
            }
          ]
        }
      }
    },
    "multizone_zone_snippet": {
      "description": "Per-zone AHU in a multizone building JSON (zones[i].ventilation.components).",
      "zones": [
        {
          "name": "Soggiorno_Cucina",
          "net_floor_area": 58.4,
          "zone_volume_m3": 175.0,
          "ventilation": {
            "components": [
              {
                "name": "infiltration",
                "ventilation_type": "constant_ach",
                "air_changes_per_hour": 0.15
              },
              {
                "name": "ahu",
                "ventilation_type": "mechanical_supply",
                "supply_flow_m3_h": 350.0,
                "sensible_heat_recovery_efficiency": 0.75,
                "supply_temperature_setpoint_c": 19.0,
                "supply_fan_specific_power_w_per_m3_s": 1200.0,
                "extract_fan_specific_power_w_per_m3_s": 900.0,
                "profile": "ventilation_profile"
              }
            ]
          }
        }
      ]
    }
  }
}
```

## Distribution system inputs (EN 15316-3) configuration reference

[Original JSON reference](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/docs/distribution_system_configuration_reference.json)

```json
{
  "meta": {
    "library": "pybuildingenergy",
    "version": "2.0.3",
    "topic": "Distribution system inputs (EN 15316-3) configuration reference",
    "derived_from": [
      "src/pybuildingenergy/source/distribution_15316_3.py (DistributionSystemCalculator)",
      "src/pybuildingenergy/source/iso_15316_1.py (HeatingSystemCalculator, distribution block)",
      "examples/new_building_input_en.md"
    ],
    "architecture": [
      "Distribution sits between emission and generation: it receives the useful energy required downstream (Q_*_dis_out_kWh, normally the emission input Q_H_em_in_kWh) and returns the energy the generator must supply (Q_*_dis_in_kWh), the thermal losses and the pump auxiliary electricity.",
      "It can be configured on TWO levels. Level 1: flat keys inside the HVAC dict of HeatingSystemCalculator (heating only), in one of two modes chosen by 'distribution_calculation_mode' (simplified | analytical). Level 2: DistributionSystemCalculator, used standalone or fed to Level 1 through 'distribution_15316_3_config'; it handles heating, cooling and DHW.",
      "Energy balance per service: Q_in = Q_out + Q_losses - Q_aux_recovered_by_fluid (clipped at 0). For cooling the recoverable terms change sign."
    ],
    "notes": [
      "Every key is optional (cfg.get with a default).",
      "Most numeric inputs are silently clipped at 0 (max(value, 0)); only eei and *_fraction keys are clipped at [0, 1], and time_step_hours must be > 0.",
      "The water volumetric heat capacity is not identical everywhere: 1.15 kWh/(m3 K) in DistributionSystemCalculator, 1.163 in the fast path of HeatingSystemCalculator and c_w = 1.16 in its emission/simplified code."
    ]
  },
  "level_1_heating_system_distribution_keys": {
    "usage": "Keys of the flat HVAC dict passed to pybuildingenergy.HeatingSystemCalculator (they live next to the emission and generation keys).",
    "common": {
      "distribution_calculation_mode": {
        "type": "string",
        "default": "simplified",
        "allowed": [
          "simplified",
          "analytical"
        ],
        "aliases": {
          "analytical": [
            "analitico",
            "analitica"
          ],
          "simplified": [
            "semplice",
            "simplificato"
          ]
        },
        "description": "Any other value fails an assertion at construction time."
      },
      "distribution_operation_time": {
        "type": "number",
        "default": 1,
        "unit": "h",
        "description": "Operating hours per step (tH_dis_i_ON). In analytical flat mode it is also used as time_step_hours."
      },
      "heat_losses_recovered": {
        "type": "boolean",
        "default": true,
        "description": "false disables the recoverable share of the losses."
      },
      "recoverable_losses": {
        "type": "number",
        "default": 0.0,
        "unit": "kWh",
        "description": "System recoverable losses (QW_sys_ls_rbl_tz_i) subtracted from the emission demand before it enters the calculation."
      }
    },
    "simplified_mode": {
      "distribution_loss_coeff": {
        "type": "number",
        "default": 48,
        "unit": "W/K",
        "description": "Global loss coefficient: losses [kWh] = (T_mean_pipes - T_internal) * coeff / 1000 * operation_time. T_mean = (supply + return) / 2."
      },
      "distribution_aux_power": {
        "type": "number",
        "default": 30,
        "unit": "W",
        "description": "Pump electric power; auxiliary [kWh] = operation_time * power / 1000 * distribution_aux_recovery / 100."
      },
      "distribution_aux_recovery": {
        "type": "number",
        "default": 80,
        "unit": "%",
        "description": "Share of the auxiliary energy that reduces the generator input."
      },
      "distribution_loss_recovery": {
        "type": "number",
        "default": 90,
        "unit": "%",
        "description": "Share of the losses that is recovered in the heated space."
      },
      "simplified_approach": {
        "type": "number",
        "default": 80,
        "unit": "%",
        "description": "If exactly 0, no losses are treated as recoverable (any other value only acts as an on/off switch)."
      },
      "balance": "Q_dis_in = Q_em_in + losses - aux - recoverable_losses; flow V = Q_dis_in / (c_w * (supply - return) * operation_time)."
    },
    "analytical_mode": {
      "description": "Runs DistributionSystemCalculator step by step. The configuration comes from ONE of the two sources below.",
      "source_A_full_dict": {
        "key": "distribution_15316_3_config",
        "aliases": [
          "distribution_config"
        ],
        "type": "object",
        "description": "A complete DistributionSystemCalculator config (see level_2). When it is a dict it is used as is and all flat distribution_* keys below are ignored."
      },
      "source_B_flat_keys": {
        "_note": "Used only when no config dict is supplied: the code builds a single 'heating' pipe section from these keys. Nominal power = emission nominal_power; time step = distribution_operation_time; supply/return temperatures = the values of the current step; operation_mode is always 'demand'.",
        "distribution_length_m": {
          "type": "number",
          "default": 1.0,
          "unit": "m",
          "description": "Straight pipe length; also used as max_length_m for the pump head."
        },
        "distribution_equivalent_length_m": {
          "type": "number",
          "default": 0.0,
          "unit": "m"
        },
        "distribution_loss_coeff": {
          "type": "number",
          "default": 48,
          "unit": "W/(m K)",
          "description": "CAUTION: in analytical flat mode this same key becomes the linear thermal transmittance psi of the section (not W/K). With the default 1 m length the result equals the simplified W/K value; if you raise distribution_length_m keep or lower this value accordingly."
        },
        "distribution_ambient_temperature_C": {
          "type": "number",
          "default": 20.0,
          "unit": "degC"
        },
        "distribution_design_flow_m3_h": {
          "type": "number",
          "default": 0.0,
          "unit": "m3/h",
          "description": "0 = derive from nominal power and delta-T."
        },
        "distribution_design_deltaT_K": {
          "type": "number",
          "default": 10.0,
          "unit": "K"
        },
        "distribution_pump_control_code": {
          "type": "integer",
          "default": 4,
          "description": "See pump_control_constants."
        },
        "distribution_eei": {
          "type": "fraction",
          "default": 0.23
        },
        "distribution_hydraulic_correction_factor": {
          "type": "number",
          "default": 1.0
        },
        "distribution_aux_recovery_fraction": {
          "type": "fraction",
          "default": "distribution_aux_recovery / 100",
          "description": "recoverable_aux_fraction."
        },
        "distribution_pressure_loss_per_m_kPa": {
          "type": "number",
          "default": 0.1,
          "unit": "kPa/m"
        },
        "distribution_additional_pressure_kPa": {
          "type": "number",
          "default": 0.0,
          "unit": "kPa"
        },
        "distribution_resistance_ratio": {
          "type": "number",
          "default": 0.3
        },
        "distribution_design_delta_pressure_kPa": {
          "type": "number",
          "default": 0.0,
          "unit": "kPa"
        },
        "distribution_pump_selection_factor": {
          "type": "number",
          "default": 1.0
        },
        "distribution_pump_label_power_kW": {
          "type": "number",
          "default": 0.0,
          "unit": "kW"
        },
        "distribution_part_load_mode": {
          "type": "string",
          "default": "load",
          "allowed": [
            "load",
            "constant_when_on"
          ]
        },
        "heat_losses_recovered": "same key as in common; sets the section 'recoverable' flag"
      }
    },
    "output_keys_per_step": [
      "QH_dis_i_req(kWh)",
      "QH_dis_i_in(kWh)",
      "Q_w_dis_i_ls(kWh)",
      "Q_w_dis_i_aux(kWh)",
      "Q_w_dis_i_ls_rbl_H(kWh)",
      "V_H_dis(m3/h)",
      "θH_dis_flw(°C)",
      "θH_dis_ret(°C)"
    ]
  },
  "level_2_distribution_system_calculator": {
    "module": "pybuildingenergy.source.distribution_15316_3",
    "usage": "pybuildingenergy.DistributionSystemCalculator(config).run_timeseries(dataframe) -> DistributionSimulationResult(timeseries, summary, inputs)",
    "general": {
      "time_step_hours": {
        "type": "number",
        "default": 1.0,
        "unit": "h",
        "constraint": "> 0",
        "description": "Fallback when the input has neither time_step_hours/dt_h nor a DatetimeIndex."
      },
      "demand_unit": {
        "type": "string",
        "default": "kWh",
        "allowed": [
          "Wh",
          "kWh"
        ],
        "description": "Unit of the RAW demand columns (Q_H, Q_C, Q_W ...). Columns already named *_kWh are kWh."
      }
    },
    "service_blocks": {
      "_blocks": {
        "heating": "space heating (key 'heating')",
        "cooling": "water-based space cooling (key 'cooling')",
        "dhw": "domestic hot water (key 'dhw' or alias 'domestic_hot_water')"
      },
      "_note": "All three blocks share the same keys. A missing block is treated as an empty block (no pipes, no pump energy, zero losses).",
      "pipe_sections": {
        "type": "list[object]",
        "default": [],
        "description": "Pipe stretches, each with its own insulation and surrounding temperature.",
        "section_keys": {
          "length_m": {
            "type": "number",
            "default": 0.0,
            "unit": "m",
            "constraint": ">= 0"
          },
          "equivalent_length_m": {
            "type": "number",
            "default": 0.0,
            "unit": "m",
            "constraint": ">= 0",
            "description": "Equivalent length of fittings/valves."
          },
          "linear_thermal_transmittance_W_mK": {
            "type": "number",
            "default": 0.0,
            "unit": "W/(m K)",
            "aliases": [
              "psi_W_mK"
            ],
            "constraint": ">= 0",
            "description": "psi of the insulated pipe."
          },
          "ambient_temperature_C": {
            "type": "number",
            "default": 20.0,
            "unit": "degC",
            "description": "Temperature of the space crossed by the pipe (heated room, basement, outdoors ...)."
          },
          "recoverable": {
            "type": "boolean",
            "default": true,
            "description": "true = losses of this stretch are recoverable in the heated space (counted in Q_dis_th_rbl)."
          }
        }
      },
      "operation_mode": {
        "type": "string",
        "default": "demand",
        "allowed": [
          "demand",
          "continuous",
          "fixed_fraction:<0..1>"
        ],
        "description": {
          "demand": "Operating hours = time step whenever the demand > 0, else 0.",
          "continuous": "Always operating (all hours of the step).",
          "fixed_fraction:<x>": "Operating hours = time step * x, e.g. 'fixed_fraction:0.5'."
        }
      },
      "part_load_mode": {
        "type": "string",
        "default": "load",
        "allowed": [
          "load",
          "constant_when_on"
        ],
        "description": "'load': beta = q_out / hours / nominal_power clipped to [0, 1]. 'constant_when_on': beta = 1 whenever the system operates."
      },
      "temperatures": {
        "supply_temperature_C": {
          "type": "number",
          "default": 45.0,
          "unit": "degC",
          "used_in": [
            "heating",
            "cooling"
          ]
        },
        "return_temperature_C": {
          "type": "number",
          "default": 35.0,
          "unit": "degC",
          "used_in": [
            "heating",
            "cooling"
          ],
          "description": "Mean water temperature = (supply + return) / 2."
        },
        "dhw_temperature_C": {
          "type": "number",
          "default": 55.0,
          "unit": "degC",
          "aliases": [
            "hot_water_temperature_C"
          ],
          "used_in": [
            "dhw"
          ],
          "description": "Hot-water temperature; mean = dhw_temperature_C - dhw_return_deltaT_K / 2."
        },
        "dhw_return_deltaT_K": {
          "type": "number",
          "default": 5.0,
          "unit": "K",
          "used_in": [
            "dhw"
          ],
          "description": "Recirculation loop temperature drop."
        }
      },
      "sizing": {
        "nominal_power_kW": {
          "type": "number",
          "default": 0.0,
          "unit": "kW",
          "description": "Reference power for beta and for the design flow. 0 = the maximum hourly power found in the input data."
        },
        "design_flow_m3_h": {
          "type": "number",
          "default": 0.0,
          "unit": "m3/h",
          "description": "Design flow. 0 = nominal_power / (1.15 * design_deltaT_K)."
        },
        "design_deltaT_K": {
          "type": "number",
          "default": 10.0,
          "unit": "K",
          "constraint": "> 0"
        }
      },
      "pump_hydraulics": {
        "max_length_m": {
          "type": "number",
          "default": "sum(length_m + equivalent_length_m) of pipe_sections",
          "unit": "m",
          "description": "Hydraulic path length used for the pump head."
        },
        "pressure_loss_per_m_kPa": {
          "type": "number",
          "default": 0.1,
          "unit": "kPa/m"
        },
        "additional_pressure_kPa": {
          "type": "number",
          "default": 0.0,
          "unit": "kPa",
          "description": "Extra head (heat exchanger, valves, generator)."
        },
        "resistance_ratio": {
          "type": "number",
          "default": 0.3,
          "aliases": [
            "f_comp"
          ],
          "description": "Share of extra resistances (fittings) added to the pipe head."
        },
        "design_delta_pressure_kPa": {
          "type": "number",
          "default": 0.0,
          "unit": "kPa",
          "description": "If > 0 it replaces the head computed as (1 + resistance_ratio) * pressure_loss_per_m_kPa * max_length_m + additional_pressure_kPa."
        },
        "hydraulic_correction_factor": {
          "type": "number",
          "default": 1.0,
          "aliases": [
            "f_corr"
          ],
          "description": "Multiplies the hydraulic energy."
        }
      },
      "pump_electricity": {
        "pump_control_code": {
          "type": "integer",
          "default": 4,
          "aliases": [
            "control_code"
          ],
          "description": "Selects the constants cp1, cp2 (see pump_control_constants). Codes without their own constants use the code-4 ones."
        },
        "eei": {
          "type": "fraction",
          "default": 0.23,
          "description": "Energy Efficiency Index of the pump; scales the expenditure factor by eei / 0.25."
        },
        "pump_label_power_kW": {
          "type": "number",
          "default": 0.0,
          "unit": "kW",
          "description": "If > 0: pump efficiency factor f_e = label power / hydraulic design power."
        },
        "pump_selection_factor": {
          "type": "number",
          "default": 1.0,
          "description": "Used as f_e (min 1.0) when no label power is given and the hydraulic power is outside 1-2500 W."
        }
      },
      "recovery": {
        "recoverable_aux_fraction": {
          "type": "fraction",
          "default": 0.25,
          "aliases": [
            "f_aux_rbl"
          ],
          "description": "Share of the pump auxiliary energy recoverable as heat in the space; the remaining share is recovered by the fluid and reduces Q_in."
        }
      }
    },
    "pump_control_constants": {
      "formula": "epsilon = f_e * (cp1 + cp2 / beta) * eei / 0.25 ; W_hydr = P_hydr_des * beta * operating_hours * hydraulic_correction_factor ; W_aux = W_hydr * epsilon ; P_hydr_des [kW] = delta_p [kPa] * design_flow [m3/h] / 3600",
      "f_e_rule": "label power / P_hydr if pump_label_power_kW > 0; else (1.7 P + 17 (1 - exp(-0.3 P)))/P with P in W when 1 W < P < 2500 W; else max(pump_selection_factor, 1).",
      "no_pump_energy_when": "hydraulic power <= 0, i.e. no design flow or no head (no pipe_sections/max_length_m and no additional_pressure_kPa/design_delta_pressure_kPa).",
      "codes": {
        "heating": {
          "0": [
            0.25,
            0.75
          ],
          "3": [
            0.75,
            0.25
          ],
          "4": [
            0.9,
            0.1
          ],
          "other": [
            0.9,
            0.1
          ]
        },
        "cooling": {
          "0": [
            0.25,
            0.75
          ],
          "3": [
            0.85,
            0.15
          ],
          "4": [
            0.85,
            0.15
          ],
          "other": [
            0.85,
            0.15
          ]
        },
        "dhw": {
          "0": [
            0.25,
            0.94
          ],
          "3": [
            0.5,
            0.63
          ],
          "4": [
            0.5,
            0.63
          ],
          "other": [
            0.5,
            0.63
          ]
        }
      },
      "note": "The code does not label the control codes; only their (cp1, cp2) pairs are defined."
    },
    "losses_and_signs": [
      "Heating and DHW: loss per section [kWh] = psi * (length + equivalent length) * max(T_mean - T_ambient, 0) * operating_hours / 1000",
      "Cooling: the temperature difference is max(T_ambient - T_mean, 0)",
      "Cooling: recoverable thermal losses and recoverable/recovered auxiliary energy are reported with NEGATIVE sign"
    ],
    "timeseries_input": {
      "index": "DatetimeIndex recommended (time step inferred from the median spacing).",
      "heating_demand": {
        "columns_kWh": [
          "Q_H_kWh",
          "QH_kWh",
          "Q_H_em_in_kWh",
          "space_heating_kWh"
        ],
        "columns_raw_in_demand_unit": [
          "Q_H",
          "Q_h",
          "Heating_needs"
        ],
        "fallback": "positive part of Q_HC"
      },
      "cooling_demand": {
        "columns_kWh": [
          "Q_C_kWh",
          "QC_kWh",
          "Q_C_em_in_kWh",
          "space_cooling_kWh"
        ],
        "columns_raw_in_demand_unit": [
          "Q_C",
          "Cooling_needs"
        ],
        "fallback": "negative part of Q_HC"
      },
      "dhw_demand": {
        "columns_kWh": [
          "Q_W_kWh",
          "QW_kWh",
          "Q_DHW_kWh",
          "DHW_kWh",
          "dhw_kWh"
        ],
        "columns_raw_in_demand_unit": [
          "Q_W",
          "Q_DHW"
        ],
        "fallback": 0.0
      },
      "optional_time_step": [
        "time_step_hours",
        "dt_h"
      ],
      "optional_temperature_overrides": {
        "description": "Per-row values replacing the constant temperatures of the service block.",
        "heating": [
          "theta_H_dis_supply_C",
          "T_H_supply_C",
          "theta_H_dis_return_C",
          "T_H_return_C"
        ],
        "cooling": [
          "theta_C_dis_supply_C",
          "T_C_supply_C",
          "theta_C_dis_return_C",
          "T_C_return_C"
        ],
        "dhw": [
          "theta_W_dis_hot_C",
          "T_W_supply_C",
          "dhw_temperature_C"
        ]
      },
      "note": "Chaining: pass the emission output column 'Q_H_em_in_kWh' (EmissionSystemCalculator.timeseries) as the heating demand."
    },
    "output_timeseries_columns_per_service": [
      "theta_{H|C|W}_dis_mean_C",
      "Q_{H|C|W}_dis_out_kWh",
      "Q_{H|C|W}_dis_ls_kWh",
      "Q_{H|C|W}_dis_th_rbl_kWh",
      "W_{H|C|W}_dis_hydr_kWh",
      "W_{H|C|W}_dis_aux_kWh",
      "Q_{H|C|W}_dis_aux_rbl_kWh",
      "Q_{H|C|W}_dis_aux_rvd_kWh",
      "Q_{H|C|W}_dis_rbl_kWh",
      "Q_{H|C|W}_dis_in_kWh",
      "beta_{H|C|W}_dis",
      "epsilon_{H|C|W}_dis",
      "P_{H|C|W}_hydr_des_kW",
      "delta_p_{H|C|W}_des_kPa",
      "V_{H|C|W}_des_m3_h",
      "t_{H|C|W}_dis_op_h"
    ],
    "summary_keys": {
      "per_service (prefix H, C, W)": [
        "Q?_dis_out_kWh",
        "Q?_dis_ls_kWh",
        "Q?_dis_th_rbl_kWh",
        "W?_dis_aux_kWh",
        "Q?_dis_aux_rbl_kWh",
        "Q?_dis_aux_rvd_kWh",
        "Q?_dis_rbl_kWh",
        "Q?_dis_in_kWh",
        "e_?_dis_an",
        "beta_?_dis_mean",
        "epsilon_?_dis_mean",
        "t_?_dis_op_h"
      ],
      "totals": [
        "Q_dis_ls_kWh",
        "W_dis_aux_kWh",
        "Q_dis_rbl_kWh"
      ]
    }
  },
  "example_configurations": {
    "simplified_default": {
      "description": "Level 1 simplified distribution: 48 W/K global coefficient, 30 W pump, 90% of the losses recovered.",
      "hvac_distribution_keys": {
        "distribution_calculation_mode": "simplified",
        "heat_losses_recovered": true,
        "distribution_loss_recovery": 90,
        "simplified_approach": 80,
        "distribution_aux_recovery": 80,
        "distribution_aux_power": 30,
        "distribution_loss_coeff": 48,
        "distribution_operation_time": 1
      }
    },
    "analytical_flat_keys": {
      "description": "Level 1 analytical mode built from flat keys: one 25 m pipe (psi 0.25 W/mK) running in a 15 degC unheated space.",
      "hvac_distribution_keys": {
        "distribution_calculation_mode": "analytical",
        "heat_losses_recovered": false,
        "distribution_operation_time": 1,
        "distribution_length_m": 25.0,
        "distribution_equivalent_length_m": 5.0,
        "distribution_loss_coeff": 0.25,
        "distribution_ambient_temperature_C": 15.0,
        "distribution_design_deltaT_K": 8.0,
        "distribution_pump_control_code": 4,
        "distribution_eei": 0.2,
        "distribution_pressure_loss_per_m_kPa": 0.1,
        "distribution_additional_pressure_kPa": 15.0,
        "distribution_aux_recovery_fraction": 0.25
      }
    },
    "analytical_detailed_dict": {
      "description": "Level 1 analytical mode with a full DistributionSystemCalculator dict (two pipe sections: risers in heated space + basement run).",
      "hvac_distribution_keys": {
        "distribution_calculation_mode": "analytical",
        "distribution_15316_3_config": {
          "time_step_hours": 1.0,
          "demand_unit": "kWh",
          "heating": {
            "operation_mode": "demand",
            "nominal_power_kW": 8.0,
            "design_flow_m3_h": 0.7,
            "design_deltaT_K": 10.0,
            "pipe_sections": [
              {
                "length_m": 18.0,
                "equivalent_length_m": 4.0,
                "linear_thermal_transmittance_W_mK": 0.2,
                "ambient_temperature_C": 20.0,
                "recoverable": true
              },
              {
                "length_m": 12.0,
                "equivalent_length_m": 2.0,
                "linear_thermal_transmittance_W_mK": 0.3,
                "ambient_temperature_C": 10.0,
                "recoverable": false
              }
            ],
            "pump_control_code": 4,
            "eei": 0.23,
            "additional_pressure_kPa": 10.0,
            "recoverable_aux_fraction": 0.25
          }
        }
      }
    },
    "standalone_heating_cooling_dhw": {
      "description": "DistributionSystemCalculator on its own for a residential building with heating, chilled-water cooling and a DHW recirculation loop.",
      "distribution_system_config": {
        "time_step_hours": 1.0,
        "demand_unit": "kWh",
        "heating": {
          "operation_mode": "demand",
          "nominal_power_kW": 8.0,
          "design_deltaT_K": 10.0,
          "supply_temperature_C": 40.0,
          "return_temperature_C": 30.0,
          "pipe_sections": [
            {
              "length_m": 30.0,
              "equivalent_length_m": 6.0,
              "linear_thermal_transmittance_W_mK": 0.25,
              "ambient_temperature_C": 18.0,
              "recoverable": true
            }
          ],
          "pump_control_code": 4,
          "eei": 0.23
        },
        "cooling": {
          "operation_mode": "demand",
          "nominal_power_kW": 6.0,
          "design_deltaT_K": 5.0,
          "supply_temperature_C": 7.0,
          "return_temperature_C": 12.0,
          "pipe_sections": [
            {
              "length_m": 30.0,
              "equivalent_length_m": 6.0,
              "linear_thermal_transmittance_W_mK": 0.2,
              "ambient_temperature_C": 26.0,
              "recoverable": true
            }
          ],
          "pump_control_code": 4,
          "eei": 0.23
        },
        "dhw": {
          "operation_mode": "continuous",
          "nominal_power_kW": 3.0,
          "design_deltaT_K": 10.0,
          "dhw_temperature_C": 55.0,
          "dhw_return_deltaT_K": 5.0,
          "pipe_sections": [
            {
              "length_m": 40.0,
              "equivalent_length_m": 8.0,
              "linear_thermal_transmittance_W_mK": 0.2,
              "ambient_temperature_C": 20.0,
              "recoverable": true
            }
          ],
          "pump_control_code": 0,
          "eei": 0.23
        }
      }
    },
    "pump_with_label_power_and_fixed_head": {
      "description": "Heating circuit where the pump label power and the design head are known (both override the estimated values).",
      "distribution_system_config": {
        "heating": {
          "nominal_power_kW": 12.0,
          "design_flow_m3_h": 1.0,
          "design_delta_pressure_kPa": 25.0,
          "pump_label_power_kW": 0.045,
          "eei": 0.2,
          "pump_control_code": 3,
          "part_load_mode": "load",
          "pipe_sections": [
            {
              "length_m": 40.0,
              "equivalent_length_m": 10.0,
              "linear_thermal_transmittance_W_mK": 0.22,
              "ambient_temperature_C": 18.0,
              "recoverable": true
            }
          ]
        }
      }
    },
    "continuous_operation_uninsulated_basement": {
      "description": "Worst case: pump always on (continuous), pipes crossing an unheated basement, losses not recoverable.",
      "distribution_system_config": {
        "heating": {
          "operation_mode": "continuous",
          "nominal_power_kW": 8.0,
          "supply_temperature_C": 60.0,
          "return_temperature_C": 45.0,
          "pipe_sections": [
            {
              "length_m": 35.0,
              "equivalent_length_m": 5.0,
              "linear_thermal_transmittance_W_mK": 0.6,
              "ambient_temperature_C": 8.0,
              "recoverable": false
            }
          ],
          "pump_control_code": 0
        }
      }
    }
  }
}
```

## Space emission systems (terminal units) configuration reference

[Original JSON reference](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/docs/emission_system_configuration_reference.json)

```json
{
  "meta": {
    "library": "pybuildingenergy",
    "version": "2.0.3",
    "topic": "Space emission systems (terminal units) configuration reference",
    "derived_from": [
      "src/pybuildingenergy/source/iso_15316_1.py (HeatingSystemCalculator, emission block)",
      "src/pybuildingenergy/source/emission_15316_2.py (EmissionSystemCalculator, EN 15316-2)",
      "src/pybuildingenergy/global_inputs.py (TB14 emitter table)",
      "src/pybuildingenergy/source/check_input.py (check_heating_system_inputs)",
      "examples/new_building_input_en.md, examples/heat_pump_15316_4_2_example.py"
    ],
    "architecture": [
      "Emission is configured on TWO levels that cooperate.",
      "Level 1 - 'HeatingSystemCalculator' emission keys (flat keys of the HVAC input dict): choose the terminal TYPE (Radiator / Floor heating / Fan coil via the TB14 table), the hydraulic circuit topology (C.2-C.5), the flow-temperature control and the hydraulic limits. Heating only.",
      "Level 2 - 'EmissionSystemCalculator' (EN 15316-2:2017, hourly): does not know terminal names; it is parametric (equivalent temperature effects in K, embedded-emitter losses, fan/control electricity). Heating AND cooling. It can run standalone or be plugged into Level 1 with emission_calculation_mode='en15316-2' + emission_15316_2_config.",
      "In 'simplified' mode losses come from emission_efficiency and auxiliars_power. In 'en15316-2' mode losses/auxiliaries come from the K-based EN 15316-2 result, while emitter_type/TB14 still drive the hydraulics (nominal delta-T, exponent, nominal flow).",
      "Downstream link: Q_H_em_in_kWh / QH_em_i_in is the demand passed to distribution (EN 15316-3); W_*_em_aux_kWh is an electric load that can be added to E_site_el_load_kWh for the PV calculator (see pv_system_configuration_reference.json)."
    ],
    "notes": [
      "Every key is optional (cfg.get with a default) unless marked required.",
      "The K contributions are signed as in EN 15316-2 (Table B.11): no lower bound is enforced on them. Only fan_power_W/control_power_W/fan_count/control_count are clipped at 0 and convective_fraction at [0, 1]. Negative values are expected for room_automation_K and for all cooling K contributions."
    ]
  },
  "emitter_types": {
    "_source": "TB14 default table (pybuildingenergy.global_inputs.TB14). Passing a DataFrame under the key 'TB14' replaces it: emitter_type then accepts exactly the index labels of that table.",
    "_table_columns": {
      "Emitters_nominale_deltaTeta_air_C": "Nominal emitter-to-air temperature difference (K). Note: 'nominale' is the spelling used in the code.",
      "Emitters_exponent_n": "Emission exponent n: delta-T_air_eff = delta-T_air * (Phi_eff / Phi_nominal)^(1/n)",
      "Emitters_nominal_deltaTeta_Water_C": "Nominal water supply-return difference (K). Nominal flow V_nom [m3/h] = nominal_power[kW] / (delta-T_water * 1.16)"
    },
    "types": {
      "Radiator": {
        "Emitters_nominale_deltaTeta_air_C": 50,
        "Emitters_exponent_n": 1.3,
        "Emitters_nominal_deltaTeta_Water_C": 20,
        "meaning": "Convective/radiative wall radiator: high water-to-air difference, strongly non-linear emission."
      },
      "Floor heating": {
        "Emitters_nominale_deltaTeta_air_C": 15,
        "Emitters_exponent_n": 1.1,
        "Emitters_nominal_deltaTeta_Water_C": 5,
        "meaning": "Radiant floor: low supply temperature, small delta-T, near-linear emission."
      },
      "Fan coil": {
        "Emitters_nominale_deltaTeta_air_C": 25,
        "Emitters_exponent_n": 1.0,
        "Emitters_nominal_deltaTeta_Water_C": 10,
        "meaning": "Forced-convection terminal: fast response, electric fan auxiliaries (set auxiliars_power / fan_power_W)."
      }
    },
    "unknown_type_handling": "check_heating_system_inputs() replaces an emitter_type that is not in the TB14 index with the first row of the table and reports a message. HeatingSystemCalculator itself raises KeyError on an unknown label."
  },
  "level_1_heating_system_emission_keys": {
    "usage": "pybuildingenergy.HeatingSystemCalculator(hvac_dict).compute_step(QH_kWh, T_internal_C, T_external_C); validate first with pybuildingenergy.check_heating_system_inputs(hvac_dict). These keys sit in the same flat dict as the distribution and generation keys.",
    "keys": {
      "emitter_type": {
        "type": "string",
        "default": "Floor heating",
        "allowed": [
          "Radiator",
          "Floor heating",
          "Fan coil",
          "(any index label of a custom TB14)"
        ]
      },
      "nominal_power": {
        "type": "number",
        "default": 8,
        "unit": "kW",
        "description": "Nominal emission power of the terminal(s). Keep coherent with emission_15316_2_config.heating.nominal_power_kW."
      },
      "emission_efficiency": {
        "type": "number",
        "default": 90,
        "unit": "%",
        "used_when": "emission_calculation_mode == 'simplified'",
        "description": "Losses = Q_out * (100 - eff) / eff."
      },
      "auxiliars_power": {
        "type": "number",
        "default": 0,
        "unit": "W",
        "used_when": "simplified",
        "description": "Terminal electric power (fans, actuators). IMPORTANT: in 'simplified' mode it only reduces the heat input by the recovered share (ON time * load factor * P / 1000 * auxiliary_recovery_factor); the electricity itself is NOT reported (W_H_em_aux(kWh) is always 0). To obtain terminal electricity use emission_calculation_mode='en15316-2' with fan_power_W/fan_count/control_power_W/control_count."
      },
      "auxiliary_recovery_factor": {
        "type": "number",
        "default": 100,
        "unit": "%",
        "used_when": "simplified",
        "description": "Share of the auxiliary electricity that is recovered as heat (subtracted from the emission input)."
      },
      "emission_operation_time": {
        "type": "number",
        "default": 1,
        "unit": "h",
        "description": "Operating hours per step."
      },
      "mixing_valve": {
        "type": "boolean",
        "default": true,
        "description": "true: the minimum emitter supply temperature is raised by mixing_valve_delta and the distribution/emission side follows the emitter supply temperature (mixed secondary circuit); false: no offset, the circuit follows the node (primary) supply temperature."
      },
      "mixing_valve_delta": {
        "type": "number",
        "default": 2,
        "unit": "K",
        "used_when": "mixing_valve == true",
        "description": "Temperature offset added to the minimum emitter supply temperature."
      },
      "selected_emm_cont_circuit": {
        "type": "integer",
        "default": 0,
        "allowed": [
          0,
          1,
          2,
          3
        ],
        "description": "Hydraulic behaviour of the emission circuit (EN 15316-1 annex circuit types). Any other value raises ValueError.",
        "values": {
          "0": "C.2 - CONSTANT mass flow rate and VARIABLE temperature; supply/return derived from the power balance.",
          "1": "C.3 - VARYING mass flow, CONSTANT emitter temperature; return temperature limited, flow adapts to meet the power. Reads: Max flow temperature, Max delta-T flow/return, Desired return temperature.",
          "2": "C.4 - INTERMITTENT flow (ON-OFF control): evaluates the ON-power and a duty cycle to meet the hourly energy. Reads: Desired load factor with ON-OFF.",
          "3": "C.5 - CONSTANT mass flow with VARIABLE heat exchange (bypass behaviour). Reads: Minimum flow temperature, Desired load factor."
        }
      },
      "flow_temp_control_type": {
        "type": "string",
        "default": "Type 1 - Based on demand",
        "allowed": [
          "Type 1 - Based on demand",
          "Type 2 - Based on outdoor temperature",
          "Type 3 - Constant temperature"
        ],
        "description": {
          "Type 1 - Based on demand": "Supply temperature = minimum required by the current emission demand.",
          "Type 2 - Based on outdoor temperature": "Weather-compensated curve from outdoor_temp_data (interpolated between min/max outdoor and min/max supply).",
          "Type 3 - Constant temperature": "Constant supply = constant_flow_temp[0]."
        },
        "note": "Any other string silently behaves like Type 2."
      },
      "constant_flow_temp": {
        "type": "list[number]",
        "default": [
          42
        ],
        "unit": "degC",
        "used_when": "flow_temp_control_type == 'Type 3 - Constant temperature'",
        "description": "Only the first element is used."
      },
      "heat_emission_data": {
        "type": "DataFrame",
        "default": "see defaults",
        "description": "Hydraulic limits/setpoints of the emission circuit. The code reads each cell as .loc[row_label, column_label], so both the labels below are required.",
        "cells": [
          {
            "row": "Max flow temperature HZ1",
            "column": "θH_em_flw_max_sahz_i",
            "default": 45,
            "unit": "degC"
          },
          {
            "row": "Max Δθ flow / return HZ1",
            "column": "ΔθH_em_w_max_sahz_i",
            "default": 8,
            "unit": "K"
          },
          {
            "row": "Desired return temperature HZ1",
            "column": "θH_em_ret_req_sahz_i",
            "default": 20,
            "unit": "degC"
          },
          {
            "row": "Desired load factor with ON-OFF for HZ1",
            "column": "βH_em_req_sahz_i",
            "default": 80,
            "unit": "%"
          },
          {
            "row": "Minimum flow temperature for HZ1",
            "column": "θH_em_flw_min_tz_i",
            "default": 28,
            "unit": "degC"
          }
        ]
      },
      "outdoor_temp_data": {
        "type": "DataFrame",
        "default": "see defaults",
        "used_when": "flow_temp_control_type is Type 2 (or unrecognised)",
        "description": "Weather-compensation curve of the secondary supply temperature.",
        "cells": [
          {
            "row": "Minimum outdoor temperature",
            "column": "θext_min_sahz_i",
            "default": -10,
            "unit": "degC"
          },
          {
            "row": "Maximum outdoor temperature",
            "column": "θext_max_sahz_i",
            "default": 16,
            "unit": "degC"
          },
          {
            "row": "Maximum flow temperature",
            "column": "θem_flw_max_sahz_i",
            "default": 45,
            "unit": "degC"
          },
          {
            "row": "Minimum flow temperature",
            "column": "θem_flw_min_sahz_i",
            "default": 28,
            "unit": "degC"
          }
        ]
      },
      "emission_calculation_mode": {
        "type": "string",
        "default": "simplified",
        "allowed": [
          "simplified",
          "en15316-2"
        ],
        "aliases_for_en15316-2": [
          "iso_15316_2",
          "15316_2",
          "en15316_2"
        ],
        "description": "Any value that is not one of the en15316-2 aliases falls back to 'simplified'."
      },
      "emission_time_step_hours": {
        "type": "number",
        "default": "emission_operation_time",
        "unit": "h",
        "used_when": "en15316-2"
      },
      "emission_15316_2_config": {
        "type": "object",
        "aliases": [
          "emission_config"
        ],
        "used_when": "en15316-2",
        "description": "Configuration of EmissionSystemCalculator, see level_2."
      },
      "TB14": {
        "type": "DataFrame",
        "default": "global TB14",
        "description": "Custom terminal table (same three columns as the default)."
      }
    },
    "output_keys_per_step": [
      "QH_em_i_in(kWh)",
      "QH_em_ls(kWh)",
      "W_H_em_aux(kWh)",
      "ΦH_em_eff(kW)",
      "V_H_em_eff(m3/h)",
      "βH_em(-)",
      "θH_em_flow(°C)",
      "θH_em_ret(°C)",
      "θH_em_flw_min_req(°C)",
      "emission_calculation_mode"
    ],
    "verified_combinations": "All 3 emitter types x 4 circuits (0-3) x 3 flow_temp_control_types = 36 combinations execute without error."
  },
  "level_2_emission_system_calculator": {
    "module": "pybuildingenergy.source.emission_15316_2",
    "usage": "pybuildingenergy.EmissionSystemCalculator(config).run_timeseries(dataframe) -> EmissionSimulationResult(timeseries, summary, inputs)",
    "general": {
      "time_step_hours": {
        "type": "number",
        "default": 1.0,
        "unit": "h",
        "constraint": "> 0"
      },
      "demand_unit": {
        "type": "string",
        "default": "kWh",
        "allowed": [
          "Wh",
          "kWh"
        ],
        "description": "Unit of the raw Q_H/Q_C columns (columns already named *_kWh are kWh)."
      },
      "cooling_solar_gain_temperature_C": {
        "type": "number",
        "default": 8.0,
        "unit": "K",
        "description": "Added to the outdoor temperature to form the combined external temperature in cooling."
      },
      "default_heating_internal_temperature_C": {
        "type": "number",
        "default": 20.0,
        "unit": "degC",
        "description": "Used when the input has no internal-temperature column."
      },
      "default_cooling_internal_temperature_C": {
        "type": "number",
        "default": 26.0,
        "unit": "degC"
      }
    },
    "per_service_blocks": {
      "_blocks": [
        "heating",
        "cooling"
      ],
      "_note": "Both blocks share the same keys. The temperature increase applied is the SUM of the five effects; embedded_K is NOT part of that sum. Sign convention as in EN 15316-2 eq. 16: theta_int,inc = theta_int,ini + SUM(delta); for cooling the stratification/control/hydraulic values are NEGATIVE (Table B.11), room automation is negative in both modes.",
      "stratification_K": {
        "type": "number",
        "default": 0.0,
        "unit": "K",
        "aliases": [
          "str_K"
        ],
        "description": "Vertical temperature stratification effect."
      },
      "control_K": {
        "type": "number",
        "default": 0.0,
        "unit": "K",
        "aliases": [
          "ctr_K"
        ],
        "description": "Room temperature control (emitter control accuracy)."
      },
      "radiation_K": {
        "type": "number",
        "default": 0.0,
        "unit": "K",
        "aliases": [
          "rad_K"
        ],
        "description": "Radiant asymmetry / radiation effect."
      },
      "hydraulic_balancing_K": {
        "type": "number",
        "default": 0.0,
        "unit": "K",
        "aliases": [
          "hydr_K"
        ],
        "description": "Hydraulic balancing effect."
      },
      "room_automation_K": {
        "type": "number",
        "default": 0.0,
        "unit": "K",
        "aliases": [
          "roomaut_K"
        ],
        "description": "Room automation effect (negative values reduce the increase)."
      },
      "embedded_K": {
        "type": "number",
        "default": 0.0,
        "unit": "K",
        "aliases": [
          "emb_K"
        ],
        "description": "Embedded-emitter temperature variation (EN 15316-2 eq. 20): Q_emb_ls = Q_inc * embedded_K / (theta_int,inc - theta_e,comb), signed denominator; heating values positive, cooling values negative (Table B.11). Not part of the temperature sum."
      },
      "nominal_power_kW": {
        "type": "number",
        "default": "infinity (no cap)",
        "unit": "kW",
        "description": "Caps the recalculated output at nominal_power_kW * hours."
      },
      "fan_power_W": {
        "type": "number",
        "default": 0.0,
        "unit": "W",
        "constraint": ">= 0 (clipped)",
        "description": "Power of ONE fan."
      },
      "fan_count": {
        "type": "number",
        "default": 0.0,
        "aliases": [
          "n_fans"
        ],
        "constraint": ">= 0 (clipped)"
      },
      "control_power_W": {
        "type": "number",
        "default": 0.0,
        "unit": "W",
        "constraint": ">= 0 (clipped)",
        "description": "Power of ONE control device."
      },
      "control_count": {
        "type": "number",
        "default": 0.0,
        "aliases": [
          "n_controls"
        ],
        "constraint": ">= 0 (clipped)"
      },
      "backup_available": {
        "type": "boolean",
        "default": false,
        "description": "true when a backup or other supplementary system covers any emitter deficit (EN 15316-1 eq. 16). False: the deficit is reported as unmet load and a warning is raised when it exceeds undersize_tolerance."
      },
      "undersize_tolerance": {
        "type": "number",
        "default": 0.05,
        "unit": "fraction",
        "description": "Relative deficit (of the expected emission output) above which the undersizing warning is raised when no backup is declared."
      },
      "electric_control_aux": {
        "type": "boolean",
        "default": false,
        "description": "true only for electrical control systems with auxiliary energy (EN 15316-2 Table A.12). Default false: auxiliary energy is the fans only (eq. 27-28)."
      },
      "convective_fraction": {
        "type": "fraction",
        "default": 0.7,
        "aliases": [
          "f_em_conv"
        ],
        "description": "Convective share of the emission; reported as fH_em_conv / fC_em_conv."
      }
    },
    "calculation": [
      "delta = sum of the K effects; heating and cooling: T_inc = T_int_ini + delta (cooling deltas are negative, Table B.11)",
      "Q_out_inc = Q_out * (T_inc - T_ext_comb) / (T_int_ini - T_ext_comb)  (or the user-supplied Q_*_em_out_inc_kWh column)",
      "Q_em_ls = (Q_out_inc - Q_out) + Q_emb_ls ; Q_em_in = Q_out + Q_em_ls",
      "W_aux = fan_count * fan_power_W * operating_hours / 1000 (EN 15316-2 eq. 27-28); control_count * control_power_W is added only when electric_control_aux = true (Table A.12 case: electrical control system with auxiliary energy)"
    ],
    "timeseries_input": {
      "outdoor_temperature": {
        "required": true,
        "columns": [
          "T_ext",
          "theta_ext",
          "outdoor_temperature_C",
          "T_external_C"
        ]
      },
      "internal_temperature_heating": {
        "columns": [
          "T_H_int_ini_C",
          "theta_H_int_ini_C",
          "T_op",
          "operative_temperature_C"
        ],
        "fallback": "default_heating_internal_temperature_C"
      },
      "internal_temperature_cooling": {
        "columns": [
          "T_C_int_ini_C",
          "theta_C_int_ini_C",
          "T_op",
          "operative_temperature_C"
        ],
        "fallback": "default_cooling_internal_temperature_C"
      },
      "heating_demand": {
        "columns_kWh": [
          "Q_H_kWh",
          "QH_kWh",
          "heating_kWh",
          "space_heating_kWh"
        ],
        "columns_raw": [
          "Q_H",
          "Q_h",
          "Heating_needs"
        ],
        "fallback": "positive part of Q_HC"
      },
      "cooling_demand": {
        "columns_kWh": [
          "Q_C_kWh",
          "QC_kWh",
          "cooling_kWh",
          "space_cooling_kWh"
        ],
        "columns_raw": [
          "Q_C",
          "Cooling_needs"
        ],
        "fallback": "negative part of Q_HC"
      },
      "optional_recalculated_output": {
        "heating": [
          "Q_H_em_out_inc_kWh",
          "Q_H_inc_kWh",
          "QH_inc_kWh",
          "heating_inc_kWh"
        ],
        "cooling": [
          "Q_C_em_out_inc_kWh",
          "Q_C_inc_kWh",
          "QC_inc_kWh",
          "cooling_inc_kWh"
        ]
      },
      "time_step": [
        "time_step_hours",
        "dt_h"
      ]
    },
    "output_timeseries_columns_per_service": [
      "theta_{H|C}_int_inc_delta_K",
      "theta_{H|C}_int_inc_C",
      "theta_{H|C}_e_comb_C",
      "Q_{H|C}_em_out_inc_kWh",
      "Q_{H|C}_em_temp_effect_kWh",
      "Q_{H|C}_emb_ls_kWh",
      "Q_{H|C}_em_ls_kWh",
      "Q_{H|C}_em_in_kWh",
      "W_{H|C}_em_fan_aux_kWh",
      "W_{H|C}_em_control_aux_kWh",
      "W_{H|C}_em_aux_kWh",
      "f_{H|C}_em_conv"
    ],
    "summary_keys": [
      "QH_em_out_kWh",
      "QH_em_out_inc_kWh",
      "QH_em_temp_effect_kWh",
      "QH_emb_ls_kWh",
      "QH_em_ls_kWh",
      "QH_em_in_kWh",
      "WH_em_aux_kWh",
      "theta_H_int_inc_K",
      "e_H_em_ls_an",
      "QC_em_out_kWh",
      "QC_em_in_kWh",
      "QC_em_ls_kWh",
      "WC_em_aux_kWh",
      "theta_C_int_inc_K",
      "e_C_em_ls_an",
      "W_em_aux_kWh",
      "Q_em_ls_kWh"
    ]
  },
  "example_configurations": {
    "_custom_TB14_example": {
      "Ceiling radiant panel": {
        "Emitters_nominale_deltaTeta_air_C": 12,
        "Emitters_exponent_n": 1.05,
        "Emitters_nominal_deltaTeta_Water_C": 5
      },
      "_how_to_use": "Convert to a DataFrame (index = type name) and pass it under the HVAC key 'TB14'; then emitter_type: 'Ceiling radiant panel' is valid. The numbers above are illustrative, not from a standard."
    },
    "floor_heating_simplified": {
      "description": "Radiant floor, weather-compensated, constant-flow circuit C.2, simplified losses.",
      "hvac_emission_keys": {
        "emitter_type": "Floor heating",
        "nominal_power": 8.0,
        "emission_efficiency": 90,
        "flow_temp_control_type": "Type 2 - Based on outdoor temperature",
        "selected_emm_cont_circuit": 0,
        "mixing_valve": true,
        "mixing_valve_delta": 2,
        "emission_calculation_mode": "simplified"
      }
    },
    "radiator_on_off_circuit": {
      "description": "Radiators, ON-OFF intermittent circuit C.4, demand-driven supply temperature.",
      "hvac_emission_keys": {
        "emitter_type": "Radiator",
        "nominal_power": 10.0,
        "emission_efficiency": 92,
        "flow_temp_control_type": "Type 1 - Based on demand",
        "selected_emm_cont_circuit": 2,
        "mixing_valve": false,
        "emission_calculation_mode": "simplified"
      }
    },
    "fan_coil_constant_temperature_with_auxiliaries": {
      "description": "Fan coils on constant 45 degC supply, circuit C.5. Note: in simplified mode the 60 W only reduces the heat input (recovered share); no electricity is reported. Use the en15316-2 fan-coil example below to get W_H_em_aux.",
      "hvac_emission_keys": {
        "emitter_type": "Fan coil",
        "nominal_power": 6.0,
        "emission_efficiency": 95,
        "auxiliars_power": 60,
        "auxiliary_recovery_factor": 100,
        "flow_temp_control_type": "Type 3 - Constant temperature",
        "constant_flow_temp": [
          45
        ],
        "selected_emm_cont_circuit": 3,
        "mixing_valve": true,
        "emission_calculation_mode": "simplified"
      }
    },
    "floor_heating_en15316_2_neutral": {
      "description": "Floor heating with the hourly EN 15316-2 model, all equivalent-temperature effects set to zero (structure taken from get_example_hvac_input()). Replace the zeros with the EN 15316-2 Annex B values that apply to your terminal/control (the code ships no per-terminal K table).",
      "hvac_emission_keys": {
        "emitter_type": "Floor heating",
        "nominal_power": 15.0,
        "flow_temp_control_type": "Type 2 - Based on outdoor temperature",
        "selected_emm_cont_circuit": 0,
        "mixing_valve": true,
        "mixing_valve_delta": 2,
        "emission_calculation_mode": "en15316-2",
        "emission_time_step_hours": 1.0,
        "emission_15316_2_config": {
          "time_step_hours": 1.0,
          "demand_unit": "kWh",
          "default_heating_internal_temperature_C": 20.0,
          "default_cooling_internal_temperature_C": 26.0,
          "heating": {
            "stratification_K": 0.0,
            "control_K": 0.0,
            "radiation_K": 0.0,
            "hydraulic_balancing_K": 0.0,
            "room_automation_K": 0.0,
            "embedded_K": 0.0,
            "nominal_power_kW": 15.0,
            "fan_power_W": 0.0,
            "fan_count": 0,
            "control_power_W": 0.0,
            "control_count": 0,
            "convective_fraction": 0.7
          },
          "cooling": {
            "stratification_K": 0.0,
            "control_K": 0.0,
            "radiation_K": 0.0,
            "hydraulic_balancing_K": 0.0,
            "room_automation_K": 0.0,
            "embedded_K": 0.0,
            "nominal_power_kW": 15.0,
            "fan_power_W": 0.0,
            "fan_count": 0,
            "control_power_W": 0.0,
            "control_count": 0,
            "convective_fraction": 0.7
          }
        }
      }
    },
    "fan_coil_en15316_2_heating_cooling": {
      "description": "Water fan coils with PI room control, balanced hydraulics and stand-alone room automation; K values, fans and controls copied from emission_system_config() in examples/heat_pump_15316_4_2_example.py (documented there as EN 15316-2:2017 Annex B defaults).",
      "hvac_emission_keys": {
        "emitter_type": "Fan coil",
        "nominal_power": 10.0,
        "flow_temp_control_type": "Type 2 - Based on outdoor temperature",
        "selected_emm_cont_circuit": 0,
        "mixing_valve": true,
        "emission_calculation_mode": "en15316-2",
        "emission_15316_2_config": {
          "demand_unit": "kWh",
          "cooling_solar_gain_temperature_C": 8.0,
          "heating": {
            "stratification_K": 0.35,
            "control_K": 0.7,
            "radiation_K": 0.0,
            "hydraulic_balancing_K": 0.1,
            "room_automation_K": -0.5,
            "embedded_K": 0.0,
            "nominal_power_kW": 10.0,
            "fan_power_W": 10.0,
            "fan_count": 4.0,
            "control_power_W": 0.1,
            "control_count": 4.0,
            "convective_fraction": 0.95
          },
          "cooling": {
            "stratification_K": -0.4,
            "control_K": -0.7,
            "radiation_K": 0.0,
            "hydraulic_balancing_K": -0.1,
            "room_automation_K": -0.5,
            "embedded_K": 0.0,
            "nominal_power_kW": 8.0,
            "fan_power_W": 10.0,
            "fan_count": 4.0,
            "control_power_W": 0.1,
            "control_count": 4.0,
            "convective_fraction": 0.95
          }
        }
      }
    },
    "standalone_emission_system_calculator_heating_cooling": {
      "description": "EmissionSystemCalculator used on its own (no HeatingSystemCalculator), for a reversible fan-coil system.",
      "emission_system_config": {
        "demand_unit": "kWh",
        "heating": {
          "stratification_K": 0.35,
          "control_K": 0.7,
          "hydraulic_balancing_K": 0.1,
          "room_automation_K": -0.5,
          "nominal_power_kW": 10.0,
          "fan_power_W": 10.0,
          "fan_count": 4.0,
          "control_power_W": 0.1,
          "control_count": 4.0,
          "convective_fraction": 0.95
        },
        "cooling": {
          "stratification_K": -0.4,
          "control_K": -0.7,
          "hydraulic_balancing_K": -0.1,
          "room_automation_K": -0.5,
          "nominal_power_kW": 8.0,
          "fan_power_W": 10.0,
          "fan_count": 4.0,
          "control_power_W": 0.1,
          "control_count": 4.0,
          "convective_fraction": 0.95
        }
      }
    }
  }
}
```

## Heat pump configuration reference

[Original JSON reference](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/docs/heat_pump_configuration_reference.json)

```json
{
  "meta": {
    "library": "pybuildingenergy",
    "version": "2.0.3",
    "topic": "Heat pump configuration reference",
    "derived_from": [
      "src/pybuildingenergy/source/heat_pump_15316_4_2.py",
      "src/pybuildingenergy/source/performance_14511_14825.py"
    ],
    "notes": [
      "Every key below is read by the code with cfg.get(...); all keys are optional except that at least a heating (or dhw) performance map is needed for a meaningful result.",
      "Enumerated string values are case-insensitive (the code lower-cases them).",
      "'Fraction' means a value clipped to [0, 1].",
      "Two calculators cooperate: HeatPumpPerformanceDataCalculator (optional, normalises manufacturer rating points into maps) and HeatPumpSystemCalculator (bin-method simulation)."
    ]
  },
  "calculators": {
    "HeatPumpPerformanceDataCalculator": {
      "module": "pybuildingenergy.source.performance_14511_14825",
      "purpose": "Normalise EN 14511 rating points and apply the EN 14825 part-load correction; output heating_map / cooling_map to feed HeatPumpSystemCalculator.",
      "usage": "pybuildingenergy.HeatPumpPerformanceDataCalculator(config).run() -> HeatPumpPerformanceDataResult(rating_points, heating_map, cooling_map, summary, inputs)",
      "parameters": {
        "unit_type": {
          "type": "string",
          "default": "air-to-water",
          "allowed": [
            "air-to-water",
            "water-to-water",
            "brine-to-water",
            "air-to-air",
            "water-to-air",
            "brine-to-air"
          ],
          "description": "Selects the EN 14825 part-load formula. air-to-air, water-to-air and brine-to-air use the linear formula (1 - Cd*(1 - CR)); any other value uses the water-based formula CR / (Cd*CR + (1 - Cd))."
        },
        "capacity_control": {
          "type": "string",
          "default": "fixed",
          "allowed": [
            "fixed",
            "on-off",
            "on_off",
            "variable / inverter (any other value)"
          ],
          "description": "'fixed', 'on-off' and 'on_off' apply the part-load degradation everywhere. Any other value (e.g. variable/inverter) sets the part-load factor to 1.0 when capacity_ratio >= 0.9."
        },
        "heating_design_load_kW": {
          "type": "number|null",
          "default": null,
          "unit": "kW",
          "description": "Design heating load, used to derive reference_load_kW = part_load_ratio * design load."
        },
        "cooling_design_load_kW": {
          "type": "number|null",
          "default": null,
          "unit": "kW",
          "description": "Design cooling load, same use as above for cooling points."
        },
        "heating_degradation_coefficient": {
          "type": "number",
          "default": 0.9,
          "range": [
            0,
            1
          ],
          "description": "Cd for heating rating points (raises ValueError outside [0, 1])."
        },
        "cooling_degradation_coefficient": {
          "type": "number",
          "default": 0.9,
          "range": [
            0,
            1
          ],
          "description": "Cd for cooling rating points (raises ValueError outside [0, 1])."
        },
        "heating_rating_points": {
          "type": "list[object]|DataFrame",
          "default": [],
          "description": "Heating rating points, see rating_point_format."
        },
        "cooling_rating_points": {
          "type": "list[object]|DataFrame",
          "default": [],
          "description": "Cooling rating points, see rating_point_format."
        }
      },
      "rating_point_format": {
        "required_columns": [
          "source_temperature_C",
          "sink_temperature_C",
          "capacity_kW"
        ],
        "one_of_required": {
          "heating": [
            "cop",
            "input_power_kW"
          ],
          "cooling": [
            "eer",
            "input_power_kW"
          ]
        },
        "optional_columns": [
          "rating_condition",
          "part_load_ratio (default 1.0)",
          "reference_load_kW",
          "degradation_coefficient",
          "test_standard"
        ],
        "column_aliases": {
          "source_temperature_C": [
            "source_temp_C",
            "T_source_C",
            "T_ext",
            "outdoor_temperature_C",
            "outdoor_air_temperature_C"
          ],
          "sink_temperature_C": [
            "sink_temp_C",
            "T_sink_C",
            "supply_temperature_C",
            "outlet_temperature_C",
            "leaving_water_temperature_C"
          ],
          "capacity_kW": [
            "declared_capacity_kW",
            "rated_capacity_kW",
            "heating_capacity_kW",
            "cooling_capacity_kW",
            "Pdh_kW",
            "Pdc_kW"
          ],
          "input_power_kW": [
            "effective_power_input_kW",
            "power_input_kW",
            "declared_input_power_kW",
            "P_el_kW",
            "PCon_kW"
          ],
          "cop": [
            "COP",
            "cop_d",
            "COPd",
            "declared_cop",
            "rated_cop"
          ],
          "eer": [
            "EER",
            "eer_d",
            "EERd",
            "declared_eer",
            "rated_eer"
          ]
        }
      }
    },
    "HeatPumpSystemCalculator": {
      "module": "pybuildingenergy.source.heat_pump_15316_4_2",
      "purpose": "EN 15316-4-2 bin-method heat pump generation: space heating, DHW and (reversible) cooling.",
      "usage": "pybuildingenergy.HeatPumpSystemCalculator(config).run_timeseries(loads_df) -> HeatPumpSimulationResult(bins, summary, inputs)",
      "parameters": {
        "simulation": {
          "bin_width_C": {
            "type": "number",
            "default": 1.0,
            "unit": "K",
            "constraint": "> 0",
            "description": "Width of the outdoor-temperature bins."
          },
          "time_step_hours": {
            "type": "number",
            "default": 1.0,
            "unit": "h",
            "constraint": "> 0",
            "description": "Fallback time step when the input has neither a time_step_hours/dt_h column nor a DatetimeIndex."
          },
          "demand_unit": {
            "type": "string",
            "default": "Wh",
            "allowed": [
              "Wh",
              "kWh"
            ],
            "description": "Unit of the raw demand columns (Q_H, Q_C, Q_HC). Columns already named *_kWh are always kWh."
          }
        },
        "services": {
          "heating_enabled": {
            "type": "boolean",
            "default": true,
            "description": "false zeroes the space-heating demand."
          },
          "cooling_enabled": {
            "type": "boolean",
            "default": true,
            "description": "false zeroes the space-cooling demand."
          },
          "dhw_enabled": {
            "type": "boolean",
            "default": true,
            "description": "false zeroes the DHW demand."
          }
        },
        "heat_source": {
          "source_type": {
            "type": "string",
            "default": "air",
            "allowed": {
              "air": [
                "air",
                "outdoor_air",
                "outside_air"
              ],
              "ground": [
                "ground",
                "brine",
                "ground_brine"
              ],
              "water": [
                "water",
                "groundwater",
                "surface_water"
              ],
              "exhaust_air": [
                "exhaust_air",
                "exhaust"
              ]
            },
            "description": "Source temperature used for map look-up when the input table has no source-temperature column. 'air' follows the outdoor temperature."
          },
          "ground_source_temperature_C": {
            "type": "number",
            "default": 10.0,
            "unit": "degC",
            "used_when": "source_type is ground/brine"
          },
          "water_source_temperature_C": {
            "type": "number",
            "default": 10.0,
            "unit": "degC",
            "used_when": "source_type is water/groundwater"
          },
          "exhaust_air_temperature_C": {
            "type": "number",
            "default": 20.0,
            "unit": "degC",
            "used_when": "source_type is exhaust_air"
          }
        },
        "heating_sink_temperature_curve": {
          "description": "Linear weather-compensation curve of the space-heating supply temperature, clipped between the two end values. Ignored for rows where the input table provides T_H_sink_C.",
          "design_outdoor_temperature_C": {
            "type": "number",
            "default": -7.0,
            "unit": "degC"
          },
          "heating_cutoff_temperature_C": {
            "type": "number",
            "default": 16.0,
            "unit": "degC"
          },
          "heating_sink_temp_at_design_C": {
            "type": "number",
            "default": 45.0,
            "unit": "degC"
          },
          "heating_sink_temp_at_cutoff_C": {
            "type": "number",
            "default": 30.0,
            "unit": "degC"
          },
          "heating_deltaT_K": {
            "type": "number",
            "default": 5.0,
            "unit": "K",
            "constraint": "> 0",
            "description": "Supply-return difference used when no return temperature column is provided."
          }
        },
        "dhw": {
          "dhw_target_temperature_C": {
            "type": "number",
            "default": 60.0,
            "unit": "degC",
            "description": "Delivery temperature."
          },
          "dhw_cold_water_temperature_C": {
            "type": "number",
            "default": 10.0,
            "unit": "degC"
          },
          "dhw_sink_temperature_C": {
            "type": "number",
            "default": "min(dhw_target_temperature_C, hp_operating_limit_C)",
            "unit": "degC",
            "description": "Condenser-side temperature used for map look-up. The share of DHW above the HP limit is covered by the backup."
          }
        },
        "cooling": {
          "cooling_sink_temperature_C": {
            "type": "number",
            "default": 7.0,
            "unit": "degC",
            "description": "Chilled-water temperature used for the cooling map look-up."
          },
          "cooling_max_source_temperature_C": {
            "type": "number|null",
            "default": null,
            "unit": "degC",
            "description": "Above this source temperature cooling is not available from the heat pump."
          }
        },
        "operating_limits": {
          "hp_operating_limit_C": {
            "type": "number|null",
            "default": 55.0,
            "unit": "degC",
            "description": "Maximum HP supply temperature. Heating/DHW temperature above it is covered by the backup (fraction computed from the temperature lift). null = no limit."
          },
          "hp_min_source_temperature_C": {
            "type": "number|null",
            "default": null,
            "unit": "degC",
            "description": "Below this source temperature the HP is switched off for heating/DHW."
          },
          "bivalent_temperature_C": {
            "type": "number|null",
            "default": null,
            "unit": "degC",
            "used_when": "backup_mode == 'alternative'",
            "description": "HP available only at or above this source temperature; below it the backup takes the whole load."
          },
          "hp_cutoff_temperature_C": {
            "type": "number|null",
            "default": null,
            "unit": "degC",
            "used_when": "backup_mode == 'part_parallel'",
            "description": "HP available only at or above this source temperature."
          },
          "utility_cutoff_hours_per_day": {
            "type": "number",
            "default": 0.0,
            "unit": "h/day",
            "range": [
              0,
              24
            ],
            "description": "Utility lock-out hours; reduces the effective operating hours of each bin by (24 - h) / 24."
          }
        },
        "backup_heater": {
          "backup_mode": {
            "type": "string",
            "default": "parallel",
            "allowed": [
              "none",
              "parallel",
              "alternative",
              "part_parallel"
            ],
            "description": {
              "none": "No backup: any load the HP cannot cover is reported as unmet.",
              "parallel": "Backup covers whatever the HP cannot (capacity or temperature limit); the HP is always available.",
              "alternative": "Like parallel, plus the HP is switched off below bivalent_temperature_C (if set).",
              "part_parallel": "Like parallel, plus the HP is switched off below hp_cutoff_temperature_C (if set)."
            }
          },
          "backup_efficiency": {
            "type": "number",
            "default": 1.0,
            "constraint": "> 0",
            "description": "Generic backup efficiency, used as default for the two service-specific values below."
          },
          "heating_backup_efficiency": {
            "type": "number",
            "default": "backup_efficiency",
            "constraint": "> 0"
          },
          "dhw_backup_efficiency": {
            "type": "number",
            "default": "backup_efficiency",
            "constraint": "> 0"
          },
          "cooling_backup_eer": {
            "type": "number|null",
            "default": null,
            "description": "EER of the cooling backup, if any."
          }
        },
        "part_load": {
          "part_load_performance_method": {
            "type": "string",
            "default": "simple",
            "allowed": [
              "simple",
              "en14825"
            ],
            "description": "'en14825' applies the EN 14825 part-load factor (see en14825_part_load_factor)."
          },
          "part_load_unit_type": {
            "type": "string",
            "default": "air-to-water",
            "allowed": [
              "air-to-water",
              "water-to-water",
              "brine-to-water",
              "air-to-air",
              "water-to-air",
              "brine-to-air"
            ],
            "description": "Selects the EN 14825 formula (linear for the *-to-air types)."
          },
          "part_load_degradation_coefficient": {
            "type": "fraction",
            "default": 0.9,
            "description": "Cd, default for the three service-specific values."
          },
          "heating_part_load_degradation_coefficient": {
            "type": "fraction",
            "default": "part_load_degradation_coefficient"
          },
          "dhw_part_load_degradation_coefficient": {
            "type": "fraction",
            "default": "part_load_degradation_coefficient"
          },
          "cooling_part_load_degradation_coefficient": {
            "type": "fraction",
            "default": "part_load_degradation_coefficient"
          },
          "part_load_minimum_capacity_ratio": {
            "type": "fraction",
            "default": 0.0,
            "description": "Minimum modulation ratio, default for the three service-specific values."
          },
          "heating_part_load_minimum_capacity_ratio": {
            "type": "fraction",
            "default": "part_load_minimum_capacity_ratio"
          },
          "dhw_part_load_minimum_capacity_ratio": {
            "type": "fraction",
            "default": "part_load_minimum_capacity_ratio"
          },
          "cooling_part_load_minimum_capacity_ratio": {
            "type": "fraction",
            "default": "part_load_minimum_capacity_ratio"
          }
        },
        "service_priority": {
          "combined_operation": {
            "type": "string",
            "default": "alternative",
            "allowed": [
              "alternative",
              "independent"
            ],
            "description": "'alternative': heating and DHW share the HP runtime and are served one after the other. 'independent': each service gets the full runtime."
          },
          "dhw_priority": {
            "type": "boolean",
            "default": true,
            "description": "With combined_operation='alternative', true serves DHW before space heating, false the opposite."
          }
        },
        "auxiliaries": {
          "external_auxiliary_power_W": {
            "type": "number",
            "default": 0.0,
            "unit": "W",
            "constraint": ">= 0",
            "description": "External pumps/fans power while running."
          },
          "standby_power_W": {
            "type": "number",
            "default": 0.0,
            "unit": "W",
            "constraint": ">= 0"
          },
          "auxiliary_loss_to_ambient_fraction": {
            "type": "fraction",
            "default": 1.0
          },
          "auxiliary_recovered_fraction": {
            "type": "fraction",
            "default": 0.0
          },
          "auxiliary_location_b_factor": {
            "type": "fraction",
            "default": 0.0,
            "description": "Temperature-reduction factor b of the auxiliary location (0 = heated space, 1 = outdoors)."
          }
        },
        "storage": {
          "heating_storage_loss_kWh_per_day": {
            "type": "number",
            "default": 0.0,
            "unit": "kWh/day",
            "constraint": ">= 0",
            "description": "Buffer tank standby loss at the test condition."
          },
          "dhw_storage_loss_kWh_per_day": {
            "type": "number",
            "default": 0.0,
            "unit": "kWh/day",
            "constraint": ">= 0",
            "description": "DHW tank standby loss at the test condition."
          },
          "storage_test_deltaT_K": {
            "type": "number",
            "default": 45.0,
            "unit": "K",
            "constraint": "> 0",
            "description": "Temperature difference tank-ambient at which the loss values were measured."
          },
          "storage_ambient_temperature_C": {
            "type": "number",
            "default": 20.0,
            "unit": "degC"
          },
          "storage_location_b_factor": {
            "type": "fraction",
            "default": 0.0
          }
        },
        "performance_maps": {
          "heating_performance_map": {
            "type": "list[object]|DataFrame",
            "default": null,
            "alias": "performance_map",
            "map_columns": [
              "source_temperature_C",
              "sink_temperature_C",
              "capacity_kW",
              "cop"
            ],
            "description": "Space-heating map."
          },
          "dhw_performance_map": {
            "type": "list[object]|DataFrame",
            "default": "heating_performance_map",
            "map_columns": [
              "source_temperature_C",
              "sink_temperature_C",
              "capacity_kW",
              "cop"
            ],
            "description": "DHW map; falls back to the heating map."
          },
          "cooling_performance_map": {
            "type": "list[object]|DataFrame",
            "default": null,
            "map_columns": [
              "source_temperature_C",
              "sink_temperature_C",
              "capacity_kW",
              "eer"
            ],
            "description": "Optional. Present = reversible heat pump."
          },
          "constraints": "capacity_kW >= 0, cop/eer > 0. A full source x sink grid is bilinearly interpolated; a scattered map falls back to inverse-distance weighting.",
          "column_aliases": {
            "source_temperature_C": [
              "source_temp_C",
              "T_source_C",
              "T_ext",
              "outdoor_temperature_C"
            ],
            "sink_temperature_C": [
              "sink_temp_C",
              "T_sink_C",
              "supply_temperature_C",
              "T_supply_C"
            ],
            "capacity_kW": [
              "heating_capacity_kW",
              "cooling_capacity_kW",
              "thermal_capacity_kW",
              "power_kW"
            ],
            "cop": [
              "COP"
            ],
            "eer": [
              "EER"
            ]
          }
        }
      },
      "timeseries_input": {
        "index": "DatetimeIndex recommended (time step inferred from the median spacing).",
        "outdoor_temperature": {
          "required": true,
          "columns": [
            "T_ext",
            "theta_ext",
            "outdoor_temperature_C",
            "T_external_C"
          ]
        },
        "heating_demand": {
          "columns_kWh": [
            "Q_H_kWh",
            "QH_kWh",
            "heating_kWh",
            "space_heating_kWh"
          ],
          "columns_raw_in_demand_unit": [
            "Q_H",
            "Q_h",
            "Heating_needs"
          ],
          "fallback": "positive part of Q_HC"
        },
        "cooling_demand": {
          "columns_kWh": [
            "Q_C_kWh",
            "QC_kWh",
            "cooling_kWh",
            "space_cooling_kWh"
          ],
          "columns_raw_in_demand_unit": [
            "Q_C",
            "Cooling_needs"
          ],
          "fallback": "negative part of Q_HC"
        },
        "dhw_demand": {
          "columns_kWh": [
            "Q_W_kWh",
            "Q_DHW_kWh",
            "DHW_kWh",
            "dhw_kWh",
            "domestic_hot_water_kWh"
          ],
          "columns_raw_in_kWh": [
            "Q_W",
            "Q_DHW"
          ],
          "fallback": 0.0
        },
        "optional_per_row_overrides": {
          "time_step": [
            "time_step_hours",
            "dt_h"
          ],
          "source_temperature": [
            "T_H_source_C",
            "T_W_source_C",
            "T_C_source_C",
            "T_source_C",
            "source_temperature_C",
            "heating_source_temperature_C",
            "dhw_source_temperature_C",
            "cooling_source_temperature_C"
          ],
          "heating_supply": [
            "T_H_sink_C",
            "theta_H_supply_C",
            "heating_supply_temperature_C"
          ],
          "heating_return": [
            "T_H_return_C",
            "theta_H_return_C",
            "heating_return_temperature_C"
          ],
          "dhw_temperatures": [
            "T_W_sink_C",
            "dhw_sink_temperature_C",
            "dhw_tank_temperature_C",
            "T_W_target_C",
            "dhw_target_temperature_C",
            "dhw_delivery_temperature_C",
            "T_W_cold_C",
            "dhw_cold_water_temperature_C",
            "cold_water_temperature_C"
          ],
          "cooling_sink": [
            "T_C_sink_C",
            "cooling_sink_temperature_C",
            "chilled_water_temperature_C"
          ]
        }
      },
      "result_summary_keys_seen_in_tests": [
        "QH_gen_out_kWh",
        "QW_gen_out_kWh",
        "QC_gen_out_kWh",
        "E_total_electricity_kWh",
        "SPF_HW_gen",
        "SEER_C_gen"
      ]
    }
  },
  "example_configurations": {
    "_shared_maps": {
      "air_to_water_heating_map": [
        {
          "source_temperature_C": -7,
          "sink_temperature_C": 35,
          "capacity_kW": 5.0,
          "cop": 3.2
        },
        {
          "source_temperature_C": -7,
          "sink_temperature_C": 55,
          "capacity_kW": 4.0,
          "cop": 2.4
        },
        {
          "source_temperature_C": 2,
          "sink_temperature_C": 35,
          "capacity_kW": 6.0,
          "cop": 3.8
        },
        {
          "source_temperature_C": 2,
          "sink_temperature_C": 55,
          "capacity_kW": 5.0,
          "cop": 2.8
        },
        {
          "source_temperature_C": 7,
          "sink_temperature_C": 35,
          "capacity_kW": 7.0,
          "cop": 4.2
        },
        {
          "source_temperature_C": 7,
          "sink_temperature_C": 55,
          "capacity_kW": 6.0,
          "cop": 3.2
        }
      ],
      "cooling_map": [
        {
          "source_temperature_C": 25,
          "sink_temperature_C": 7,
          "capacity_kW": 5.0,
          "eer": 3.0
        },
        {
          "source_temperature_C": 25,
          "sink_temperature_C": 18,
          "capacity_kW": 6.0,
          "eer": 3.6
        },
        {
          "source_temperature_C": 35,
          "sink_temperature_C": 7,
          "capacity_kW": 4.0,
          "eer": 2.5
        },
        {
          "source_temperature_C": 35,
          "sink_temperature_C": 18,
          "capacity_kW": 5.0,
          "eer": 3.1
        }
      ],
      "ground_heating_map": [
        {
          "source_temperature_C": 0,
          "sink_temperature_C": 35,
          "capacity_kW": 6.0,
          "cop": 4.3
        },
        {
          "source_temperature_C": 0,
          "sink_temperature_C": 55,
          "capacity_kW": 5.6,
          "cop": 3.0
        },
        {
          "source_temperature_C": 10,
          "sink_temperature_C": 35,
          "capacity_kW": 7.0,
          "cop": 5.4
        },
        {
          "source_temperature_C": 10,
          "sink_temperature_C": 55,
          "capacity_kW": 6.5,
          "cop": 3.7
        }
      ]
    },
    "air_to_water_heating_dhw_parallel_backup": {
      "description": "Monoblock air/water HP, heating + DHW, electric resistance in parallel, no cooling.",
      "config": {
        "source_type": "air",
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "design_outdoor_temperature_C": -7.0,
        "heating_cutoff_temperature_C": 16.0,
        "heating_sink_temp_at_design_C": 45.0,
        "heating_sink_temp_at_cutoff_C": 30.0,
        "dhw_target_temperature_C": 55.0,
        "hp_operating_limit_C": 58.0,
        "backup_mode": "parallel",
        "backup_efficiency": 1.0,
        "combined_operation": "alternative",
        "dhw_priority": true,
        "external_auxiliary_power_W": 100.0,
        "standby_power_W": 5.0,
        "dhw_storage_loss_kWh_per_day": 1.8,
        "heating_performance_map": "@air_to_water_heating_map"
      }
    },
    "air_to_water_reversible_en14825_part_load": {
      "description": "Reversible air/water HP with EN 14825 part-load correction and inverter minimum modulation.",
      "config": {
        "source_type": "air",
        "demand_unit": "kWh",
        "hp_operating_limit_C": 58.0,
        "cooling_sink_temperature_C": 7.0,
        "cooling_max_source_temperature_C": 43.0,
        "part_load_performance_method": "en14825",
        "part_load_unit_type": "air-to-water",
        "heating_part_load_degradation_coefficient": 0.9,
        "cooling_part_load_degradation_coefficient": 0.9,
        "part_load_minimum_capacity_ratio": 0.25,
        "heating_performance_map": "@air_to_water_heating_map",
        "cooling_performance_map": "@cooling_map"
      }
    },
    "air_to_water_bivalent_alternative": {
      "description": "Bivalent-alternative: below -3 degC the HP is off and a boiler (efficiency 0.92) takes all the load.",
      "config": {
        "source_type": "air",
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "backup_mode": "alternative",
        "bivalent_temperature_C": -3.0,
        "heating_backup_efficiency": 0.92,
        "dhw_backup_efficiency": 0.92,
        "heating_performance_map": "@air_to_water_heating_map"
      }
    },
    "air_to_water_part_parallel_with_utility_cutoff": {
      "description": "Part-parallel with HP cut-off at 0 degC and 2 h/day of utility lock-out.",
      "config": {
        "source_type": "air",
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "backup_mode": "part_parallel",
        "hp_cutoff_temperature_C": 0.0,
        "hp_min_source_temperature_C": -15.0,
        "utility_cutoff_hours_per_day": 2.0,
        "heating_performance_map": "@air_to_water_heating_map"
      }
    },
    "no_backup_strict": {
      "description": "No backup: anything the HP cannot deliver is reported as unmet (useful for sizing checks).",
      "config": {
        "source_type": "air",
        "cooling_enabled": false,
        "dhw_enabled": false,
        "demand_unit": "kWh",
        "backup_mode": "none",
        "heating_performance_map": "@air_to_water_heating_map"
      }
    },
    "brine_to_water_ground_source": {
      "description": "Ground-source (brine/water) HP with constant 6 degC source.",
      "config": {
        "source_type": "ground",
        "ground_source_temperature_C": 6.0,
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "part_load_unit_type": "brine-to-water",
        "heating_performance_map": "@ground_heating_map"
      }
    },
    "water_to_water_groundwater": {
      "description": "Groundwater HP: 12 degC source.",
      "config": {
        "source_type": "groundwater",
        "water_source_temperature_C": 12.0,
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "part_load_unit_type": "water-to-water",
        "heating_performance_map": "@ground_heating_map"
      }
    },
    "exhaust_air_dhw_only": {
      "description": "Exhaust-air HP dedicated to DHW: heating and cooling switched off.",
      "config": {
        "source_type": "exhaust_air",
        "exhaust_air_temperature_C": 21.0,
        "heating_enabled": false,
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "dhw_target_temperature_C": 55.0,
        "dhw_sink_temperature_C": 55.0,
        "dhw_storage_loss_kWh_per_day": 2.0,
        "heating_performance_map": "@air_to_water_heating_map"
      }
    },
    "independent_services_with_buffer": {
      "description": "Independent heating and DHW runtime (dual circuit) with buffer tank losses.",
      "config": {
        "source_type": "air",
        "cooling_enabled": false,
        "demand_unit": "kWh",
        "combined_operation": "independent",
        "heating_storage_loss_kWh_per_day": 1.2,
        "dhw_storage_loss_kWh_per_day": 1.8,
        "storage_test_deltaT_K": 45.0,
        "storage_ambient_temperature_C": 18.0,
        "storage_location_b_factor": 0.5,
        "heating_performance_map": "@air_to_water_heating_map"
      }
    },
    "manufacturer_rating_points_pipeline": {
      "description": "Step 1: HeatPumpPerformanceDataCalculator turns EN 14511 rating points into maps. Step 2: feed result.heating_map / result.cooling_map to HeatPumpSystemCalculator as heating_performance_map / cooling_performance_map.",
      "performance_data_config": {
        "unit_type": "air-to-water",
        "capacity_control": "fixed",
        "heating_design_load_kW": 8.0,
        "cooling_design_load_kW": 6.0,
        "heating_degradation_coefficient": 0.9,
        "cooling_degradation_coefficient": 0.9,
        "heating_rating_points": [
          {
            "rating_condition": "EN 14511 A7/W35",
            "source_temperature_C": 7.0,
            "sink_temperature_C": 35.0,
            "capacity_kW": 10.0,
            "cop": 4.5,
            "part_load_ratio": 0.5
          }
        ],
        "cooling_rating_points": [
          {
            "rating_condition": "EN 14511 A35/W7",
            "source_temperature_C": 35.0,
            "sink_temperature_C": 7.0,
            "capacity_kW": 8.0,
            "eer": 3.5,
            "part_load_ratio": 0.5
          }
        ]
      }
    }
  }
}
```

## Photovoltaic system configuration and coupling with electric loads

[Original JSON reference](https://github.com/EURAC-EEBgroup/pyBuildingEnergy/blob/master/docs/pv_system_configuration_reference.json)

```json
{
  "meta": {
    "library": "pybuildingenergy",
    "version": "2.0.3",
    "topic": "Photovoltaic system configuration and coupling with electric loads",
    "derived_from": [
      "src/pybuildingenergy/source/renewables_15316_4_3_4_6.py",
      "src/pybuildingenergy/source/primary_energy_52000_1.py",
      "examples/heat_pump_15316_4_2_example.py (renewable_summary_with_electric_load)"
    ],
    "calculator": "pybuildingenergy.RenewableEnergySystemCalculator(config).run_timeseries(dataframe)",
    "key_finding_on_coupling": [
      "The PV config has NO key that points to a heat pump or to the building: the PV calculator is decoupled.",
      "The link is made through DATA: the input DataFrame column 'E_site_el_load_kWh' is the electricity demand the PV is self-consumed against. Whatever you sum into that column (heat pump electricity, ventilation fans, lighting, appliances, pump/fan auxiliaries) is what the PV 'covers'.",
      "Hourly link: works for any load you have hourly (building appliances/lighting, W_*_aux_kWh of emission/distribution/storage, E_C_total_kWh of CoolingGenerationSystemCalculator, CHP/boiler timeseries).",
      "Heat pump: HeatPumpSystemCalculator returns temperature BINS (not an hourly series), so there is no native hourly HP-electricity column. Options: (a) annual link (as done in examples/heat_pump_15316_4_2_example.py), (b) distribute summary['E_total_electricity_kWh'] over the hours yourself, e.g. proportionally to the hourly thermal demand (see coupling_recipes).",
      "Downstream: E_grid_after_PV_kWh and E_PV_export_kWh are recognised by PrimaryEnergyAccountingCalculator as delivered and exported electricity."
    ]
  },
  "config_schema": {
    "time_step_hours": {
      "type": "number",
      "default": 1.0,
      "unit": "h",
      "constraint": "> 0",
      "description": "Fallback when the input has neither a time_step_hours/dt_h column nor a DatetimeIndex."
    },
    "demand_unit": {
      "type": "string",
      "default": "kWh",
      "allowed": [
        "Wh",
        "kWh"
      ],
      "description": "Unit of raw thermal demand columns (only relevant for solar thermal). Electricity columns are always kWh."
    },
    "pv": {
      "_alias_of_block": "photovoltaic",
      "enabled": {
        "type": "boolean",
        "default": "true if capacity_kWp > 0",
        "description": "Switch the PV system on/off."
      },
      "capacity_kWp": {
        "type": "number",
        "default": 0.0,
        "unit": "kWp",
        "aliases": [
          "pv_kWp"
        ],
        "constraint": ">= 0",
        "description": "Installed peak power."
      },
      "annual_yield_kWh_kWp": {
        "type": "number",
        "default": 1100.0,
        "unit": "kWh/kWp/year",
        "aliases": [
          "yield_kWh_kWp_a"
        ],
        "constraint": ">= 0",
        "description": "Specific annual yield at the site (e.g. from PVGIS). Expected annual generation = capacity * yield * (1-shading) * (1-orientation) * (1-degradation)."
      },
      "performance_ratio": {
        "type": "fraction",
        "default": 0.8,
        "description": "PR, used only to shape the hourly profile when a GHI column is present (the annual total is rescaled to the expected yield)."
      },
      "shading_loss_fraction": {
        "type": "fraction",
        "default": 0.0,
        "aliases": [
          "pv_shading_loss_fraction"
        ],
        "description": "Loss due to shading."
      },
      "orientation_loss_fraction": {
        "type": "fraction",
        "default": 0.0,
        "description": "Loss due to non-optimal azimuth/tilt (not modelled geometrically: apply it here)."
      },
      "degradation_loss_fraction": {
        "type": "fraction",
        "default": 0.0,
        "description": "Ageing loss."
      },
      "self_consumption_mode": {
        "type": "string",
        "default": "fixed_fraction",
        "allowed": [
          "fixed_fraction",
          "dispatch"
        ],
        "description": {
          "fixed_fraction": "Self-consumed energy each step = min(E_site_el_load_kWh, generation * self_consumption_fraction).",
          "dispatch": "Step-by-step dispatch: direct use first, surplus charges the battery (if any), residual load discharges it, remainder is exported/imported. Forced automatically when a battery capacity > 0 is set."
        }
      },
      "self_consumption_fraction": {
        "type": "fraction",
        "default": 1.0,
        "used_when": "self_consumption_mode == 'fixed_fraction' and no battery",
        "description": "Max share of generation usable on site (1.0 = everything that matches the load)."
      },
      "battery": {
        "_location": "pv.battery (or top-level 'battery')",
        "capacity_kWh": {
          "type": "number",
          "default": 0.0,
          "unit": "kWh",
          "constraint": ">= 0",
          "description": "Usable battery capacity. 0 = no battery."
        },
        "roundtrip_efficiency": {
          "type": "fraction",
          "default": 0.9,
          "description": "Split evenly: charge and discharge efficiency = sqrt(roundtrip)."
        },
        "initial_soc_fraction": {
          "type": "fraction",
          "default": 0.5,
          "description": "State of charge at the first step."
        },
        "min_soc_fraction": {
          "type": "fraction",
          "default": 0.0,
          "description": "Reserve that is never discharged."
        },
        "max_charge_power_kW": {
          "type": "number",
          "default": "capacity_kWh",
          "unit": "kW",
          "description": "Charge power limit (default = 1C)."
        },
        "max_discharge_power_kW": {
          "type": "number",
          "default": "capacity_kWh",
          "unit": "kW",
          "description": "Discharge power limit (default = 1C)."
        }
      }
    },
    "solar_thermal": "Same calculator also accepts a 'solar_thermal' block (area_m2, annual_yield_kWh_m2, priority dhw_first|heating_first|proportional, ...) which reduces Q_H/Q_W upstream of the heat pump. Not part of the PV configuration and omitted here."
  },
  "timeseries_input": {
    "index": "DatetimeIndex recommended (step inferred from median spacing).",
    "electric_load": {
      "role": "The electricity the PV is self-consumed against. THIS is the link to heat pump / building.",
      "columns": [
        "E_site_el_load_kWh",
        "electricity_load_kWh",
        "E_electricity_load_kWh",
        "E_total_electricity_kWh"
      ],
      "default_when_missing": 0.0,
      "note": "If missing, PV generation is computed but nothing is self-consumed (all exported)."
    },
    "irradiance": {
      "role": "Optional: shapes the hourly PV profile. The annual total is always rescaled to capacity * annual_yield * losses.",
      "columns": [
        "GHI",
        "ghi",
        "ghi_W_m2",
        "global_horizontal_irradiance_W_m2",
        "I_sol_global_W_m2",
        "G(h)"
      ],
      "unit": "W/m2",
      "fallback": "Deterministic daylight/month profile when no irradiance is present."
    },
    "time_step": [
      "time_step_hours",
      "dt_h"
    ]
  },
  "outputs": {
    "timeseries_columns": [
      "E_PV_gen_kWh",
      "E_site_el_load_kWh",
      "E_PV_direct_self_consumed_kWh",
      "E_PV_self_consumed_kWh",
      "E_PV_export_kWh",
      "E_grid_after_PV_kWh",
      "E_battery_charge_kWh",
      "E_battery_discharge_to_load_kWh",
      "E_battery_losses_kWh",
      "E_battery_state_of_charge_kWh"
    ],
    "summary_keys": [
      "E_PV_gen_kWh",
      "E_PV_direct_self_consumed_kWh",
      "E_PV_self_consumed_kWh",
      "E_PV_export_kWh",
      "E_grid_after_PV_kWh",
      "E_battery_charge_kWh",
      "E_battery_discharge_to_load_kWh",
      "E_battery_losses_kWh",
      "f_PV_self_consumed"
    ],
    "balance": "E_grid_after_PV_kWh = load - E_PV_self_consumed_kWh ; E_PV_export_kWh = generation - direct use - battery charge (surplus)."
  },
  "electric_load_sources": {
    "hourly_available": {
      "building_lighting_and_appliances": "your own hourly series (or LightingSystemCalculator timeseries 'E_L_total_kWh')",
      "emission_auxiliaries": "EmissionSystemCalculator.timeseries['W_H_em_aux_kWh' / 'W_C_em_aux_kWh']",
      "distribution_auxiliaries": "DistributionSystemCalculator.timeseries['W_H_dis_aux_kWh' / 'W_C_dis_aux_kWh' / 'W_W_dis_aux_kWh']",
      "storage_auxiliaries": "StorageSystemCalculator.timeseries['W_H_sto_aux_kWh' / 'W_W_sto_aux_kWh']",
      "cooling_generation": "CoolingGenerationSystemCalculator.timeseries['E_C_total_kWh']",
      "ventilation_fans": "VentilationSystemCalculator.timeseries['E_vent_fan_kWh']",
      "chp_or_boiler_auxiliaries": "CogenerationSystemCalculator / BoilerGeneratorCalculator timeseries (they read E_site_el_load_kWh themselves)"
    },
    "annual_only": {
      "heat_pump": "HeatPumpSystemCalculator.summary['E_total_electricity_kWh'] (bin method: no hourly series)."
    }
  },
  "coupling_recipes": {
    "A_pv_to_building_electric_loads_hourly": [
      "loads['E_site_el_load_kWh'] = lighting_kWh + appliances_kWh + fans_kWh   # hourly, same DatetimeIndex as GHI/PV",
      "pv = pybuildingenergy.RenewableEnergySystemCalculator(pv_config).run_timeseries(loads)",
      "pv.summary['E_grid_after_PV_kWh'], pv.summary['E_PV_export_kWh']"
    ],
    "B_pv_to_heat_pump_and_building_hourly_approximation": [
      "hp = pybuildingenergy.HeatPumpSystemCalculator(hp_config).run_timeseries(loads)",
      "e_hp_year = hp.summary['E_total_electricity_kWh']",
      "thermal = loads['Q_H_kWh'] + loads['Q_W_kWh'] + loads['Q_C_kWh']",
      "loads['E_site_el_load_kWh'] = other_loads_kWh + e_hp_year * thermal / thermal.sum()   # HP electricity distributed proportionally to thermal demand (approximation)",
      "pv = pybuildingenergy.RenewableEnergySystemCalculator(pv_config).run_timeseries(loads)"
    ],
    "C_annual_link_as_in_repo_example": [
      "pv = RenewableEnergySystemCalculator(pv_config).run_timeseries(loads)   # loads without E_site_el_load_kWh",
      "self_consumed = min(annual_electricity_load_kWh, pv.summary['E_PV_gen_kWh'] * self_consumption_fraction)",
      "E_PV_export = pv_gen - self_consumed ; E_grid_after_PV = annual_electricity_load_kWh - self_consumed",
      "(this is renewable_summary_with_electric_load() inside examples/heat_pump_15316_4_2_example.py; it is example code, not library API)"
    ],
    "D_to_primary_energy_52000_1": [
      "pybuildingenergy.PrimaryEnergyAccountingCalculator(pe_config).run_annual({'E_delivered_electricity_kWh': pv.summary['E_grid_after_PV_kWh'], 'E_exported_electricity_kWh': pv.summary['E_PV_export_kWh']})"
    ]
  },
  "example_configurations": {
    "pv_fixed_fraction_simple": {
      "description": "4.5 kWp, no battery, 100% of matching generation usable on site.",
      "config": {
        "pv": {
          "enabled": true,
          "capacity_kWp": 4.5,
          "annual_yield_kWh_kWp": 1250.0,
          "performance_ratio": 0.8,
          "shading_loss_fraction": 0.05,
          "orientation_loss_fraction": 0.0,
          "degradation_loss_fraction": 0.0,
          "self_consumption_mode": "fixed_fraction",
          "self_consumption_fraction": 1.0
        }
      }
    },
    "pv_limited_self_consumption": {
      "description": "Same array, but only 70% of generation is assumed usable (inverter limits, curtailment).",
      "config": {
        "pv": {
          "capacity_kWp": 4.5,
          "annual_yield_kWh_kWp": 1250.0,
          "self_consumption_mode": "fixed_fraction",
          "self_consumption_fraction": 0.7
        }
      }
    },
    "pv_with_battery_dispatch": {
      "description": "4.5 kWp + 5 kWh battery, hourly dispatch (direct use -> charge -> discharge -> export/import).",
      "config": {
        "pv": {
          "capacity_kWp": 4.5,
          "annual_yield_kWh_kWp": 1250.0,
          "self_consumption_mode": "dispatch",
          "battery": {
            "capacity_kWh": 5.0,
            "roundtrip_efficiency": 0.9,
            "initial_soc_fraction": 0.5,
            "min_soc_fraction": 0.1,
            "max_charge_power_kW": 2.5,
            "max_discharge_power_kW": 2.5
          }
        }
      }
    },
    "pv_dispatch_without_battery": {
      "description": "Step-by-step matching without storage (instantaneous self-consumption only).",
      "config": {
        "pv": {
          "capacity_kWp": 4.5,
          "annual_yield_kWh_kWp": 1250.0,
          "self_consumption_mode": "dispatch"
        }
      }
    },
    "pv_hourly_profile_from_ghi": {
      "description": "Provide a GHI column in the input DataFrame: the hourly shape follows irradiance, the annual total stays at capacity * yield * losses.",
      "config": {
        "pv": {
          "capacity_kWp": 6.0,
          "annual_yield_kWh_kWp": 1150.0,
          "performance_ratio": 0.82
        }
      },
      "required_dataframe_columns": [
        "GHI",
        "E_site_el_load_kWh"
      ]
    }
  }
}
```
