<!-- Liquid Bonds: Mikami  -->

------------------------------------------------------------------------

<figure>
<a href="media/bond_models/mikami.png" target="_blank">
<img src="media/bond_models/mikami.png" width="300"> </a>
</figure>

## Bond properties

![L\_b](https://latex.codecogs.com/png.latex?L_b "L_b") - length of
liquid bridge, is the distance between particle surfaces

![R\_b](https://latex.codecogs.com/png.latex?R_b "R_b") – radius of
liquid bridge. It is assumed that radius does not change during
simulation. Bond radius cannot be larger than particle radius
(![R\_b\\leq R\_1\\,; R\_b \\leq R\_2](https://latex.codecogs.com/png.latex?R_b%5Cleq%20R_1%5C%2C%3B%20R_b%20%5Cleq%20R_2 "R_b\leq R_1\,; R_b \leq R_2"))

![h\_1,h\_2](https://latex.codecogs.com/png.latex?h_1%2Ch_2 "h_1,h_2") –
distances between end point of spheres and wetting points (boundary of
wetted/dry surfaces).
![h\_1\\leq R\_1\\,; h\_2\\leq R\_2](https://latex.codecogs.com/png.latex?h_1%5Cleq%20R_1%5C%2C%3B%20h_2%5Cleq%20R_2 "h_1\leq R_1\,; h_2\leq R_2")

![V\_b](https://latex.codecogs.com/png.latex?V_b "V_b") – volume of
liquid bridge. Volume calculated according to the position of particles
in the initial time point as:

![h\_1=R\_1-\\sqrt{(R\_1^2-R\_b^2 )}](https://latex.codecogs.com/png.latex?h_1%3DR_1-%5Csqrt%7B%28R_1%5E2-R_b%5E2%20%29%7D "h_1=R_1-\sqrt{(R_1^2-R_b^2 )}")

![h\_2=R\_2-\\sqrt{(R\_2^2-R\_b^2 )}](https://latex.codecogs.com/png.latex?h_2%3DR_2-%5Csqrt%7B%28R_2%5E2-R_b%5E2%20%29%7D "h_2=R_2-\sqrt{(R_2^2-R_b^2 )}")

![V\_b=\\pi\\cdot R\_b^2\\cdot (L\_b+h\_1+h\_2)-\\frac{\\pi\\cdot h\_1^2 (3R\_1-h\_1)}{3}-\\frac{\\pi\\cdot h\_2^2 (3R\_2-h\_2)}{3}](https://latex.codecogs.com/png.latex?V_b%3D%5Cpi%5Ccdot%20R_b%5E2%5Ccdot%20%28L_b%2Bh_1%2Bh_2%29-%5Cfrac%7B%5Cpi%5Ccdot%20h_1%5E2%20%283R_1-h_1%29%7D%7B3%7D-%5Cfrac%7B%5Cpi%5Ccdot%20h_2%5E2%20%283R_2-h_2%29%7D%7B3%7D "V_b=\pi\cdot R_b^2\cdot (L_b+h_1+h_2)-\frac{\pi\cdot h_1^2 (3R_1-h_1)}{3}-\frac{\pi\cdot h_2^2 (3R_2-h_2)}{3}")

## Main equations

![R^\*=\\frac{R\_1\\cdot R\_2}{R\_1+R\_2}](https://latex.codecogs.com/png.latex?R%5E%2A%3D%5Cfrac%7BR_1%5Ccdot%20R_2%7D%7BR_1%2BR_2%7D "R^*=\frac{R_1\cdot R_2}{R_1+R_2}")

![\\bar{v}\_{rel}=\\bar{v}\_2-\\bar{v}\_1-\\frac{(\\bar{\\omega}\_1+\\bar{\\omega}\_2)\\times\\bar{r}\_c}{2}](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%7D%3D%5Cbar%7Bv%7D_2-%5Cbar%7Bv%7D_1-%5Cfrac%7B%28%5Cbar%7B%5Comega%7D_1%2B%5Cbar%7B%5Comega%7D_2%29%5Ctimes%5Cbar%7Br%7D_c%7D%7B2%7D "\bar{v}_{rel}=\bar{v}_2-\bar{v}_1-\frac{(\bar{\omega}_1+\bar{\omega}_2)\times\bar{r}_c}{2}")

![F\_{cap}=\\exp(A\\cdot L\_b+B)+C](https://latex.codecogs.com/png.latex?F_%7Bcap%7D%3D%5Cexp%28A%5Ccdot%20L_b%2BB%29%2BC "F_{cap}=\exp(A\cdot L_b+B)+C")

![A=-1.1\\cdot V\_b^{0.53}](https://latex.codecogs.com/png.latex?A%3D-1.1%5Ccdot%20V_b%5E%7B0.53%7D "A=-1.1\cdot V_b^{0.53}")

![B=(-0.34\\cdot \\ln(V\_b)-0.96)\\cdot\\theta-0.019 \\ln(V\_b)+0.48](https://latex.codecogs.com/png.latex?B%3D%28-0.34%5Ccdot%20%5Cln%28V_b%29-0.96%29%5Ccdot%5Ctheta-0.019%20%5Cln%28V_b%29%2B0.48 "B=(-0.34\cdot \ln(V_b)-0.96)\cdot\theta-0.019 \ln(V_b)+0.48")

![C=0.0042\\cdot \\ln(V\_b)+0.078](https://latex.codecogs.com/png.latex?C%3D0.0042%5Ccdot%20%5Cln%28V_b%29%2B0.078 "C=0.0042\cdot \ln(V_b)+0.078")

![F\_{vis,n}=v\_{rel,n}\\cdot 6 \\cdot \\pi \\cdot \\mu \\cdot \\frac{(R^\*)^2}{L\_b}](https://latex.codecogs.com/png.latex?F_%7Bvis%2Cn%7D%3Dv_%7Brel%2Cn%7D%5Ccdot%206%20%5Ccdot%20%5Cpi%20%5Ccdot%20%5Cmu%20%5Ccdot%20%5Cfrac%7B%28R%5E%2A%29%5E2%7D%7BL_b%7D "F_{vis,n}=v_{rel,n}\cdot 6 \cdot \pi \cdot \mu \cdot \frac{(R^*)^2}{L_b}")
(Zhu et al., 2011; Lian et al., 1998)

![F\_{vis,t}=v\_{rel,t}\\cdot 6 \\cdot \\pi \\cdot \\mu \\cdot R^\* \\cdot\[\\frac{8}{15}\\cdot \\ln(\\frac{R^\*}{L\_b})+0.9588\]](https://latex.codecogs.com/png.latex?F_%7Bvis%2Ct%7D%3Dv_%7Brel%2Ct%7D%5Ccdot%206%20%5Ccdot%20%5Cpi%20%5Ccdot%20%5Cmu%20%5Ccdot%20R%5E%2A%20%5Ccdot%5B%5Cfrac%7B8%7D%7B15%7D%5Ccdot%20%5Cln%28%5Cfrac%7BR%5E%2A%7D%7BL_b%7D%29%2B0.9588%5D "F_{vis,t}=v_{rel,t}\cdot 6 \cdot \pi \cdot \mu \cdot R^* \cdot[\frac{8}{15}\cdot \ln(\frac{R^*}{L_b})+0.9588]")
(Lian et al., 1998)

## Force and moment in normal direction

![F\_n=F\_{cap}+F\_{vis,n}](https://latex.codecogs.com/png.latex?F_n%3DF_%7Bcap%7D%2BF_%7Bvis%2Cn%7D "F_n=F_{cap}+F_{vis,n}")

## Force and moment in shear direction

![F\_t = F\_{vis,t}](https://latex.codecogs.com/png.latex?F_t%20%3D%20F_%7Bvis%2Ct%7D "F_t = F_{vis,t}")

## Moments

![M\_{tot}=\\frac{r\_c}{2}\\cdot F\_{t,b}](https://latex.codecogs.com/png.latex?M_%7Btot%7D%3D%5Cfrac%7Br_c%7D%7B2%7D%5Ccdot%20F_%7Bt%2Cb%7D "M_{tot}=\frac{r_c}{2}\cdot F_{t,b}")

## Breakage criteria

Elongation of the bond is used as rupture criteria (Lian et al., 1993):

![L\_b&gt;(1+0.5\\theta)\\sqrt\[3\]{V\_b}](https://latex.codecogs.com/png.latex?L_b%3E%281%2B0.5%5Ctheta%29%5Csqrt%5B3%5D%7BV_b%7D "L_b>(1+0.5\theta)\sqrt[3]{V_b}")

## Minimal bond thickness

In order to avoid very large viscous forces, the bond length is limited
by minimal thickness which can be specified by user in model settings
(![L\_b&gt;L\_{min}](https://latex.codecogs.com/png.latex?L_b%3EL_%7Bmin%7D "L_b>L_{min}")).

## Literature

Lian G., Thornton C., Adams M. J. (**1993**). A theoretical study of the
liquid bridge forces between two rigid spherical bodies. **Journal of
Colloidal and Interface Science, 161, 138–147**.

Lian G., Thornton C., Adams M. J. (**1998**). Discrete particle
simulation of agglomerate impact coalescence. **Chemical Engineering
Science 53, 3381–3391**.

Mikami T., Kamiya H., Horio M. (**1998**). Numerical simulation of
cohesive powder behavior in a fluidized bed. **Chemical Engineering
Science, 53, 1927–1940**.

Zhu R.R., Zhu W.B., Xing L.C., Sun Q.Q. (**2011**). DEM simulation on
particle mixing in dry and wet particle spouted bed. **Powder
Technology, 210, 73–81**.

| Symbol                                                                                                                                                            | Description                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| ![F\_n, F\_t](https://latex.codecogs.com/png.latex?F_n%2C%20F_t "F_n, F_t")                                                                                       | Force in normal and tangential directions \[N\]      |
| ![F\_{cap}, F\_{vis}](https://latex.codecogs.com/png.latex?F_%7Bcap%7D%2C%20F_%7Bvis%7D "F_{cap}, F_{vis}")                                                       | Capillary and viscous force \[N\]                    |
| ![C](https://latex.codecogs.com/png.latex?C "C")                                                                                                                  | Length of liquid bridge \[N\]                        |
| ![m\_1, m\_2](https://latex.codecogs.com/png.latex?m_1%2C%20m_2 "m_1, m_2")                                                                                       | Particle masses \[kg\]                               |
| ![\\bar{v}\_{rel}](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_%7Brel%7D "\bar{v}_{rel}")                                                                  | Relative velocity \[m/s\]                            |
| ![\\bar{v}\_1, \\bar{v}\_2](https://latex.codecogs.com/png.latex?%5Cbar%7Bv%7D_1%2C%20%5Cbar%7Bv%7D_2 "\bar{v}_1, \bar{v}_2")                                     | Translational velocities of contact partners \[m/s\] |
| ![r\_1, r\_2](https://latex.codecogs.com/png.latex?r_1%2C%20r_2 "r_1, r_2")                                                                                       | Particle radii \[m\]                                 |
| ![R^\*](https://latex.codecogs.com/png.latex?R%5E%2A "R^*")                                                                                                       | Equivalent radius \[m\]                              |
| ![\\bar{r}\_c](https://latex.codecogs.com/png.latex?%5Cbar%7Br%7D_c "\bar{r}_c")                                                                                  | Contact vector \[m\]                                 |
| ![\\bar{r}\_n](https://latex.codecogs.com/png.latex?%5Cbar%7Br%7D_n "\bar{r}_n")                                                                                  | Normalized contact vector \[-\]                      |
| ![\\bar{\\omega}\_1, \\bar{\\omega}\_2](https://latex.codecogs.com/png.latex?%5Cbar%7B%5Comega%7D_1%2C%20%5Cbar%7B%5Comega%7D_2 "\bar{\omega}_1, \bar{\omega}_2") | Rotation velocities of particles \[rad/s\]           |
| ![\\mu](https://latex.codecogs.com/png.latex?%5Cmu "\mu")                                                                                                         | Dynamic viscosity \[Pa\*s\]                          |
| ![\\theta](https://latex.codecogs.com/png.latex?%5Ctheta "\theta")                                                                                                | Contact angle \[rad\]                                |
