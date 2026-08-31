<!-- Geometries Editor  -->

------------------------------------------------------------------------

The geometries editor allows to add, modify or to define time-dependent
velocities of geometrical objects. Two types of geometries are available
in MUSEN: \* real geometries - normal walls, apparatuses part etc.,
which are considered in contact detection algorithm \* analysis
volumes - imaginary volumes which are used for data analysis only.

The geometry can be imported from external CAD programs (STL volumes) or
created based on standard MUSEN geometries (Sphere, Box, Cylinder,
Hollow sphere).

In the geometries editor following parameters can be specified:

-   **Name:** by double-click on the geometry the new name can be
    specified;
-   **Add:** add a real geometry or analysis volume to the scene;
-   **Delete:** remove selected geometry from the scene;
-   **Color:** choose a desired color of the selected geometry;
-   **Material:** material of real geometries can be modified (taken
    from the materials editor);
-   **Center:** center of geometrical objects. In the case of STL
    geometry – this point is defined as a center of bounding box. In
    Fig. 1 determination of center is schematically shown;
-   **Rotation:** rotate object around X, Y and Z axis. Rotation can be
    applied only for STL volumes;
-   **Shift upwards & Shift downwards:** geometrical object will be
    automatically shifted upwards or downwards until first contact with
    particle. Can be effectively used in compression tests to place
    compression walls
    (<https://www.youtube.com/watch?v=um8A3S9W4ek&feature=youtu.be>);
-   **Geometrical parameters:** specify the spatial parameters like
    length, breadth, height, radius etc. of the chosen geometry;
-   **Number of Triangles:** choose the degree of geometry accuracy for
    the simulation. The more the number of triangles, the greater is the
    degree of accuracy, however, the more is time is consumed during the
    simulation. There are a minimum and a maximum for each geometry;
-   **Mass & Free motion direction:** combination of this feature with
    definition of time-dependent velocity can be effectively used for
    many investigations. It allows to define total mass of geometrical
    object and free motion direction. In the each calculation time-step
    total force acting on geometry will be calculated and according to
    this force object will automatically move in free motion direction.
    For example, in order to simulate shear test: define axial velocity
    of object, set its mass and define Z-direction as free motion
    direction;
-   **Time-dependent velocity:** translational and rotational velocity
    of object for several time points can be defined
    (<https://www.youtube.com/watch?v=woCKp1ohOEM&feature=youtu.be>).
    There is no interpolation between time points. For example: if two
    time points 2, 4 seconds and accordingly velocities 0.1, 0.9 m/s are
    defined. Then on time interval \[0;2) object will have no velocity,
    on interval \[2;4) will have velocity 0.1 m/s and on \[4,..\] will
    have velocity 0.9 m/s. For specification of rotational velocity,
    rotational point (center of rotation) and angular velocities should
    be defined.
-   **Force-dependent velocity:** instead of time points, the velocity intervals are switched by the force acting on the geometry. 
    Each interval defines a force limit, whether this limit is a `MIN` or a `MAX` value, and the translational and rotational velocities to apply. 
    The geometry moves with the velocities of the current interval until the sensed force leaves the limit, then the next interval takes over; after the last interval the geometry stops.
-   **Constant force:** a single interval is used. 
    The geometry moves with the defined velocities while the sensed force stays within the limit, and both velocities are reversed as soon as it leaves the limit. 
    The geometry therefore oscillates around the force limit and holds an approximately constant load on the bed.
-   **Cyclic force:** the same single-interval constant-force press, but the geometry returns to its start position after each stroke. 
    Once the geometry has traveled the **stroke length** along the force direction, it jumps back within one time step to the position where the stroke started and presses again. 
-   **Force direction:** for all force-based motion types, the sensed force is the total force acting on all walls of the geometry, projected onto this direction. 
    Only the orientation matters – the vector is normalized internally. 
    The default is `0 0 1`, i.e. the Z-component of the total force. 
    Set it to the axis the geometry actually works along, e.g. `1 0 0` for a piston that feeds a bed in X-direction. 

<figure>
<a href="media/scene/objectcenter.png" target="_blank">
<img src="media/scene/objectcenter.png" width="400"> </a>
<figcaption>
Fig. 1: Calculation of object center.
</figcaption>
</figure>
