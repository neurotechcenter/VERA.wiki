The MayoReface component makes use of the [Mayo Clinic re-facing algorithm](https://www.nitrc.org/projects/mri_reface/). There are currently both Docker and non-Docker implementations available. In VERA, plan to use the [Docker Desktop](https://www.docker.com/products/docker-desktop/) implementation if you are using a PC or a Mac with an Intel chip. There is currently no Docker implementation available for ARM (m-series) Macs, so if you use an ARM Mac, download the non-Docker for Mac version. 

Importantly, note that this component will also overwrite the data from all other locations where the same volume name can be found (e.g., if you re-face the loaded MRI, the MayoReface project folder AND the MRILoader folder will both contain the re-faced MRI).

# Installation
## Windows PC 
### Dependencies
* Windows Subsystem for Linux 2 (WSL2)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Mayo Clinic Re-Facing Algorithm for Docker](https://www.nitrc.org/frs/?group_id=1525)

If using this component on Windows, you will need to set up WSL2 for Docker. You can do this by following the tutorial [here](https://docs.docker.com/desktop/features/wsl/) or by using our tool to set up Freesurfer on Windows [here](https://github.com/neurotechcenter/Freesurfer4Windows). You will likely also want to use Freesurfer when working with VERA for electrode localization, so I recommend using Freesurfer4Windows.

Once WSL2 is set up, install Docker Desktop and download the Mayo Refacing Algorithm. This should be all that is needed to run the refacing tool in VERA.

### VERA Settings

* Docker: C:\Program Files\Docker\Docker\Docker Desktop.exe
* mri_reface: C:\Users\{USERNAME}\Documents\VERA_Dependencies\mri_reface_0.3.3_docker
* UbuntuSubsystemPath (WSL): \mnt\ 

## Intel Mac
### Dependencies
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Mayo Clinic Re-Facing Algorithm for Docker](https://www.nitrc.org/frs/?group_id=1525)

On macOS, check your processor architecture type by going to the Apple icon and selecting "About This Mac." The "chip" field is your processor type. If you have an Intel processor, you should only need to install Docker Desktop and download the Mayo Refacing Algorithm to run the refacing tool in VERA.

### VERA Settings

* Docker: /Applications/Docker.app
* mri_reface: /Users/{USERNAME}/Documents/VERA_dependencies/mri_reface

## ARM Mac (M-series)
### Dependencies
* [Xcode 16.2 or older](https://xcodereleases.com/)
* [CMake](https://cmake.org/download/)
* [ANTs](https://github.com/ANTsX/ANTs)
* [NiftyReg](https://github.com/KCL-BMEIS/niftyreg)
* [MATLAB R2022a runtime (v912)](https://www.mathworks.com/products/compiler/matlab-runtime.html)
* [Doxygen](https://doxygen.nl/download.html)
* [Mayo Clinic Re-Facing Algorithm Executable for Mac](https://www.nitrc.org/frs/?group_id=1525)

On macOS, check your processor architecture type by going to the Apple icon and selecting "About This Mac." The "chip" field is your processor type. If you have an M-series (ARM) Mac, you will need to set up the various dependencies yourself, as there is no Docker version of the Refacing tool that is compatible with ARM Macs.

### Core Dependency Downloads
Download Xcode 16.2, CMake, Doxygen, and the MATLAB R2022a Runtime (v912). The MATLAB Runtime is distributed for Intel architecture, but it will work on ARM architecture.

You will also need to download the Mac version of the refacing tool.

### Setting up ANTs for ARM Macs
You will need to download the ANTs source code from GitHub and compile it manually. Make sure you first download CMake and Xcode, as both of these will be used to compile ANTs. The compilation instructions on their GitHub main page (Installation > Building from source) work well. Note that the install and build folders will be created in the same parent directory as the ANTs source code, so they may be hard to find if you do not make a subdirectory to contain everything. They provided the following code block. I created a new folder 'ANTs' and ran this from my new folder in the command line:

```
workingDir=${PWD}
git clone https://github.com/ANTsX/ANTs.git
mkdir build install
cd build
cmake \
    -DCMAKE_INSTALL_PREFIX=${workingDir}/install \
    ../ANTs 2>&1 | tee cmake.log
make -j 4 2>&1 | tee build.log
cd ANTS-build
make install 2>&1 | tee install.log
```

### Setting up NiftyReg for ARM Macs
You will also need to download the NiftyReg source code from GitHub and compile it manually. This is more difficult. Make sure you first download CMake, Xcode, and Doxygen. You may need to restart your computer.

Critically, NiftyReg does not compile with Xcode 16.4. I was able to compile NiftyReg with Xcode 16.2.

Follow the instructions on the [NiftyReg GitHub Wiki](https://github.com/KCL-BMEIS/niftyreg/wiki/install) to compile NiftyReg. After downloading the GitHub project, first change into the niftyreg directory, then create the niftyreg_build and niftyreg_install folders. If you run CMake from the build folder, you will need to point CMake to the 'above' directory. These steps look like this:

```
cd niftyreg
mkdir niftyreg_{build,install}
cd niftyreg_build
ccmake ../
```

When CMake is open, you will need to set CMAKE_INSTALL_PREFIX to ../niftyreg_install. This is because niftyreg_install is in the parent directory, relative to niftyreg_build.

You will also need to disable OPEN_SSE in CMake.

Next, in CMake, press 'c' to configure, 'e' to exit, and 'g' to generate the Makefile. This will be used to compile NiftyReg.

Once the Makefile is generated, you can compile with the following commands:

```
make
make install
```

### VERA Settings

* ANTs: /Users/{USERNAME}/Documents/git/ANTs/ANTs/install/bin
* MATLAB: /Applications/MATLAB/MATLAB_Runtime/v912
* mri_reface: /Users/{USERNAME}/Documents/VERA_dependencies/mri_reface
* nifty_reg: /Users/{USERNAME}/Documents/git/niftyreg/niftyreg_install/bin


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