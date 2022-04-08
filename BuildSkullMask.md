The BuildSkullMask Component uses SPM12 to create a skull mask from the MRI.



# Inputs and Outputs

* Inputs: MRI


* Outputs: Mask

# Settings


### MRIIdentifier
Default: MRI

### MaskIdentifier
Default: SkullMask



## XML Example

```
<Component Type="BuildSkullMask">
  <Name>"Build Skull Mask"</Name>
    <MRIIdentifier>"MRI"</MRIIdentifier>
    <MaskIdentifier>"Skullmask"</MaskIdentifier>
</Component>
```
