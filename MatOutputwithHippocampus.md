The MatOutputwithHippocampus Component creates a Matlab .mat file containing information about surfaces, electrode locations, and labels. It is a copy of the MatOutput component, with two additional surfaces added for the left and right hippocampi. Makes use of the outputs from the LabelVolume2Surface component to create the left and right hippocampus surfaces. 



# Inputs and Outputs

* Inputs: ElectrodeLocation, ElectrodeDefinition, Surface, LHippocampusSurface, RHippocampusSurface


* Outputs: None

# Settings


### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### SurfaceIdentifier1
Default: Surface

### SurfaceIdentifier2
Default: LHippocampusSurface

### SurfaceIdentifier3
Default: RHippocampusSurface


## XML Example


```
<Component Type="MatOutputwithHippocampus">
      <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
      <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
      <Name>"Create brain.mat with Hippocampus Surface"</Name>
      <SurfaceIdentifier1>"Surface"</SurfaceIdentifier1>
      <SurfaceIdentifier2>"LHippocampusSurface"</SurfaceIdentifier2>
      <SurfaceIdentifier3>"RHippocampusSurface"</SurfaceIdentifier3>
   </Component>
```
## Matlab struct description

* cortex, LHippocampus, RHippocampus: Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between left and right hemisphere if your data comes from a freesurfer Surface.

* ix, cmapstruct, viewstruct, vcontribs, tala for compatibility with the NeuralAct package.

* electrodeLabels, electrodeNames; electrodeLabels is a list of identifiers corresponding to the closest surface label. electrodeNames is a matlab map which can be used to find a human readable label for the identifier

* SecondaryLabel are labels created within VERA for each electrode.

* annotation, LHippocampus_annotation, and RHippocampus_annotation are structs containing annotation information for the surface

* electrodeInformation contains additional information of the electrodes such as their definitions, annotations (such as distance between an electrode and a surface or volume label). Label is identical to the SecondaryLabel. The DefinitionIdentifier maps each location to the Definition

* electrodeNames - name of each electrode based on their association with the ElectrodeDefinition

* tala.electrodes - X,Y,Z coordinate of the electrodes