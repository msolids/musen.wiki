<!-- Solid Bonds  -->



 [[_TOC_]]

 --- 


<figure>
<a href="media/bond_models/ppwithbond.png" target="_blank">
<img src="media/bond_models/ppwithbond.png" height="200" align="middle">
</a>
</figure>

## Bond properties 

$`L_b(t)=|O_2-O_1|`$ (Recalculated in each step)

$`L_{init}=L_b(t=0)`$

$`I=\frac{\pi\cdot R_b^4}{4}`$

$`J=\frac{\pi\cdot R_b^4}{2}`$

$`A_b=\pi\cdot R_b^2`$


## Contact vector 

$`\bar{r}_c=O_2-O_1`$

$`\bar{r}_n=\frac{O_2-O_1}{|O_2-O_1 |}`$

## Velocities 

$`\bar{v}_{rel}=\bar{v}_2-\bar{v}_1-\frac{(\bar{\omega}_1+\bar{\omega}_2)\times\bar{r}_c}{2}`$

$`\bar{\omega}_{rel}=\bar{\omega}_1-\bar{\omega}_2`$

$`\bar{\omega}_{rel,n}=\bar{r}_n\cdot(\bar{r}_n\cdot\bar{\omega}_{rel})`$

$`\bar{\omega}_{rel,t}=\bar{\omega}_{rel}-\bar{\omega}_{rel,n}`$

$`\bar{v}_{rel,n}=\bar{r}_n\cdot(\bar{r}_n\cdot\bar{v}_{rel})`$

$`\bar{v}_{rel,t}=\bar{v}_{rel}-\bar{v}_{rel,n}`$

$`\Delta\bar{\delta}_{\omega n,b}=\bar{\omega}_{rel,n}\cdot\Delta t`$

$`\Delta\bar{\delta}_{\omega t,b}=\bar{\omega}_{rel,t}\cdot\Delta t`$

$`\Delta\bar{\delta}_t=\bar{v}_{rel,t}\cdot \Delta t`$

## Forces and Moments 

## Elastic bond 

### Force and moment in normal direction

$`\bar{F}_{n,b}=\bar{r}_n\times(L_b-L_{init})\cdot\frac{E}{L_{init}}\cdot A_b `$

$`\bar{M}_{n,b}=T\cdot \bar{M}_{n,b}+\Delta\vec{\delta}_{ωn,b}\cdot\frac{E}{2L_{init}(1+\nu)}\cdot J`$

In some literature sources $`\bar{M}_{n,b}`$ is also named as torsional moment (Shen et al., 2016).

### Force and moment in shear direction

$`\bar{F}_{t,b}=T\cdot \bar{F}_{t,b}+\Delta\bar{\delta}_t\cdot \frac{E}{2L_{init} (1+\nu)}\cdot A_b`$

$`\bar{M}_{t,b}=T\cdot\bar{M}_{t,b}+\Delta\vec{\delta}_{\omega t,b}\cdot \frac{E}{L_{init}}\cdot I`$

In some literature sources $`\bar{M}_{t,b}`$ is also named as rolling or bending moment (Shen et al., 2016).

### Total forces and moment

$`F_{n,tot}=F_{n,b}`$

$`F_{t,tot}=F_{t,b}`$

$`M_{tot}=M_{t,b}+M_{n,b}+\frac{r_c}{2}\cdot F_{t,b
}`$

## Kelvin-Voigt model 

### Force and moment in normal direction

$`\bar{F}_{n,b}=\bar{r}_n\times(L_b-L_{init})\cdot\frac{E}{L_{init}}\cdot A_b `$

$`\bar{F}_{n,diss}=\frac{\bar{v}_{rel,n}}{L_{init}} \cdot \eta \cdot A_b`$

$`\bar{M}_{n,b}=T\cdot \bar{M}_{n,b}+\Delta\vec{\delta}_{ωn,b}\cdot\frac{E}{2L_{init}(1+\nu)}\cdot J`$

### Force and moment in shear direction

$`\bar{F}_{t,b}=T\cdot \bar{F}_{t,b}+\Delta\bar{\delta}_t\cdot \frac{E}{2L_{init} (1+\nu)}\cdot A_b`$

$`\bar{F}_{t,diss}=\frac{\bar{v}_{rel,t}}{L_{init}} \cdot \eta \cdot A_b`$

$`\bar{M}_{t,b}=T\cdot\bar{M}_{t,b}+\Delta\vec{\delta}_{\omega t,b}\cdot \frac{E}{L_{init}}\cdot I`$

### Total forces

