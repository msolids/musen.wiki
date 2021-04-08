<!-- Simulator  -->

------------------------------------------------------------------------

Simulator is parallelized DEM-solver, based on fast-contact detection
algorithm and efficient integration scheme. Several parameters of
simulator can be specified:

-   **Simulation Step** – time step which is used in the integration
    scheme
-   **Saving Step** – how often data will be saved into result file
-   **End Time** – end time point when simulation should be finished
    (there is no possibility to continue simulation)
-   **External Acceleration** – vector of external acceleration
-   **Simulation Domain** – volume which is used for calculation. If
    some particle leaves simulation domain – it will be automatically
    become inactive status. All bonds connected to this particle will
    also become inactive status
-   **Collisions Saving** – this option allows to save information about
    collisions during simulation. **Note:** saving of collision data can
    significantly slow down calculations and can lead to large amount of
    generated data. Tipp: save collisions for case studies where
    relative short time interval is modeled.

For the systems which are consisting only from primary particles
recommended time step is calculated based on Rayleigh time. **Note:**
for this calculation only active particles existing on scene are
considered. If new particles will be generated during simulation or
solid bonds existing on the scene, then other simulation time step
should be used. Rayleigh time is calculated depending on particle radius
![R\_i](https://latex.codecogs.com/png.latex?R_i "R_i"), Poisson ratio
![\\nu\_i](https://latex.codecogs.com/png.latex?%5Cnu_i "\nu_i"),
Young’s modulus ![E\_i](https://latex.codecogs.com/png.latex?E_i "E_i")
and density
![\\rho\_i](https://latex.codecogs.com/png.latex?%5Crho_i "\rho_i"):

![\\Delta t\_{sim,recom}=T\_{Rayleigh}=\\min \\left\\{\\frac{\\pi\\cdot R\_i\\cdot \\sqrt{2\\rho\_i (1+\\nu\_i)}}{\\sqrt{E\_i}\\cdot(0.163\\nu\_i+0.8766)}\\right\\}](https://latex.codecogs.com/png.latex?%5CDelta%20t_%7Bsim%2Crecom%7D%3DT_%7BRayleigh%7D%3D%5Cmin%20%5Cleft%5C%7B%5Cfrac%7B%5Cpi%5Ccdot%20R_i%5Ccdot%20%5Csqrt%7B2%5Crho_i%20%281%2B%5Cnu_i%29%7D%7D%7B%5Csqrt%7BE_i%7D%5Ccdot%280.163%5Cnu_i%2B0.8766%29%7D%5Cright%5C%7D "\Delta t_{sim,recom}=T_{Rayleigh}=\min \left\{\frac{\pi\cdot R_i\cdot \sqrt{2\rho_i (1+\nu_i)}}{\sqrt{E_i}\cdot(0.163\nu_i+0.8766)}\right\}")

If scene consisting of primary particles, as well as solid bonds the
recommended simulation time step calculated as 10% (factor 0.1) of:

![\\Delta t\_{sim,recom}=0.1\\cdot \\min \\left\\{T\_{Rayleigh},T\_{sim,bond}\\right\\}](https://latex.codecogs.com/png.latex?%5CDelta%20t_%7Bsim%2Crecom%7D%3D0.1%5Ccdot%20%5Cmin%20%5Cleft%5C%7BT_%7BRayleigh%7D%2CT_%7Bsim%2Cbond%7D%5Cright%5C%7D "\Delta t_{sim,recom}=0.1\cdot \min \left\{T_{Rayleigh},T_{sim,bond}\right\}")

where
![T\_{sim,bond}](https://latex.codecogs.com/png.latex?T_%7Bsim%2Cbond%7D "T_{sim,bond}")
is estimated according following equation (O’Sullivan and Bray, 2003;
Brown et al., 2014)

![T\_{sim,bond}=\\min \\left\\{ 2\\cdot \\sqrt{\\frac{m\_{min}}{K\_{b,i,max}}}\\right\\}](https://latex.codecogs.com/png.latex?T_%7Bsim%2Cbond%7D%3D%5Cmin%20%5Cleft%5C%7B%202%5Ccdot%20%5Csqrt%7B%5Cfrac%7Bm_%7Bmin%7D%7D%7BK_%7Bb%2Ci%2Cmax%7D%7D%7D%5Cright%5C%7D "T_{sim,bond}=\min \left\{ 2\cdot \sqrt{\frac{m_{min}}{K_{b,i,max}}}\right\}")

where
![m\_{min}](https://latex.codecogs.com/png.latex?m_%7Bmin%7D "m_{min}")
is the minimal mass of particles connected with this bond and
![K\_{b,i,max}](https://latex.codecogs.com/png.latex?K_%7Bb%2Ci%2Cmax%7D "K_{b,i,max}")
is the largest bond stiffness calculated for elastic solid beam theory,
depending on Young’s modulus
![E\_b](https://latex.codecogs.com/png.latex?E_b "E_b"), Poisson ratio
![\\nu\_b](https://latex.codecogs.com/png.latex?%5Cnu_b "\nu_b"),
initial length
![L\_{init}](https://latex.codecogs.com/png.latex?L_%7Binit%7D "L_{init}"),
cross-cut surface
![A\_b](https://latex.codecogs.com/png.latex?A_b "A_b") as:

![K\_{b,i,max}=\\max\\left\\{ \\frac{E\_b \\cdot A\_b}{L\_{init}} ,\\frac{E\_b \\cdot A\_b}{2\\cdot L\_{init}\\cdot(1+\\nu\_b)}\\right\\}](https://latex.codecogs.com/png.latex?K_%7Bb%2Ci%2Cmax%7D%3D%5Cmax%5Cleft%5C%7B%20%5Cfrac%7BE_b%20%5Ccdot%20A_b%7D%7BL_%7Binit%7D%7D%20%2C%5Cfrac%7BE_b%20%5Ccdot%20A_b%7D%7B2%5Ccdot%20L_%7Binit%7D%5Ccdot%281%2B%5Cnu_b%29%7D%5Cright%5C%7D "K_{b,i,max}=\max\left\{ \frac{E_b \cdot A_b}{L_{init}} ,\frac{E_b \cdot A_b}{2\cdot L_{init}\cdot(1+\nu_b)}\right\}")

When the simulation has been started there is exist a possibility to
pause simulation. **However, this option is made only to check current
state visually.** In order to save scene, or to analyze results the
simulation should be continued and correctly stopped.

## Literature

1.  N. Brown, J.-F. Chen, J.Y. Ooi (**2014**). A bond model for DEM
    simulation of cementitious materials and deformable structures,
    **Granular Materials 16, 299-311**.
2.  C. O’Sullivan, J.D. Bray (**2003**). Selecting a suitable time step
    for discrete element simulations that use the central difference
    time integration scheme, **Engineering Computations 21, 278-303**.
