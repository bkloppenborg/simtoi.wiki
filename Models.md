This page describes the models, positions, shaders, and features available for use in fitting data with SIMTOI.

## Model List
    * cylinder - a cylindrical disk
    * disk_andrews2009 - a circular disk with a density profile defined by Andrews et al. (2009)
    * disk_concentric_rings - a circular disk comprised of different user-defined disks
    * disk_pascucci2004 - a circular disk with a density profile defined by Pascucci et al. (2004)
    * roche_lobe - a surface defined by the equipotential Roche surface
    * roche_rotator - a surface defined by the equipotential of a rapidly rotating star 
    * sphere - a spherical surface

## Position List
    * orbit_bound
    * xy - surface position is defined in terms of the plane of the sky
    * xyz - surface position is defined by the three cartesian coordinates (x,y in the plane of the sky, z in and out of the sky)

## Shader 
    * disk_andrews2009 - the disk temperature profile is defined by Andrews et al. (2009)
    * disk_pascucci_2004 - the disk temperature profile is defined by Pascucci et al. (2004)
    * disk_power_law - the disk temperature profile is defined by a power law
    * ldl_claret2000 - stellar limb darkening defined by the four parameter law in Claret et al. (2000)
    * ldl_fields2003 - stellar limb darkening defined by the law in Fields et al. (2003)
    * ldl_logarithmic - stellar limb darkening defined by a logarithmric decline
    * ldl_power_law - stellar limb darkening defined by a power slaw
    * ldl_quadratic - stellar limb darkening defined by a quadratic decline
    * ldl_square_root - stellar limb darkening defined by a square root decline

## Features
    * uniform_spot - circular spot with uniform temperature
