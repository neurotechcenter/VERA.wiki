The LoadFreeviewPointFile Component loads Freesurfers PointSet file and associates them with an electrode definition if present.



# Inputs and Outputs

* Inputs: None

* OptionalInputs: ElectrodeDefinition


* Outputs: ElectrodeLocation

# Settings


### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### LocationDataType
Data type of the electrode location - has to be a subclass of PointSet

Default: ElectrodeLocation

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

###  LocationDefinitionDataType
Datatype of ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### InputFilePath

Path to a folder containing Freesurfer pointsets. Path is relative to the current project folder. Absolute paths can also be used.

## XML Example


```
<Component Type="LoadFreeviewPointFile">
    <Name>"Load Electrodes"</Name>
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
    <InputFilepath>"../Subjects/SubjectName/imaging/electrodes/"</InputFilepath>
</Component>
```