$`\bar{F}_{t,tot}=\bar{F}_{t,b}+\bar{F}_{t,diss}`$

$`\bar{F}_{n,tot}=\bar{F}_{n,b}+\bar{F}_{n,diss}`$

## Maxwell model 

Forces and moments which are acting at the time point ($`t+\Delta t`$) are calculated as increment to the values on the previous time step ($`t`$).
Additional definitions:

$`k_n=E`$

$`k_t=\frac{E}{2(1+\nu)}`$

$`\tau_n=\frac{\eta}{k_n}`$

$`\tau_t=\frac{\eta}{k_t}`$

### Force and moment in normal direction

$`\bar{F}_{n,b}^{t+∆t}=T\cdot\bar{F}_{n,b}^t\cdot(1-\frac{∆t}{τ_n})+∆\bar{δ}_n\cdot k_n \cdot \frac{A_b}{L_{init}}`$

$`\bar{M}_{n,b}^{t+∆t}=T\cdot \bar{M}_{n,b}^t+∆\bar{δ}_{ωn,b}\cdot \frac{k_t}{L_{init}}\cdot J`$

### Force and moment in shear direction

$`\bar{F}_{t,b}^{t+∆t}=T\cdot\bar{F}_{t,b}^t\cdot(1-\frac{∆t}{τ_t})+∆\bar{δ}_t\cdot k_t \cdot \frac{A_b}{L_{init}}`$

$`\bar{M}_{t,b}^{t+∆t}=T\cdot \bar{M}_{t,b}^t+∆\bar{δ}_{ωt,b}\cdot \frac{k_n}{L_{init}}\cdot I`$

### Total forces and moment

$`F_{n,tot}=F_{n,b}`$

$`F_{t,tot}=F_{t,b}`$

$M_{tot}=M_{t,b}+M_{n,b}+\frac{r_c}{2}\cdot F_{t,b
}$

## Breakage criteria 

$`\frac{F_{n,tot}}{A_b} +\frac{M_{t,b}\cdot R_b}{I}=\sigma_{max}`$

$`\frac{F_{t,tot}}{A_b} +\frac{M_{n,b}\cdot R_b}{J}=\tau_{max}`$

Some of materials do not break during compression. To consider this the option **Compressive Breakage** can be used. If this option is disabled, then breakage condition for normal strength ($`\sigma_{max}$) is analyzed only when the length of the bond $L_b$ is larger than initial length $L_{init}`$ (bond situated in elongated state).

| Symbol   | Description   |
 | ----------- | ----------- |
|$`A_b`$|Cross-cut surface of the bond [m<sup>2</sup>]|
|$`\Delta\bar{\delta}_{\omega n,b}, \Delta \bar{\delta}_{\omega t,b}`$|Increment of displacement (in current step) between particles in contact point due to the rotational velocities [m]  |
|$`\Delta\bar{\delta}_{t}`$|Tangential displacement in the current step [m]  |
|$`\eta`$|Dynamic viscosity [Pa s]  |
|$`E`$|Young modulus for particle or bond [Pa]  |
|$`I,J`$|Moments of inertia of the bond [m<sup>3</sup>]  |
|$`k_n, k_t`$|Spring constant [Pa]  |
|$`L_b`$|Current bond length [m]  |
|$`L_{init}`$|Initial bond length [m]  |
|$`O_1,O_2`$|Centers of contact partners [m]  |
|$`r_1,r_2`$|Particle radii [m]  |
|$`r_b`$|Bond radius [m]  |
|$`T`$|Transformation matrix (to consider rotation of the bond in the global coordinate system) [-]  |
|$`\bar{\omega}_1, \bar{\omega}_2`$|Rotation velocities of particles [rad/s]  |

## Literature
1. Dosta M., Antonyuk S., Heinrich S. (**2013**). Multiscale simulation of agglomerates breakage in fluidized beds, __Industrial Engineering Chemistry Research 52, 11275-11281__.
1. Kozhar S., Dosta M., Antonyuk S., Heinrich S., Gilson L., Bröckel U. (**2015**). DEM simulations of amorphous irregular shaped micrometer-sized titania agglomerates at compression, __Advanced Powder Technology 26, 767-777__.
1. Potyondy D.O., Cundall P.A. (**2004**). A bonded-particle model for rock, __Int. J. of Rock Mechanics and Mining Sci. 41, 1329-1364__.
1. Shen Z., Jiang M., Thornton C. (**2016**). DEM simulation of bonded granular material. Part I: Contact model and application to cemented sand, __Computers and Geotechnics 75, 192-209__.
