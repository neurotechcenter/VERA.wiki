The IntracranialContactLocalizationOutput Component creates a Matlab .mat file containing information about surfaces, electrode locations, and labels (the same as the MatOutput component). In addition to the MatOutput results, this component also saves the contact_data_struct and shank_model_all results from the IntracranialContactLocalization component. 


# Inputs and Outputs

* Inputs: ElectodeLocation, ElectrodeDefinition, Surface, SavePathIdentifier, ICLocalizationResultsPathIdentifier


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

### ICLocalizationResultsPathIdentifier
A path variable to the Intracranial Contact Localization results folder

## XML Example


```
<Component Type="IntracranialContactLocalizationOutput">
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <SavePathIdentifier>"default"</SavePathIdentifier>
    <EEGNamesIdentifier>"EEGNames"</EEGNamesIdentifier>
    <Name>"IntracranialContactLocalizationOutput"</Name>
</Component>
```
## Matlab struct description

* surfaceModel.Model - Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between the left (1) and right (2) hemisphere if your data comes from a freesurfer Surface.

* surfaceModel.Annotation - Identifier number associating each vertice of a surface with a given annotation

* surfaceModel.AnnotationLabel - Surface annotation map connecting identifier values with annotation
            

* electrodes.Definition - Implanted grid/shank type, name, NElectrodes, spacing, and volume

* electrodes.DefinitionIdentifier - Number associating individual electrodes with their implant

* electrodes.Annotation - Results of calculation determining the distance from each electrode to each volume (voxel) label. The nearest distance to each unique label found is stored.

* electrodes.Label - Nearest voxel label to the electrode coordinates, accounting for ReplaceLabels component if used. If ReplaceLabels is not used, a label for each distance calculation is stored (e.g. if the distance to volume labels and the left hippocampus are calculated, two labels will be stored).

* electrodes.Name - name of each electrode based on their association with the ElectrodeDefinition

* electrodes.Location - electrode locations (x,y,z)