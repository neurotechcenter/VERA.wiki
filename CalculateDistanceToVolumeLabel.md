The CalculateDistanceToVolumeLabel calculates the distance from each electrode to a given annotated volume and creates labels.
If the distance is 0 (i.e., the ElectrodeLocation is on the surface) the volume annotation will be added as a label to the location. 
For each volume annotation, an electrode location will contain the distance to the closest point with this annotation with its label and the volume identifier. 

# Inputs and Outputs

* Inputs: Surface, ElectrodeLocations

* Outputs: Annotated Electrode Locations

# Settings
Properties can be set via the Pipeline Workflow File

### VolumeIdentifier
A label volume

Default: ASEG

### ElectrodeLocationIdentifier

Default: ElectrodeLocation

### ElectrodeLocationIdentifierOut

Default: ElectrodeLocation

### Prefix
The Prefix will be added in front of every label (useful if you want to add hemisphere identifiers for example)

Default: Empty

### IsoValue
Isovalue at which to compute the surface. If the selected value cannot successfully generate the surface model, an alternative value calculated using the histogram of the data is used.

Default: 0.1

### LabelIds
A list of Ids associated with the volume. If it is empty, all values within the volume will be treated as labels

Default: Empty

### LabelNames
A list of names that identify the LabelIds. If this list is empty, VERA will try to use existing Labels as defined by Freesurfers FreeSurferColorLUT.txt

Default: Empty 

### LoadLUTFile
Load lookup table file. Set to 'true' to select a file to load, 'FreeSurferColorLUT' to explicitly load the default (eliminating warning messages), or 'thomas' to load the THOMAS lookup table, if available. 

Default: False. This loads FreeSurferColorLUT.txt.

## XML Example
In this example, we will use a Skullmask to annotate the distance of each electrode from the skull. In the volume, the skull is denoted by 0 and everything else is labeled as 1. 

```
<Component Type="CalculateDistanceToVolumeLabel">
    <Name>"Calculate Distance to Skull"</Name>
    <VolumeIdentifier>"Skullmask"</VolumeIdentifier>
    <IsoValue>0.1</IsoValue>
    <LabelIds>[0]</LabelIds>
    <LabelNames>["Skull"]</LabelNames>
    <LoadLUTFile>"FreeSurferColorLUT"</LoadLUTFile>
</Component>
````
