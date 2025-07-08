<!-- CMUSEN: Command-line simulator  -->
# General information

With the help of **cmusen** the command line calculations can be performed on Windows or Linux.
Usage:

```Shell
cmusen -key[=value] [-key[=value] [...]]
```

| Key               | Description                                               | Example                                  |
|-------------------|-----------------------------------------------------------|------------------------------------------|
| `-s`, `-script`   | Path to script file                                       | `cmusen -script=/home/script.txt`   |
| `-t`, `-threads`  | Maximum number of threads available for the program       | `cmusen -threads=8`                      |
| `-a`, `-affinity` | Hexadecimal mask of cores pin threads to them             | `cmusen -affinity=7F`                    |
| `-v`, `-version`  | Print information about current version                   | `cmusen -version`                        |
| `-m`, `-models`   | Print information about available models and their parameters | `cmusen -models`                     |

Call **cmusen** without parameters to show help with all the available options listed here.

**Note: On Linux, there is a difference between lowercase and uppercase letters.**

## Script file

The running script file is a text file.
Each new row of this file defines a specific parameter needed to perform calculations.

## Main parameters

To start calculations, it is required to specify an input and an output file, as well as the computational component that will be used.
Depending on the type of the component selected, different parameters can be defined in the script.

| Identifier    | Value       | Comments                                                                                                                                                                                                                                                                                     |
|---------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `JOB`         |             | An optional parameter that allows defining several jobs in one script file. If there is only one job, this parameter can be skipped.                                                                                                                                                        |
| `SOURCE_FILE` | `Path`      | The name of the file to be opened. **Read/write access must be allowed for this file.**                                                                                                                                                                                                     |
| `RESULT_FILE` | `Path`      | The output file to which the results will be saved.                                                                                                                                                                                                                                          |
| `COMPONENT`   | `Component` | The following components are available:<br><br>• `SIMULATOR`<br>• `PACKAGE_GENERATOR`<br>• `BONDS_GENERATOR`<br>• `RESULTS_ANALYZER`<br>• `SNAPSHOT_GENERATOR`<br>• `EXPORT_TO_TEXT`<br>• `IMPORT_FROM_TEXT`                                                                    |

## DEM simulation - SIMULATOR component

The source file to be opened already contains a set of parameters needed
to perform simulation. However, it is possible to override these
settings using the options listed below.

