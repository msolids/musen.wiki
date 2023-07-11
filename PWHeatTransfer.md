# Particle-Wall Model: Heat Transfer

Heat flow between colliding particle and wall.

```math
\dot{Q} = h A f_{res} \left( T_{w} - T_{p} \right)
```
```math
A = \pi R_{c}^{2}
```
```math
R_{c} = \sqrt{R_{p} \delta_{n}}
```

Integration of heat is done as:
```math
\dot{Q}_{p} = +\dot{Q}
```
```math
T_{p} = T_{p} + \frac{\dot{Q}_{p}}{C_{p} m_{p}} \Delta t_{sim}
```

| Symbol           | Parameter name            | Description                                                    |
|------------------|---------------------------|----------------------------------------------------------------|
| $\delta_{n}$     |                           | Normal overlap \[m\]                                           |
| $A$              |                           | Contact area \[m<sup>2</sup>\]                                 |
| $C_{p}$          |                           | Particle heat capacity \[J/kg/K\]                              |
| $f_{res}$        | RESISTIVITY_FACTOR        | Thermal conduction resistivity factor \[-\]                    |
| $h$              | HEAT_TRANSFER_COEFF       | Heat transfer coefficient \[W/(m<sup>2</sup>K)\]               |
| $m_{p}$          |                           | Particle mass \[kg\]                                           |
| $\dot{Q}$        |                           | Heat flow due to heat exchange \[W\]                           |
| $`\dot{Q}_{p}`$  |                           | Particle heat flow \[W\]                                       |
| $R_{c}$          |                           | Contact radius \[m\]                                           |
| $R_{p}$          |                           | Particle radius \[m\]                                          |
| $\Delta t_{sim}$ |                           | Simulation time step \[s\]                                     |
| $T_{p}$          |                           | Particle temperature \[K\]                                     |
| $T_{w}$          | WALL_TEMPERATURE          | Wall temperature \[K\]                                         |
