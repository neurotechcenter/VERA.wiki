ANTCoregistration uses [ANT](https://github.com/ANTsX/ANTs) for Rigid,Affine or nonlinear coregistration.
To use ANT you will need to download it from the ANT github, and set the path to the ANT executables (typically in the /bin subfolder!). 

As of now, ANT is only implemented for Linux and macOS systems - WSL support will be added later.

# Inputs and Outputs

* Inputs: Reference Volume, Coregistration Volume

* OptionalInputs: ElectrodeLocations, Surface

* Outputs: Coregistered Volume, Coregistered, Electrode location and Surface if used

# Settings


### ReferenceIdentifier
Default: MNI

Reference Volume all other data will be referenced.

### CoregistrationIdentifier
Default: MRI

The volume will be adapted to fit the ReferenceVolume.


### Type
Default: SyN

Type of coregistration you want to use. 
Right now, 3 types are supported:
Rigid, Affine and SyN


### SurfaceIdentifier
Default: Empty

This surface will be projected into the same space as the Coregistration volume.

### ElectrodeLocationIdentifier
Default: Empty

If this setting is configured, the electrode locations will be projected and are available as an output aswell.

## XML Example


```
<Component Type="ANTCoregistration">
  <Name>"ANT Coregistration"</Name>
  <Type>"SyN"</Type>
  <CoregistrationIdentifier>"CT"</CoregistrationIdentifier>
  <ReferenceIdentifier>"MRI"</ReferenceIdentifier>
  <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
</Component>
```
