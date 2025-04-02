SplitLocations allows the selection of a subset of electrodes to create a new ElectrodeLocation. Multi-select implant names from a dialog listbox.

# Inputs and Outputs

* Inputs: ElectrodeDefinition and ElectrodeLocation to extract from

* Outputs: The new ElectrodeLocation

# Settings

### ElectrodeDefinitionIn
Default: ElectrodeDefinition

### ElectrodeLocationIn
Default: ElectrodeLocation

### ElectrodeLocationOut
Default: Empty


## XML Example
```
<Component Type="SplitLocations">
    <DefinitionIn>"ElectrodeDefinition"</DefinitionIn>
    <LocationIn>"ElectrodeLocation"</LocationIn>
    <LocationOut>"HippocampalLocations"</LocationOut>
    <Name>"SplitLocations"</Name>
</Component>
```
