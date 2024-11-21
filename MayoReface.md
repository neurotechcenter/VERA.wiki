The MayoReface component makes use of the [Mayo Clinic re-facing algorithm](https://www.nitrc.org/projects/mri_reface/). The current implementation uses a Docker image using [Docker Desktop](https://www.docker.com/products/docker-desktop/). Importantly, note that this component will also overwrite the data from the loading location (e.g. if you re-face the loaded MRI, the MayoReface project folder AND the MRILoader folder will both contain the re-faced MRI).

If using this component on Windows you will need to set up WSL for Docker. You can do this by following the tutorial [here](https://docs.docker.com/desktop/features/wsl/) or by using our tool to set up Freesurfer on Windows [here](https://github.com/neurotechcenter/Freesurfer4Windows).

This component has currently only been tested on intel chips and does not appear to work on ARM chips (such as the new M-type Mac computers).


# Dependencies

* mri_reface
* Docker
* C drive mounting path if used on Windows with WSL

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