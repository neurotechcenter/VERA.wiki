# Inputs and Outputs

* Outputs: Left Thalamus Identifier, Right Thalamus Identifier, Segmentation Path 


# Settings

### LeftVolumeIdentifier
Data Identifier for Left Thalamus
Default: LThomasVolume

### RightVolumeIdentifier
Data Identifier for Right Thalamus
Default: RThomasVolume

### SegmentationPathIdentifier
Name for the PathInformation data output.
Default: SegmentationPath


## XML Example
Loads the segmentation from THOMAS. For more information about the THOMAS atlas check out the THOMAS documentation [here](https://github.com/thalamicseg/hipsthomasdocker).


```
<Component Type="LoadThomasSegmentation">
    <Name>"Load Thomas Segmentation FGATIR"</Name>
    <LeftVolumeIdentifier>"LThomasVolumeFGATIR"</LeftVolumeIdentifier>
    <RightVolumeIdentifier>"RThomasVolumeFGATIR"</RightVolumeIdentifier>
</Component>
```