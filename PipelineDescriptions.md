## Pipeline Descriptions

Below is a list of the currently distributed VERA pipelines and their external software dependencies.

**Using VERA with Freesurfer on PC**

Use [Freesurfer4Windows](https://github.com/neurotechcenter/Freesurfer4Windows) to install Freesurfer and the UbuntuSubsystemPath dependencies.

**Using mri_reface**

If you are using the mri_reface tool from the Mayo Clinic on Windows or an Intel Mac, the only required dependencies are Docker and mri_reface. If you are using mri_reface on an ARM mac, you will need to install the dependencies (ANT, MCRv912, nifty_reg, and mri_reface) separately.


### Pipelines

**0_pipelinenoROSA**

Tutorial pipeline. Pipelines 0-4 are used to introduce increasingly complex functions using VERA.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**1_pipelinebasic**

Introduces ROSA trajectories and semi-automated electrode localization.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**2_pipelinelabeling**

Introduces labeling electrodes based on a Freesurfer volume atlas.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**3_pipelineSubsegmentation**

Introduces Freesurfer subsegmentations of the hippocampus to get more refined anatomical labels.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**4_pipelineFull**

Adds EEG electrode names, a method for associating the names of the implanted electrodes with the electrode names recorded using the amplifier. Also applies an MNI transformation.
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**ComplexTutorialPipeline**

Similar to 4_pipelineFull, this also generates surface models of the hippocampus and saves them.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**CreateFreesurferModel_pipeline**

This short pipeline demonstrates using VERA to generate the Freesurfer segmentation and surface model.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)

**DBS_pipeline**

This pipeline demonstrates the use of PaCER to localize DBS electrodes.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [PaCER](https://github.com/adhusch/PaCER)
* [SPM12](https://github.com/spm/spm12)

**Full_ECoG_Pipeline**

This pipeline demonstrates a common approach to localizing ECoG electrodes. In particular, it implements the NeuralAct electrode projection method to project electrodes onto the surface of the brain model.
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [NeuralAct](https://www.nitrc.org/projects/neuralact/)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**Full_ROSA_Pipeline**

This pipeline demonstrates the use of ROSA trajectories to assist in localizing electrodes. It is very similar to the complex tutorial pipeline, with the addition of generating the thalamic segmentation.
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**Full_SEEG_Pipeline**

This pipeline is very similar to the full ROSA pipeline, but excludes loading the ROSA trajectories.
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**Hippocampal_Surface_Pipeline**

This short pipeline is focused on generating the hippocampal segmentation and surface models.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**LoadElectrodesPipeline**

This pipeline demonstrates loading electrode locations as .dat files (as opposed to using VERA to localize the electrodes).
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**PaulkPipeline**

This pipeline demonstrates loading BIDS data with the Paulk formatting.
* [ANT](https://github.com/ANTsX/ANTs)
* [BIDS](https://github.com/bids-standard/bids-matlab)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)

**RefaceDicomPipeline**

This pipeline takes dicom files as an input and loads the header information for those dicom files, then refaces the volume using the MayoReface component and saves the refaced volume as dicom files.
* [ANT](https://github.com/ANTsX/ANTs)
* [Docker](https://www.docker.com/)
* [MATLAB R2022A Runtime MCRv912](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [mri_reface](https://www.nitrc.org/projects/mri_reface)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)

**SimpleTutorialPipeline**

This simple tutorial pipeline demonstrates the use of VERA to localize electrodes in a semi-automated fashion.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [SPM12](https://github.com/spm/spm12)

**Thomas_Pipeline**

This pipeline demonstrates the use of the [Thalamus Optimized Multi Atlas Segmentation (THOMAS)](https://pubmed.ncbi.nlm.nih.gov/30894331/) thalamic atlas.
* [Docker](https://www.docker.com/)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [PaCER](https://github.com/adhusch/PaCER)
* [SPM12](https://github.com/spm/spm12)
* [Thomas](https://github.com/thalamicseg/hipsthomasdocker)

**WashU_Pipeline**

This is the standard VERA pipeline used at Washington University in St Louis. It performs the MRI/CT coregistration, image refacing, semi-automated electrode localization, and report generation. It will also output the brain surface model, as well as the hippocampal, thalamic, and cingulate surface models (with the labeled electrode locations). This pipeline also produces the MNI-transformed electrode locations and surface model.
* [ANT](https://github.com/ANTsX/ANTs)
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Docker](https://www.docker.com/)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [MATLAB R2022A Runtime MCRv912](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [mri_reface](https://www.nitrc.org/projects/mri_reface)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)
* [SPM12](https://github.com/spm/spm12)

**WashU_LoadElecs_Pipeline**

This is the standard VERA pipeline used at Washington University in St Louis. It requires loadable electrode locations.
* [ANT](https://github.com/ANTsX/ANTs)
* [BCI2000 Mex](https://www.bci2000.org/mediawiki/index.php/Main_Page)
* [Docker](https://www.docker.com/)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [MATLAB R2022A Runtime MCRv912](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [mri_reface](https://www.nitrc.org/projects/mri_reface)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)
* [SPM12](https://github.com/spm/spm12)