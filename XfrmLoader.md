The XfrmLoader Component loads a transformation matrix (text file).

# Inputs and Outputs

* Inputs: none

* Outputs: Transformation matrix

# Settings

### TIdentifier
Transformation matrix loaded from a text file.

Default: T

### FileTypeWildcard
A wildcard identifier limits what type of file can be loaded. 

Default: \*.\*

### InputFilepath
An optional input specifying a file to be loaded. Path is relative to the current project folder. Absolute paths can also be used. If you want to load DICOM files, enter one slice file name. If this is empty (default) a file load dialog will be used. 

Default: empty


## XML Example


```
<Component Type="XfrmLoader">
    <Name>"Load Transformation Matrix"</Name>
    <TIdentifier>"T"</TIdentifier>
</Component>
```
