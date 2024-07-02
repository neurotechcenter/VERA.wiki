# Downloading and configuring VERA
This tutorial aims to get you started with VERA using a simple project. The project will allow you to (1) Coregister MRI and CT, (2) define the number and type of electrodes implanted, (3) create a 3D model of the cortical surface, (4) localize the implanted electrodes, (5) export the electrode locations as a PowerPoint, and (6) create a MATLAB export for further analysis. 

### Terminology - A short Guide

* Component
A Component refers to a contained processing stage. For example, aligning CT and MRI images or determining the electrode locations.
* Pipeline
The pipeline is a series of Components for a VERA project.

# Prerequisites
The core of VERAs architecture is its modularity. To achieve the goals of this tutorial, you will have to install additional software packages for specific functions.


### MATLAB
VERA is a toolbox written entirely in MATLAB, and you will need a MATLAB installation with **MATLAB R2018b or higher**. Some [VERA Components](https://github.com/neurotechcenter/VERA/wiki/Components) require additional MATLAB toolboxes to be installed. We recommend installing the "Image Processing Toolbox", "Statistics and Machine Learning Toolbox", "MATLAB Report Generator Toolbox", and the "Computer Vision Toolbox."

### VERA

You can download the VERA code directly from the [Github Repository](https://github.com/neurotechcenter/VERA). 

## External Software
While the specific dependencies depend on the pipeline, the following tools will be sufficient for most use cases. Please follow the instructions from the respective tools.

### Freesurfer
[Freesurfer](https://surfer.nmr.mgh.harvard.edu/) will allow us to reconstruct the cortical surface and label cortical and subcortical structures. Note that if you want to install Freesurfer on windows, you will need to do this via [WSL](https://docs.microsoft.com/en-us/windows/wsl/about). An easy way to accomplish this is to use [Freesurfer4Windows](https://github.com/neurotechcenter/Freesurfer4Windows). If freesurfer is used via windows, you will have to add the WSL path pointing to your mounted windows drives into VERA (UbuntuSubsystemPath). The default value if you are using Freesurfer4Windows should be /mnt/

Make sure to copy a freesurfer license into the freesurfer folder! Freesurfer will not run without a license file present. You can get a [freesurfer license here.](https://surfer.nmr.mgh.harvard.edu/fswiki/License)

### SPM12
[SPM12](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/) is a well-supported, widely used neuroimaging tool we will use for coregistration. Be sure to specify the operating system and MATLAB version you would like to use SPM12 for, as this may affect what is downloaded. Consider using the [developer version of SPM12](https://github.com/spm/spm), as this standard version distributed on their web page is not compatible with macOS Sonoma or with MATLAB 2024a and above. 

### ReportGenerator
 The [ReportGenerator](https://github.com/neurotechcenter/ReportGenerator/) is a small tool developed in our lab to produce easy-to-read information about implanted electrodes.

# Video Tutorials

## VERA Installation Tutorial
[![VERA Installation Tutorial](http://img.youtube.com/vi/2hFgupjIqII/0.jpg)](http://www.youtube.com/watch?v=2hFgupjIqII "VERA Installation Tutorial")

## VERA Basic Use Tutorial
[![VERA Basic UseTutorial](http://img.youtube.com/vi/QqYPwyU4ZzI/0.jpg)](http://www.youtube.com/watch?v=QqYPwyU4ZzI "VERA Basic Use Tutorial")

## VERA Extended Use Tutorial
[![VERA Extended Use Tutorial](http://img.youtube.com/vi/IepXPnorrAk/0.jpg)](http://www.youtube.com/watch?v=IepXPnorrAk "VERA Extended Use Tutorial")


# Running VERA

## Creating a new Project
Now that all the surrounding tools are installed, it is time to start VERA. Run **startup_VERA.m ** from the VERA root directory. 
To create a new project, click in the Menu on **File -> New Project**. Now, create a new folder for your subject, and choose the appropriate pipeline. For this tutorial, we created a Pipeline called **SimpleTutorialPipeline**. If you want to add your pipeline definitions to the available list, copy them into the PipelineDefinitions folder in the VERA root directory. VERA will initialize the folder with VERAs [project structure](https://github.com/neurotechcenter/VERA/wiki/Project-Directory-Specifications) and load the project view.

This is how VERA should look after creating the project.
![VERA after the initial creation of the project. The project shows all the components before initialization](images/simple_pipeline_first.png)

## Configuring the Dependencies

Assuming that this is the first time you are running VERA, you will have to tell VERA how to resolve the dependencies to Freesurfer, SPM12 and if you are on Windows using WSL, to the WSL root directory. Open the settings window under **Configuration->Settings**.
![The settings GUI shows all Dependencies which need to be resolved by entering paths](images/settings_gui.png)

These configurations will be stored, and you will only have to add them the first time you use VERA. Due to the nature of VERA, dependencies will only show up after loading a project as each project can have different dependencies. You can now click on the three dots next to the dependence and select the SPM12 and Freesurfer root directories. If you are using WSL, you will have to specify the point for the windows drives (if you used Freesufer4Windows, it should be set to /mnt/). 
 
You can now press **Configuration-> Configure all Components**, which will initialize the components.
VERA should look now like this:

<img src="images/configured.png" width="200"/>

## Understanding the Pipeline

The tree structure on the left-hand side of the GUI represents the different steps to be completed. Internally, VERA will ensure that a Component can only be used if all the required data exists. VERA will indicate the status of a Component with the icon next to the component name. 

### The Icons and their meaning
<img src="images/ready_1.png" width="20"/> This icon indicates that the Component is ready. You can either right-click on the Component and select run or select the Component and choose run in the Menu item corresponding to the name of the Component. 

<img src="images/configured1.png" width="20"/> The wrench indicates that the component is configured, but upstream data (i.e., the output from another component is missing).

<img src="images/success.png" width="20"/> This task is completed and no more actions are required

## Getting to Work

Here we will guide you through running the localization, step by step, explaining each Component.
In this project, you now have four components that can be executed, indicated by the item next to their name. Each Component can be started by right-clicking -> run or through the Menu on top after selection.

### Electrode Definition
As a first step, we need to define some information about the implanted electrodes. Following components can use this information.
Run the **Electrode Definition** component (right-click->Run). A new window will open up, allowing you to enter electrode definitions.

<img src="images/electrode_definition.png" width="400"/> 


VERA currently supports definitions for Grids, Strips, Depth, and DBS electrodes. You will need to specify a name, the number of contacts, the spacing (center to center), and the contact volume for each defined electrode. A typical electrode volume for SEEG electrodes is around 30mm^3.

To add a new definition, press the **Add** button on the lower right, a new line will appear. If you want to delete a definition, select it using the checkbox on the left to the definition and press delete. 

Side Note: If you are using a ROSA robot for implantation, VERA offers the possibility to import ROSA trajectories through the [ImportROSFile](https://github.com/neurotechcenter/VERA/wiki/ImportROSFile) component, reducing the effort for electrode localization significantly.

Here is an example of a finished entry for the electrode definition:

<img src="images/electrode_config_finished.png" width="400"/> 

After you have entered the definitions, you can close the window. You can inspect the electrode definition by switching to the right panel's ***Electrode Definition*** view tab.

### Loading MRI and CT

The following two Components (MRILoader, CTLoader) will load the MRI and CT. After clicking run, a selection window will open up, prompting to select the files accordingly. At this time, VERA accepts NiFti and DICOM files (choose any file from the sequence). If the DICOM contains data from multiple volumes, you will be prompted to choose the correct DICOM from a list.

You can inspect the images by selecting the Slice Viewer on the right. The Slice Viewer allows you to change the image contrast and opacity for each image. 

VERA should look like this after importing both MRI and CT. As you can see, MRI and CT need to be coregistered. Coregistration is part of the VERA pipeline and will be done later.

<img src="images/slice_viewer_inital.png"/> 

### Loading the Freesurfer Segmentation

This Component allows you to load an already existing Freesurfer segmentation. Loading a Freesurfer segmentation includes cortical surfaces from both hemispheres, the standard ASEG subcortical segmentation, and the spherical coordinates. Please ensure that the MRI used for the segmentation is the same as the one you loaded in the previous step, as all data will be projected into the MRI RAS space, and it is assumed that MRI and 3D model is in the same space. Press run and select the Freesurfer project folder for the subject to load the segmentation. It is also possible to run the Freesurfer segmentation within VERA using the [FreesurferModelGeneration](https://github.com/neurotechcenter/VERA/wiki/FreesurferModelGeneration) Component.

You can now see the labeled 3D surface in the 3D view on the right.

<img src="images/3D_view.png"/> 

### Aligning and Coregistration of the MRI and CT

Now that all the Inputs are defined, we can move on to process or data. The only Component ready to be executed in your pipeline is MoveRASOrigin. This Component recentered the CT to closer overlap with the MRI. This is necessary because sometimes, the coordinate system differences between CT and MRI make it impossible for SPM12s coregistration algorithm to converge. 

In this step, we could press right-click on MoveRASOrigin and then run on Coregistration (which uses SPM12 to coregister CT and MRI). A faster way is to right-click the Coregistration component and press "Run to here". This action will prompt VERA to run all Components necessary to run the Coregistration. In our case, this will first run MoveRASOrigin and, after that, launch the Coregistration.

<img src="images/run_to_here.png" width="400"/> 

You can check the results of the registration in the Slice Viewer. 

<img src="images/coregistration_done.png"/> 

### MatlabElectrodeSelection

Next, we want to find each electrode's exact X, Y, and Z coordinates and assign it to a specific SEEG shank. For this purpose, we create the MatlabElectrodeSelection GUI. After running the GUI, you can see electrode definitions on the left and the 3D surface on the left. In addition, the red dots represent potential electrodes as determined by a thresholded CT. The threshold can be changed with the upper scrollbar at the bottom. The scrollbar below will change the opacity of the 3D model. Using the ROSA trajectory import, the GUI will show the trajectories and enable you to use the automated localization in the Menu on the top left. 

On the top of the window, you can see MATLABs [camera toolbar](https://www.mathworks.com/help/matlab/ref/cameratoolbar.html), which you can use to manipulate the brain with overlapped electrode locations. Once you put the 3D image into an optimal angle, deselect the toolbar (a second click on the selected toolbar item will unselect it).

To add locations to a specific definition, select the definition (In brackets, you can see the number of associated electrodes and the total number of expected locations) and then click on the location you want to associate with the definition. If an electrode is a grey, it is already associated with another definition. Click the location again to remove the association. 

Alternatively, you can take advantage of the automated localization functionality. Select a non-edge electrode then right-click the definition and select "find all connected locations".

<img src="images/find_electrodes.gif"/> 

It can sometimes happen that the Matlab localization cannot find all locations or find more than the expected number of locations. This can have multiple reasons. The tool will identify the shank-screws as electrodes. This will cause an additional electrode to appear. Similarly, if electrodes are close to the shank screw, they appear as a single location. Sometimes, electrodes outside the cortex will not be connected to the clinical system - they will appear in the imaging, but you might not want to add them in VERA. Some locations outside of the brain stem from wires and cables; they can be ignored as they are just artifacts.

After successful localization, you can close the window. If you want to change any locations, you can always rerun this Component. 

### FreesurferElectrodeSelection

We use this Component to verify that all electrode locations are correct manually. For this purpose, we will open up Freesurfers Freeview. Here is a short tutorial on [Freeview](https://andysbrainbook.readthedocs.io/en/latest/FreeSurfer/FS_ShortCourse/FS_06_Freeview.html).
If you run the Component, VERA will open Freeview, load the CT and import the electrode locations. If you also have trajectories, additional point sets for the trajectories will be added as well. 

<img src="images/freeview_startup.png"/>

As a first pass, to check if all electrodes are roughly at the correct location, select all point sets on the left side and increase their size (Radius) to 2. Next, you can create a 3D view from the CT. To enable this, select the CT, and enable "Show as isosurface in 3D view". Now adjust the low and high threshold until the electrodes are segmented correctly.

 <img src="images/freeview_quickcheck.png"/>

If you need to edit the points of a definition, you can select the Point-Set and use Freeview's edit button (<img src="images/point_set_button.png" width="40" />). Editing allows you to drag around buttons, create new points with a left-click or delete points using a shift-left click. 

Don't forget to save all your changes before you close Freeview!. 

NOTE: If you run the FreesurferElectrodeSelection a second time, it will ask you to keep or override changes. Override will remove all changes made in Freeview and reload the Locations defined by MatlabElectrodeSelection.

### Reorder Electrodes

The last step is to ensure the electrodes are in the correct order, corresponding to the channel labels they receive. For example, the first electrode of an SEEG electrode is most proximal. The ReorderElectrodes Component allows you to reorder the contacts and the definitions, to best reflect the order of the electrodes.

On the left, you can see all the electrode definitions, using shift, you can select multiple definitions and their numbering on the brain. The up and down buttons next to the list can be used to change the order of the definitions, which will change the electrode numbering relative to the other definitions. By default, electrode locations will be shown in the "Clinical Numbering Scheme, " which individually handles each electrode. If you switch to the "Research numbering scheme," you can see increases similar to the channel numbers. 

<img src="images/reorder_electrodes.png"/>

If you need to resort to a channel, you can either try the automatic version (by selecting the channels you want to resort to) or press the Auto-Sort button. Otherwise, you can manually resort to the indices by selecting one definition and pressing the Re-sort indices button. This will open up a new window where you can click on each electrode to assign it a number in increasing order. If you made a mistake, you could right-click to remove the assignment.

## Output

The last section of VERA is output. Outputs do not alter data within the pipeline but are meant to export into different formats or generate reports. Outputs can be created at any stage of VERA, so an Output could be available although not all Processing components have been executed. 

For today, we have two output components. The first Component will use the electrode locations and the 3D model as a MATLAB mat file for external use. The second Component will allow you to create a project structure that our ReportGenerator can use.

### ReportGenerator
Running the ReportGenerator Component will open up the report generator. Watch [this video](https://www.youtube.com/watch?v=WmGGB5kaluk) to understand how to use the report generator. After creating the report has finished, close the ReportGenerator GUI and you will be prompted with a window to ask where to store the report. 