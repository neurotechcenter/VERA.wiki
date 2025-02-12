The TalairachProjection Component projects a surface and electrodes into Talairach space, similar to the procedure explained [here](https://github.com/neurotechcenter/TalaraichAlignmentTool).



# Inputs and Outputs

* Inputs: MRI, Surface(s), ElectrodeLocation,


* Outputs: Surface(s), Projected ElectrodeLocations

# Settings


### MRIIdentifier
Default: MRI

### SurfaceIdentifier

Default: Surface

### SurfaceOutIdentifier
Name of the projected surface

Default: TalairachSurface

### ElectrodeLocationIdentifier

Default: ElectrodeLocation

### ElectrodeLocationOutIdentifier
Name of the projected electrode locations

Default: TalairachElectrodeLocation

### ProjectionType
The TalairachProjection Component allows different projection types:
* none: rotated and translated but not resized
* talairach: projected into the defined talairach space
* mni: after talairach projection surface and electrodes will be multiplied with a standard transformation matrix to convert into MNI space.

Default: Talairach

### TIdentifier
Transformation matrix produced by the TalairachProjection component

Default: TalairachT


### AdditionalSurfaceIdentifiers
Additional surfaces you might want to project the same way.

Default: Empty

### AdditionalSurfaceOutIdentifiers
Identifiers for the newly created Surfaces.
Default: Empty

## XML Example


```
<Component Type="TalairachProjection">
    <Name>"Project Surface into Talairach Space"</Name>
</Component>
```
