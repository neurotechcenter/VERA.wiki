The MayoReface component makes use of the [Mayo Clinic re-facing algorithm](https://www.nitrc.org/projects/mri_reface/). There are currently both Docker and non-Docker implementations available. In VERA, plan to use the [Docker Desktop](https://www.docker.com/products/docker-desktop/) implementation if you are using a PC or a Mac with an Intel chip. There is currently no Docker implementation available for ARM (m-series) Macs, so if you use an ARM Mac, download the non-Docker for Mac version. 

## Windows PC 
### Dependencies
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Mayo Clinic Re-Facing Algorithm for Docker](https://www.nitrc.org/frs/?group_id=1525)
* Windows Subsystem for Linux (WSL)

If using this component on Windows, you will need to set up WSL for Docker. You can do this by following the tutorial [here](https://docs.docker.com/desktop/features/wsl/) or by using our tool to set up Freesurfer on Windows [here](https://github.com/neurotechcenter/Freesurfer4Windows).

## Intel Mac
### Dependencies
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Mayo Clinic Re-Facing Algorithm for Docker](https://www.nitrc.org/frs/?group_id=1525)

## ARM Mac (M-series)
### Dependencies
* [Mayo Clinic Re-Facing Algorithm Executable for Mac](https://www.nitrc.org/frs/?group_id=1525)
* [ANTs](http://stnava.github.io/ANTs/)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)
* [MATLAB R2022a runtime (v912)](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [Doxygen](https://doxygen.nl/download.html)
* [Xcode 16.2 or older](https://xcodereleases.com/)

If you are using an ARM Mac, you will also need to download [ANTs](http://stnava.github.io/ANTs/), [nifty_reg](https://github.com/KCL-BMEIS/niftyreg), and the [MATLAB R2022a runtime (v912)](https://www.mathworks.com/products/compiler/matlab-runtime.html). You will need to follow the instructions on their respective GitHub pages to compile ANTs and nifty_reg. For nifty_reg, be sure to install doxygen and disable OPEN_SSE in CMake. It is also possible that you will need to use [Xcode 16.2](https://xcodereleases.com/) or below on macOS.

Set the path in the VERA settings for ANTs and nifty_reg to the install/bin folder for each respectively. Importantly, note that this component will also overwrite the data from all other locations where the same volume name can be found (e.g. if you re-face the loaded MRI, the MayoReface project folder AND the MRILoader folder will both contain the re-faced MRI).



# Dependencies

* mri_reface
* Docker (for PC and Intel Macs)
* ANTs (for ARM Macs)
* nifty_reg (for ARM Macs)
* MATLAB 2022a Runtime (v912)

# Inputs and Outputs

* Inputs: Input volume, image type

* Outputs: Re-faced volume

# Settings

### Identifier
Default: MRI

### ImType
Default: T1

Options: T1|T2|FLAIR|FDG|PIB|FBP|TAU|CT|AUTO


## XML Example

```
<Component Type="MayoReface">
    <Name>"Reface MRI"</Name>
    <Identifier>"MRI"</Identifier>
    <ImType>"T1"</ImType
</Component>
```