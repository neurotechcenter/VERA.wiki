The FreesurferElectrodeLocalization Component opens Freeview to localize electrode locations. For this purpose, it will also load the CT, generate PointSets for all available electrode definitions and, if available, trajectories. 

The FreesurferElectrodeLocalization will check whether all electrode locations have been identified. If some locations are missing the Component will fail.

# Dependencies

* Freesurfer

# Inputs and Outputs

* Inputs: Volume (Typically the CT), Electrode Definitions
* Optional Inputs: Existing Electrode Locations, Trajectories

* Outputs: New Electrode Locations

# Settings


### CTIdentifier
Name of the CT
Default: CT

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### TrajectoryIdentifier
Default: Trajectory

## XML Example

```
<Component Type="FreesurferElectrodeLocalization">
<Name>"Identify Electrodes"</Name>
  <CTIdentifier>"CT"</CTIdentifier>
  <TrajectoryIdentifier>"Trajectory"</TrajectoryIdentifier>
</Component>
````
