<!-- Contact Model: Sintering  -->

------------------------------------------------------------------------

During modeling of sintering process rotation of particles is not
considered.

## Velocities

![\\bar{v}\_{rel} = \\bar{v}\_2 - \\bar{v}\_1](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%7D%20%3D%20%5Cbar%7Bv%7D_2%20-%20%5Cbar%7Bv%7D_1 "\bar{v}_{rel} = \bar{v}_2 - \bar{v}_1")

![\\bar{v}\_{rel,n}=\\bar{r}\_n\\cdot(\\bar{r}\_n\\cdot\\bar{v}\_{rel})](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%2Cn%7D%3D%5Cbar%7Br%7D_n%5Ccdot%28%5Cbar%7Br%7D_n%5Ccdot%5Cbar%7Bv%7D_%7Brel%7D%29 "\bar{v}_{rel,n}=\bar{r}_n\cdot(\bar{r}_n\cdot\bar{v}_{rel})")

![\\bar{v}\_{rel,t}=\\bar{v}\_{rel}-\\bar{v}\_{rel,n}](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%2Ct%7D%3D%5Cbar%7Bv%7D_%7Brel%7D-%5Cbar%7Bv%7D_%7Brel%2Cn%7D "\bar{v}_{rel,t}=\bar{v}_{rel}-\bar{v}_{rel,n}")

## Additional parameters

![\\xi\_n=r\_1+r\_2-\|O\_2-O\_1\|](https://latex.codecogs.com/png.latex?%5Cxi_n%3Dr_1%2Br_2-%7CO_2-O_1%7C "\xi_n=r_1+r_2-|O_2-O_1|")

![R^\* = \\frac{r\_1 \\cdot r\_2}{r\_1 + r\_2}](https://latex.codecogs.com/png.latex?R%5E%2A%20%3D%20%5Cfrac%7Br_1%20%5Ccdot%20r_2%7D%7Br_1%20%2B%20r_2%7D "R^* = \frac{r_1 \cdot r_2}{r_1 + r_2}")

![a\_s=(4 \\cdot R^\* \\cdot \\xi\_n )^{0.5}](https://latex.codecogs.com/png.latex?a_s%3D%284%20%5Ccdot%20R%5E%2A%20%5Ccdot%20%5Cxi_n%20%29%5E%7B0.5%7D "a_s=(4 \cdot R^* \cdot \xi_n )^{0.5}")

## Normal force

![F\_n=1.125 \\cdot \\pi \\cdot 2 \\cdot R^\* \\cdot \\gamma - v\_{rel,n} \\cdot \\pi \\cdot \\frac{a\_s^4}{8 \\cdot D}](https://latex.codecogs.com/png.latex?F_n%3D1.125%20%5Ccdot%20%5Cpi%20%5Ccdot%202%20%5Ccdot%20R%5E%2A%20%5Ccdot%20%5Cgamma%20-%20v_%7Brel%2Cn%7D%20%5Ccdot%20%5Cpi%20%5Ccdot%20%5Cfrac%7Ba_s%5E4%7D%7B8%20%5Ccdot%20D%7D "F_n=1.125 \cdot \pi \cdot 2 \cdot R^* \cdot \gamma - v_{rel,n} \cdot \pi \cdot \frac{a_s^4}{8 \cdot D}")

## Tangential force

![F\_t = v\_{rel,t} \\cdot (-0.01) \\cdot \\pi \\cdot a\_s^2 \\cdot \\frac{(2\\cdot R^\*)^2}{8D}](https://latex.codecogs.com/png.latex?F_t%20%3D%20v_%7Brel%2Ct%7D%20%5Ccdot%20%28-0.01%29%20%5Ccdot%20%5Cpi%20%5Ccdot%20a_s%5E2%20%5Ccdot%20%5Cfrac%7B%282%5Ccdot%20R%5E%2A%29%5E2%7D%7B8D%7D "F_t = v_{rel,t} \cdot (-0.01) \cdot \pi \cdot a_s^2 \cdot \frac{(2\cdot R^*)^2}{8D}")

## Summarized forces and moments acting on particle (wall)

![\\bar F\_{tot} = \\bar F\_n + \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7Btot%7D%20%3D%20%5Cbar%20F_n%20%2B%20%5Cbar%20F_t "\bar F_{tot} = \bar F_n + \bar F_t")

![\\bar F\_{1} = \\bar F\_n + \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7B1%7D%20%3D%20%5Cbar%20F_n%20%2B%20%5Cbar%20F_t "\bar F_{1} = \bar F_n + \bar F_t")

![\\bar F\_{2} = -\\bar F\_n - \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7B2%7D%20%3D%20-%5Cbar%20F_n%20-%20%5Cbar%20F_t "\bar F_{2} = -\bar F_n - \bar F_t")

**Literatur** Bessler R., da Silva M.R., do Rosario J.J., Dosta M.,
Heinrich S., Janssen R. (**2015**). Sintering Simulation of Periodic
Macro Porous Alumina, Journal of Americ. **Ceramic Society 98,
3496-3502**.

Parhami F., McMeeking R. (**1998**). A network model for initial stage
sintering, **Mech. Mat. 2, 111–124**.

Martin C., Bordia R. (**2009**). The effect of a substrate on the
sintering of constrained films, **Acta Mater. 2, 549–558**.

| Symbol                                                                                                                         | Description                                                    |
|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| ![\\bar F\_n,\\, \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_n%2C%5C%2C%20%5Cbar%20F_t "\bar F_n,\, \bar F_t") | Force in normal and tangential directions \[N\]                |
| ![O\_1,\\,O\_2](https://latex.codecogs.com/png.latex?O_1%2C%5C%2CO_2 "O_1,\,O_2")                                              | Centers of contact partners \[m\]                              |
| ![R^\*](https://latex.codecogs.com/png.latex?R%5E%2A "R^*")                                                                    | Equivalent radius \[m\]                                        |
| ![r\_1,\\,r\_2](https://latex.codecogs.com/png.latex?r_1%2C%5C%2Cr_2 "r_1,\,r_2")                                              | Particle radii \[m\]                                           |
| ![\\bar r\_c](https://latex.codecogs.com/png.latex?%5Cbar%20r_c "\bar r_c")                                                    | Contact vector \[m\]                                           |
| ![\\bar r\_n](https://latex.codecogs.com/png.latex?%5Cbar%20r_n "\bar r_n")                                                    | Normalized contact vector \[-\]                                |
| ![\\bar v\_{rel}](https://latex.codecogs.com/png.latex?%5Cbar%20v_%7Brel%7D "\bar v_{rel}")                                    | Relative velocity \[m/s\]                                      |
| ![\\bar v\_1,\\, \\bar v\_2](https://latex.codecogs.com/png.latex?%5Cbar%20v_1%2C%5C%2C%20%5Cbar%20v_2 "\bar v_1,\, \bar v_2") | Velocities of contact partners \[m/s\]                         |
| ![\\Delta\\bar\\xi\_t](https://latex.codecogs.com/png.latex?%5CDelta%5Cbar%5Cxi_t "\Delta\bar\xi_t")                           | Increment of tangential displacement in the current step \[m\] |
| ![\\gamma](https://latex.codecogs.com/png.latex?%5Cgamma "\gamma")                                                             | Surface energy \[\]                                            |
| ![\\xi\_n](https://latex.codecogs.com/png.latex?%5Cxi_n "\xi_n")                                                               | Normal overlap \[m\]                                           |
