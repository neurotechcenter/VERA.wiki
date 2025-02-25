The TwoPointElectrodeDefinition Component takes an ElectrodeDefinition as an input and creates a new ElectrodeDefinition with 2 electrodes for each implant. This is useful when predicting electrode locations from a line manually defined in freeview from the CT. 



# Inputs and Outputs

* Inputs: ElectrodeDefinition


* Outputs: Two-point ElectrodeDefinition

# Settings


### Identifier
Default: ElectrodeDefinition

### TwoPointIdentifier
Default: ElectrodeDefinition_2Points


## XML Example
Creates a new ElectrodeDefinition with 2 electrodes per implant.

```
<Component Type="TwoPointElectrodeDefinition">
  <Name>"Create Two Point Electrode Definition"</Name>
  <Identifier>"ElectrodeDefinition"</Identifier>
  <TwoPointIdentifier>"ElectrodeDefinition_2Points"</TwoPointIdentifier>
</Component>
```
