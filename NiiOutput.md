The NiiOutput Component creates a .nii file containing the volume in its current state. This is helpful, for example, when exporting coregistered volumes.



# Inputs and Outputs

* Inputs: Volume


* Outputs: None

# Settings


### VolumeIdentifier
Default: MRI


## XML Example


```
<Component Type="NiiOutput">
    <Name>"Create mri.nii"</Name>
    <VolumeIdentifier>"MRI"</VolumeIdentifier>
</Component>
```
