The FreesurferThicknessLoader Component imports the cortical thickness from the freesurfer segmentation and applies it as an annotation to the surface model


# Dependencies

* Freesurfer

# Inputs and Outputs

* Inputs: Segmentation folder

* Outputs: Surface

# Settings

### SegmentationPathIdentifier
Default: SegmentationPath

### SurfaceIdentifier
Default: thickness

## XML Example
Loads an existing 3D Model and applies the cortical thickness as an annotation.


```
<Component Type="FreesurferThicknessLoader">
  <Name>"Load Cortical Thickness"</Name>
  <SurfaceIdentifier>"corticalThickness"</SurfaceIdentifier>
</Component>
```
