The ManuallySetLabels Component opens a window allowing the user to manually review and edit electrode labels in a table. Each row shows the channel number, the Channel Name (computed from the associated ElectrodeDefinition, if available), and the X/Y/Z location - only the Label column can be edited. Multiple labels for a single electrode can be entered as a comma-separated list (e.g. "Hippocampus, Deep"). Edits are applied live as you type; simply close the window when you are done.


# Inputs and Outputs

* Inputs: ElectrodeLocation

* OptionalInputs: ElectrodeDefinition

* Outputs: ElectrodeLocation

# Settings

### ElectrodeLocationIdentifier
Default: ElectrodeLocation

### ElectrodeDefinitionIdentifier
Used to look up the Channel Name (e.g. "LA1") shown for each electrode in the table. If this input is not connected, the Channel Name column will be blank.

Note: for the optional input to be resolved, the Component producing ElectrodeDefinition must appear *before* ManuallySetLabels in the pipeline - this is required at pipeline-load time, independent of the order Components are actually run in.

Default: ElectrodeDefinition

## XML Example
```
<Component Type="ManuallySetLabels">
  <Name>"ManuallySetLabels"</Name>
  <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
</Component>
```

# GUI

The GUI is an ElectrodeLocationTableView (https://github.com/neurotechcenter/VERA/wiki/ElectrodeLocationTableView), the same table view used to browse electrode locations in the main VERA GUI. When opened by ManuallySetLabels, only the Label column is editable - Channel, Channel Name, and X/Y/Z remain read-only.