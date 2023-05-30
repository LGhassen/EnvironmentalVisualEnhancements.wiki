Particle fields are designed to handle lots of small particles efficiently on the GPU, for use in environmental effects such as rain, snow and dust.

Particle field configs are separate from the cloud layer config, the Particle field config is then referenced in the volumetric cloud config. Particle fields have a separate manager and config nodes.

The particle field density will be modulated by the cloud's coverage map and coverage curve at the current camera position. Additionally every cloud type has a ParticleFieldDensity variable to further modulate it.