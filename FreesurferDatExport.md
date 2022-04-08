The FreesurferDatExport Component generates Freesurfer point set files for each electrodedefinition/location set.



# Inputs and Outputs

* Inputs: Electrode Location, Electrode Definition


* Outputs: None

# Settings


### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition


## XML Example


```
<Component Type="FreesurferDatExport">
  <Name>"Write Freesurfer PointSet files"</Name>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
</Component>
```
