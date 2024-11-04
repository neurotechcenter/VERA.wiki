The FlipVolume Component flips a volume across the sagittal (x), coronal (y), or transverse (z) planes.



# Inputs and Outputs

* Inputs: Input Volume, Flip Axis


* Outputs: Flipped Volume

# Settings


### Identifier
The volume to be flipped. For example, "MRI" would cause the MRI volume to be flipped along the default axis

Default: CT

### FlipAxis
Axis along which to flip the volume. Options are x, y, or z.

Default: x

## XML Example

Flip the MRI along the z axis

```
<Component Type="FlipVolume">
    <Name>"Flip Volume"</Name>
    <Identifier>"MRI"</Identifier>
    <FlipAxis>"z"</FlipAxis>
</Component>
```
