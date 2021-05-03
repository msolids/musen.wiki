<!-- CMUSEN: Command-line simulator  -->

------------------------------------------------------------------------

## General information

With the help of ****cmusen**** the command line calculations can be
performed on Windows or Linux. Usage: cmusen -key\[=value\]
\[-key\[=value\]\] …

<textarea><table>
<thead>
  <tr>
    <th>Key</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td colspan="3"><b>Mandatory arguments to start simulation</b></td>
  </tr>
  <tr>
    <td>-s, -script</td>
    <td>Path to script file</td>
    <td>cmusen -script=/home/data/script.txt</td>
  </tr>
  <tr>
    <td colspan="3"><b>Optional arguments</b></td>
  </tr>
  <tr>
    <td>-t, -threads</td>
    <td>Maximum number of threads available for the program</td>
    <td>cmusen -threads=8</td>
  </tr>
  <tr>
    <td>-a, -affinity</td>
    <td>Hexadecimal mask of cores pin threads to them</td>
    <td>cmusen -affinity=7F</td>
  </tr>
  <tr>
    <td colspan="3"><b>Information</b></td>
  </tr>
  <tr>
    <td>-v, -version   </td>
    <td>Print information about current version</td>
    <td>cmusen -version</td>
  </tr>
  <tr>
    <td>-m, -models    </td>
    <td>Print information about available models and their parameters</td>
    <td>cmusen -models</td>
  </tr>
</tbody>
</textarea>
</table>

Call **cmusen** without parameters to show help with all the available
options listed here.

**Note: On Linux, there is a difference between lowercase and uppercase
letters.**

## Script file

The running script file is a text file. Each new row of this file
defines specific parameter needed to perform calculations.

## Main parameters

To start calculations, it is required to specify an input and an output
file, as well as the computational component that will be used.
Depending on the type of component selected, different parameters can be
defined in the script.

| Identifier       | Value     | Comments                                                                                                                                                                                                                                                                                                                                        |
|------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **JOB**          |           | An optional parameter that allows to define several jobs in one script file. If there is only one job, this parameter can be skipped.                                                                                                                                                                                                           |
| **SOURCE FILE**  | Path      | The name of the file to be opened. **Read/write access must be available for this file.**                                                                                                                                                                                                                                                       |
| **RESULT\_FILE** | Path      | The output file to which the results will be saved.                                                                                                                                                                                                                                                                                             |
| **COMPONENT**    | Component | Following components are available:<WRAP> <br/>\* \*\*\*\*SIMULATOR\*\*\*\* <br/>\* \*\*\*\*PACKAGE\_GENERATOR\*\*\*\* <br/>\* \*\*\*\*BONDS\_GENERATOR\*\*\*\*<br/>\* \*\*\*\*RESULTS\_ANALYZER\*\*\*\* <br/>\* \*\*\*\*SNAPSHOT\_GENERATOR\*\*\*\* <br/>\* \*\*\*\*EXPORT\_TO\_TEXT\*\*\*\* <br/>\* \*\*\*\*IMPORT\_FROM\_TEXT\*\*\*\* <WRAP> |

## DEM simulation - SIMULATOR component

The source file to be opened already contains a set of parameters needed
to perform simulation. However, it is possible to override these
settings using the options listed below.

