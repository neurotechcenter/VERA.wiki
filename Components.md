# What is a Component?
A VERA Component is a processing stage in the VERA processing pipeline. Each Component defines Inputs and Outputs as well as optional Inputs.
The defined Inputs will define if (1) the Component can be inserted at this stage of the Pipeline, and if (2) the Component can be executed. Additional Inputs will be considered but will be passed into the Process method if they are available. Similarly, Outputs define which Component can be executed after the current Component.

# Inputs and Outputs

Each Component defines what data it requires and the data it creates. These Input and Output definitions decide whether a Component is placed in the Input, Processing (a component which has both inputs and outputs is a processing stage), our Output (i.e., a stage without further processing) Component.

# Creating a Component
To define a Component, create a new MatLab class. The class has to be derived from **AComponent** and implement all abstract members of AComponent. 

## Abstract Methods
Abstract methods need to be implemented by each Component. VERA will call these methods if certain conditions are met.


### Publish
The Publish method is called when an instance of the Component class is added to the Pipeline. The Publish method defines the Inputs, Outputs, and Dependencies (e.g., request for paths to external programs like SPM12). 
For this purpose, the AComponent class defines methods that can only be used within the Publish method.
* AddInput(name,type) - Define an input for the component
* AddOptionalInput(name,type) - Define an optional input for this component. Optional inputs will not prevent running the component
* AddOutput(name,type) - Define an output for the component
* RequestDependency(name,type) - Request a Dependency, such as a Path to SPM, or the temp path for intermediate files

### Initialize
Initialization allows you to check settings and configurations of the object prior to the execution of the process function. Errors can be thrown if settings are invalid, or variables can be initialized.

### Process
The process method will be called with each Input in the same order in which they have been defined in the Publish method. The Process method is expected to return Outputs in the same orde as defined in the Publish method. To create output objects, AComponent provides the "CreateOutput" method. This method takes the Data Identifier to create a new, empty Data object. If required, the third input parameter can be used to copy data from another object of the same Data type.

## Understanding Properties and Serialization
VERA allows you to preconfigure Components via public properties. This way you can use the [Pipeline Workflow File](https://github.com/neurotechcenter/VERA/wiki/Understanding-the-Pipeline-Workflow-File) to pre-configure Components. Simply put, all public properties can be set via the Pipeline Workflow File and will be stored if the project is stored. To ensure that all available data types can be stored, Properties will be serialized using MatLabs jsonencode function.

### Defining your own serialization
Sometimes it is necessary to store some of the Properties in a different format. VERA enables custom serialization by overriding the Serialize and Deserialize methods. These methods are defined in Serializable.m. Additionally, it is possible to add the name of a Property to the 
 "ignoreList"  (obj.ignoreList). A property name that is part of that list will not be serialized. Similarly, the acStorage Property allows serialization of non-public properties. This is especially useful if you dont want to expose property data directly, but through accessors.

