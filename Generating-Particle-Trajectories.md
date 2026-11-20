# Generating Particle Trajectories

The particle simulator releases particles from boundary edges of a velocity field and moves them
with the flow. You choose where particles enter, how many and how often, run the simulation and
play it back. The trajectories are saved as a CSV that `particle_sampling` reads during vehicle
experiments.

```text
velocity field -> spawn edge -> release & settings -> run & play back
```

## 1. Requirements

- A velocity field in `velocity_fields/<name>/raw/` (see [[Generating Flow Fields]]).
- Python 3 with `numpy`, `matplotlib` and Tk (`sudo apt install python3-tk`). Firedrake is not
  needed.

## 2. Start the tool

```bash
python3 tools/particle_simulator/app.py
```

## 3. Walk through the steps

### Step 1: Velocity field

![Step 1: a loaded velocity field, coloured by flow speed](images/particles_1_field.png)

Choose a field from the list and press **Load**.

- **Seconds between snapshots** is filled in automatically (from the flow generator's settings,
  or from `Velocity2d.pvd`). Change it only if you know the field was saved at another interval.
- The slider under **Show the field at time** colours the map by flow speed at any time.
- The tool checks the **spin-up**: the flow starts from rest, and the panel reports when the
  domain-mean speed has settled, i.e. stays within a band around its level over the last 30 % of the
  field (never before the boundary ramp-up ends). Particles are started after that time by default.

### Step 2: Spawn edge

![Step 2: the inflow edge selected](images/particles_2_edges.png)

The boundary is split into edges at corners and where the flow through it changes:

| Colour | Edge |
|---|---|
| green | water flows in |
| orange | water flows out |
| grey | shore |

The inflow edges are selected to start with (yellow). Click an edge on the map or in the list
to choose it instead; Shift-click adds or removes edges. The list shows each edge's length and the
mean speed of water flowing in through it.

### Step 3: Release & settings

![Step 3: release settings; the black dots show one release](images/particles_3_settings.png)

| Setting | Default | Meaning |
|---|---|---|
| Particles per release | 100 | spread along the chosen edges |
| Release every (s) | 10 | 0 releases once, at the start |
| Start distance from edge (m) | 1 | particles start this far inside the water |
| Simulated time (s) | 600 | |
| Time step (s) | 1 | particle integration step |
| Diffusivity D (m²/s) | 0.05 | random walk, displacement √(2 D Δt) per step; 0 turns it off |
| Field time at start (s) | end of spin-up | field time at particle time 0 |
| Random seed | 1 | same seed and settings give the same trajectories |
| Write CSV every N steps | 1 | keep 1 if `particle_sampling` uses the file |
| Placement along the edge | even | `even` spacing or `random` positions |

The black dots on the map show one release. The panel shows the number of releases and particles
and warns when the run reaches past the end of the field (the last snapshot is then held) or
starts during the spin-up.

Set the **Output CSV** path. The default is
`lagrangian_sim/outputs/<field>/<field>_particles.csv`.

### Step 4: Run & view

![Particle playback](images/particles_run.gif)

Press **Run**. Particles appear live while the CSV is written; **Stop** ends the run early and
keeps what was written.

After the run:

- **Play** replays the run at 1×, 5×, 20× or 60×.
- Drag the slider to any time.
- Particles are coloured by release, and the background shows the flow speed at that time.
- **Open output folder** shows the files.

![Step 4: after the run, with the spin-up crop section](images/particles_4_run.png)

**Crop the spin-up from the field.** The plot shows the domain-mean speed over the whole field,
the settled band and the crop time (prefilled with the detected end of the spin-up). **Write
cropped field** creates `velocity_fields/<name>_from<T>s/`, a copy that starts at that time and is
renumbered from 0. The snapshots are hard links, so it takes no extra disk space. Use the cropped
field for both the particle simulation (load it in step 1) and the vehicle current (point
`tools/vtu_converter` at its `raw/Velocity2d`), so both start after the spin-up.

## 4. Method

| Part | Choice |
|---|---|
| Integration | second-order midpoint (RK2) with time step Δt |
| Velocity in space | linear within each mesh triangle |
| Velocity in time | linear between consecutive snapshots |
| Diffusion | random walk √(2 D Δt) ξ, ξ ~ N(0, 1) per component |
| Leaving the domain | a particle that leaves the mesh is marked `exited` and no longer moved |

## 5. Output

```text
lagrangian_sim/outputs/<field>/<name>.csv
lagrangian_sim/outputs/<field>/<name>.json
```

The CSV has one row per particle per written step:

| Column | Meaning |
|---|---|
| `particle_id` | unique particle number |
| `generation` | release number (0 = first release) |
| `step`, `time` | step number and particle time (s), starting at 0 |
| `x`, `y` | position (m, Gazebo world) |
| `u`, `v` | flow velocity at the particle (m/s) |
| `status` | `released`, `active` or `exited` |
| `vtu_frame`, `vtu_file` | snapshot used |

The CSV `time` starts at 0; the field is read at *field time at start* + `time`. The `.json`
file records every setting, the chosen edges and their coordinates, so a run can be reported and
repeated exactly.

## 6. Use the trajectories in an experiment

Pass the CSV to the sampling node:

```bash
ros2 run particle_sampling particle_sampling_node --ros-args \
  -p csv_path:=$PWD/lagrangian_sim/outputs/<field>/<name>.csv
```

## Command-line alternative

`lagrangian_sim/simulate_lagrangian_particles.py` runs the same integrator from a JSON config,
without the UI (seeding in a rectangle or along the upstream mesh edge):

```bash
python3 lagrangian_sim/simulate_lagrangian_particles.py --config lagrangian_sim/config.example.json
```
