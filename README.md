# Neighbourhood CFD for air-temperature sensor siting (OpenFOAM 12)

Steady RANS model of a 100 × 40 m neighbourhood (buildings, trees, hedges, cars,
lawn, stone, asphalt) with prescribed surface temperatures and Boussinesq
buoyancy. It reports the air-temperature departure from the 293 K inflow at
100 candidate sensor positions at screen height (z = 1.5 m), and ranks them by
how little their surroundings influence the air a sensor would read.

Case files for the Master's thesis *Neighbourhood-Scale CFD Simulation of
Screen-Height Temperature Bias for the Siting of Low-Cost Air-Temperature
Sensors* (UCLouvain, 2026; supervisor Prof. Francesco Contino).

![Study poster](StudyPoster.jpg)

## Key results

- 16 cases (4 wind speeds × 2 directions × day/night) are weighted over an
  assumed 24 h cycle over Belgium into one influence map.
- The least-influenced position, (63, 11), carries 2.46 K of weighted influence
  against 4.04 K at the worst position on the same lawn: a 39 % reduction from
  position alone. The top ten positions lie within 0.2 K of the best, so the
  answer is a region rather than a single point.
- Switching between three positions by wind direction and time of day brings it
  to 1.78 K, 92 % of what switching across all 100 positions achieves.
  Averaging several fixed sensors does not help: every well-sited position
  carries the same sign of bias in a given case.

The model ranks positions; it does not predict absolute sensor error.

## Validation

**Flow: AIJ Case C** (eight-cube array, wind tunnel), realizable k-ε against
standard k-ε on identical mesh, inflow and probes. Criteria: FAC2 ≥ 0.66,
|FB| < 0.30.

| Angle | Model | FAC2 | FB | NMSE |
|---|---|---|---|---|
| 0° | standard k-ε | 0.783 | +0.317 (fails) | 0.218 |
| 0° | realizable k-ε | 0.792 | +0.148 | 0.203 |
| 22.5° | standard k-ε | 0.875 | +0.060 | 0.150 |
| 22.5° | realizable k-ε | 0.883 | +0.090 | 0.124 |
| 45° | standard k-ε | 0.850 | +0.067 | 0.095 |
| 45° | realizable k-ε | 0.825 | +0.148 | 0.134 |

Realizable k-ε passes every criterion at all three angles and was kept.

**Buoyancy: de Vahl Davis cavity** (laminar, Ra 10³–10⁶), testing the coded
Boussinesq source in isolation. Every quantity is within its reference band;
the largest deviation is the hot-wall Nusselt number at Ra 10⁶, +0.99 %
against a 3 % allowance. Hot- and cold-wall Nusselt numbers agree to within
3 × 10⁻⁵ % (energy balance).

**Grid independence** (heating, +x, Uref = 5 m/s):

| Cells | Mean ΔT (K) | Least-influenced position |
|---|---|---|
| 313,678 | +3.088 | (51, 11) |
| 535,749 | +2.921 | (51, 11) |
| 1,028,880 | +2.891 | (51, 11) |
| 2,410,901 | +3.001 | (51, 11) |

The magnitude moves within about 0.1 K; the ranking is the same on all four
meshes. The case files use the 1,028,880-cell mesh.

## Model

| Item | Setting |
|---|---|
| Solver | OpenFOAM 12, `foamRun` with `incompressibleFluid`, SIMPLE, 4000 iterations |
| Turbulence | RANS, realizable k-ε (Shih et al., 1995), wall functions |
| Buoyancy | Boussinesq source in momentum, buoyancy production G_b in k and ε, coded in `constant/fvModels` (OpenFOAM 12 has no buoyancy term for incompressible solvers) |
| Inflow | Log-law atmospheric boundary layer, z0 = 0.03 m, Uref at 90 m |
| Ground | Coded temperature boundary condition, zoned by material; rough walls (Ks = 0.05 m) |
| Mesh | blockMesh (2 m cubes) + snappyHexMesh; 1 m around the neighbourhood, uniform 0.5 m across the whole measurement region; blockage 2.37 % (AIJ limit 3 %) |
| Parallel | MPI, 8 subdomains (scotch) |
| Run cost | About 22 h per case on an 8-core Linux virtual machine with 10 GB of memory |

## Limitations

- No radiation, humidity or vegetation permeability; surface temperatures are
  prescribed per element class, not computed.
- Steady RANS cannot represent the unsteady wake mixing that LES resolves.
- Inlet roughness cannot be matched exactly at the wall (Ks would exceed the
  0.5 m near-wall cell), the incompatibility described by Blocken et al. (2007).
- The 24 h weighting is an assumed day, not a measured wind climatology.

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

To model a different neighbourhood, replace the STL files in
`constant/triSurface/` and the material ranges in the coded ground condition,
then remesh. Solver and numerical settings stay the same.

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

## Reproducibility check

3 m/s, hot. Mean of the probe values over iterations 3100–4000, minus 293 K:

| | Mean ΔT | Least influenced | Most influenced |
|---|---|---|---|
| +x | +2.584 K | (51, 11) +0.93 K | (69, 23) +5.05 K |
| −x | +2.401 K | (69, 11) +1.11 K | (69, 25) +4.49 K |

## Citation

See [CITATION.md](CITATION.md).

## Licence

MIT, see [LICENSE](LICENSE).