| Identifier                   | Value                                                                                                      | Comments                                                                                                                        |
|------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **SIMULATION\_STEP**         | Time step \[s\]                                                                                            | Simulation time step.                                                                                                           |
| **SAVING\_STEP**             | Time step \[s\]                                                                                            | Saving time step.                                                                                                               |
| **END\_TIME**                | Time \[s\]                                                                                                 | End simulation time.                                                                                                            |
| **SIMULATION\_STEP\_FACTOR** | Factor                                                                                                     | Sets simulation time step as a factor relative to the recommended time step. If SIMULATION\_STEP is also defined, overrides it. |
| **SAVING\_STEP\_FACTOR**     | Factor                                                                                                     | Sets saving time step as a factor relative to the recommended time step. If SAVING\_STEP is also defined, overrides it.         |
| **END\_TIME\_FACTOR**        | Factor                                                                                                     | Sets end simulation time as a factor relative to the recommended time step. If END\_TIME is also defined, overrides it.         |
| **SIMULATOR\_TYPE**          | CPU or GPU                                                                                                 | CPU – default simulation using CPU.                                                                                             |
|                              |                                                                                                            | GPU – CUDA simulation using GPU.                                                                                                |
| **MODEL\_PP**                | ModelPPName                                                                                                | Contact model to describe particle-particle interactions.                                                                       |
| **MODEL\_PW**                | ModelPWName                                                                                                | Contact model to describe particle-wall interactions.                                                                           |
| **MODEL\_SB**                | ModelSBName                                                                                                | Model to describe solid bonds.                                                                                                  |
| **MODEL\_LB**                | ModelLBName                                                                                                | Model to describe liquid bridges.                                                                                               |
| **MODEL\_EF**                | ModelEFName                                                                                                | Model to describe external forces.                                                                                              |
| **MODEL\_PP\_PARAMS**        | Parameters                                                                                                 | Parameters for the PP model.                                                                                                    |
| **MODEL\_PW\_PARAMS**        | Parameters                                                                                                 | Parameters for the PW model.                                                                                                    |
| **MODEL\_SB\_PARAMS**        | Parameters                                                                                                 | Parameters for the SB model.                                                                                                    |
| **MODEL\_LB\_PARAMS**        | Parameters                                                                                                 | Parameters for the LB model.                                                                                                    |
| **MODEL\_EF\_PARAMS**        | Parameters                                                                                                 | Parameters for the EF model.                                                                                                    |
| **EXT\_ACCEL**               | X Y Z                                                                                                      | External acceleration for three coordinates.                                                                                    |
| **SIMULATION\_DOMAIN**       | X<sub>min</sub> Y<sub>min</sub> Z<sub>min</sub><br/> X<sub>max</sub> Y<sub>max</sub> <br/> Z<sub>max</sub> | The simulation domain in which the modelling is performed.                                                                      |
| **AGGLOMERATES\_DB**         | Path                                                                                                       | The name of the file with agglomerates DB. Must be specified only if agglomerates are generated during simulation.              |
| **CONNECTED\_PP\_CONTACT**   | YES/NO                                                                                                     | 0/NO/FALSE – no contacts between particles directly connected with bonds.                                                       |
|                              |                                                                                                            | 1/YES/TRUE – treat contacts between particles connected by bonds normally.                                                      |
| **SAVE\_COLLISIONS**         | YES/NO                                                                                                     | 0/NO/FALSE – no collision saving.                                                                                               |
|                              |                                                                                                            | 1/YES/TRUE – collisions information will be saved in a separate file.                                                           |
| **ANISOTROPY**               | YES/NO                                                                                                     | 0/NO/FALSE – do not consider anisotropy of particles.                                                                           |
|                              |                                                                                                            | 1/YES/TRUE – consider anisotropy of particles.                                                                                  |
| **DIFF\_CONTACT\_RADIUS**    | YES/NO                                                                                                     | 0/NO/FALSE – radius and contact radius of particles are the same.                                                               |
|                              |                                                                                                            | 1/YES/TRUE – contact radius of particles differs from their radius.                                                             |
| **VERLET\_AUTO**             | YES/NO                                                                                                     | 0/NO/FALSE – no automatic adaptation of Verlet distance.                                                                        |
|                              |                                                                                                            | 1/YES/TRUE – automatic adaptation of Verlet distance.                                                                           |
| **VERLET\_COEF**             | Value                                                                                                      | Verlet coefficient value.If **VERLET\_AUTO** is enabled, it is used as the initial value of the Verlet coefficient.             |
| **VERLET\_MAX\_CELLS**       | Number                                                                                                     | The maximum number of cells for the Verlet list.                                                                                |
| **VARIABLE\_TIME\_STEP**     | YES/NO                                                                                                     | 0/NO/FALSE – constant simulation time step.                                                                                     |
|                              |                                                                                                            | 1/YES/TRUE – variable simulation time step.                                                                                     |
| **MAX\_PART\_MOVE**          | Distance \[m\]                                                                                             | The maximum allowable movement of particles per time step. Is used if **VARIABLE\_TIME\_STEP** is enabled.                      |
| **STEP\_INC\_FACTOR**        | Factor                                                                                                     | Factor to increase the simulation time step. Is used if **VARIABLE\_TIME\_STEP** is enabled.                                    |

