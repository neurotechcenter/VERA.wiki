The DicomOutput Component creates dicom files from a volume. This component should be used in conjunction with the LoadDicomHeader component to save the correct header information. For this reason, this component only works if dicom files were used initially to create the VERA volume.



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

## XML Example
```
<Component Type="DicomOutput">
    <VolumeIdentifier>"MRI"</VolumeIdentifier>
    <HeaderIdentifier>"MRIHeader"</HeaderIdentifier>
    <SavePathIdentifier>"default"</SavePathIdentifier>
    <Name>"MRI Dicom Output"</Name>
</Component>
```