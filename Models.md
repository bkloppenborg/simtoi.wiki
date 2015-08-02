This page describes the models, positions, shaders, and features available for use in fitting data with SIMTOI.

## Stellar models

| Model ID                 | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| roche_lobe               | Roche Lobe                                                  |
| roche_rotator            | Roche Rotator                                               |
| sphere                   | Sphere                                                      |

## Disk models

| Model ID                 | Description                                                 |
|--------------------------|-------------------------------------------------------------|
| cylinder                 | A simple cylindrical model with hard edges                  |
| disk_andrews2009         | A flared Disk following the density equation in Andrews (2009) |
| disk_concentric_rings    | A disk consisting of a series of concentric rings connected at the midplane |
| disk_pascucci2004        | A flared Disk following the density equation in Pascucci (2004) |

NOTE: All models except the cylinder are derived from the concentric ring disk model.
This tessleation scheme consists of a series of concentric cylinders of finite height that
are connected at the midplane (z=0) by a flux plane.
The shaders used in these models exclusively absorb light from behind the tesselated surface,
thus there can be undesired rendering effects when viewed at moderate to high inclinations or
when the number of rings is very low or very high.
The accuracy of the inner radius, `r_in` is limited to 0.01 mas due to a decision to accelerate
the rendering of the midplane.

