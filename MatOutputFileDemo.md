In many cases, the primary goal when generating a VERA project is to produce an output file that contains information on the subject's surface model, electrode locations, electrode labels (from a given atlas), and a key relating the electrode numbering found in VERA to the electrode numbering found in a recording scheme. Most of the example Pipeline files distributed with VERA include a MatOutput component to produce such an output file. In our lab, we colloquially refer to this as the "brain.mat" file.

Below is a breakdown of a simple script that demonstrates the use of a brain.mat file. This script can be found in [VERA/Tools/OutputDemo/VERAPlotElectrodesDemo.m](https://github.com/neurotechcenter/VERA/blob/master/Tools/OutputDemo/VERAPlotElectrodesDemo.m).

# Brain.mat structure

### surfaceModel.Model 
Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between the left (1) and right (2) hemisphere if your data comes from a freesurfer Surface.

### surfaceModel.Annotation
Identifier number associating each vertice of a surface with a given annotation

### surfaceModel.AnnotationLabel
Surface annotation map connecting identifier values with annotation

### electrodes.Definition
Implanted grid/shank type, name, NElectrodes, spacing, and volume

### electrodes.DefinitionIdentifier
Number associating individual electrodes with their implant

### electrodes.Annotation
Results of calculation determining the distance from each electrode to each volume (voxel) label. The nearest distance to each unique label found is stored.

### electrodes.Label
Nearest voxel label to the electrode coordinates, accounting for ReplaceLabels component if used. If ReplaceLabels is not used, a label for each distance calculation is stored (e.g. if the distance to volume labels and the left hippocampus are calculated, two labels will be stored). 

### electrodes.Name
Name of each electrode based on their association with the ElectrodeDefinition

### electrodes.Location
Electrode locations (x,y,z)

### electrodeNamesKey
Key relating EEG recorded electrode names (from amplifier) to VERA electrode names (from VERA Electrode Definition/ROSA)

