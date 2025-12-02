The IntracranialContactLocalization component utilizes the [automated SEEG electrode localization method](https://github.com/GanshengT/intracranial_contact_loc) developed by [Gansheng Tan](https://github.com/GanshengT). 


# Dependencies
* [Intracranial Contact Localization Method](https://github.com/GanshengT/intracranial_contact_loc)
To make VERA recognize dependencies, click Configuration at the top, then click settings, add path to IntracranialContactLocalization. The path is where this component outputs electrode contacts.

# Inputs and Outputs

* Inputs: Post-OP CT, Electrode Definition, ROSA trajectories, path to segmentation

* Outputs: Electrode contact locations, path to results

# Settings


### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### CTIdentifier
Post-OP CT

Default: CT

### TrajectoryIdentifier
Default: Trajectory

### SegmentationPathIdentifier
Default: SegmentationPath

### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ICLocalizationResultsIdentifier
Default: IntracranialContactLocalizationResults

## XML Example



```
<Component Type="IntracranialContactLocalization">
    <CTIdentifier>"CT"</CTIdentifier>
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
    <TrajectoryIdentifier>"Trajectory"</TrajectoryIdentifier>
    <SegmentationPathIdentifier>"SegmentationPath"</SegmentationPathIdentifier>
    <Name>"Intracranial Contact Localization"</Name>
</Component>
```
