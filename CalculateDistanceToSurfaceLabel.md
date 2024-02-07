The CalculateDistanceToSurfaceLabel calculates the distance from each electrode to a given annotated surface and creates labels.
If the distance is 0 (i.e., the ElectrodeLocation is on the surface) the surface annotation will be added as a label to the location. You can specify a 'Radius' in mm to apply the surface label to an electrode within that distance from the surface.
For each Surface annotation, an electrode location will contain the distance to the closest point with this annotation with its label and the surface identifier. 

# Inputs and Outputs

* Inputs: Surface, ElectrodeLocations

* Outputs: Annotated Electrode Locations

# Settings
Properties can be set via the Pipeline Workflow File

### SurfaceIdentifier
Default: Surface

### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ElectrodeLocationIdentifierOut
Default: ElectrodeLocation

### Prefix
The Prefix will added in front of every label (useful if you want to add hemisphere identifiers for example)
Default: Empty

## XML Example
In this example, all labels will be prefixed with the word aparac_.

```
<Component Type="CalculateDistanceToSurfaceLabel">
  <Name>"Calculate Distance to Surface"</Name>
  <Prefix>"aparac_"</Prefix>
  <Radius>3</Radius>
</Component>
````
