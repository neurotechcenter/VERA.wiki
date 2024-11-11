The YeoParcellation component generates the parcellation from the [Yeo functional connectivity atlas](https://pubmed.ncbi.nlm.nih.gov/21653723/). To use this atlas, you must first replace the fsaverage, fsaverage5, and fsaverage6 folders found in your Freesurfer installation in the 'subjects' subfolder with the copies found at this [link](ftp://surfer.nmr.mgh.harvard.edu/pub/data/Yeo_JNeurophysiol11_FreeSurfer.zip).


# Dependencies

* Freesurfer

# Inputs and Outputs

* Inputs: Segmentation path

* Outputs: Segmentation path

# Settings

### SegmentationPathIdentifier
Default: SegmentationPath


## XML Example

```
<Component Type="YeoParcellation"/>
```