<!-- Contact Model: Hertz  -->

------------------------------------------------------------------------

The normal overlap $\xi_n$ and the equivalent radius $R^*$ are calculated from
the contact radii $r_{c,1}, r_{c,2}$ – the distance at which particles interact,
which equals the particle radius unless set otherwise. Moments and rolling
friction use the particle radii $r_1, r_2$, which carry the mass and the moment
of inertia.

## Velocities

```math
\bar{v}_{rel} = \bar{v}_2 - \bar{v}_1 + \bar{\omega}_1 \times \bar{r}_c - \bar{\omega}_2 \times \bar{r}_{c_2}
```

```math
\bar{v}_{rel,n}=\bar{r}_n\cdot(\bar{r}_n\cdot\bar{v}_{rel})
```

```math
\bar{v}_{rel,t}=\bar{v}_{rel}-\bar{v}_{rel,n}
```

## Additional parameters

```math
\gamma_{12} = \sqrt{\gamma_1\gamma_2}
```

```math
R^* = \frac{r_{c,1} \cdot r_{c,2}}{r_{c,1} + r_{c,2}}
```

```math
M^* = \frac{m_1 \cdot m_2}{m_1 + m_2}
```

## Normal force

```math
a=\sqrt{\xi_{n}\ R^*}
```

```math
F_n^{JKR} = \frac{4a^3E^*}{3R^*}-\sqrt{8\pi E^* \gamma_{12}a^3}-\bar r_n \cdot sgn(\bar v_{rel,n} \cdot r_n ) \cdot 1.8257 \alpha \cdot |\bar v_{rel,n} \cdot |\sqrt{k_n \cdot M^* }
```

## Tangential (shear) force

```math
\Delta\bar{\xi}_t = \bar{v}_{rel,t}\cdot \Delta t
```

```math
k_t = 8 \cdot G^* \cdot \sqrt{R^* \xi_n }
```

```math
\Delta \bar{F}_t = [ k_t \cdot \Delta \bar{\xi}_t - 1.8257 \cdot \alpha \cdot \bar{v}_{rel,t} \cdot \sqrt{k_t\cdot M^* }]
```

```math
\bar{F}_{t,pr}^{cor} = \bar{F}_{t,pr}-\bar{r}_n \cdot (\bar{r}_n \cdot \bar{F}_{t,pr} )
```

```math
\bar{F}_{t,pr}^{cor} = \bar{F}_{t,pr}^{cor} \cdot |\bar F_{t,pr}|\, / \,|\bar F_{t,pr}^{cor} |
```

```math
\bar F_t = \bar F_{t,pr}^{cor} + \Delta \bar F_t
```

if

```math
|\bar F_t| > \mu_{sl}\cdot |\bar F_n |
```

then

```math
\bar F_t = \mu_{sl} \cdot |\bar F_n | \cdot \frac{\bar F_t}{|\bar F_t|}
```

## Rolling friction

```math
\bar M_{ro,1} = -\mu_{ro} \cdot |\bar F_n| \cdot r_1 \cdot \frac{\bar\omega_1}{|\bar\omega_1|}
```

```math
\bar M_{ro,2} = -\mu_{ro} \cdot |\bar F_n| \cdot r_2 \cdot \frac{\bar\omega_2}{|\bar\omega_2|}
```

## Summarized forces and moments acting on particle

```math
\bar F_{tot} = \bar F_n + \bar F_t
```

```math
\bar F_{1} = \bar F_n + \bar F_t
```

```math
\bar F_{2} = -\bar F_n - \bar F_t
```

```math
\bar M_{tot,1} = \bar r_n \times \bar F_t \cdot r_1 + \bar M_{ro,1}
```

```math
\bar M_{tot,2} = -\bar r_n \times \bar F_t \cdot r_2 + \bar M_{ro,2}
```

## Literature

1.  Johnson K.L., Kendall K., Roberts A.D. (**1971**). Surface energy
    and the contact of elastic solids,**A. Math. Phys. Sci. 324**

| Symbol                                                                                                                      | Description                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| $a$                                                                   | Radius of the contact area \[m\]                               |
| $\bar F_n, \bar F_t$  | Force in normal and tangential directions \[N\]                |
| $\bar F_{t,pr}$                             | Tangential force on previous iteration \[N\]                   |
| $G^*$                                                                 | Equivalent shear modulus\[Pa\]                                 |
| $k_n, k_t$                                             | Spring constant \[N/m\]                                        |
| $M^*$                                                                 | Equivalent mass \[kg\]                                         |
| $\bar M_{ro}$                                     | Moment due to the rolling friction \[N\]                       |
| $m_1, m_2$                                             | Particle masses \[kg\]                                         |
| $R^*$                                                                 | Equivalent radius \[m\]                                        |
| $r_1, r_2$                                             | Particle radii \[m\]                                           |
| $r_{c,1}, r_{c,2}$                                     | Particle contact radii \[m\]                                   |
| $\bar r_c$                                                   | Contact vector \[m\]                                           |
| $\bar r_n$                                                   | Normalized contact vector \[-\]                                |
| $\bar v_{rel}$                                  | Relative velocity \[m/s\]                                      |
| $\bar v_1, \bar v_2$  | Velocities of contact partners \[m/s\]                         |
| $\alpha$                                                           | Damping parameter \[-\]                                        |
| $\Delta\bar\xi_t$                            | Increment of tangential displacement in the current step \[m\] |
| $\gamma_{surf}$                                 | Surface energy \[J/m2\]                                        |
| $\mu_{ro}, \mu_{sl}$ | Coefficient of rolling friction and sliding friction \[-\]     |
| $\xi_n$                                                              | Normal overlap \[m\]                                           |
| $\omega_1, \omega_2$           | Rotation velocities of particles \[rad/s\]                     |
