# Downloading and configuring VERA
This Tutorial is aimed to get you started with VERA using a simple project. The project will allow you to (1) Coregister MRI and CT, (2) define the number and type of electrodes implanted, create a 3D model of the cortical surface, (4) localize the implanted electrodes, (5) export the electrode locations as a PowerPoint, and (6) create a MATLAB export for further analysis. 

# Prerequisites
The core of VERAs architecture is its modularity. To achieve the goals of this tutorial, you will have to install additional software packages for specific functions.


### MATLAB
VERA is a toolbox written completely in MATLAB, you will therefore need a MATLAB installation with **MATLAB R2016b or higher**. Some [VERA Components](https://github.com/neurotechcenter/VERA/wiki/Components) require additional MATLAB toolboxes to be installed. We recommend to install the "Image Processing Toolbox".

### Freesurfer
[Freesurfer](https://surfer.nmr.mgh.harvard.edu/) will allow us to reconstruct the cortical surface and label cortical and subcortical structures. Note that if you want to install Freesurfer on windows you will need to do this via [WSL](https://docs.microsoft.com/en-us/windows/wsl/about). An easy way to accomplish this is to use [Freesurfer4Windows](https://github.com/neurotechcenter/Freesurfer4Windows).

### SPM12
(SPM12)[https://www.fil.ion.ucl.ac.uk/spm/software/spm12/] is a well-supported, widely used neuroimaging tool that we will use for coregistration. 


