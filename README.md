# Four-Bar Mechanism Kinematics & Simulation

A Python-based analytical solver and visualization tool for planar **four-bar linkage mechanisms**. It computes joint positions, angular velocities, angular accelerations, and linear velocity vectors across a full cycle of crank rotation.

## Features
- **Position Analysis:** Solves closed-loop vector equations using `arctan2` for quadrant-safe angle determination ($\theta_3, \theta_4$).
- **Velocity & Acceleration Analysis:** Solves linear matrix systems for link angular velocities ($\omega_3, \omega_4$), angular accelerations ($\alpha_3, \alpha_4$), and coupler joint linear velocities ($V_A, V_B$).
- **Dynamic Visualization:** Animates linkage motion with real-time velocity vector arrows (`quiver`) and kinematic readouts using `matplotlib.animation`.

## Simulations

### 1. Crank-Rocker Mechanism (Standard Configuration)
![Crank-Rocker Simulation](./img/crank_rocker.gif)

### 2. Double-Crank / Alternate Linkage Configuration
![Alternate Linkage Simulation](./img/double_crank.gif)
