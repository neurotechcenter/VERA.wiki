The LoadDicomHeader Component loads the headers from all dicom files in a volume. Select a single dicom file from a folder containing a volume to point the component to the folder.

# Inputs and Outputs

* Inputs: none

* Outputs: Dicom Headers

# Settings

### Identifier
Identifier of dicom headers

Default: dicomHeader

### InputFilepath
An optional input specifying a file to be loaded. Path is relative to the current project folder. Absolute paths can also be used. If you want to load DICOM files, enter one slice file name. If this is empty (default) a file load dialog will be used. 

Default: empty

### Anonymize
Flag to enable/disable anonymizing dicom header

Default: 1


## XML Example


```
<Component Type="LoadDicomHeader">
    <Identifier>"MRIHeader"</Identifier>
    <InputFilepath>""</InputFilepath>
    <Anonymize>1</Anonymize>
    <Name>"Load MRI Dicom Header"</Name>
</Component>
```
