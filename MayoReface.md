The MayoReface component makes use of the [Mayo Clinic re-facing algorithm](https://www.nitrc.org/projects/mri_reface/). There are currently both Docker and non-Docker implementations available. In VERA, plan to use the [Docker Desktop](https://www.docker.com/products/docker-desktop/) implementation if you are using a PC or a Mac with an Intel chip. There is currently no Docker implementation available for ARM (m-series) Macs, so if you use an ARM Mac, download the non-Docker for Mac version. 

# Windows PC 
### Dependencies
* Windows Subsystem for Linux 2 (WSL2)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Mayo Clinic Re-Facing Algorithm for Docker](https://www.nitrc.org/frs/?group_id=1525)

If using this component on Windows, you will need to set up WSL2 for Docker. You can do this by following the tutorial [here](https://docs.docker.com/desktop/features/wsl/) or by using our tool to set up Freesurfer on Windows [here](https://github.com/neurotechcenter/Freesurfer4Windows). You will likely also want to use Freesurfer when working with VERA for electrode localization, so I recommend using Freesurfer4Windows.

Once WSL2 is set up, install Docker Desktop and download the Mayo Refacing Algorithm. This should be all that is needed to run the refacing tool in VERA.

# Intel Mac
### Dependencies
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Mayo Clinic Re-Facing Algorithm for Docker](https://www.nitrc.org/frs/?group_id=1525)

On MacOS, check your processor architecture type by going to the Apple icon and selecting "About This Mac." The "chip" field is your processor type. If you have an Intel processor, you should only need to install Docker Desktop and download the Mayo Refacing Algorithm to run the refacing tool in VERA.

# ARM Mac (M-series)
### Dependencies
* [Xcode 16.2 or older](https://xcodereleases.com/)
* [ANTs](https://github.com/ANTsX/ANTs)
* [nifty_reg](https://github.com/KCL-BMEIS/niftyreg)
* [MATLAB R2022a runtime (v912)](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [Doxygen](https://doxygen.nl/download.html)
* [Mayo Clinic Re-Facing Algorithm Executable for Mac](https://www.nitrc.org/frs/?group_id=1525)

On MacOS, check your processor architecture type by going to the Apple icon and selecting "About This Mac." The "chip" field is your processor type. If you have an M-series (ARM) Mac, you will need to set up the various dependencies yourself, as there is no Docker version of the Refacing tool that is compatible with ARM Macs.

# Setting up ANTS for ARM Macs
You will need to download and compile ANTs.


If you are using an ARM Mac, you will also need to download [ANTs](http://stnava.github.io/ANTs/), [nifty_reg](https://github.com/KCL-BMEIS/niftyreg), and the [MATLAB R2022a runtime (v912)](https://www.mathworks.com/products/compiler/matlab-runtime.html). You will need to follow the instructions on their respective GitHub pages to compile ANTs and nifty_reg. For nifty_reg, be sure to install doxygen and disable OPEN_SSE in CMake. It is also possible that you will need to use [Xcode 16.2](https://xcodereleases.com/) or below on macOS.

Set the path in the VERA settings for ANTs and nifty_reg to the install/bin folder for each respectively. Importantly, note that this component will also overwrite the data from all other locations where the same volume name can be found (e.g. if you re-face the loaded MRI, the MayoReface project folder AND the MRILoader folder will both contain the re-faced MRI).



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