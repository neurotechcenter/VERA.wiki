The MatlabElectrodeSelection Component enables semi to fully automated electrode localization implemented through matlab. 

# Dependencies
* Image Processing Toolbox
* Statistics and Machine Learning Toolbox
* Computer Vision Toolbox

# Inputs and Outputs

* Inputs: Post-OP CT, ElectrodeDefinition

* OptionalInputs: Surface, Trajectory, Existing electrode Locations

* Outputs: Electrode locations

# Settings


### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### CTIdentifier
Post-OP CTs

Default: CT

### SurfaceIdentifier
Optional identifier surface. This helps to orient yourself during manual selection

Default: Surface

### ElectrodeLocationIdentifier
Optional identifier which uses existing electrode locations
Default: ElectrodeLocation

### TrajectoryIdentifier
Optional Identifier for trajectories (for example rosa trajectories). This allows fully automated localization of electrodes.

Default: Trajectory

## XML Example



```
<Component Type="MatlabElectrodeSelection">
  <Name>"Localize Electrodes"</Name>

</Component>
```
