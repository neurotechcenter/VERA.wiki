This template component provides a starting point for creating new components. It simply takes in two volumes and outputs a third volume that is a copy of the first volume (the second volume is ignored).

# Inputs and Outputs

* Inputs: Volumes

* Outputs: Volume

# Settings


### Object1Identifier
Data identifier of the first object
Default: CT

### Object2Identifier
Data identifier of the second object
Default: MRI

### Object3Identifier
Data identifier of the output object
Default: OutputVolume




## XML Example

```
<Component Type="TemplateComponent">
  <Name>"Template Component"</Name>
  <Object1Identifier>"CT"</Object1Identifier>
  <Object2Identifier>"MRI"</Object2Identifier>
  <Object3Identifier>"AnyNameYouWant"</Object3Identifier>
</Component>
````
