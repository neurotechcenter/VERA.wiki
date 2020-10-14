# Tutorial 1 - Manual Electrode Localization using SPM12 and FreeSurfer
In this tutorial, we will use SPM12 and FreeSurfers 3D reconstruction to manually localize the Electrodes in an ECoG patient.
For this tutorial we will required the following Information
* Information about the implanted Grids (Grid Name, Number of Electrodes, Spacing and Electrode Volume)
* The MRI used for the Freesurfer reconstruction
* The Freesurfer segmentation folder
* A Post-op CT


## Dependencies
In this section we will discuss the Dependencies for the Tutorial Pipeline
### SPM12 
In this Tutorial we will use the [Coregistration] (https://github.com/neurotechcenter/VERA/wiki/Coregistration) Component. This Component requires SPM12 to be available on your system. For this purpose please download SPM12 from [here] (https://www.fil.ion.ucl.ac.uk/spm/software/spm12/) and unpack it into an appropriate directory. 

### FreeSurfer
We will use the FreeSurfer segmentation to show the electrode locations on a 3D Brain model. If you are using Windows 10, you can use WSL to work with FreeSurfer. We recommend [this script] (https://github.com/neurotechcenter/Freesurfer4Windows) to install FreeSurfer via WSL on Windows 10.  

## 1. Creating the Pipeline Definition File
The first step is to create the [Pipeline Definition File] (https://github.com/neurotechcenter/VERA/wiki/Understanding-the-Pipeline-Definition-File). This file will tell VERA what Inputs, Processing Steps and Outputs our pipeline has. The PWF file is a simple xml file. 

* Create a new Pipeline Definition File in the _PipelineDefinitions_ folder of your VERA directory.    
VERA is only able to find pwfs stored in this path. Name the file _MySimplePipeline.pwf_. A _SimplePipeline.pwf_ is provided as reference implementation. 

* Open your _MySimplePipeline.pwf_ with any Text editor.    
Create a simple xml body:

    <PipelineDefinition Name="My Simple Pipeline">
    
    </PipelineDefinition>


