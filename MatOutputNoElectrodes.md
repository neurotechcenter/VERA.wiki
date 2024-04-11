The MatOutputNoElectrodes Component creates a Matlab .mat file containing information about surfaces, with no requirement for electrode locations. It is a copy of the MatOutput component, with the output for the electrode locations and labels removed. 



# Inputs and Outputs

* Inputs: Surface


* Outputs: None

# Settings


### SurfaceIdentifier
Default: Surface

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path and file name. If a relative path is given, the folder will be placed in the current project folder. I would advise against using absolute paths, which will reduce project portability. If only a folder is specified, the file is saved as the name of the component.

Default: Empty (opens a file save dialog box)


## XML Example


```
<Component Type="MatOutputNoElectrodes">
    <Name>"Create brain.mat with No Electrodes"</Name>
    <SurfaceIdentifier>"Surface"</SurfaceIdentifier>
    <SavePathIdentifier>"DataOutput/noElecsSurf.mat"</SavePathIdentifier>
</Component>
```
## Matlab struct description

* cortex: Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between left and right hemisphere if your data comes from a freesurfer Surface.

* ix, cmapstruct, viewstruct, vcontribs, tala for compatibility with the NeuralAct package.

* annotation is a struct containing annotation information for the surface