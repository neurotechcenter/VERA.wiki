The ImportROSFile Component allows you to import Trajectories from the [ROSA system](https://neurosurgery.wustl.edu/items/robotic-assisted-brain-surgery/). The component will also prefill the ElectrodeDefinitions, assuming 3.5mm spaced Depth electrodes. **Please make sure to adjust these settings, as they are estimated from the trajectory length only.**

All locations will be in the same coordinate system as the output volume.



# Inputs and Outputs

* Inputs: InputFilepath

### InputFilepath
An optional input specifying a path to a folder in which the input file(s) to be loaded can be found. If this is empty (default) a file load dialog will be used. 

Default: empty

* Outputs: ElectrodeDefinition, Trajectory, Volume which defines the Trajectory coordinate system

# Settings


### TrajectoryIdentifier
ElectrodeLocation data defining the Trajectory for each specified ElectrodeDefinition based on the ROSA file

Default: Trajectory

### ElectrodeDefinitionIdentifier

Default: ElectrodeDefinition

### VolumeIdentifier
The Volume obtained from ROSA is necessary to identify the coordinate system of the trajectories


Default: ROSAVolume

## XML Example



```
<Component Type="ImportROSFile">
  <Name>"Import ROSA File"</Name>
</Component>
```