\|**SELECTIVE\_SAVING\_P** \|0/1 0/1 0/1 <br/>0/1 0/1 0/1 \|Select the
particle properties that will be saved in the result file.
<ol>
<li>
Angular velocity
</li>
<li>
Coordinates
</li>
<li>
Force
</li>
<li>
Orientation
</li>
<li>
Velocity
</li>
<li>
Stress
</li>
</ol>

\|**SELECTIVE\_SAVING\_TW** \|0/1 0/1 0/1 \|Select the wall properties
that will be saved in the result file.
<ol>
<li>
Coordinates
</li>
<li>
Force
</li>
<li>
Velocity
</li>
</ol>

\|**SELECTIVE\_SAVING\_SB** \|0/1 0/1 0/1 \|Select the solid bond
properties that will be saved in the result file.
<ol>
<li>
Force
</li>
<li>
Tangential overlap
</li>
<li>
Total torque
</li>
</ol>

\|**SELECTIVE\_SAVING\_LB** \|0/1 \|Select the liquid bridge properties
that will be saved in the result file.
<ol>
<li>
Force
</li>
</ol>

\|**MATERIAL\_PROPERTY** \|Property CompoundKey Value \|Possible
properties: DENSITY, DYNAMIC\_VISCOSITY, YOUNG\_MODULUS,
NORMAL\_STRENGTH, TANGENTIAL\_STRENGTH, POISSON\_RATIO, SURFACE\_ENERGY,
ATOMIC\_VOLUME, SURFACE\_TENSION, TIME\_THERM\_EXP\_COEFF,
YIELD\_STRENGTH \|\|\|\|\|\| \|**INTERACTION\_PROPERTY** \|Property
CompoundKey1 CompoundKey2 Value \|Possible properties:
RESTITUTION\_COEFFICIENT, SLIDING\_FRICTION, ROLLING\_FRICTION
\|\|\|\|\|\|

The input parameter for SELECTIVE\_SAVING\_… identifiers must contain a
binary sequence, where each symbol means whether the corresponding
property has to be saved or not (1 – property is saved, 0 – property is
not saved). Order of properties in sequence for each object type is
shown above. As an example, to save only forces and velocities of
particles, the following line has to be added to the script file:
SELECTIVE\_SAVING\_P 0 0 1 0 1 0

Each model can have a set of parameters. The list of parameters can be
visualized in graphical interface in Model Manager or with -m key of the
command line version. To set specific parameter in command line version,
identifiers like MODEL\_PP\_PARAMS, MODEL\_PW\_PARAMS can be used. The
pair containing the parameter name and the parameter value should be
specified.

## Packing generation – PACKAGE\_GENERATOR component

To generate packing, PACKAGE\_GENERATOR component can be used. By
default, all parameters defined in the source file (SOURCE\_FILE) fill
be used. To override some values following options can be applied.

| Identifier                | Value                                                          | Comments                                                                  |
|---------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------|
| **PACK\_GEN\_VOLUME**     | GeneratorIndex Name/Key                                        | Name or key of the virtual volume where to generate particles.            |
| **PACK\_GEN\_MIXTURE**    | GeneratorIndex Name/Key                                        | Name or key of the mixture to generate.                                   |
| **PACK\_GEN\_POROSITY**   | GeneratorIndex Value                                           | Target generation porosity                                                |
| **PACK\_GEN\_OVERLAP**    | GeneratorIndex Value                                           | Target maximum overlap between particles                                  |
| **PACK\_GEN\_ITERATIONS** | GeneratorIndex Value                                           | Maximum allowed number of iterations                                      |
| **PACK\_GEN\_VELOCITY**   | GeneratorIndex X Y Z                                           | Initial velocity of generated particles                                   |
| **PACK\_GEN\_INSIDE**     | GeneratorIndex YES/NO                                          | Whether to generate particles inside real geometries                      |
| **SIMULATOR\_TYPE**       | CPU/GPU                                                        | CPU – default simulation using CPU.<br/> GPU – CUDA simulation using GPU. |
| **VERLET\_COEF**          | Value                                                          | Verlet coefficient value.                                                 |
| **MIXTURE\_PROPERTY**     | MixtureIndex FractionIndex CompoundKey Diameter NumberFraction | Changes existing mixtures.                                                |

## Export scene – EXPORT\_TO\_TEXT and SNAPSHOT\_GENERATOR components

