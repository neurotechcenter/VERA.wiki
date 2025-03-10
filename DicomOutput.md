The DicomOutput Component creates dicom files from a volume. This component should be used in conjunction with the LoadDicomHeader component to save the correct header information. If you did not start with dicom files, you can use the component CreateDicomHeader to generate a dicom header. This will cause the exported dicom files to be in a different coordinate system starting at 0,0,0 instead of the PatientImagePosition found in a dicom file header that is loaded.



# Inputs and Outputs

* Inputs: Volume, Dicom Header


* Outputs: None

# Settings


### VolumeIdentifier
Default: MRI

### HeaderIdentifier
Default: MRIHeader

### SavePathIdentifier
The SavePathIdentifier allows to specify a save path. All files will be saved as slice_n.dcm. If a relative path is given, the folder will be placed in the current project folder.  If the SavePathIdentifier is set to an empty string, a file save dialog box will be used.

Default: default (saves the file in a "DataOutput" folder as "VolumeIdentifer/slice_n.dcm")

### CreatedHeader
This flag should be enabled if CreateDicomHeader was used. This flips the image along the first axis. Not sure why it is necessary.

## XML Example
```
<Component Type="DicomOutput">
    <VolumeIdentifier>"MRI"</VolumeIdentifier>
    <HeaderIdentifier>"MRIHeader"</HeaderIdentifier>
    <SavePathIdentifier>"default"</SavePathIdentifier>
    <CreatedHeader>1</CreatedHeader>
    <Name>"MRI Dicom Output"</Name>
</Component>
```