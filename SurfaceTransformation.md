The SurfaceTransformation component creates transforms a surface with a given transformation matrix.

# Inputs and Outputs

* Inputs: SurfaceIdentifier
          TIdentifier

* Outputs: SurfaceIdentifier

# Settings
Properties can be set via the Pipeline Workflow File

### SurfaceIdentifier
Surface identifier of the surface you want to transform
Default: Surface

### TIdentifier
Transformation matrix identifier
Default: T_MNI



## XML Example
Transform the cortex surface into MNI coordinate space.

```
<Component Type="SurfaceTransformation">
    <Name>"Project Surface to MNI"</Name>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <TIdentifier>"T_MNI"</TIdentifier>
</Component>
````
