The MatOutputLegacy Component creates a Matlab .mat file containing information about surfaces, electrode locations, and labels. Note that this produces a legacy output format used by VERA until April 11, 2024. This format was used to enable using old/obsolete analysis pipelines, and is no longer needed. If you have output files in this old format you would like to convert to the new format (or vice versa) a conversion script can be found in VERA/Tools/OutputConversion.



# Inputs and Outputs

* Inputs: ElectodeLocation, ElectrodeDefinition, Surface, SavePathIdentifier


* Outputs: None

# Settings


### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### SurfaceIdentifier
Default: Surface

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path and file name. If a relative path is given, the folder will be placed in the current project folder. Absolute paths are not supported as they reduce project portability. If only a folder is specified, the file is saved as the name of the component. If the SavePathIdentifier is set to an empty string, a file save dialog box will be used.

Default: default (saves the file in a "DataOutput" folder as "ProjectName_ComponentName.mat")

## XML Example


```
<Component Type="MatOutputLegacy">
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <Name>"Create brain.mat"</Name>
    <SavePathIdentifier>"DataOutput/brain.mat"</SavePathIdentifier>
</Component>
```
## Matlab struct description

* cortex: Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between left and right hemisphere if your data comes from a freesurfer Surface.

* ix, cmapstruct, viewstruct, vcontribs, tala for compatibility with the NeuralAct package.

* electrodeLabels, electrodeNames; electrodeLabels is a list of identifiers corresponding to the closest surface label. electrodeNames is a matlab map which can be used to find a human readable label for the identifier

* SecondaryLabel are labels created within VERA for each electrode.

* annotation is a struct containing annotation information for the surface

* electrodeInformation contains additional information of the electrodes such as their definitions, annotations (such as distance between an electrode and a surface or volume label). Label is identical to the SecondaryLabel. The DefinitionIdentifier maps each location to the Definition

* electrodeNames - name of each electrode based on their association with the ElectrodeDefinition

* tala.electrodes - X,Y,Z coordinate of the electrodes