| Identifier                    | Value                                                                                                      | Comments                                                                                                                                                                                                                                       |
|-------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **SIMULATION_STEP**           | Time step \[s\]                                                                                            | Simulation time step.                                                                                                                                                                                                                          |
| **SAVING_STEP**               | Time step \[s\]                                                                                            | Saving time step.                                                                                                                                                                                                                              |
| **END_TIME**                  | Time \[s\]                                                                                                 | End simulation time.                                                                                                                                                                                                                           |
| **SIMULATION_STEP_FACTOR**    | Factor                                                                                                     | Sets simulation time step as a factor relative to the recommended time step. If SIMULATION_STEP is also defined, overrides it.                                                                                                                 |
| **SAVING_STEP_FACTOR**        | Factor                                                                                                     | Sets saving time step as a factor relative to the recommended time step. If SAVING_STEP is also defined, overrides it.                                                                                                                         |
| **END_TIME_FACTOR**           | Factor                                                                                                     | Sets end simulation time as a factor relative to the recommended time step. If END_TIME is also defined, overrides it.                                                                                                                         |
| **SIMULATOR_TYPE**            | CPU or GPU                                                                                                 | CPU - default simulation using CPU.                                                                                                                                                                                                            |
|                               |                                                                                                            | GPU - CUDA simulation using GPU.                                                                                                                                                                                                               |
| **MODEL_PP**                  | ModelPPName                                                                                                | Contact model to describe particle-particle interactions.                                                                                                                                                                                      |
| **MODEL_PW**                  | ModelPWName                                                                                                | Contact model to describe particle-wall interactions.                                                                                                                                                                                          |
| **MODEL_SB**                  | ModelSBName                                                                                                | Model to describe solid bonds.                                                                                                                                                                                                                 |
| **MODEL_LB**                  | ModelLBName                                                                                                | Model to describe liquid bridges.                                                                                                                                                                                                              |
| **MODEL_EF**                  | ModelEFName                                                                                                | Model to describe external forces.                                                                                                                                                                                                             |
| **MODEL_PPHT**                | ModelPPHTName                                                                                              | Model to describe particle-particle heat transfer.                                                                                                                                                                                             |
| **MODEL_PP_PARAMS**           | Parameters                                                                                                 | Parameters for the PP model.                                                                                                                                                                                                                   |
| **MODEL_PW_PARAMS**           | Parameters                                                                                                 | Parameters for the PW model.                                                                                                                                                                                                                   |
| **MODEL_SB_PARAMS**           | Parameters                                                                                                 | Parameters for the SB model.                                                                                                                                                                                                                   |
| **MODEL_LB_PARAMS**           | Parameters                                                                                                 | Parameters for the LB model.                                                                                                                                                                                                                   |
| **MODEL_EF_PARAMS**           | Parameters                                                                                                 | Parameters for the EF model.                                                                                                                                                                                                                   |
| **MODEL_PPHT_PARAMS**         | Parameters                                                                                                 | Parameters for the PPHT model.                                                                                                                                                                                                                 |
| **EXT_ACCEL**                 | X Y Z                                                                                                      | External acceleration for three coordinates.                                                                                                                                                                                                   |
| **SIMULATION_DOMAIN**         | X<sub>min</sub> Y<sub>min</sub> Z<sub>min</sub><br/> X<sub>max</sub> Y<sub>max</sub> <br/> Z<sub>max</sub> | The simulation domain in which the modelling is performed.                                                                                                                                                                                     |
| **PBC_FLAGS**                 | YES/NO YES/NO YES/NO                                                                                       | Activity od periodical boundaries (X Y Z).                                                                                                                                                                                                     |
| **PBC_DOMAIN**                | X<sub>min</sub> Y<sub>min</sub> Z<sub>min</sub><br/> X<sub>max</sub> Y<sub>max</sub> <br/> Z<sub>max</sub> | The domain of periodical boundary conditions.                                                                                                                                                                                                  |
| **AGGLOMERATES_DB**           | Path                                                                                                       | The name of the file with agglomerates DB. Must be specified only if agglomerates are generated during simulation.                                                                                                                             |
| **CONNECTED_PP_CONTACT**      | YES/NO                                                                                                     | 0/NO/FALSE - no contacts between particles directly connected with bonds.                                                                                                                                                                      |
|                               |                                                                                                            | 1/YES/TRUE - treat contacts between particles connected by bonds normally.                                                                                                                                                                     |
| **ANISOTROPY**                | YES/NO                                                                                                     | 0/NO/FALSE - do not consider anisotropy of particles.                                                                                                                                                                                          |
|                               |                                                                                                            | 1/YES/TRUE - consider anisotropy of particles.                                                                                                                                                                                                 |
| **DIFF_CONTACT_RADIUS**       | YES/NO                                                                                                     | 0/NO/FALSE - radius and contact radius of particles are the same.                                                                                                                                                                              |
|                               |                                                                                                            | 1/YES/TRUE - contact radius of particles differs from their radius.                                                                                                                                                                            |
| **RESET_INITIAL_BOND_LENGTH** | YES/NO                                                                                                     | 1/YES/TRUE - before starting the simulation, set initial bond length of all bonds equal to their actual length at time point 0.                                                                                                                |
| **VERLET_AUTO**               | YES/NO                                                                                                     | 0/NO/FALSE - no automatic adaptation of Verlet distance.                                                                                                                                                                                       |
|                               |                                                                                                            | 1/YES/TRUE - automatic adaptation of Verlet distance.                                                                                                                                                                                          |
| **VERLET_COEF**               | Value                                                                                                      | Verlet coefficient value.If **VERLET_AUTO** is enabled, it is used as the initial value of the Verlet coefficient.                                                                                                                             |
| **VERLET_MAX_CELLS**          | Number                                                                                                     | The maximum number of cells for the Verlet list.                                                                                                                                                                                               |
| **VARIABLE_TIME_STEP**        | YES/NO                                                                                                     | 0/NO/FALSE - constant simulation time step.                                                                                                                                                                                                    |
|                               |                                                                                                            | 1/YES/TRUE - variable simulation time step.                                                                                                                                                                                                    |
| **MAX_PART_MOVE**             | Distance \[m\]                                                                                             | The maximum allowable movement of particles per time step. Is used if **VARIABLE_TIME_STEP** is enabled.                                                                                                                                       |
| **STEP_INC_FACTOR**           | Factor                                                                                                     | Factor to increase the simulation time step. Is used if **VARIABLE_TIME_STEP** is enabled.                                                                                                                                                     |
| **LIMIT_PARTICLE_VELOCITY**   | Velocity \[m/s\]                                                                                           | Maximum particle velocity allowed. Set to 0 to disable.                                                                                                                                                                                        |
| **SELECTIVE_SAVING_P**        | 0/1 0/1 0/1 <br/>0/1 0/1 0/1 <br/>0/1                                                                      | Select the particle properties that will be saved in the result file.                                                                                                                                                                          |
| **SELECTIVE_SAVING_TW**       | 0/1 0/1 0/1                                                                                                | Select the wall properties that will be saved in the result file.                                                                                                                                                                              |
| **SELECTIVE_SAVING_SB**       | 0/1 0/1 0/1                                                                                                | Select the solid bond properties that will be saved in the result file.                                                                                                                                                                        |
| **SELECTIVE_SAVING_LB**       | 0/1                                                                                                        | Select the liquid bridge properties that will be saved in the result file.                                                                                                                                                                     |
| **MATERIAL_PROPERTY**         | Property CompoundKey Value                                                                                 | Possible properties: DENSITY, HEAT_CAPACITY, DYNAMIC_VISCOSITY, THERMAL_CONDUCTIVITY, YOUNG_MODULUS, NORMAL_STRENGTH, TANGENTIAL_STRENGTH, POISSON_RATIO, SURFACE_ENERGY, ATOMIC_VOLUME, SURFACE_TENSION, TIME_THERM_EXP_COEFF, YIELD_STRENGTH |
| **INTERACTION_PROPERTY**      | Property CompoundKey1 CompoundKey2 Value                                                                   | Possible properties: RESTITUTION_COEFFICIENT, SLIDING_FRICTION, ROLLING_FRICTION                                                                                                                                                               |

