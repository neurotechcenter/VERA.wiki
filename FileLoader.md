The FileLoader Component allows to load Nifti and DICOM based images as well as gifti surfaces. On a more basic level, the FileLoader allows to load any type of data which implements the [IFileLoader](https://github.com/neurotechcenter/VERA/wiki/IFileLoader) interface. Note that for loading dicom files, you should select one of the dicom slices as the input.



# Inputs and Outputs

* Inputs: None


* Outputs: Data of specified type

# Settings

### Identifier
Identifier for the data which should be loaded.

Default: Empty

### IdentifierType
Data type of the data being loaded. This has to be an existing VERA data type.

Default: Empty

### FileTypeWildcard
A wildcard identifier limits what type of file can be loaded. 

Default: \*.\*

### InputFilepath
An optional input specifying a file to be loaded. Path is relative to the current project folder. Absolute paths can also be used. If you want to load DICOM files, enter one slice file name. If this is empty (default) a file load dialog will be used. 

Default: empty

## XML Example

Load an MRI Volume

```
<Component Type="FileLoader">
    <Name>"Load MRI"</Name>
    <Identifier>"MRI"</Identifier>
    <IdentifierType>"Volume"</IdentifierType>
    <InputFilepath>"../Subjects/SubjectName/imaging/DICOM/MRI/IM-0001-0001-0001.dcm"</InputFilepath>
</Component>
```
