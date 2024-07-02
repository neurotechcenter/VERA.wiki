The SPM12FileLoader Component allows to load Nifti and DICOM based images using SPM12. If you are having issues with the standard version of spm12, consider using the [developer version from GitHub](https://github.com/spm/spm). This resolves some issues with macOS Sonoma and with MATLAB 2024a and above.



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
