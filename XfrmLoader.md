The XfrmLoader Component loads a transformation matrix (text file).

# Inputs and Outputs

* Inputs: none

* Outputs: Transformation matrix

# Settings

### TIdentifier
Transformation matrix loaded from a text file.

Default: T

### FileTypeWildcard
Default: *.*

### InputFilepath
Default: empty


## XML Example


```
<Component Type="XfrmLoader">
    <Name>"Load Transformation Matrix"</Name>
    <TIdentifier>"T"</TIdentifier>
</Component>
```
