In many cases, the primary goal when generating a VERA project is to produce an output file that contains information on the subject's surface model, electrode locations, electrode labels (from a given atlas), and a key relating the electrode numbering found in VERA to the electrode numbering found in a recording scheme. Most of the example Pipeline files distributed with VERA include a MatOutput component to produce such an output file. In our lab, we colloquially refer to this as the "brain.mat" file. Unless otherwise specified, the brain.mat file can be found in the DataOutput folder inside of a VERA project folder.

Below is a breakdown of a simple MATLAB script that demonstrates the use of a brain.mat file. This script can be found in [VERA/Tools/OutputDemo/VERAPlotElectrodesDemo.m](https://github.com/neurotechcenter/VERA/blob/master/Tools/OutputDemo/VERAPlotElectrodesDemo.m). This script can also optionally create a rotating .gif of the brain model, if that is useful.

Note that the first figure generated will be saved to a *.fig file with the same name and location as the loaded brain.mat file.

# Brain.mat Structure
Below is a description of the various fields saved in a brain.mat file. This information can also be found in the [MatOutput](https://github.com/neurotechcenter/VERA/wiki/MatOutput) component description.

### surfaceModel.Model 
Contains vert (x,y,z points) and tri (triangle triangulation vector) to create the 3D model specified through SurfaceIdentifier in VERA. Additionally, it also contains triId and vertId, which allows you to distinguish between the left (1) and right (2) hemisphere if your data comes from a freesurfer Surface.

### surfaceModel.Annotation
Identifier number associating each vertex of a surface with a given annotation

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
Relevant VERA folders must be added to the MATLAB path, and the brain.mat file must be loaded. This section also includes some settings about the model, electrodes, and figure rotation.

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

modelOpacity        = 0.1; % Range from 0 to 1
electrodeRadius     = 0.75;
viewX               = -114; 
viewY               = 25;   
GenerateRotatingGif = 1;
numGifFrames        = 180;
numGifColors        = 256;
GifDelayTime        = 0.1; % seconds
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
Generate a figure with a labeled brain surface model and labeled electrode locations. Name the electrodes by number based on the order of the electrodes found in the electrodes.Name structure. In the key, electrode labels are on top and surface model labels are on the bottom. They are separated by a gray bar.

<img width="800" height="800" alt="LabeledBrainLabeledElectrodesFig" src="https://github.com/user-attachments/assets/7d4b8806-1c0d-48da-8ae5-71d6f25bb8fb" />

```
% Plot brain model using VERA function (uses trisurf)

LabeledBrainLabeledElectrodesFig = figure('Position',[50 50 1200 900]);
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
view(viewX,viewY)

% Modify colorbar to include more detailed labeling (surface labels on bottom, electrode labels on top)
cb                      = colorbar;
cb.Ticks                = [surfName_id; (surfName_id(end)+1:1:surfName_id(end)+length(uniqueElectrodeLabels))']+0.5;
cb.TickLabels           = [surfNames(:); uniqueElectrodeLabels(:)];
cb.TickLabelInterpreter = 'none';
clim([surfName_id(1) surfName_id(end)+length(uniqueElectrodeLabels)+1])

% Save full color figure
saveas(LabeledBrainLabeledElectrodesFig,[filepath,filename(1:end-4),'.fig'])
````

### Create Rotating Figure
Create a rotating .gif of the brain model and electrode locations. This can be useful to view the electrode locations, but takes some time to run. Use the GenerateRotatingGif flag to run. The number of gif frames, time between frames, and number of possible colors can also be set in the header. These influence the file size and quality of the final output.

![LabeledBrainLabeledElectrodesFig](https://github.com/user-attachments/assets/3e95d498-48ea-4562-9b88-c77d287e362b)

```
if GenerateRotatingGif
    set(gcf,'color','w');
    set(gca,'CameraViewAngleMode','Manual')
    axis equal
    zoom(1.3)
    for i = 1:numGifFrames
        view(i/numGifFrames*360+viewX,viewY)
        drawnow
        frame = getframe(LabeledBrainLabeledElectrodesFig);
        im{i} = frame2im(frame);
    end
    
    for i = 1:numGifFrames
        [A,map] = rgb2ind(im{i},numGifColors);
        if i == 1
            imwrite(A,map,[filepath,filename(1:end-4),'.gif'],"gif","LoopCount",Inf,"DelayTime",GifDelayTime);
        else
            imwrite(A,map,[filepath,filename(1:end-4),'.gif'],"gif","WriteMode","append","DelayTime",GifDelayTime);
        end
    end
    clear frame im A map
end
````

### Plot implanted electrodes on brain model
Simplified version of the above example, which does not require electrode labels.

<img width="800" height="800" alt="LabeledBrainNoElecLabelsFig" src="https://github.com/user-attachments/assets/83c1a7a6-fa43-488d-9aad-c624fecf39a7" />

```
% Plot brain model using VERA function. This example ignores the electrode
% labels (for the case where no labels exist)
LabeledBrainNoElecLabelsFig = figure('Position',[50 50 1200 900]);
plot3DModel(gca,brainmat.surfaceModel.Model,surfRemap);
colormap(surfcmap); % colorize with annotation for Surface
alpha(modelOpacity);
hold on;
% Plot electrodes in one color
plotBallsOnVolume(gca,brainmat.electrodes.Location,[],electrodeRadius);
view(viewX,viewY)

% Colorbar with only surface labels
cb                      = colorbar;
cb.Ticks                = [surfName_id; surfName_id(end)+1]+0.5;
cb.TickLabels           = [surfNames; {'electrodes'}];
cb.TickLabelInterpreter = 'none';
clim([1 surfName_id(end)+2]) % add 2, one for unknown, 1 for 'electrodes'
````

### Plot brain model with trajectories
Plots the electrodes on a grayscale brain model with trajectories instead of individual points.

<img width="800" height="800" alt="GrayscaleBrainElecTrajectoriesFig" src="https://github.com/user-attachments/assets/e532365b-ad21-4319-91b0-373cef415574" />

```
% Plot grayscale brain model with sticks identifying implant trajectories

% DefinitionIdentifier relates electrodes in the Definition to the order
% found in other structures, like Name, Label, and Location
fixedOrder  = unique(brainmat.electrodes.DefinitionIdentifier,'stable');
NumImplants = size(brainmat.electrodes.Definition,1);
NumElecs    = [brainmat.electrodes.Definition(fixedOrder).NElectrodes];
implantcmap = jet(NumImplants);

GrayscaleBrainElecTrajectoriesFig = figure('Position',[50 50 1200 900]);
plot3DModel(gca,brainmat.surfaceModel.Model,[]);
alpha(modelOpacity);
hold on;
elecCtr = 1;
for i = 1:NumImplants
    plot3([brainmat.electrodes.Location(elecCtr,1), brainmat.electrodes.Location(elecCtr + NumElecs(i)-1,1)],...
          [brainmat.electrodes.Location(elecCtr,2), brainmat.electrodes.Location(elecCtr + NumElecs(i)-1,2)],...
          [brainmat.electrodes.Location(elecCtr,3), brainmat.electrodes.Location(elecCtr + NumElecs(i)-1,3)],...
          'Color',implantcmap(i,:),'LineWidth',6)

    elecCtr = elecCtr + NumElecs(i);
end
colormap([0.5 0.5 0.5; implantcmap]); 
view(viewX,viewY)

% Colorbar with grayscale brain model and implant trajectories in jet
cb                      = colorbar;
cb.Ticks                = [0:NumImplants]+1.5;
cb.TickLabels           = {'cortex',brainmat.electrodes.Definition(fixedOrder).Name};
cb.TickLabelInterpreter = 'none';
clim([1 NumImplants+2])
````

### Plot implanted electrodes on gray brain model, using electrode labels
Plots the electrodes with anatomical labels applied on a grayscale brain model.

<img width="800" height="800" alt="GrayscaleBrainElecLabelsFig" src="https://github.com/user-attachments/assets/3aa408cb-0596-405b-b6d1-ef63c8f942a6" />

```
% Plot brain model using VERA function (uses trisurf)

GrayscaleBrainElecLabelsFig = figure('Position',[50 50 1200 900]);
plot3DModel(gca,brainmat.surfaceModel.Model);
colormap([0.5 0.5 0.5]); % colorize grayscale
alpha(modelOpacity);
hold on;
% Plot electrodes colorized by brain area
for i=1:length(uniqueElectrodeLabels)
    % Find the electrodes that belong to each unique label and color them appropriately
    elecsToPlot = strcmp(uniqueElectrodeLabels{i},electrodeLabels);
    plotBallsOnVolume(gca,brainmat.electrodes.Location(elecsToPlot,:),electrodeColors(i,:),electrodeRadius);
end
% Plot electrode numbering
plotElNums(brainmat.electrodes.Location*1.075, 1:size(brainmat.electrodes.Location,1), 12);
view(viewX,viewY)

% Modify colorbar to include electrode labeling
cb                      = colorbar;
cb.Ticks                = [0:length(uniqueElectrodeLabels)]+1.5;
cb.TickLabels           = [{'cortex'}; uniqueElectrodeLabels(:)];
cb.TickLabelInterpreter = 'none';
clim([1 length(uniqueElectrodeLabels) + 2])
````

### Plot implanted electrodes using custom electrode names from the recording amplifier
This final figure takes into account all of the available information, including a key that correlates the names and number of electrodes from a recording montage to the names and numbers from the implantation montage. In particular, note that while electrodes UL5 and UL6 were implanted, they were not recorded from, so their labels are not shown.

<img width="800" height="800" alt="ElecNamingKeyFig" src="https://github.com/user-attachments/assets/227fdf98-4874-43f3-b628-bc393356730c" />

```
if ~isempty(brainmat.electrodeNamesKey)
    elNamesKey = struct2cell(brainmat.electrodeNamesKey);
    
    eeg_idx     = zeros(size(brainmat.electrodes.Name,1),1);
    eeg_elNames = cell(size(brainmat.electrodes.Name,1),1);
    
    for i = 1:size(brainmat.electrodes.Name,1)
        % find indices of recorded electrodes
        if any(strcmp(elNamesKey(2,:),brainmat.electrodes.Name{i}))
            eeg_idx(i) = find(strcmp(elNamesKey(2,:),brainmat.electrodes.Name{i}));
        end
        % create cell of recorded electrode names with the correct indices
        if eeg_idx(i) ~= 0
            eeg_elNames{i} = elNamesKey(1,eeg_idx(i))';
        else
            eeg_elNames{i} = '';
        end
    end
    
    ElecNamingKeyFig = figure('Position',[50 50 1200 900]);
    plot3DModel(gca,brainmat.surfaceModel.Model);
    colormap([0.5 0.5 0.5]); % colorize grayscale
    alpha(modelOpacity);
    hold on;
    % Plot electrodes colorized by brain area
    for i=1:length(uniqueElectrodeLabels)
        % Find the electrodes that belong to each unique label and color them appropriately
        elecsToPlot = strcmp(uniqueElectrodeLabels{i},electrodeLabels);
        plotBallsOnVolume(gca,brainmat.electrodes.Location(elecsToPlot,:),electrodeColors(i,:),electrodeRadius);
        
    end
    for i = 1:size(brainmat.electrodes.Location,1)
        % Plot electrode names
        text(brainmat.electrodes.Location(i,1)*1.075,...
             brainmat.electrodes.Location(i,2)*1.075,...
             brainmat.electrodes.Location(i,3)*1.075,...
             eeg_elNames{i},'FontSize',12,'FontWeight','bold','color','b');
    end
    view(viewX,viewY)
    
    % Modify colorbar to include electrode labeling
    cb                      = colorbar;
    cb.Ticks                = [0:length(uniqueElectrodeLabels)]+1.5;
    cb.TickLabels           = [{'cortex'}; uniqueElectrodeLabels(:)];
    cb.TickLabelInterpreter = 'none';
    clim([1 length(uniqueElectrodeLabels) + 2])
end
````

# Other Brain Structures
This script should also work for plotting other brain structures from output models created using VERA.

### Cingulate
<img width="600" height="600" alt="Cingulate" src="https://github.com/user-attachments/assets/b3ba2923-5ff1-40f0-a77b-2277fbeca252" />

### Thalamus
<img width="600" height="600" alt="Thalamus" src="https://github.com/user-attachments/assets/abfafb34-646d-4e66-99d1-990302cac3fe" />

### Left Hippocampus
<img width="600" height="600" alt="LeftHippocampus" src="https://github.com/user-attachments/assets/0b444383-c26b-4b15-8c25-e19993a646d5" />

### Right Hippocampus
<img width="600" height="600" alt="RightHippocampus" src="https://github.com/user-attachments/assets/4e6c1eef-545e-4e6b-b98d-3041a0e55857" />

