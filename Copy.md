The Copy component creates new Data with a different Identifier.

# Inputs and Outputs

* Inputs: Data to be copied

* Outputs: Copy of the Data

# Settings
Properties can be set via the Pipeline Workflow File

### CopyFromIdentifier
Data identifier of the data you want to copy
Default: Empty

### CopyToIdentifier
Identifier of the new Data
Default: Empty

### IdentifierType
Data type of the data to be copied

Default: Empty



## XML Example
We create a new volume from an existing CT into CT_Copy.

```
<Component Type="Copy">
  <Name>"Copy CT"</Name>
  <CopyFromIdentifier>"CT"</CopyFromIdentifier>
  <CopyToIdentifier>"CT_Copy"</CopyToIdentifier>
  <IdentifierType>"Volume"</IdentifierType>
</Component>
````
