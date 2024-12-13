The ElectrodeDefinitionConfiguration Component opens a GUI to create ElectrodeDefinitions. It is possible to load a pre-formatted Excel file containing the ElectrodeDefinition. A template file can be found in VERA/components/ElectrodeDefinition.



# Inputs and Outputs

* Inputs: None


* Outputs: ElectrodeDefinition

# Settings


### Identifier
Default: ElectrodeDefinition


### InputFilePath
Default: empty

InputFilepath is relative to the project directory


### FileTypeWildcard
Default: *.xlsx


## XML Example
Creates a new ElectrodeDefinition and stores it as ElectrodeDefinition.

```
<Component Type="ElectrodeDefinitionConfiguration">
  <Name>"Define Electrodes"</Name>
  <Identifier>"ElectrodeDefinition"</Identifier>
</Component>
```
