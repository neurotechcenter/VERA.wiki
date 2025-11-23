The FSDicomImport Component uses Freesurfers mri_convert function to convert DICOM and .mgz to Nifti for use within VERA.



# Inputs and Outputs

* Inputs: None


* Outputs: Volume

# Settings


### Identifier
An identifier for the loaded image
Default: MRI



## XML Example

Loading a DICOM.

```
<Component Type="FSDicomImport">
    <Name>"Load DICOM MRI"</Name>
    <Identifier>"MRI"</Identifier>
</Component>
```
