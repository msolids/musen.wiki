<!-- Hertz-Mindlin model with linear cohesion  -->

------------------------------------------------------------------------

This is soft-sphere model which is used to calculate particle-particle
or particle wall contact. In both cases calculations are similar,
however, when particle-wall contact is calculated, then particle radius
and mass are considered as equivalent radius
![R^\*](https://latex.codecogs.com/png.latex?R%5E%2A "R^*") and mass
![M^\*](https://latex.codecogs.com/png.latex?M%5E%2A "M^*").

## Velocities

![\\bar{v}\_{rel} = \\bar{v}\_2 - \\bar{v}\_1 + \\bar{\\omega}\_1 \\times \\bar{r}\_c - \\bar{\\omega}\_2 \\times \\bar{r}\_{c\_2}](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%7D%20%3D%20%5Cbar%7Bv%7D_2%20-%20%5Cbar%7Bv%7D_1%20%2B%20%5Cbar%7B%5Comega%7D_1%20%5Ctimes%20%5Cbar%7Br%7D_c%20-%20%5Cbar%7B%5Comega%7D_2%20%5Ctimes%20%5Cbar%7Br%7D_%7Bc_2%7D "\bar{v}_{rel} = \bar{v}_2 - \bar{v}_1 + \bar{\omega}_1 \times \bar{r}_c - \bar{\omega}_2 \times \bar{r}_{c_2}")

![\\bar{v}\_{rel,n}=\\bar{r}\_n\\cdot(\\bar{r}\_n\\cdot\\bar{v}\_{rel})](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%2Cn%7D%3D%5Cbar%7Br%7D_n%5Ccdot%28%5Cbar%7Br%7D_n%5Ccdot%5Cbar%7Bv%7D_%7Brel%7D%29 "\bar{v}_{rel,n}=\bar{r}_n\cdot(\bar{r}_n\cdot\bar{v}_{rel})")

![\\bar{v}\_{rel,t}=\\bar{v}\_{rel}-\\bar{v}\_{rel,n}](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%2Ct%7D%3D%5Cbar%7Bv%7D_%7Brel%7D-%5Cbar%7Bv%7D_%7Brel%2Cn%7D "\bar{v}_{rel,t}=\bar{v}_{rel}-\bar{v}_{rel,n}")

## Additional parameters

![\\alpha = \\frac{\\ln(e)}{\\sqrt{\\pi^2 + \\ln^2(e)}}](https://latex.codecogs.com/png.latex?%5Calpha%20%3D%20%5Cfrac%7B%5Cln%28e%29%7D%7B%5Csqrt%7B%5Cpi%5E2%20%2B%20%5Cln%5E2%28e%29%7D%7D "\alpha = \frac{\ln(e)}{\sqrt{\pi^2 + \ln^2(e)}}")

![O\_{21}=\|O\_2-O\_1\|](https://latex.codecogs.com/png.latex?O_%7B21%7D%3D%7CO_2-O_1%7C "O_{21}=|O_2-O_1|")

![R^\* = \\frac{r\_1 \\cdot r\_2}{r\_1 + r\_2}](https://latex.codecogs.com/png.latex?R%5E%2A%20%3D%20%5Cfrac%7Br_1%20%5Ccdot%20r_2%7D%7Br_1%20%2B%20r_2%7D "R^* = \frac{r_1 \cdot r_2}{r_1 + r_2}")

![M^\* = \\frac{m\_1 \\cdot m\_2}{m\_1 + m\_2}](https://latex.codecogs.com/png.latex?M%5E%2A%20%3D%20%5Cfrac%7Bm_1%20%5Ccdot%20m_2%7D%7Bm_1%20%2B%20m_2%7D "M^* = \frac{m_1 \cdot m_2}{m_1 + m_2}")

![E^\*=\\left(\\frac{1-\\nu^2\_1}{E\_1}+\\frac{1-\\nu^2\_2}{E\_2}\\right)^{-1}](https://latex.codecogs.com/png.latex?E%5E%2A%3D%5Cleft%28%5Cfrac%7B1-%5Cnu%5E2_1%7D%7BE_1%7D%2B%5Cfrac%7B1-%5Cnu%5E2_2%7D%7BE_2%7D%5Cright%29%5E%7B-1%7D "E^*=\left(\frac{1-\nu^2_1}{E_1}+\frac{1-\nu^2_2}{E_2}\right)^{-1}")

![A\_c=\\pi\\xi\_n R^\*](https://latex.codecogs.com/png.latex?A_c%3D%5Cpi%5Cxi_n%20R%5E%2A "A_c=\pi\xi_n R^*")

## Normal force

![k\_n=2E^\*\\sqrt{\\xi\_{n}\\cdot R^\*}](https://latex.codecogs.com/png.latex?k_n%3D2E%5E%2A%5Csqrt%7B%5Cxi_%7Bn%7D%5Ccdot%20R%5E%2A%7D "k_n=2E^*\sqrt{\xi_{n}\cdot R^*}")

![\\bar F\_n = - \\bar r\_n \\cdot \\frac{2}{3} \\xi\_n \\cdot k\_n -\\bar{r}\_n \\cdot sgn(\\bar{v}\_{rel,n} \\cdot \\bar{r}\_n) \\cdot 1.8257 \\cdot \\alpha \\cdot \|\\bar{v}\_{rel,n}\|\\cdot \\sqrt{k\_n \\cdot M^\*}](https://latex.codecogs.com/png.latex?%5Cbar%20F_n%20%3D%20-%20%5Cbar%20r_n%20%5Ccdot%20%5Cfrac%7B2%7D%7B3%7D%20%5Cxi_n%20%5Ccdot%20k_n%20-%5Cbar%7Br%7D_n%20%5Ccdot%20sgn%28%5Cbar%7Bv%7D_%7Brel%2Cn%7D%20%5Ccdot%20%5Cbar%7Br%7D_n%29%20%5Ccdot%201.8257%20%5Ccdot%20%5Calpha%20%5Ccdot%20%7C%5Cbar%7Bv%7D_%7Brel%2Cn%7D%7C%5Ccdot%20%5Csqrt%7Bk_n%20%5Ccdot%20M%5E%2A%7D "\bar F_n = - \bar r_n \cdot \frac{2}{3} \xi_n \cdot k_n -\bar{r}_n \cdot sgn(\bar{v}_{rel,n} \cdot \bar{r}_n) \cdot 1.8257 \cdot \alpha \cdot |\bar{v}_{rel,n}|\cdot \sqrt{k_n \cdot M^*}")

## Tangential (shear) force

![\\Delta\\bar\\xi\_t = \\bar v\_{rel,t} \\cdot \\Delta t](https://latex.codecogs.com/png.latex?%5CDelta%5Cbar%5Cxi_t%20%3D%20%5Cbar%20v_%7Brel%2Ct%7D%20%5Ccdot%20%5CDelta%20t "\Delta\bar\xi_t = \bar v_{rel,t} \cdot \Delta t")

![k\_t=8\\cdot G^\*\\cdot\\sqrt{R^\*\\cdot\\xi\_n}](https://latex.codecogs.com/png.latex?k_t%3D8%5Ccdot%20G%5E%2A%5Ccdot%5Csqrt%7BR%5E%2A%5Ccdot%5Cxi_n%7D "k_t=8\cdot G^*\cdot\sqrt{R^*\cdot\xi_n}")

![\\Delta \\bar{F}\_t = \[ k\_t \\cdot \\Delta \\bar{\\xi}\_t - 1.8257 \\cdot \\alpha \\cdot \\bar{v}\_{rel,t}\|\\cdot \\sqrt{k\_t \\cdot M^\*} \]](https://latex.codecogs.com/png.latex?%5CDelta%20%5Cbar%7BF%7D_t%20%3D%20%5B%20k_t%20%5Ccdot%20%5CDelta%20%5Cbar%7B%5Cxi%7D_t%20-%201.8257%20%5Ccdot%20%5Calpha%20%5Ccdot%20%5Cbar%7Bv%7D_%7Brel%2Ct%7D%7C%5Ccdot%20%5Csqrt%7Bk_t%20%5Ccdot%20M%5E%2A%7D%20%5D "\Delta \bar{F}_t = [ k_t \cdot \Delta \bar{\xi}_t - 1.8257 \cdot \alpha \cdot \bar{v}_{rel,t}|\cdot \sqrt{k_t \cdot M^*} ]")

![\\bar{F}\_{t,pr}^{cor} = \\bar{F}\_{t,pr}-\\bar{r}\_n \\cdot (\\bar{r}\_n \\cdot \\bar{F}\_{t,pr} )](https://latex.codecogs.com/png.latex?%5Cbar%7BF%7D_%7Bt%2Cpr%7D%5E%7Bcor%7D%20%3D%20%5Cbar%7BF%7D_%7Bt%2Cpr%7D-%5Cbar%7Br%7D_n%20%5Ccdot%20%28%5Cbar%7Br%7D_n%20%5Ccdot%20%5Cbar%7BF%7D_%7Bt%2Cpr%7D%20%29 "\bar{F}_{t,pr}^{cor} = \bar{F}_{t,pr}-\bar{r}_n \cdot (\bar{r}_n \cdot \bar{F}_{t,pr} )")

![\\bar{F}\_{t,pr}^{cor} = \\bar{F}\_{t,pr}^{cor} \\cdot \|\\bar F\_{t,pr}\|\\, / \\,\|\\bar F\_{t,pr}^{cor} \|](https://latex.codecogs.com/png.latex?%5Cbar%7BF%7D_%7Bt%2Cpr%7D%5E%7Bcor%7D%20%3D%20%5Cbar%7BF%7D_%7Bt%2Cpr%7D%5E%7Bcor%7D%20%5Ccdot%20%7C%5Cbar%20F_%7Bt%2Cpr%7D%7C%5C%2C%20%2F%20%5C%2C%7C%5Cbar%20F_%7Bt%2Cpr%7D%5E%7Bcor%7D%20%7C "\bar{F}_{t,pr}^{cor} = \bar{F}_{t,pr}^{cor} \cdot |\bar F_{t,pr}|\, / \,|\bar F_{t,pr}^{cor} |")

![\\bar F\_t = \\bar F\_{t,pr}^{cor} + \\Delta \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_t%20%3D%20%5Cbar%20F_%7Bt%2Cpr%7D%5E%7Bcor%7D%20%2B%20%5CDelta%20%5Cbar%20F_t "\bar F_t = \bar F_{t,pr}^{cor} + \Delta \bar F_t")

if  
![\|\\bar F\_t\| &gt; \\mu\_{sl}\\cdot \|\\bar F\_n \|](https://latex.codecogs.com/png.latex?%7C%5Cbar%20F_t%7C%20%3E%20%5Cmu_%7Bsl%7D%5Ccdot%20%7C%5Cbar%20F_n%20%7C "|\bar F_t| > \mu_{sl}\cdot |\bar F_n |")

then
![\\bar F\_t = \\mu\_{sl} \\cdot \|\\bar F\_n \| \\cdot \\frac{\\bar F\_t}{\|\\bar F\_t\|}](https://latex.codecogs.com/png.latex?%5Cbar%20F_t%20%3D%20%5Cmu_%7Bsl%7D%20%5Ccdot%20%7C%5Cbar%20F_n%20%7C%20%5Ccdot%20%5Cfrac%7B%5Cbar%20F_t%7D%7B%7C%5Cbar%20F_t%7C%7D "\bar F_t = \mu_{sl} \cdot |\bar F_n | \cdot \frac{\bar F_t}{|\bar F_t|}")

## Rolling friction

![\\bar M\_{ro,1} = -\\mu\_{ro} \\cdot \|\\bar F\_n\| \\cdot r\_1 \\cdot \\frac{\\bar\\omega\_1}{\|\\bar\\omega\_1\|}](https://latex.codecogs.com/png.latex?%5Cbar%20M_%7Bro%2C1%7D%20%3D%20-%5Cmu_%7Bro%7D%20%5Ccdot%20%7C%5Cbar%20F_n%7C%20%5Ccdot%20r_1%20%5Ccdot%20%5Cfrac%7B%5Cbar%5Comega_1%7D%7B%7C%5Cbar%5Comega_1%7C%7D "\bar M_{ro,1} = -\mu_{ro} \cdot |\bar F_n| \cdot r_1 \cdot \frac{\bar\omega_1}{|\bar\omega_1|}")

![\\bar M\_{ro,2} = -\\mu\_{ro} \\cdot \|\\bar F\_n\| \\cdot r\_2 \\cdot \\frac{\\bar\\omega\_2}{\|\\bar\\omega\_2\|}](https://latex.codecogs.com/png.latex?%5Cbar%20M_%7Bro%2C2%7D%20%3D%20-%5Cmu_%7Bro%7D%20%5Ccdot%20%7C%5Cbar%20F_n%7C%20%5Ccdot%20r_2%20%5Ccdot%20%5Cfrac%7B%5Cbar%5Comega_2%7D%7B%7C%5Cbar%5Comega_2%7C%7D "\bar M_{ro,2} = -\mu_{ro} \cdot |\bar F_n| \cdot r_2 \cdot \frac{\bar\omega_2}{|\bar\omega_2|}")

## Summarized forces and moments acting on particle (wall)

![\\bar F\_{tot} = \\bar F\_n + \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7Btot%7D%20%3D%20%5Cbar%20F_n%20%2B%20%5Cbar%20F_t "\bar F_{tot} = \bar F_n + \bar F_t")

![\\bar F\_{1} = \\bar F\_n + \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7B1%7D%20%3D%20%5Cbar%20F_n%20%2B%20%5Cbar%20F_t "\bar F_{1} = \bar F_n + \bar F_t")

![\\bar F\_{2} = -\\bar F\_n - \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7B2%7D%20%3D%20-%5Cbar%20F_n%20-%20%5Cbar%20F_t "\bar F_{2} = -\bar F_n - \bar F_t")

![\\bar M\_{tot,1} = \\bar r\_n \\times \\bar F\_t \\cdot r\_1 + \\bar M\_{ro,1}](https://latex.codecogs.com/png.latex?%5Cbar%20M_%7Btot%2C1%7D%20%3D%20%5Cbar%20r_n%20%5Ctimes%20%5Cbar%20F_t%20%5Ccdot%20r_1%20%2B%20%5Cbar%20M_%7Bro%2C1%7D "\bar M_{tot,1} = \bar r_n \times \bar F_t \cdot r_1 + \bar M_{ro,1}")

![\\bar M\_{tot,2} = -\\bar r\_n \\times \\bar F\_t \\cdot r\_2 + \\bar M\_{ro,2}](https://latex.codecogs.com/png.latex?%5Cbar%20M_%7Btot%2C2%7D%20%3D%20-%5Cbar%20r_n%20%5Ctimes%20%5Cbar%20F_t%20%5Ccdot%20r_2%20%2B%20%5Cbar%20M_%7Bro%2C2%7D "\bar M_{tot,2} = -\bar r_n \times \bar F_t \cdot r_2 + \bar M_{ro,2}")

## Literature

1.  Hertz H. (**1882**). Über die Berührung fester elastischer Körper.
    **Journal die reine und angewandte Mathematik, 92, 156-171**.
2.  Tsuji Y., Tanaka T., Ishida T. (**1992**). Lagrangian numerical
    simulation of plug flow of cohesionless particles in horizontal
    pipe. **Powder Technology, 71 239-250**.

| Symbol                                                                                                                         | Description                                                    |
|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| ![A\_c](https://latex.codecogs.com/png.latex?A_c "A_c")                                                                        | Contact surface \[m<sup>2</sup>\]                              |
| ![E^\*](https://latex.codecogs.com/png.latex?E%5E%2A "E^*")                                                                    | Equivalent Young’s modulus \[Pa\]                              |
| ![E\_1,\\,E\_2](https://latex.codecogs.com/png.latex?E_1%2C%5C%2CE_2 "E_1,\,E_2")                                              | Young’s moduli of contact partners \[Pa\]                      |
| e                                                                                                                              | Restitution coefficient \[-\]                                  |
| ![\\bar F\_n,\\, \\bar F\_t](https://latex.codecogs.com/png.latex?%5Cbar%20F_n%2C%5C%2C%20%5Cbar%20F_t "\bar F_n,\, \bar F_t") | Force in normal and tangential directions \[N\]                |
| ![\\bar F\_{t,pr}](https://latex.codecogs.com/png.latex?%5Cbar%20F_%7Bt%2Cpr%7D "\bar F_{t,pr}")                               | Tangential force on previous iteration \[N\]                   |
| ![G^\*](https://latex.codecogs.com/png.latex?G%5E%2A "G^*")                                                                    | Equivalent shear modulus \[Pa\]                                |
| ![k\_{coh}](https://latex.codecogs.com/png.latex?k_%7Bcoh%7D "k_{coh}")                                                        | Cohesion energy density \[J/m<sup>3</sup>\]                    |
| ![M^\*](https://latex.codecogs.com/png.latex?M%5E%2A "M^*")                                                                    | Equivalent mass \[kg\]                                         |
| ![\\bar M\_{ro}](https://latex.codecogs.com/png.latex?%5Cbar%20M_%7Bro%7D "\bar M_{ro}")                                       | Moment due to the rolling friction \[N\]                       |
| ![m\_1,\\,m\_2](https://latex.codecogs.com/png.latex?m_1%2C%5C%2Cm_2 "m_1,\,m_2")                                              | Particle masses \[kg\]                                         |
| ![O\_1,\\,O\_2](https://latex.codecogs.com/png.latex?O_1%2C%5C%2CO_2 "O_1,\,O_2")                                              | Centers of contact partners \[m\]                              |
| ![R^\*](https://latex.codecogs.com/png.latex?R%5E%2A "R^*")                                                                    | Equivalent radius \[m\]                                        |
| ![r\_1,\\,r\_2](https://latex.codecogs.com/png.latex?r_1%2C%5C%2Cr_2 "r_1,\,r_2")                                              | Particle radii \[m\]                                           |
| ![\\bar r\_c](https://latex.codecogs.com/png.latex?%5Cbar%20r_c "\bar r_c")                                                    | Contact vector \[m\]                                           |
| ![\\bar r\_n](https://latex.codecogs.com/png.latex?%5Cbar%20r_n "\bar r_n")                                                    | Normalized contact vector \[-\]                                |
| ![\\bar v\_{rel}](https://latex.codecogs.com/png.latex?%5Cbar%20v_%7Brel%7D "\bar v_{rel}")                                    | Relative velocity \[m/s\]                                      |
| ![\\bar v\_1,\\, \\bar v\_2](https://latex.codecogs.com/png.latex?%5Cbar%20v_1%2C%5C%2C%20%5Cbar%20v_2 "\bar v_1,\, \bar v_2") | Velocities of contact partners \[m/s\]                         |
| ![\\Delta\\bar\\xi\_t](https://latex.codecogs.com/png.latex?%5CDelta%5Cbar%5Cxi_t "\Delta\bar\xi_t")                           | Increment of tangential displacement in the current step \[m\] |
| ![\\mu\_{ro},\\,\\mu\_{sl}](https://latex.codecogs.com/png.latex?%5Cmu_%7Bro%7D%2C%5C%2C%5Cmu_%7Bsl%7D "\mu_{ro},\,\mu_{sl}")  | Coefficient of rolling friction and sliding friction \[-\]     |
| ![\\omega\_1,\\,\\omega\_2](https://latex.codecogs.com/png.latex?%5Comega_1%2C%5C%2C%5Comega_2 "\omega_1,\,\omega_2")          | Rotation velocities of particles \[rad/s\]                     |
| ![\\xi\_n](https://latex.codecogs.com/png.latex?%5Cxi_n "\xi_n")                                                               | Normal overlap \[m\]                                           |
