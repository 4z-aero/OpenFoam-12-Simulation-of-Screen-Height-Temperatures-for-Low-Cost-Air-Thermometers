# Neighbourhood CFD for air-temperature sensor siting (OpenFOAM 12)

Steady RANS model of a 100 × 40 m neighbourhood (buildings, trees, hedges, cars,
lawn, stone, asphalt) with prescribed surface temperatures and Boussinesq
buoyancy. It reports the air-temperature departure from the 293 K inflow at
100 candidate sensor positions at screen height (z = 1.5 m).

## Folders

| Folder | Wind direction | Inlet | Outlet |
|---|---|---|---|
| `windPlusX/` | +x | xmin | xmax |
| `windMinusX/` | −x | xmax | xmin |

Both folders are complete cases with the same mesh settings, solver settings
and geometry. The mesh itself is not stored; each folder's README builds it.
Only the inlet/outlet boundary conditions in `0/` differ (`U`, `k`, `epsilon`,
`p`, `T_HotDay`, `T_ColdNight`). Each folder has its own README with the
commands.

## Case matrix (16 runs)

| Setting | Values | Where it's set |
|---|---|---|
| Wind speed Uref (at 90 m) | 1, 3, 5, 8 m/s | `Uref` in `0/U`, `0/k`, `0/epsilon` (files are set for 3 m/s) |
| Wind direction | +x, −x | choice of folder |
| Thermal state | hot (day), cold (night) | rename `0/T_HotDay` or `0/T_ColdNight` to `0/T` |

## Requirements

OpenFOAM 12 (openfoam.org), including its C++ compiler: the buoyancy sources
(`constant/fvModels`) and the ground temperature condition (`T`) are coded and
compile automatically on the first run.

## Check

3 m/s, hot. Mean of the probe values over iterations 3100–4000, minus 293 K:

| | Mean ΔT | Least influenced | Most influenced |
|---|---|---|---|
| +x | +2.584 K | (51, 11) +0.93 K | (69, 23) +5.05 K |
| −x | +2.401 K | (69, 11) +1.11 K | (69, 25) +4.49 K |

## Citation

See [CITATION.md](CITATION.md).

## Licence

MIT, see [LICENSE](LICENSE).
