# What is a Pipeline Workflow File?
The Pipeline Workflow File (.pwf) is an xml formatted file which allows a sequence of Components to be executed. On load, VERA test the xml file to ensure that the order of Components is correct. Most importantly, VERA will check if all Components have access to the specified Inputs required.

# XML Tags
## Root Element <PipelineDefinition>
All Pipeline Definition Files must start with the root tag <PipelineDefinition>.
###  Attributes
* Name (required)
Specifies the Name of the Pipeline
### Example
    <PipelineDefinition Name="Example Pipeline">
    </PipelineDefinition>`

## Component Element <Component>
Component Elements define a VERA Component. The Pipeline will be executed, preferably in the order specified of the Component Element, although this order can change and depends on availabe Input data. The content of a property element is formatted as a json, to allow for more complex properties. Please look at MatLabs' jsonencode for more information about the json format.

### Attributes
* Type (Required)
Component Type (Name of the MatLab class)

### Access to Class Properties
Pipeline Definition Files can access all public class properties. One property that is available for all Components is the Name property. It defines the name of the Pipeline stage and has to be unique within the whole Pipeline. If a Component needs to be used multiple times within a Pipeline, you can change the name to allow for multiple uses.
### Example

    <Component Type="FileLoader">  
        <Name>"MRI Loader"</Name> 
    </Component>

## View Elements <View>
In addition to the execution Pipeline, the Pipeline Definition File can also contain views that will be shown in the right panel of the GUI.
Similar to Components, a View requires a Type which is the name of the corresponding View class

### Attributes
* Type (Required)
MatLab class type
* Component (Optional)
Some Views have an associated View. These views will only be visible if the Component is selected. The value of Component has to be the Name of the specified Component. If the name of the Component is not specified it equals the class name. Similar to Components, it is possible to access public class properties. 

### Example
    <View Type="ElectrodeDefinitionView" Component="Electrode Definition">
        <Name>"Electrode Definition"</Name>
    </View>

# A Full Example
In this example, we create a Pipeline called _Simple Pipeline_. The Pipeline will have two File Loaders, one for an MRI and one for a CT. Please look at the FileLoader Component for more information.

    <PipelineDefinition Name="Simple Pipeline">
        <Component Type="FileLoader">
            <Name>"MRI Loader"</Name>
            <Identifier>"CT"</Identifier>
        </Component>
        <Component Type="FileLoader">
            <Name>"CT Loader"</Name>
            <Identifier>"MRI"</Identifier>
        </Component>        
    </PipelineDefinition>