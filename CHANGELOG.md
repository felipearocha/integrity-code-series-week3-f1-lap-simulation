# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- chore(meta): add CI matrix, Dependabot, and Integrity Code Series cross-links

### CI
- ci: drop Python 3.10 from matrix (modern scipy/numpy require >=3.11)
- ci: test failures now fail the job; bump checkout and setup-python to v7
- ci: Dependabot no longer raises floors in requirements.txt; action updates are grouped

### Fixed
- ERS regen is limited to the braking power (eta_dt F_brake v): energy charged per lap 1.00 -> 0.44 MJ, lap 51.94 -> 52.30 s
- ERS deploy is limited to what the tyres can transmit, so no battery energy is discarded by the traction cap: lap 52.30 -> 51.20 s
- Fuel burns on engine shaft power only, not on MGU-K deployment: fuel per lap 1.66 -> 1.47 kg
- Rolling resistance uses weight plus downforce: lap 51.20 -> 51.66 s, fuel 1.48 kg; overall default lap 51.94 -> 51.66 s, top speed 276.0 -> 290.8 km/h
- Tyre temperature floor is the track temperature (38 C), not a 40 C clip that stopped cooling: end-of-lap tyre temperature 40.0 -> 38.1 C, wear 1.766 -> 1.769 %, lap time unchanged at 51.94 s; the grip window stays inactive (mu_eff = 0.40 at every node)
- Traction ceiling uses weight plus downforce, not four times downforce
- Track closes: one net revolution and zero end gap (was 76.5 rad and 66.8 m)
- Corner widths and amplitudes are independent draws
- test_energy_conservation checks the SOC balance
- test_lap_time_physical floor comes from the power-limited top speed (38.0 s), not an unsourced 55 s

### Changed
- Default lap went from 56.32 s to 51.94 s (before the ERS, fuel and rolling-resistance fixes above)
- "Six coupled ODEs" replaced: slip angle is algebraic, fuel is not fed back
- Grip window, lateral limit and fuel limitations stated in the README

### Added
- CITATION.cff
- .gitignore; tracked bytecode removed

### Removed
- ruff code-style badge (no ruff config or check exists in this repository)

## [0.0.1] - 2026-03-03

### Added
- Add files via upload

### Other
- Create README.md
- Initial commit

[0.0.1]: https://github.com/felipearocha/integrity-code-series-week3-f1-lap-simulation/releases/tag/v.0.0.1
