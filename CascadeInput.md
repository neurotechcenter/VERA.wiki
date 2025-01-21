The CascadeInput Component allows you to load Data from another VERA project into your project.

# Inputs and Outputs

* Inputs: None

* Outputs: Data from loaded VERA project, depending on the OutputIdentifiers 

# Settings
Properties can be set via the Pipeline Workflow File


### OutputIdentifiers
List of Data identifiers to be imported from the project

Default: Surface, ElectrodeDefinition, ElectrodeLocation

### OutputIdentifierTypes
List of Data types corresponding to OutputIdentifiers

Default: Surface, ElectrodeDefinition, ElectrodeLocation

## XML Example

In this example, the CT, MRI, Surface, as well as the ElectrodeDefinition and ElectrodeLocation, will be loaded from an existing VERA project.

```
<Component Type="CascadeInput">
    <Name>"Load VERA Project"</Name>
    <OutputIdentifiers>["CT","MRI","Surface","ElectrodeDefinition","ElectrodeLocation"]</OutputIdentifiers>
    <OutputIdentifierTypes>["Volume","Volume","Surface","ElectrodeDefinition","ElectrodeLocation"]</OutputIdentifierTypes>
</Component>
````