The input parameter for SELECTIVE_SAVING\_… identifiers must contain a
binary sequence, where each symbol means whether the corresponding
property has to be saved or not (1 - property is saved, 0 - property is
not saved). Order of properties in sequence for each object type is
shown above. As an example, to save only forces and velocities of
particles, the following line has to be added to the script file:
SELECTIVE_SAVING_P 0 0 1 0 1 0

Each model can have a set of parameters. The list of parameters can be
visualized in graphical interface in Model Manager or with -m key of the
command line version. To set specific parameter in command line version,
identifiers like MODEL_PP_PARAMS, MODEL_PW_PARAMS can be used. The pair
containing the parameter name and the parameter value should be
specified.

## Packing generation - PACKAGE_GENERATOR component

To generate packing, PACKAGE_GENERATOR component can be used. By
default, all parameters defined in the source file (SOURCE_FILE) fill be
used. To override some values following options can be applied.

| Identifier              | Value                                                          | Comments                                                                  |
|-------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------|
| **PACK_GEN_VOLUME**     | GeneratorIndex Name/Key                                        | Name or key of the virtual volume where to generate particles.            |
| **PACK_GEN_MIXTURE**    | GeneratorIndex Name/Key                                        | Name or key of the mixture to generate.                                   |
| **PACK_GEN_POROSITY**   | GeneratorIndex Value                                           | Target generation porosity                                                |
| **PACK_GEN_OVERLAP**    | GeneratorIndex Value                                           | Target maximum overlap between particles                                  |
| **PACK_GEN_ITERATIONS** | GeneratorIndex Value                                           | Maximum allowed number of iterations                                      |
| **PACK_GEN_VELOCITY**   | GeneratorIndex X Y Z                                           | Initial velocity of generated particles                                   |
| **PACK_GEN_INSIDE**     | GeneratorIndex YES/NO                                          | Whether to generate particles inside real geometries                      |
| **SIMULATOR_TYPE**      | CPU/GPU                                                        | CPU - default simulation using CPU.<br/> GPU - CUDA simulation using GPU. |
| **VERLET_COEF**         | Value                                                          | Verlet coefficient value.                                                 |
| **MIXTURE_PROPERTY**    | MixtureIndex FractionIndex CompoundKey Diameter NumberFraction | Changes existing mixtures.                                                |

