This component loads the segmentation folder for a THOMAS segmentation. Note that this requires the current version of the [THOMAS algorithm](https://github.com/thalamicseg/hipsthomasdocker) as of Nov. 11, 2025.

# Dependencies
* none

# Inputs and Outputs

* Outputs: Left Thalamus Identifier, Right Thalamus Identifier, Segmentation Path 


# Settings

### InputFilepath
An optional input specifying a file to be loaded. Path is relative to the current project folder. Absolute paths can also be used. If this is empty (default), a file load dialog will be used. 

Default: empty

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
Loads the segmentation from THOMAS. For more information about the THOMAS atlas, check out the THOMAS documentation [here](https://github.com/thalamicseg/hipsthomasdocker).


```
<Component Type="LoadThomasSegmentation">
    <Name>"Load Thomas Segmentation FGATIR"</Name>
    <InputFilepath>"../SubjectID/Thomas_Segmentation/Segmentation"</InputFilepath>
    <LeftVolumeIdentifier>"LThomasVolumeFGATIR"</LeftVolumeIdentifier>
    <RightVolumeIdentifier>"RThomasVolumeFGATIR"</RightVolumeIdentifier>
</Component>
```