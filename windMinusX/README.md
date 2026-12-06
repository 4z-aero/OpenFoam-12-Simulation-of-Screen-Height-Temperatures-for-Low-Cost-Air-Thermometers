# Wind along −x

Case with inlet `xmax`, outlet `xmin`. Start files in `0/` are set for Uref = 3 m/s.
`0/T_HotDay` and `0/T_ColdNight` are the two thermal states; one of them is
renamed to `T` before a run.

## Commands

```sh
source /opt/openfoam12/etc/bashrc            # path to your OpenFOAM 12

# 1. Mesh (once, in this folder)
blockMesh                > log.blockMesh
surfaceFeatures          > log.surfaceFeatures
snappyHexMesh -overwrite > log.snappyHexMesh
checkMesh                > log.checkMesh     # expect 1028880 cells, 1 skewed face, 1 failed mesh check is expected.

# 2. Copy the meshed folder for this case, outside the repository
mkdir -p ~/runs && cp -r . ~/runs/U3_hot_windMinusX
cd ~/runs/U3_hot_windMinusX

# 3. Thermal state: keep one, remove the other
mv 0/T_HotDay 0/T && rm 0/T_ColdNight        # hot (day)
# mv 0/T_ColdNight 0/T && rm 0/T_HotDay      # cold (night)

# 4. Wind speed: edit Uref in 0/U, 0/k, 0/epsilon (see the comments in each file)

# 5. Run, 4000 iterations, in parallel on 8 cores
decomposePar                     > log.decomposePar
mpirun -np 8 foamRun -parallel   > log.foamRun
reconstructPar                   > log.reconstructPar
```

- One copy per case: the run restarts from the latest time folder, so a
  finished folder will not rerun.
- Do steps 3 and 4 before `decomposePar`, which splits whatever is in `0/`.
- Another core count: change `numberOfSubdomains` in `system/decomposeParDict`
  and `-np` to match. Serial: skip decomposePar/reconstructPar and run
  `foamRun > log.foamRun`.
- The mesh is identical in both folders. Instead of step 1 you can copy it:
  `cp -r ../windPlusX/constant/polyMesh constant/`

## Results

| Output | Location |
|---|---|
| 100 sensor positions (T, U, p, k, epsilon), every 100 iterations | `postProcessing/probes/0/` |
| Approach-flow profile | x = 150 m column of `postProcessing/vstack/0/` |
| Vertical profiles at y = 20 m | `postProcessing/vstack/0/` |
| Planes (VTK, open in ParaView) | `postProcessing/Tplane`, `Tplane_upper`, `Vplane_streamwise`, `Vplane_spanwise` |

Study values are the mean of the probe rows at iterations 3100–4000, minus
293 K. Check for 3 m/s, hot: mean +2.401 K, least (69, 11) +1.11 K, most (69, 25) +4.49 K.

