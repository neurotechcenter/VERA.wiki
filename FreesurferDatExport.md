The FreesurferDatExport Component generates Freesurfer point set files for each electrodedefinition/location set.



# Inputs and Outputs

* Inputs: Electrode Location, Electrode Definition


* Outputs: None

# Settings


### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path. If a relative path is given, the folder will be placed in the current project folder. I would advise against using absolute paths, which will reduce project portability. Implants will be saved in individual *.dat files according to their names.

Default: Empty (opens a file save dialog box)


## XML Example


```
<Component Type="FreesurferDatExport">
    <Name>"Write Freesurfer PointSet files"</Name>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <SavePathIdentifier>"DataOutput/Electrodes"</SavePathIdentifier>
</Component>
```
