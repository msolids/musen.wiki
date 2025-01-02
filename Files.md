<!-- Files  -->

------------------------------------------------------------------------

## MUSEN Files

To increase program flexibility the MUSEN simulation framework stores
all data on a hard drive as a set of separate files. In Fig. 1 the
structure of used files is shown schematically. All names like
*SimResults, Materials*, etc. are exemplary file names.

<figure>
<a href="media/files/musenfiles.png" target="_blank">
<img src="media/files/musenfiles.png" width="500"> </a>
<figcaption>
Fig. 1. Schematic representation of files used in MUSEN.
</figcaption>
</figure>

The main file *SimResults.mdem* stores all data related to the current
scene (information about particles, their time-dependent motion, walls,
etc.). This file is always opened during with write access during
simulation or scene modification. This means that, if some file is
opened: it cannot be copied, moved or renamed; **all modifications in
the scene can be automatically saved to the file!** If you open scene
and delete some data from it, then this data can be automatically
removed from the source file.

If you create some scene and save it into *MyScene.mdem* and you want to
perform a new simulation study, then **copy file as MySceneSim1.mdem and
run simulations with newly created file**. This will help to avoid any
data loss. File *SimResults.coll* is an optional file which can be
created during simulation (if option *Save Collision* is activated). It
stores information about collisions. If you want to analyze collision
data, then this file should have same name as main results file and
should be stored in the same folder. *Materials.mdb, Agglomerates.madb,
Geometries.mgdb* – database with materials, agglomerates and geometries.

## Merge Files

This module is used for merging several \*.mdem files into the one
result file.

*List of files for merging* is contained paths to the \*.mdem files
which have to be merged into the one result \*.mdem file. Files have to
be located from the first one to the last one in the list from the top
to the bottom respectively. At least two files have to be added for the
merging. For handling the list the next functions are available:

-   **Add**: add a file to the list;
-   **Remove**: remove the selected file from the list;
-   **Remove all**: remove all files from the list;
-   **Up**: move up selected file in the list;
-   **Down**: move down selected file in the list;

*Path to the result file* has to contain the path to final \*.mdem file
which is generated during the merging process. To select the result file
button [button](media/files/button.png) is used. In order to load result
file after merging checkbox *Load result file after merging* has to be
checked.

<figure>
<a href="media/files/mergefilestab.png" target="_blank">
<img src="media/files/mergefilestab.png" width="400"> </a>
<figcaption>
Fig. 2: Merge files Tab
</figcaption>
</figure>

## Export as text / Import from text