## Export scene - EXPORT_TO_TEXT component

| Identifier                   | Value                                         | Comments                                                                                                                                                                                                       |
|------------------------------|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **TIME_INTERVAL**            | TimeMin TimeMax                               | Exported time interval                                                                                                                                                                                         |
| **TEXT_EXPORT_PRECISION**    | Value                                         | Double precision for values                                                                                                                                                                                    |
| **TEXT_EXPORT_OBJECTS**      | 0/1 0/1 0/1                                   | Selection of object types for export: <br/>Particles - Solid bonds - Walls                                                                                                                                     |
| **TEXT_EXPORT_CONST**        | 0/1 0/1 0/1 <br/>0/1 0/1                      | Selection of constant object properties for export: <br/>ID - Type - Geometry info - Material - Activity interval                                                                                              |
| **TEXT_EXPORT_TD_PART**      | 0/1 0/1 0/1 <br/>0/1 0/1 0/1 <br/>0/1 0/1 0/1 | Selection of time-dependent object properties of particles for export: <br/>Angular velocity - Coordinates - Force - Force amplitude - Orientation - Principal stress - Stress tensor - Temperature - Velocity |
| **TEXT_EXPORT_TD_BOND**      | 0/1 0/1 0/1 <br/>0/1 0/1 0/1 <br/>0/1         | Selection of time-dependent object properties of bonds for export: <br/>Coordinates - Force - Force amplitude - Tangential overlap - Temperature - Total torque - Velocity                                     |
| **TEXT_EXPORT_TD_WALL**      | 0/1 0/1 0/1 <br/>0/1                          | Selection of time-dependent object properties of walls for export: <br/>Coordinates - Force - Force amplitude - Velocity                                                                                       |
| **TEXT_EXPORT_SCENE**        | 0/1 0/1 0/1 <br/>0/1                          | Selection of scene information for export: <br/>Simulation domain - Periodical boundary conditions - Anisotropy flag - Contact radius flag                                                                     |
| **TEXT_EXPORT\_ GEOMETRIES** | 0/1 0/1 0/1 <br/>0/1                          | Selection of geometries information for export: <br/>Basic info - Time-dependent properties - Walls lists - Analysis volumes                                                                                   |
| **TEXT_EXPORT_MATERIALS**    | 0/1 0/1 0/1                                   | Selection of materials information for export: <br/>Compounds - Interactions - Mixtures                                                                                                                        |
| **TEXT_EXPORT_GENERATORS**   | 0/1 0/1                                       | Selection of generators for export: <br/>Package generator - Bonds generator                                                                                                                                   |

## Create snapshot - SNAPSHOT_GENERATOR component

Snapshot generator is used to save specific time point as a separate
file.

| Identifier        | Value            | Comments                                             |
|-------------------|------------------|------------------------------------------------------|
| **SNAPSHOT_TIME** | Time point \[s\] | Time point for which a snapshot should be generated. |

## Results analysis - RESULTS_ANALYZER component

| Identifier      | Value                                                              | Comments |
|-----------------|--------------------------------------------------------------------|----------|
| **POSTPROCESS** | **GeometriesAnalyzer** Variable,Variable,(…) Geometry \[Filename\] |          |
| **POSTPROCESS** | **BondsAnalyzer** Variable ResultType \[Filename\]                 |          |
| **POSTPROCESS** | **ParticlesAnalyzer** Variable ResultType \[Filename\]             |          |
| **POSTPROCESS** | **AgglomeratesAnalyzer** Variable ResultType \[Filename\]          |          |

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
