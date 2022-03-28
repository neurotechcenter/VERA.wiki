Component to swap the Electrode Label between Grids/Strips/Depth electrodes with identical properties



# Inputs and Outputs

* Inputs: Electrode Definitions and Electrode Locations

*OptionalInputs: Surface


* Outputs: Electrode Locations

# Settings


### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### SurfaceIdentifier
Surface will be shown in the GUI if available
Default: Surface

## XML Example


```
<Component Type="AlterElectrodeLabels">
  <Name>"Rename Labels"</Name>
</Component>
```

## GUI
