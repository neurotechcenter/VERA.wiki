The ReportGenerator Component interacts with the [ReportGenerator](https://github.com/neurotechcenter/ReportGenerator) to generate Powerpoint style reports for each location.

Running this tool will open up the ReportGenerator. After generating the report and closing ReportGenerator, VERA will prompt you for a storage location for the ppt report.



# Inputs and Outputs

* Inputs: Volume, Surface, Electrode Definitions, and Electrode Locations


* Outputs: None

# Settings


### ImageIdentifier
Volume on which all the locations will be shown

Default: MRI

### SurfaceIdentifier
Each pdf report starts with 4 views of a specified surface, colored according to their labels

Default: Surface

### ElectrodeDefinitionIdentifier

Default: ElectrodeDefinition

### ElectrodeLocationIdentifier

Default: ElectrodeLocation

## XML Example




```
<Component Type="ReportGenerator">
  <Name>"Generate Report"</Name>
    <ImageIdentifier>"MRI"</ImageIdentifier>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
</Component>
```
