The FreesurferSurfaceLoader Component imports relevant data from an existing Freesurfer segmentation. Running the Component will open a prompt to select an existing Freesurfer subject folder.


# Dependencies

* Freesurfer

# Inputs and Outputs

* Inputs: None


* Outputs: Surface, Left Hemisphere Sphere, Right Hemisphere Sphere

# Settings


### SurfaceIdentifier
Default: Surface

### SphereIdentifier
Default: Sphere

### AnnotationType
Default: aparc

## XML Example
Loads an existing3D Model loads the Destrieux Atlas annotation. For more information about Freesurfer atlases check out the Freesurfer documentation [here](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation).


```
<Component Type="FreesurferSurfaceLoader">
  <Name>"Generate Freesurfer Model"</Name>
  <AnnotationType>"aparc.a2009s"</AnnotationType>
</Component>
```
