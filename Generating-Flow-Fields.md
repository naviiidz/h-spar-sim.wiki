# Generating Flow Fields

The flow generator turns a water region of a Gazebo world into a time-varying velocity field. You
draw the region on the map, say where water enters and leaves, and the tool meshes the region with
gmsh and solves the 2D shallow-water equations with Thetis (Firedrake).

```text
Gazebo map -> draw region -> boundary conditions -> depth & settings -> mesh -> Thetis run
```

## 1. Requirements

One Python environment with:

| Package | Used for |
|---|---|
| [Firedrake](https://www.firedrakeproject.org/install.html) | finite-element solver (also installs PETSc) |
| [Thetis](https://thetisproject.org/download.html) | shallow-water model, installed into the Firedrake environment |
| `gmsh` (`pip install gmsh`) | meshing |
| `matplotlib`, `numpy`, Tk (`sudo apt install python3-tk`) | the UI |

If the run later fails with `cannot open shared object file`, install Firedrake's system packages:

```bash
sudo apt install $(python3 firedrake-configure --show-system-packages)
```

## 2. Start the tool

`launch.sh` starts the UI with the Firedrake Python and sets the PETSc variables. Point it at your
installation first:

```bash
export FIREDRAKE_VENV=/path/to/venv-firedrake
export PETSC_DIR=/path/to/petsc
export PETSC_ARCH=arch-firedrake-default
tools/flow_generator/launch.sh
```

## 3. Walk through the steps

### Step 1: Map

![Step 1: choose the map](images/flowgen_1_map.png)

Pick the Gazebo world (`sydney_regatta` or `baylands`) and an output name, for example
`sydney_regatta_2ms`. The map comes from your local Gazebo Fuel cache (`~/.gz/fuel`) and is
downloaded only if it is missing. The output name is used for the folders
`meshes/<name>/` and `velocity_fields/<name>/`. **Load a saved region (region.json)…** restores
a previous setup and jumps to the boundaries.

### Step 2: Draw region

![Drawing the region outline point by point](images/flowgen_draw.gif)

Click points along the outline of the water region; click the first point again (or press
**Close polygon**) to finish. Right-click removes the last point. Use the toolbar under the map to
zoom, and turn the zoom tool off before clicking points.

To reuse an outline, press **Load outline from a .geo or region.json**. For Sydney Regatta the
outline used in the paper is `meshes/sydney_regatta/water_polygon.geo`.

### Step 3: Boundaries

![Step 3: boundary conditions, edge 10 selected](images/flowgen_3_boundaries.png)

Every edge starts as shore (no flow through it). Select edges on the map or in the list (Shift
for several), choose a type under **Set selected edges to**, enter the value and press
**Apply**:

| Type | Value | Meaning |
|---|---|---|
| Shore / wall | – | no flow through the edge |
| Inflow | speed (m/s) | water enters at this speed |
| Inflow, waves pass out | speed (m/s) | water enters at this speed, and the water level is held at 0, so waves from inside leave through the edge |
| Outflow | speed (m/s) | water leaves at this speed |
| Open water level | elevation (m) | water level held fixed; water may enter or leave |

Use at least one inflow and one open edge (usually the outlet with level 0). Without an open edge
the water level drifts unless inflow and outflow balance exactly.

**Region cut out of a larger water body:** use *Inflow, waves pass out* for the inflow edge. With a
plain *Inflow* edge and an open edge at the other end, both ends reflect long waves: the start-up
excites a standing wave in the water level (period about 4L/√(gh), e.g. 214 s for a 530 m region at
10 m depth) that never dies out, so the flow keeps pulsing and never settles. With *Inflow, waves pass
out* the same region settles within a few hundred seconds and still receives the set inflow speed.

### Step 4: Depth & settings

![Step 4: depth and simulation settings](images/flowgen_4_settings.png)

| Setting | Default | Notes |
|---|---|---|
| Water depth (m) | 10 | constant over the region |
| Mesh cell size (m) | 15 | smaller cells are more accurate and slower |
| Simulated time (h) | 1 | must cover the spin-up plus your longest mission |
| Save every (s) | 10 | snapshot interval; use **1 s** if the field drives the vehicle |
| Solver time step (s) | 2 | "Save every" must be a whole multiple of it |
| Boundary ramp-up (s) | 300 | inflow and levels ramp from 0 over this time |
| Viscosity (m²/s) | 1 | |
| Manning bed friction | 0 (off) | |
| Inflow speed variation | 0 (steady) | inflow and outflow speeds vary as 1 + a·sin(2πt/P); e.g. 0.2 for ±20 % |
| Variation period (s) | 600 | P above; keep it well away from the region's standing-wave period |

The panel shows an estimate of the run time. For orientation: Sydney Regatta with about 3600
triangles takes roughly 2.3 h for 1 h of simulated time on one core. The first run of a new setup
also spends about 10 minutes compiling solver kernels.

The flow starts from rest. The first part of the field (at least the ramp-up) is the spin-up
and should not be used for experiments; the particle simulator detects it, skips it, and can write
a copy of the field without it (see [[Generating Particle Trajectories]], step 4).

### Step 5: Mesh & run

![Step 5: the mesh shown on the map before the run](images/flowgen_5_mesh.png)

1. Press **1. Build mesh (gmsh)** and check the triangles on the map.
2. Press **2. Run flow simulation (Firedrake)**. The solver log and progress are shown live;
   **Stop** ends the run.
3. **Open output folder** shows the result.

## 4. Output

```text
meshes/<name>/region.json                    # everything chosen in the UI
meshes/<name>/<name>.msh                     # gmsh mesh
velocity_fields/<name>/raw/Velocity2d.pvd    # snapshot index, read by the particle simulator
velocity_fields/<name>/raw/Velocity2d/Velocity2d_<n>.vtu
velocity_fields/<name>/thetis/               # other Thetis output (elevation, logs)
velocity_fields/<name>/region.json           # copy of the settings
velocity_fields/<name>/run_info.json         # number of snapshots and wall time
```

The tool never overwrites a velocity field it did not create.

To rerun a saved setup without the UI:

```bash
python3 tools/flow_generator/build_mesh.py meshes/<name>/region.json
$FIREDRAKE_VENV/bin/python tools/flow_generator/run_flow.py meshes/<name>/region.json
```

## 5. Use the field for the vehicle

The vehicle reads the current from an HDF5 lookup file. Convert the snapshots:

```bash
mkdir -p velocity_fields/<name>/h5 && cd velocity_fields/<name>/h5
python3 ../../../tools/vtu_converter/convert_to_lookup.py "../raw/Velocity2d/*.vtu"
```

`drag_query_server` currently loads `velocity_fields/sydney_regatta/h5/velocity_lookup.h5` and
treats consecutive snapshots as 1 s apart, so save the field every 1 s when the vehicle uses it.

Next: [[Generating Particle Trajectories]]
