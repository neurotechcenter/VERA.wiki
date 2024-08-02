The MatOutputNoElectrodes Component creates a Matlab .mat file containing information about surfaces, with no requirement for electrode locations. It is a copy of the MatOutput component, with the output for the electrode locations and labels removed. 



# Inputs and Outputs

* Inputs: Surface


* Outputs: None

# Settings


### SurfaceIdentifier
Default: Surface

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path and file name. If a relative path is given, the folder will be placed in the current project folder. Absolute paths are not supported as they reduce project portability. If only a folder is specified, the file is saved as the name of the component. If the SavePathIdentifier is set to an empty string, a file save dialog box will be used.

Default: default (saves the file in a "DataOutput" folder as "ProjectName_ComponentName.mat")


## XML Example


```
<Component Type="MatOutputNoElectrodes">
    <Name>"Create brain.mat with No Electrodes"</Name>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <SavePathIdentifier>"DataOutput/noElecsSurf.mat"</SavePathIdentifier>
</Component>
```
## Matlab struct description

* surfaceModel.Model - Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between the left (1) and right (2) hemisphere if your data comes from a freesurfer Surface.

* surfaceModel.Annotation - Identifier number associating each vertice of a surface with a given annotation

* surfaceModel.AnnotationLabel - Surface annotation map connecting identifier values with annotation