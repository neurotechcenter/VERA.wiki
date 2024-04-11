The NiiOutput Component creates a .nii file containing the volume in its current state. This is helpful, for example, when exporting coregistered volumes.



# Inputs and Outputs

* Inputs: Volume


* Outputs: None

# Settings


### VolumeIdentifier
Default: MRI

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path and file name. If a relative path is given, the folder will be placed in the current project folder. I would advise against using absolute paths, which will reduce project portability. If only a folder is specified, the file is saved as the name of the component.

Default: Empty (opens a file save dialog box)


## XML Example


```
<Component Type="NiiOutput">
    <Name>"Create mri.nii"</Name>
    <VolumeIdentifier>"MRI"</VolumeIdentifier>
    <SavePathIdentifier>"DataOutput/MRI.nii"</SavePathIdentifier>
</Component>
```
