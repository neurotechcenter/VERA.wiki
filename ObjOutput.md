The ObjOutput Component creates a .obj file containing the volume as an obj file. This can be useful for 3D printing models.



# Inputs and Outputs

* Inputs: Surface, Savepath


* Outputs: None

# Settings


### SurfaceIdentifier
Default: Surface

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path and file name. If a relative path is given, the folder will be placed in the current project folder. Absolute paths are not supported as they reduce project portability. If only a folder is specified, the file is saved as the name of the component. If the SavePathIdentifier is set to an empty string, a file save dialog box will be used.

Default: default (saves the file in a "DataOutput" folder as "ProjectName_ComponentName.obj")


## XML Example


```
<Component Type="ObjOutput">
    <Name>"Create .obj"</Name>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <SavePathIdentifier>"DataOutput/SurfaceModel.obj"</SavePathIdentifier>
</Component>
```
