The NiiOutput Component creates a .nii file containing the volume in its current state. This is helpful, for example, when exporting coregistered volumes.



# Inputs and Outputs

* Inputs: Volume


* Outputs: None

# Settings


### VolumeIdentifier
Default: MRI

### RASResliceFlag
This flag causes the volume to be resliced into RAS coordinates. The pixel size stays the same.
Default: 1

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path and file name. If a relative path is given, the folder will be placed in the current project folder. Absolute paths are not supported as they reduce project portability. If only a folder is specified, the file is saved as the name of the component. If the SavePathIdentifier is set to an empty string, a file save dialog box will be used.

Default: default (saves the file in a "DataOutput" folder as "ProjectName_ComponentName.nii")


## XML Example


```
<Component Type="NiiOutput">
    <Name>"Create mri.nii"</Name>
    <VolumeIdentifier>"MRI"</VolumeIdentifier>
    <SavePathIdentifier>"DataOutput/MRI.nii"</SavePathIdentifier>
</Component>
```
