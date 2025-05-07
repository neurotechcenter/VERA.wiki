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

### IsoValue
Isovalue at which to compute the surface. If the selected value cannot successfully generate the surface model, an alternative value calculated using the histogram of the data is used.

Default: 0.1

### LabelIds 
Labels which should be considered for generation of the Surface model. If none is specified VERA defaults to the Freesurfer label map.

Default: Empty

### LabelNames
Label names associated with the LabelIds

Default: Empty

### LoadLUTFile
Load lookup table file. Set to 'true' to select a file to load, 'FreeSurferColorLUT' to explicitly load the default (eliminating warning messages), or 'thomas' to load the THOMAS lookup table, if available. 

Default: False. This loads FreeSurferColorLUT.txt.

## XML Example

Generate a 3D model of the left Hippocampus based on Freesurfer

```
<Component Type="LabelVolume2Surface">
    <Name>"Generate Cingulate Surface"</Name>
    <VolumeIdentifier>"ASEG"</VolumeIdentifier>
    <SurfaceIdentifier>"CingulateSurface"</SurfaceIdentifier> 
    <LabelNames>["ctx-lh-caudalanteriorcingulate","ctx-lh-isthmuscingulate","ctx-lh-posteriorcingulate","ctx-lh-rostralanteriorcingulate","ctx-rh-caudalanteriorcingulate","ctx-rh-isthmuscingulate","ctx-rh-posteriorcingulate","ctx-rh-rostralanteriorcingulate"]</LabelNames>
    <LabelIds>[1002,1010,1023,1026,2002,2010,2023,2026]</LabelIds>
    <Smoothing>3</Smoothing>
    <IsoValue>0.1</IsoValue>
    <LoadLUTFile>"FreeSurferColorLUT"</LoadLUTFile>
</Component>
```
