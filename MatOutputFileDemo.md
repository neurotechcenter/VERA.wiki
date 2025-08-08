In many cases, the primary goal when generating a VERA project is to produce an output file that contains information on the subject's surface model, electrode locations, electrode labels (from a given atlas), and a key relating the electrode numbering found in VERA to the electrode numbering found in a recording scheme. Most of the example Pipeline files distributed with VERA include a MatOutput component to produce such an output file. In our lab, we colloquially refer to this as the "brain.mat" file.

Below is a breakdown of a simple MATLAB script that demonstrates the use of a brain.mat file. This script can be found in [VERA/Tools/OutputDemo/VERAPlotElectrodesDemo.m](https://github.com/neurotechcenter/VERA/blob/master/Tools/OutputDemo/VERAPlotElectrodesDemo.m).

# Brain.mat Structure
Below is a description of the various fields saved in a brain.mat file. This information can also be found in the [MatOutput](https://github.com/neurotechcenter/VERA/wiki/MatOutput) component description.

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

# VERAPlotElectrodesDemo
This section will describe the various demonstrations shown in the demo script and their expected output figures.

## Initialization Steps

### Startup, load brain.mat and add VERA to MATLAB path
Relevant VERA folders must be added to the MATLAB path, and the brain.mat file must be loaded

```
% Add VERA to path
p = mfilename('fullpath');
FILEPATH = fileparts(p);
addpath(genpath(fullfile(FILEPATH,'..','..','classes')));
addpath(genpath(fullfile(FILEPATH,'..','..','Components')));
addpath(genpath(fullfile(FILEPATH,'..','..','dependencies')));
clear p FILEPATH

% Load output from VERA MatOutput component
[filename,filepath] = uigetfile('*.mat','Select brain.mat file to load','MultiSelect','off');
if filepath == 0
    fprintf('\nError: Please select at least one file.\n')
    return;
end

brainmat = load(fullfile(filepath,filename));

GenerateRotatingGif = 0;
modelOpacity        = 0.1; % Range from 0 to 1
electrodeRadius     = 0.75;
````

### Create surface annotation colors
The VERA function [createColormapFromAnnotations()](https://github.com/neurotechcenter/VERA/blob/master/classes/GUI/functions/createColormapFromAnnotations.m) generates a color map which can be used to label the brain surface model.

```
[surfRemap,surfcmap,surfNames,surfName_id] = createColormapFromAnnotations(brainmat.surfaceModel);
````

### Create electrode annotation colors
Converts electrode labels into an easier-to-use cell array and assigns a color to each electrode label.

```
for i = 1:length(brainmat.electrodes.Label)
    if isempty(brainmat.electrodes.Label{i})
        brainmat.electrodes.Label(i) = {{'no-label'}};
    end
end

electrodeLabels       = cellfun(@(x)x{1},brainmat.electrodes.Label,'UniformOutput',false); % convert to easier to use cell array
uniqueElectrodeLabels = unique(electrodeLabels);
electrodeColors       = distinguishable_colors(length(uniqueElectrodeLabels));
````

## Example Figures

### Plot implanted electrodes on brain model, using electrode labels
Generate a figure with a labeled brain surface model and labeled electrode locations. Name the electrodes by number based on the order of the electrodes found in the electrodes.Name structure

```
% Plot brain model using VERA function (uses trisurf)

fullcolorFig = figure('Position',[50 50 1200 900]);
modelPlot = plot3DModel(gca,brainmat.surfaceModel.Model,surfRemap);
colormap(surfcmap); % colorize with annotation for Surface
alpha(modelOpacity);
hold on;
% Plot electrodes colorized by brain area (annotation)
for i = 1:length(uniqueElectrodeLabels)
    % Find the electrodes that belong to each unique label and color them appropriately
    elecsToPlot = strcmp(uniqueElectrodeLabels{i},electrodeLabels);
    elecPlot = plotBallsOnVolume(gca,brainmat.electrodes.Location(elecsToPlot,:),electrodeColors(i,:),electrodeRadius);
end
% Plot electrode numbering
plotElNums(brainmat.electrodes.Location*1.075, 1:size(brainmat.electrodes.Location,1), 12);
view(-114,25)

% Modify colorbar to include more detailed labeling (surface labels on bottom, electrode labels on top)
cb                      = colorbar;
cb.Ticks                = [surfName_id; (surfName_id(end)+1:1:surfName_id(end)+length(uniqueElectrodeLabels))']+0.5;
cb.TickLabels           = [surfNames(:); uniqueElectrodeLabels(:)];
cb.TickLabelInterpreter = 'none';
clim([surfName_id(1) surfName_id(end)+length(uniqueElectrodeLabels)+1])

% Save full color figure
saveas(fullcolorFig,[filepath,filename(1:end-4),'.fig'])
````




