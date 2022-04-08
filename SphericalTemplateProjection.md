The SphericalTemplateProjection Component uses freesurfer style spherical coordinate space to project ECoG electrodes into a standard space.


# Inputs and Outputs

* Inputs: Electrode Locations, Left and Right Sphere, Surface, Left and Right Template Sphere, Template Surface


* Outputs: ElectrodeLocations in template space

# Settings


### TemplateSurfaceIdentifier
Default: TemplateSurface

### TemplateSphereIdentifier
The identifier will be preceded with L_ and R_ respectively to find the correct sphere data.

Default: TemplateSphere

### SurfaceIdentifier

Default: Surface

### SphereIdentifier
The identifier will be preceded with L_ and R_ respectively to find the correct sphere data.

Default: Sphere

### ElectrodeLocationInputIdentifier

Default: ElectrodeLocation

### ElectrodeLocationOutputIdentifier

Default: TemplateElectrodeLocation


