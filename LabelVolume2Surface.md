The LabelVolume2Surface Component creates a surface based on the information provided by a label volume.



# Inputs and Outputs

* Inputs: Input Volume


* Outputs: Surface

# Settings


### VolumeIdentifier
The label volume used to generate a surface. For example, create a volume based on the Hippocampal segmentation

Default: Empty

### SurfaceIdentifier
Identifier of the Surface which will be generated from the Volume

Default: None

### Smoothing
Box Smoothing applied based on Matlabs [smooth3](https://www.mathworks.com/help/matlab/ref/smooth3.html) function. 
Default: Empty

### LabelIds 
Labels which should be considered for generation of the Surface model. If none is specified VERA defaults to the Freesurfer label map.

Default: Empty

### LabelNames
Label names associated with the LabelIds

## XML Example

Generate a 3D model of the left Hippocampus based on Freesurfer

```
<Component Type="LabelVolume2Surface">
  <Name>"Generate Left Hippocampus Model"</Name>
    <VolumeIdentifier>"LHippocampus"</VolumeIdentifier>
    <SurfaceIdentifier>"LHippocampusSurface"</SurfaceIdentifier>
    <Smoothing>3</Smoothing>
</Component>
```
