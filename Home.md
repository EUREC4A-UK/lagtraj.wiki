- should match instead of round lat lon

- time integration currently uses end and it iterates with the start and end point of velocity field

- selected vertical part of column used for moisture weighted velocity. Might want to detect the inversion. LowerTroposphereHumidityWeighted. Roel uses velocity at a specific pressure level. Steef has implemented velocity at height

- mask out part of the domain which is say over the land when calculating gradients, currently this box is based on defining the number of degrees of the box

- calculate absolute height and pressure at run-time during integration of trajectory so that we have a pressure which is consistent with the thermodynamic fields, and don't have to calculate for the entire domain

- convergence check for velocity integration in trajectory integration?

- averaging area needs to be larger that LES size?




