The ManualVolumeAlignment Component transforms a volume according to the AC/PC anatomical markers as determined by a GUI. This component can also take a transformation matrix as an input.



# Inputs and Outputs

* Inputs: Volume, Transformation matrix (optional)


* Outputs: Volume, Transformation matrix

# Settings

### VolumeIdentifier
Default: CT

### TIdentifier
Transformation matrix produced by the ManualVolumeAlignment component. If a transformation matrix is loaded, this input is passed through as an output

Default: TManual

## XML Example


```
<Component Type="ManualVolumeAlignment">
    <Name>"Align CT Volume"</Name>
    <VolumeIdentifier>"CT"</VolumeIdentifier>
    <TIdentifier>"T"</TIdentifier>
</Component>
```
