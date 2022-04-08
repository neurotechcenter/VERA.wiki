The FileLoader Component allows to load Nifti and DICOM based images. On a more basic level, the FileLoader allows to load any type of data which implements the [IFileLoader](https://github.com/neurotechcenter/VERA/wiki/IFileLoader) interface.



# Inputs and Outputs

* Inputs: None


* Outputs: Data of specified type

# Settings


### Identifier
Identifier for the data which should be loaded.

Default: Empty


### FileTypeWildcard
A wildcard identifier limits what type of file can be loaded. 

Default: *.*

## XML Example

Load an MRI Volume

```
<Component Type="SPM12FileLoader">
  <Name>"Load MRI"</Name>
    <Identifier>"MRI"</Identifier>
    <IdentifierType>"Volume"</IdentifierType>
</Component>
```
