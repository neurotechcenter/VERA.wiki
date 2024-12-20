The ImportROSFile Component allows you to import Trajectories from the [ROSA system](https://neurosurgery.wustl.edu/items/robotic-assisted-brain-surgery/). Please select the *.ros file associated with the ROSA plan. The number of electrodes and inter-electrode spacing will need to be entered manually to ensure accuracy.

All locations will be in the same coordinate system as the output volume.



# Inputs and Outputs

* Inputs: None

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

### InputFilepath
An optional input specifying a path to a folder in which the input file(s) to be loaded can be found. Path is relative to the current project folder. Absolute paths can also be used. If this is empty (default) a file load dialog will be used. 

Default: empty

## XML Example

```
<Component Type="ImportROSFile">
  <Name>"Import ROSA File"</Name>
  <InputFilepath>"../Subjects/SubjectName/notes/executed/"</InputFilepath>
</Component>
```
