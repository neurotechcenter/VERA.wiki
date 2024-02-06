Generated the thalamic segmentation using the THOMAS atlas

# Dependencies
* [hipsthomasdocker](https://github.com/thalamicseg/hipsthomasdocker)


# Inputs and Outputs

* Inputs: MRIIdentifier

* Outputs: Left Thalamus Identifier, Right Thalamus Identifier, Segmentation Path 


# Settings

### MRIIdentifier
Default: MRI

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
Generates the segmentation for the MRI using the THOMAS atlas. For more information about the THOMAS atlas check out the THOMAS documentation [here](https://github.com/thalamicseg/hipsthomasdocker).


```
<Component Type="ThomasSegmentation">
    <Name>"Thomas Segmentation FGATIR"</Name>
    <MRIIdentifier>"FGATIR"</MRIIdentifier>
    <LeftVolumeIdentifier>"LThomasVolumeFGATIR"</LeftVolumeIdentifier>
    <RightVolumeIdentifier>"RThomasVolumeFGATIR"</RightVolumeIdentifier>
</Component>
```