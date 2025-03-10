The CreateDicomHeader Component generates a dicom header from an available volume. Note that the coordinate system will differ, as the ImagePositionPatient header value starts at 0,0,0 instead of the coordinates that come from the scan. It is recommended to use LoadDicomHeader instead if you started with dicom files originally and want to modify and export the dicom files. 

# Inputs and Outputs

* Inputs: Volume

* Outputs: Dicom Headers

# Settings

### VolumeIdentifier
Volume used to create the dicom header

default: MRI


### HeaderIdentifier
Identifier of dicom headers

Default: MRIHeader


## XML Example

```
<Component Type="CreateDicomHeader">
    <VolumeIdentifier>"MRI"</VolumeIdentifier>
    <HeaderIdentifier>"MRIHeader"</HeaderIdentifier>
    <Name>"Create MRI Dicom Header"</Name>
</Component>
```
