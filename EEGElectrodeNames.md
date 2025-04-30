Generate a key relating EEG recording electrode names (from amplifier) to the electrode names used in VERA (from ElectrodeDefinition). This component has two options: either a BCI2000 data file can be loaded and the electrode names can be extracted from this file (typically captured from the recording amplifier) or an Excel file can be loaded with the appropriate channel name key. 

If a BCI2000 data file is loaded, a series of rules are tested to try to best match the amplifier electrode names to VERA's electrode names. This is VERY institution-specific, so it is possible this step will fail. A RuleTemplate function has been included in this components folder so new rules can be easily introduced. The goal of these rule functions should be to transform the VERA electrode naming scheme into the EEG electrode naming scheme. VERA will then look inside this folder for functions with the word 'Rule' in the name, so it is suggested to give the function a name like 'Rule_Institution1.m'.

If a generic rule is not applicable, a template Excel file has also been included in Tools/ElectrodeNamesKey. This can be loaded using the EEGElectrodeNames component to store the electrode names key in the VERA output file.

Finally, a window will open allowing the user to manually edit the key if there are any mistakes. Be sure to double-check the results in this window!

Note: As of April 30, 2025, this component was updated to also store the channel numbers. If you would like to retain the old functionality, an EEGElectrodeNames_legacy component can be used.


# Inputs and Outputs

* Inputs: ElectrodeDefinitionIdentifier, ElectrodeLocationIdentifier

* Outputs: EEGNamesIdentifier

# Settings

### InputFilepath
An optional input specifying a path to either a BCI2000 *.dat file or an Excel file containing EEG naming information. Path is relative to the current project folder. Absolute paths can also be used. If this is empty (default) a file load dialog will be used. 

### SkipGUI
default: 0

Skips opening a GUI to inspect/modify the EEGElectrodeNames. If you load an excel file that you are confident has an accurate pairing of the channel names, you can skip opening the GUI for easier running.


## XML Example
Creates a new EEGNames and stores it as EEGNamesIdentifier.

```
<Component Type="EEGElectrodeNames">
    <ElectrodeDefinitionIdentifier>"ElectrodeDefinition"</ElectrodeDefinitionIdentifier>
    <ElectrodeLocationIdentifier>"ElectrodeLocation"</ElectrodeLocationIdentifier>
        <InputFilepath>"../Subjects/SubjectName/data/baseline/ECOGS001R01.dat"</InputFilepath>
    <SkipGUI>0</SkipGUI>
</Component>
```
