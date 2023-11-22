The LoadFSMNIProjection Component imports the fsaverage transformation matrix to be applied to surfaces and electrode locations.



# Inputs and Outputs

* Inputs: None

* OptionalInputs SegmentationPathIdentifier


* Outputs: Transformation Matrix

# Settings


### SegmentationPathIdentifier
Path Identifier for segmentation. A prompt to specify the segmentation folder will be opened if the Path does not exist. 

Default: SegmentationPath

### TIdentifier
Transformation matrix identifier

Default: T_MNI

## XML Example



```
<Component Type="LoadFSMNIProjection">
  <Name>"Load MNI Projection Matrix"</Name>
  <TIdentifier>"T_MNI"</TIdentifier>
</Component>
```
