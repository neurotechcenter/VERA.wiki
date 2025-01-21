The BuildSkullMask Component uses SPM12 to create a skull mask from the MRI. Often combined with the ApplyMask component. If you are having issues with the standard version of spm12, consider using the [developer version from GitHub](https://github.com/spm/spm). This resolves some issues with macOS Sonoma and with MATLAB 2024a and above.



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