This module is used to export simulation results as file in text format
(\*.txt, more information about this format is given in
[TextFile](files#text-file-format)). User can choose one of the
available modes of exporting data:

-   **Save all**: export all objects and properties for saved time
    points and all additional information;
-   **Save selective**: export selected objects and properties, apply
    constraints, distribution by time.

Selective saving mode allows us to export only selected objects and
properties (Fig. 3 - Properties Tab) as well as apply constraints for
materials, analysis volumes and diameters (Fig. 4 - Constraints Tab).
Also, in this mode one can use distribution results by time (Linear
interpolation is used to obtain data between saved time points).

Properties Tab:

-   **Object type**: selection of type of objects (Geometry consists of
    many Triangular walls objects);
-   **Constant properties**: selection of general information about
    objects and time-independent data;
-   **Scene info**: selection of some additional information of scene;
-   **Time**: selection of specific time interval;
-   **TD properties**: selection of time-dependent data of objects;
-   **Geometries**: selection of information about geometries.

Each property can be obtained for specific time interval, divided into
classes (Fig. 1 - Time). Values will be exported for each time point
from interval **\[T<sub>FROM</sub>;T<sub>TO</sub>\]** starting from
**T<sub>FROM</sub>** with specified time step ∆T. For example for
initial data **T<sub>FROM</sub> = 0 s, T<sub>TO</sub> = 5 s,∆T = 1 s**,
the results will be generated for time points **0, 1, 2, 3, 4, 5 s**. To
get values for only one specific time point **T** specify
**T<sub>FROM</sub> = T<sub>TO</sub> = T**. There is also a possibility
to obtain results only for those time points, which were saved during
the simulation (thereby avoiding the interpolated results). To update
time parameters from current simulation click on the button
[button](media/files/button2.png).

Constraints Tab:

-   **Materials**: selection of materials available in the materials
    manager;
-   **Analysis volumes**: selection of analysis volumes (Object is
    considered in the volume only if all coordinates of the object is in
    the volume and that is true for all time points);
-   **Diameters**: selection of minimum and maximum of diameters of the
    objects to be considered.

<figure>
<a href="media/files/exports_properties.png" target="_blank">
<img src="media/files/exports_properties.png" width="400"> </a>
<figcaption>
Fig. 3: Properties Tab of the Export as text
</figcaption>
</figure>
<figure>
<a href="media/files/exports_constraints.png" target="_blank">
<img src="media/files/exports_constraints.png" width="400"> </a>
<figcaption>
Fig. 4: Constraints Tab of the Export as text
</figcaption>
</figure>

## Text File Format

Each line of a text file describes a single object or specific scene
property and can have the following format:

IDENTIFIER OBJ_ID OBJ_TYPE_IDENT OBJ_TYPE OBJ_GEOM_IDENT OBJ_GEOM
OBJ_MATERIAL_IDENT MATERIAL_ID OBJ_ACTIVITY_IDENT OBJECT_ACTIVITY
OBJ_TIME_IDENT OBJECT_TIME OBJ_COORD_IDENT OBJECT_COORD …

Each line starts with one of the following indicators, which define the
type of information stored in this line. There exist eight possible
types of **main identifiers**:

| IDENTIFIER | Description                                                                                        |
|------------|----------------------------------------------------------------------------------------------------|
| 0          | Line with one of the physical objects (Particle, Wall, Solid bond, etc.)                           |
| 22         | Line with simulation domain (more information about simulation domain is given [here](Simulator) ) |
| 25         | Line with main description of a geometrical object                                                 |
| 26         | Line with time-dependent properties of specific geometrical object                                 |
| 27         | Line with the number of planes and indexes of walls included into this geometry                    |
| 28         | Line with information about periodic boundary conditions                                           |
| 29         | A flag indicating whether anisotropy of particles is taken into account during the simulation      |
| 30         | A flag indicating whether particles have increased contact radius                                  |
| 32         | Line with compound                                                                                 |
| 33         | Line with compound interaction                                                                     |
| 34         | Line with compound mixture                                                                         |
| 38         | Line with information about analysis volume                                                        |
| 39         | Line with main description of package generator                                                    |
| 40         | Line with additional configuration of package generator                                            |
| 41         | Line with description of bonds generator                                                           |

Each line starting with the main identifier equal to **0** contains
complete information about a particular physical object. This
information is separated by internal identifiers (marked as blue) and
for all objects have a similar format:

**Information about a sphere:** <br/>0 \| OBJ_ID 1 1 5 RADIUS
CONTACT-RADIUS 23 MATERIAL_ID 24 START_ACTIV END_ACTIV 2 TP_1 16
ANGL_VEL 12 COORD 20 FORCE 18 FORCE_AMPL 31 ORIENTATION 42 PRINC_STRESS
36 STRESS_TENSOR 37 TEMPERATURE 15 VEL 2 TP_2 …

**Information about a solid bond:** <br/>0 \| OBJ_ID 1 9 5 ID1 ID2
DIAMETER INIT_LENGTH 23 MATERIAL_ID 24 START_ACTIV END_ACTIV 2 TP_1 12
COORD 20 FORCE 18 FORCE_AMPL 45 TANG_OVERLAP 37 TEMPERATURE 43
TOT_TORQUE 15 VEL 2 TP_2 …

**Information about a wall:** <br/>0 \| OBJ_ID 1 14 5 \_ 23 MATERIAL_ID
24 START_ACTIV END_ACTIV2 TP_1 44 PLANE_COORD 20 FORCE 18 FORCE_AMPL 15
VEL 2 TP_2 …

Lines that do not start from 0 describe specific properties of the scene
and have the following format:

**Information about the simulation domain:**

22 \| coordMin coordMax

**Information about a geometrical object:**

25 \| Geometry_name mass freeMotionX freeMotionY freeMotionZ

26 \| Time-dependent velocity properties

27 \| NumberOfPlanes IndexesOfPlanesInTheGeometry

**Information about boundary conditions:**

28 \| Boundary conditions

Information about anisotropy:

29 \| Flag

Information about contact radius:

30 \| Flag

**Information about materials:**

32 \| compound_key compound_name 0 density 2 dynamic_viscosity 7
young_modulus 8 normal_strength 9 tangential_strength 10 poisson_ratio
11 surface_energy 12 atomic_volume 13 surface_tension 14
time_therm_exp_coeff 15 yield_strength

33 \| compound_key_1 compound_key_2 200 restitution_coefficient 201
static_friction 202 rolling_friction \|

34 \| mixture_key mixture_name 0 compound diameter contact_diameter
fraction 1 compound diameter contact_diameter fraction 2 …

Table 2. Description of properties.
<textarea><table>
<thead>
  <tr>
    <th>ID</th>
    <th>Name</th>
    <th>Value</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td colspan="4"><br>Time-independent data:</td>
  </tr>
  <tr>
    <td></td>
    <td>OBJ_ID</td>
    <td>ID</td>
    <td>Unique identifier of the object</td>
  </tr>
  <tr>
    <td rowspan="3"><br>1</td>
    <td rowspan="3"><br>OBJ_TYPE</td>
    <td>1</td>
    <td>Sphere</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Solid bond</td>
  </tr>
  <tr>
    <td>14</td>
    <td>Triangular wall</td>
  </tr>
  <tr>
    <td rowspan="3"><br>5</td>
    <td rowspan="3"><br>OBJ_GEOM</td>
    <td>R, CR</td>
    <td>Radius and contact radius of a sphere</td>
  </tr>
  <tr>
    <td>ID1, ID2, D, L</td>
    <td>Unique identifiers of connected particles, diameter and initial length of a solid bond</td>
  </tr>
  <tr>
    <td>-</td>
    <td>Triangular wall</td>
  </tr>
  <tr>
    <td>23</td>
    <td>MATERIAL_ID</td>
    <td>key</td>
    <td>Material identifier of an object</td>
  </tr>
  <tr>
    <td>24</td>
    <td>START_ACTIV END_ACTIV</td>
    <td>t1 t2</td>
    <td>Two time points which define activity interval of an object</td>
  </tr>
  <tr>
    <td colspan="4"><br>Time-dependent data:</td>
  </tr>
  <tr>
    <td>2</td>
    <td>TP_X</td>
    <td>t</td>
    <td>New time point</td>
  </tr>
  <tr>
    <td><br>12</td>
    <td>COORD</td>
    <td>X Y Z</td>
    <td>Object coordinates</td>
  </tr>
  <tr>
    <td>15</td>
    <td>VEL</td>
    <td>X Y Z</td>
    <td>Velocity</td>
  </tr>
  <tr>
    <td>16</td>
    <td>ANGL_VEL</td>
    <td>X Y Z</td>
    <td>Angular velocity</td>
  </tr>
  <tr>
    <td>18</td>
    <td>FORCE_AMPL </td>
    <td>F</td>
    <td>Magnitude of force (for bonds can be negative)</td>
  </tr>
  <tr>
    <td>20</td>
    <td>FORCE</td>
    <td>X Y Z</td>
    <td>Vector of force</td>
  </tr>
  <tr>
    <td>31</td>
    <td>ORIENTATION</td>
    <td>q0 q1 q2 q3</td>
    <td>Quaternion of orientation</td>
  </tr>
  <tr>
    <td>36</td>
    <td>STRESS_TENSOR</td>
    <td>t[0][0] t[0][1] t[0][2]<br> t[1][0] t[1][1] t[1][2]<br>t[2][0] t[2][1] t[2][2]</td>
    <td>Stress tensor of particles</td>
  </tr>
  <tr>
    <td>37</td>
    <td>TEMPERATURE</td>
    <td>T</td>
    <td>Temperature of object</td>
  </tr>
  <tr>
    <td>42</td>
    <td>PRINCIPAL_STRESS</td>
    <td>X Y Z</td>
    <td>Principal stress</td>
  </tr>
  <tr>
    <td>43</td>
    <td>TOT_TORQUE</td>
    <td>X Y Z</td>
    <td>Total torque</td>
  </tr>
  <tr>
    <td>44</td>
    <td>PLANE_COORD</td>
    <td>X1 Y1 Z1 <br/>X2 Y2 Z2 <br/>X3 Y3 Z3</td>
    <td>Corrdinates of each vertex of a wall</td>
  </tr>
  <tr>
    <td>45</td>
    <td>TANG_OVERLAP</td>
    <td>X Y Z</td>
    <td>Vector of tangential overlap</td>
  </tr>
</tbody>
</textarea>
</table>

**Examples:**  
Several examples of text files are given in the MUSEN installation
folder at *PathToMUSEN\Examples\InitScenes\\*.
