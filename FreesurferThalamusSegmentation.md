The FreesurferThalamusSegmentation component attempts to load Freesurfer's thalamus segmentation or builds the segmentation if it doesn't exist. The [Freesurfer documentation for thalamic subsegmentation](https://freesurfer.net/fswiki/ThalamicNuclei) suggests that the MATLAB R2014b runtime is required to be installed for Freesurfer to generate the thalamic subsegmentation; however, it is also possible to use the MATLAB R2019b runtime if you are using Freesurfer 7.3.2. This is important for M1 and M2 Mac users, as the R2014b runtime does not work on the newer Mac architecture. You should be able to follow the same installation instructions as described on the Freesurfer documentation but install the R2019b runtime instead if you would like to generate the thalamic subsegmentation on M1 and M2 Macs.



# Inputs and Outputs

* Inputs: None

* OptionalInputs: Path to Freesurfer Segmentation


* Outputs: Volumes representing the thalamic segmentation

# Settings


### VolumeIdentifier
Identifier for thalamic volumes.

Default: Thalamus

### SegmentationPathIdentifier
Identifier for the SegmentationPath - if available 

Default: SegmentationPath

## XML Example

Loads the thalamic segmentation and stores it as Thalamus.

```
<Component Type="FreesurferThalamusSegmentation">
    <Name>"Load Thalamus Segmentation"</Name>
    <VolumeIdentifier>"Thalamus"</VolumeIdentifier>
</Component>
```
