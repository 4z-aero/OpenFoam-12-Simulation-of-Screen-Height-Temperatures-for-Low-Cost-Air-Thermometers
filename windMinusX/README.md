# Wind along −x

Case with inlet `xmax`, outlet `xmin`. Start files are set for Uref = 3 m/s.

## Commands

Run from this folder.

```sh
source /opt/openfoam12/etc/bashrc            # path to your OpenFOAM 12

# 1. Mesh (once, about 5 min)
blockMesh                > log.blockMesh
surfaceFeatures          > log.surfaceFeatures
snappyHexMesh -overwrite > log.snappyHexMesh
checkMesh                > log.checkMesh     # expect 1028880 cells, 1 skewed face

# 2. Thermal state (pick one)
cp 0.hot/T_hot 0/T
# cp 0.cold/T_cold 0/T

# 3. Wind speed: edit Uref in 0/U, 0/k, 0/epsilon (see the comments in each file)

# 4. Run, 4000 iterations, in parallel on 8 cores
decomposePar                     > log.decomposePar
mpirun -np 8 foamRun -parallel   > log.foamRun
reconstructPar                   > log.reconstructPar
```

- Do steps 2 and 3 before `decomposePar`, which splits whatever is in `0/`.
- Another core count: change `numberOfSubdomains` in `system/decomposeParDict`
  and `-np` to match. Serial: skip decomposePar/reconstructPar and run
  `foamRun > log.foamRun`.
- The mesh is identical in both folders. Instead of step 1 you can copy it:
  `cp -r ../windPlusX/constant/polyMesh constant/`
- The run restarts from the latest time folder. For each new case, copy this
  folder after meshing to a location outside the repository
  (e.g. `cp -r . ~/runs/U5_hot`) and run there.

## Results

| Output | Location |
|---|---|
| 100 sensor positions (T, U, p, k, epsilon), every 100 iterations | `postProcessing/probes/0/` |
| Approach-flow profile | x = 150 m column of `postProcessing/vstack/0/` |
| Vertical profiles at y = 20 m | `postProcessing/vstack/0/` |
| Planes (VTK, open in ParaView) | `postProcessing/Tplane`, `Tplane_upper`, `Vplane_streamwise`, `Vplane_spanwise` |

Thesis values are the mean of the probe rows at iterations 3100–4000, minus
293 K. Check for 3 m/s, hot: mean +2.401 K, least (69, 11) +1.11 K, most (69, 25) +4.49 K.
