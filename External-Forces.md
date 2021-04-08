<!-- External Forces  -->

------------------------------------------------------------------------

## Viscous Field

This model is used to predict influence of gas/fluid phase on particle
motion.

![Re=\\frac{2\\,R\_p\\,v\_p}{\\nu\_f}](https://latex.codecogs.com/png.latex?Re%3D%5Cfrac%7B2%5C%2CR_p%5C%2Cv_p%7D%7B%5Cnu_f%7D "Re=\frac{2\,R_p\,v_p}{\nu_f}")

![C\_D= \\left\\{ \\begin{matrix} &\\frac{17}{Re^{0.6}}, & {10.1 &lt; Re} &\\frac{27}{Re^{0.8}}, & {0.5 &lt; Re &lt; 10.1} &\\frac{24}{Re}, & {Re &lt; 0.5} \\end{matrix} \\right .](https://latex.codecogs.com/png.latex?C_D%3D%20%5Cleft%5C%7B%20%5Cbegin%7Bmatrix%7D%20%26%5Cfrac%7B17%7D%7BRe%5E%7B0.6%7D%7D%2C%20%26%20%7B10.1%20%3C%20Re%7D%20%26%5Cfrac%7B27%7D%7BRe%5E%7B0.8%7D%7D%2C%20%26%20%7B0.5%20%3C%20Re%20%3C%2010.1%7D%20%26%5Cfrac%7B24%7D%7BRe%7D%2C%20%26%20%7BRe%20%3C%200.5%7D%20%5Cend%7Bmatrix%7D%20%5Cright%20. "C_D= \left\{ \begin{matrix} &\frac{17}{Re^{0.6}}, & {10.1 < Re} &\frac{27}{Re^{0.8}}, & {0.5 < Re < 10.1} &\frac{24}{Re}, & {Re < 0.5} \end{matrix} \right .")

![F\_D = {v\_p}^2 \\cdot \\pi \\cdot {R\_p}^2 \\cdot \\frac{\\rho\_g}{2} \\cdot C\_D](https://latex.codecogs.com/png.latex?F_D%20%3D%20%7Bv_p%7D%5E2%20%5Ccdot%20%5Cpi%20%5Ccdot%20%7BR_p%7D%5E2%20%5Ccdot%20%5Cfrac%7B%5Crho_g%7D%7B2%7D%20%5Ccdot%20C_D "F_D = {v_p}^2 \cdot \pi \cdot {R_p}^2 \cdot \frac{\rho_g}{2} \cdot C_D")

The drag force ![F\_D](https://latex.codecogs.com/png.latex?F_D "F_D")
acting into opposite direction of particle velocity
![v\_p](https://latex.codecogs.com/png.latex?v_p "v_p").

| Symbol                                                              | Describtion                                    |
|---------------------------------------------------------------------|------------------------------------------------|
| ![Re](https://latex.codecogs.com/png.latex?Re "Re")                 | Reynolds number \[-\]                          |
| ![\\rho\_f](https://latex.codecogs.com/png.latex?%5Crho_f "\rho_f") | Fluid density \[kg/m<sup>3</sup>\]             |
| ![R\_p](https://latex.codecogs.com/png.latex?R_p "R_p")             | Particle radius \[m\]                          |
| ![v\_p](https://latex.codecogs.com/png.latex?v_p "v_p")             | Particle velocity \[m\]                        |
| ![\\nu\_p](https://latex.codecogs.com/png.latex?%5Cnu_p "\nu_p")    | Dynamic viscosity of fluid \[m<sup>2</sup>/s\] |