| Identifier                    | Value                                   | Comments                                                                                                                                                                                                  |
|-------------------------------|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **TIME\_INTERVAL**            | TimeMin TimeMax                         | Exported time interval                                                                                                                                                                                    |
| **TEXT\_EXPORT\_PRECISION**   | Value                                   | Double precision for values                                                                                                                                                                               |
| **TEXT\_EXPORT\_OBJECTS**     | 0/1 0/1 0/1 0/1                         | Selection of object types for export: Particles – Solid bonds – Liquid bonds – Walls                                                                                                                      |
| **TEXT\_EXPORT\_SCENE**       | 0/1 0/1 0/1 0/1                         | Selection of scene information for export: Simulation domain – Periodical boundary conditions – Anisotropy flag – Contact radius flag                                                                     |
| **TEXT\_EXPORT\_CONST**       | 0/1 0/1 0/1 0/1 0/1                     | Selection of constant object properties for export: ID – Type – Geometry info – Material – Activity interval                                                                                              |
| **TEXT\_EXPORT\_TD**          | 0/1 0/1 0/1 0/1 0/1 0/1 0/1 0/1 0/1 0/1 | Selection of time-dependent object properties for export: Coordinates – Velocity – Angular velocity – Total force – Force – Orientation – Stress – Planes coordinates – Total torque – Tangential overlap |
| **TEXT\_EXPORT\_ GEOMETRIES** | 0/1 0/1 0/1                             | Selection of geometries information for export: Basic info – Time-dependent properties – Walls lists                                                                                                      |
| **TEXT\_EXPORT\_MATERIALS**   | 0/1 0/1 0/1                             | Selection of materials information for export: Compounds – Interactions - Mixtures                                                                                                                        |

SNAPSHOT\_GENERATOR is used to save specific time point as a separate
file.

| Identifier         | Value            | Comments                                             |
|--------------------|------------------|------------------------------------------------------|
| **SNAPSHOT\_TIME** | Time point \[s\] | Time point for which a snapshot should be generated. |

## Results analysis – RESULTS\_ANALYZER component

| Identifier | Value | Comments |
|------------|-------|----------|

\| **POSTPROCESS** \| **GeometriesAnalyzer** Variable,Variable,(…)
Geometry \[Filename\] \|
<ul>
<li>
Variables (multi): ForceTotal, Distance
</li>
<li>
Geometry: Name or Key
</li>
<li>
Filename: optional, default name is
RESULTS\_FILE\_VARIABLE\_GEOMETRY.csv
</li>
</ul>
\| \| **POSTPROCESS** \| **BondsAnalyzer** Variable ResultType
\[Filename\] \|
<ul>
<li>
Variables (single): ForceTotal, BondForce, Diameter, Length,Number,
VelocityTotal, Deformation, Strain (currently only vector lengths will
be returned)
</li>
<li>
ResulType: “Average”; “Maximum”;
“Distribution,MinValue,MaxValue,NumberOfClasses”
</li>
<li>
Filename: optional, default name is
RESULTS\_FILE\_RESULTTYPE\_PROPERTY.csv
</li>
</ul>
\| \| **POSTPROCESS** \| **ParticlesAnalyzer** Variable ResultType
\[Filename\] \|
<ul>
<li>
Variables (single): Coordinate, CoordinationNumber, Distance,
ForceTotal, KineticEnergy, MaxOverlap, Number, PotentialEnergy,
ResidenceTime, TotalVolume, VelocityTotal, VelocityRotational, Stress
</li>
<li>
ResulType: “Average”; “Maximum”;
“Distribution,MinValue,MaxValue,NumberOfClasses”
</li>
<li>
Filename: optional, default name is
RESULTS\_FILE\_RESULTTYPE\_PROPERTY.csv
</li>
</ul>
\| \| **POSTPROCESS** \| **AgglomeratesAnalyzer** Variable ResultType
\[Filename\] \|
<ul>
<li>
Variables (single): Coordinate, Diameter, Number, BondNumber,
PartNumber, Orientation, VelocityTotal
</li>
<li>
ResulType: “Average”; “Maximum”;
“Distribution,MinValue,MaxValue,NumberOfClasses”
</li>
<li>
Filename: optional, default name is
RESULTS\_FILE\_RESULTTYPE\_PROPERTY.csv
</li>
</ul>

\|

## Exemplary scripts

All exemplary scripts are contained in the installation folder.

## Basic script

