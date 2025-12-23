# Dataset: Vertical Upward Hydrogen Jet Fire in Tunnel

This repository is a data template for experiments of vertical upward hydrogen jet fires in a tunnel. It standardizes geometry, source conditions, thermocouple layout, and time series to enable analysis and paper-ready figures.

## Coordinate System and Units
- Origin at floor directly below the nozzle.
- Axes: x along tunnel, y lateral, z upward.
- Time zero (t=0): ignition (or first ΔT exceeding threshold; specify in `metadata.yml`).
- SI units throughout. Temperatures in Kelvin (K) preferred; otherwise state if values are ΔT in degC.

## Directory Layout
```
data/
  metadata.yml                 # Global parameters
  thermocouples.csv            # TC positions and specs
  time_series/
    T001_tc.csv                # Temperature time series (example)
    T001_tank_pressure.csv     # Tank pressure time history (optional)
  events.csv                   # Key events and timestamps
scripts/
  analyze.py                   # Minimal analysis scaffold (optional)
outputs/
  .gitkeep                     # Placeholder for generated outputs
```

## File Schemas

### data/metadata.yml
- `tunnel.height_m, width_m, span_m, hydraulic_diameter_m`
- `nozzle.diameter_m, height_from_floor_m, discharge_coefficient, type`
- `gas.species, purity, LHV_MJ_per_kg`
- `initial_conditions.tank_pressure_Pa, tank_temperature_K, ambient_pressure_Pa, ambient_temperature_K`
- `instrumentation.tc_sampling_Hz, tc_model`
- `events.t0_definition`
- `units.temperature, coordinates, time`

### data/thermocouples.csv
Columns: `tc_id, x_m, y_m, z_m, bead_diameter_m, type, notes`.

### data/time_series/T001_tc.csv
- Columns: `time_s` followed by each TC id column.
- Values can be absolute T (K) or ΔT (degC); specify in `units.temperature`.

### data/time_series/T001_tank_pressure.csv` (optional)
- `time_s, tank_pressure_Pa`.

### data/events.csv
- `event, time_s, details`.

## Naming Conventions
- One test per `test_id` (e.g., `T001`) across files.
- Add new tests by copying the example files and changing `test_id` and data content.

## Notes
- If thermocouples are unshielded, please document bead diameter for dynamic and radiation correction.
- If videos exist, state synchronization method (flash/beep) and timestamp mapping.

## License
- (Not included yet) You can add a data license (e.g., CC BY 4.0) and code license (e.g., MIT) later if you plan to open-source.