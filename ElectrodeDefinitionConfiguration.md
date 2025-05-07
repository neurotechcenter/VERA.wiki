The ElectrodeDefinitionConfiguration Component opens a GUI to create ElectrodeDefinitions. It is possible to load a pre-formatted Excel file containing the ElectrodeDefinition. A template file can be found in VERA/Tools/ElectrodeDefinitionTemplate.



# Inputs and Outputs

* Inputs: None


* Outputs: ElectrodeDefinition

# Settings


### Identifier
Default: ElectrodeDefinition


### InputFilePath
Default: empty

InputFilePath is relative to the current project folder. Absolute paths can also be used.


### FileTypeWildcard
Default: *.xlsx


## XML Example
Creates a new ElectrodeDefinition and stores it as ElectrodeDefinition.

```
<Component Type="ElectrodeDefinitionConfiguration">
  <Name>"Define Electrodes"</Name>
  <Identifier>"ElectrodeDefinition"</Identifier>
  <InputFilepath>"../Subjects/SubjectName/notes/ElectrodeDefinition.xlsx"</InputFilepath>
</Component>
```