A minimal script that opens an existing file initial.mdem, performs
simulation and writes the results into results.mdem. All parameters
specified in initial.mdem are used for simulation.

     SOURCE_FILE     D:\My simulations\initial.mdem
     RESULT_FILE     D:\My simulations\results.mdem
     COMPONENT       SIMULATOR

## Main simulation parameters

     SOURCE_FILE           D:\My simulations\initial.mdem
     RESULT_FILE           D:\My simulations\results.mdem
     COMPONENT             SIMULATOR
     SIMULATION_STEP       2e-8
     SAVING_STEP           1e-5
     END_TIME              1e-3
     EXT_ACCEL             0 0 -9.81
     SIMULATION_DOMAIN    -0.03 -0.03 -0.018 0.03 0.03 0.018

## Model selection and specification of model parameters

To use a built-in model, specify the name of the model. If you built
your own model, then the full path to the model should be specified as a
name. To change a model parameter, use MODEL\_\*\_PARAMS and specify
all(!) parameters with their values. To see the list of all available
models and their parameters, use “cmusen.exe -m”

     SOURCE_FILE       D:\My simulations\initial.mdem
     RESULT_FILE       D:\My simulations\results.mdem
     COMPONENT         SIMULATOR
     MODEL_PP          ModelPPHertzMindlin
     MODEL_PW          ModelPWHertzMindlin
     MODEL_SB          ModelSBElastic
     MODEL_SB_PARAMS   CONSIDER_BREAKAGE 1 BIMODULARITY 1 COMPRESSIVE_BREAK 0

## Packing generation with specification of new PSD

It is possible to modify the particle size distribution and the number
fractions of different components of packings. In the example below, one
generator with index 1 is created. Here, the mixture “Mixture0” is
generated into analysis volume “GenerationDomain”. This mixture consists
of 4 fractions of particles of different components and with different
diameters. Please note, that the sum of fractions in each mixture must
be equal to 1.

     SOURCE_FILE          D:\My simulations\initial.mdem
     RESULT_FILE          D:\My simulations\results.mdem
     COMPONENT            PACKAGE_GENERATOR
     PACK_GEN_VOLUME      1 GenerationDomain
     PACK_GEN_MIXTURE     1 Mixture0
     PACK_GEN_POROSITY    1 0.5
     PACK_GEN_OVERLAP     1 1e-7
     PACK_GEN_ITERATIONS  1 1e+5
     PACK_GEN_VELOCITY    1 0 0 -0.1
     PACK_GEN_INSIDE      1 NO
     SIMULATOR_TYPE       CPU
     VERLET_COEF          2
     MIXTURE_PROPERTY     1 1 CG9ZE5YQBM 1.5e-3 0.4
     MIXTURE_PROPERTY     1 2 CG9ZE5YQBM 1.8e-3 0.3
     MIXTURE_PROPERTY     1 3 BWLPWOW76F 1.9e-3 0.2
     MIXTURE_PROPERTY     1 4 BWLPWOW76F 2.1e-3 0.1

## Several jobs in one script

It is possible to define several calculation tasks within one script
file. These calculations will be performed in sequential mode according
to their order in the script file. For example, following script firstly
generates a packing and then simulates the obtained scene.

     JOB
     SOURCE_FILE ../InitScenes/PackingGeneration.mdem
     RESULT_FILE ./Result_PackingGeneration.mdem
     COMPONENT PACKAGE_GENERATOR

     JOB
     SOURCE_FILE ./Result_PackingGeneration.mdem
     RESULT_FILE ./Result_Simulation.mdem
     COMPONENT SIMULATOR
     SIMULATOR_TYPE CPU
     MODEL_PP ModelPPHertzMindlin
     MODEL_PW ModelPWHertzMindlin
     SIMULATION_STEP 2e-7
     SAVING_STEP 1e-5
     END_TIME 1e-4
     EXT_ACCEL 0 0 -9.81
     SIMULATION_DOMAIN -0.03 -0.03 -0.04 0.03 0.03 0.04

## Run simulation with modified material properties

Example of overriding density and sliding friction coefficient.

     SOURCE_FILE ../InitScenes/CompressionTest.mdem
     RESULT_FILE ./Result_CompressionTest.mdem
     COMPONENT SIMULATOR
     MATERIAL_PROPERTY DENSITY KF6843H8 3000
     INTERACTION_PROPERTY SLIDING_FRICTION KF6843H8 KF6843H8 0.1
