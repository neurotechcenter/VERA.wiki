The FreesurferHippocampalSegmentation Component attempts to load Freesurfers Hippocampal segmentation or builds the segmentation if it doesnt exist. Creating the segmentation requires the Matlab2014b runtime to be installed for Freesurfer. Please check out [Freesurfers documentation for this](https://surfer.nmr.mgh.harvard.edu/fswiki/HippocampalSubfieldsAndNucleiOfAmygdala).



# Inputs and Outputs

* Inputs: None

* OptionalInputs: Path to Freesurfer Segmentation


* Outputs: Volumes representing the left and right hippocampal segmentations (VolumeIdentifiers will be prefixed with 'L' and 'R' respectively)

# Settings


### VolumeIdentifier
Identifier for Hippocampal volumes. VolumeIdentifiers will be prefixed with 'L' and 'R' respectively.

Default: Hippocampus

### SegmentationPathIdentifier
Identifier for the SegmentationPath - if available 

Default: SegmentationPath

## XML Example

Loads the Hippocampal segmentation and stores it as LHippocampus and RHippocampus.

```
<Component Type="FreesurferHippocampalSegmentation">
  <Name>"Load Hippocampal subsegmentations"</Name>
    <VolumeIdentifier>"Hippocampus"</VolumeIdentifier>
</Component>
```
