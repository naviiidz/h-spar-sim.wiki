# H-SPAR Wiki

H-SPAR couples precomputed water-current fields with a Gazebo/VRX surface vehicle and with
Lagrangian particle transport. The two tools below prepare the inputs:

| Page | What it produces | Tool |
|---|---|---|
| [[Generating Flow Fields]] | Time-varying velocity field of a water region in a Gazebo world | `tools/flow_generator` |
| [[Generating Particle Trajectories]] | Particle trajectories released from chosen boundary edges of a velocity field | `tools/particle_simulator` |

![Particles released from the inflow edge of the Sydney Regatta field](images/particles_run.gif)

*Particles released from the inflow edge of a Sydney Regatta field, played back in the particle simulator.*

Typical order:

1. Generate a flow field for the region the vehicle operates in.
2. Generate particle trajectories in that field.
3. Run the vehicle experiments (see the repository README); the vehicle reads the current from
   the field, and `particle_sampling` reads the particle trajectories.

All coordinates are in the **Gazebo world frame** (x, y in metres), so fields, particles and the
vehicle line up without conversion.
