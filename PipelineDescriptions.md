## Pipeline Descriptions

Below is a list of the currently distributed VERA pipelines and their external software dependencies

**Using VERA with Freesurfer on PC**

Use [Freesurfer4Windows](https://github.com/neurotechcenter/Freesurfer4Windows) to install Freesurfer and the UbuntuSubsystemPath dependencies

### Pipelines

**0_pipelinenoROSA**

Tutorial pipeline. Pipelines 0-4 are used to introduce increasingly complex functions using VERA.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**1_pipelinebasic**

Introduces ROSA trajectories and semi-automated electrode localization.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**2_pipelinelabeling**

Introduces labeling electrodes based on a Freesurfer volume atlas.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**3_pipelineSubsegmentation**

Introduces Freesurfer subsegmentations of the hippocampus to get more refined anatomical labels.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**4_pipelineFull**

Adds EEG electrode names, a method for associating the names of the implanted electrodes with the electrode names recorded using the amplifier. Also applies an MNI transformation.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [BCI2000 Mex](bci2000.org)

**ComplexTutorialPipeline**

Similar to 4_pipelineFull, this also generates surface models of the hippocampus and saves them.
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**CreateFreesurferModel_pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)

**DBS_pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [PaCER](https://github.com/adhusch/PaCER)

**Full_ECoG_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [NeuralAct](https://www.nitrc.org/projects/neuralact/)
* [BCI2000 Mex](bci2000.org)

**Full_ROSA_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [BCI2000 Mex](bci2000.org)

**Full_SEEG_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [BCI2000 Mex](bci2000.org)

**Hippocampal_Surface_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**LoadElectrodesPipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [BCI2000 Mex](bci2000.org)

**PaulkPipeline**
* [BIDS](https://github.com/bids-standard/bids-matlab)
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [ANT](https://github.com/ANTsX/ANTs)

**SimpleTutorialPipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)

**Thomas_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [PaCER](https://github.com/adhusch/PaCER)
* [Docker](https://www.docker.com/)
* [Thomas](https://github.com/thalamicseg/hipsthomasdocker)

**WashU_LoadElecs_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [Docker](https://www.docker.com/)
* [ANT](https://github.com/ANTsX/ANTs)
* [MATLAB R2022A Runtime MCRv912](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)
* [mri_reface](https://www.nitrc.org/projects/mri_reface)
* [BCI2000 Mex](bci2000.org)

**WashU_Pipeline**
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [SPM12](https://github.com/spm/spm12)
* [Neurotechcenter ReportGenerator](https://github.com/neurotechcenter/ReportGenerator)
* [Docker](https://www.docker.com/)
* [ANT](https://github.com/ANTsX/ANTs)
* [MATLAB R2022A Runtime MCRv912](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)
* [mri_reface](https://www.nitrc.org/projects/mri_reface)
* [BCI2000 Mex](bci2000.org)