# What is a Component?
A VERA Component is a processing stage in the VERA processing pipeline. Each Component defines Inputs and Outputs as well as optional Inputs.
The defined Inputs will define if (1) the Component can be inserted at this stage of the Pipeline, and if (2) the Component can be executed. Additional Inputs will be considered but will be passed into the Process method if they are available. Similarly, Outputs define which Component can be executed after the current Component.

# Creating a Component
To define a Component, create a new MatLab class. The class has to be derived from **AComponent** and implement all abstract members of AComponent. 

## Abstract Methods
Abstract methods need to be implemented by each Component. VERA will call these methods if certain conditions are met.


### Publish
The Publish method is called when an instance of the Component class is added to the Pipeline. The Publish method defines the Inputs, Outputs, and Dependencies (e.g., request for paths to external programs like SPM12). 
For this purpose, the AComponent class defines methods that can be used within the Publish method.
* AddInput(name,type)
* AddOptionalInput(name,type)
* AddOutput(name,type)
* RequestDependency(name,type)

### Initialize
Initialization allows you to check Settings and Configurations of the object before the Process function. Errors can be thrown if settings are invalid.

### Process
Process is the primary function of every Component. The method will be called with each Input in the same order in which they have been defined in the Publish method. The Process method is expected to return Outputs in the same orde ras defined in the Publish method. To create output objects, AComponent provides the "CreateOutput" method. This method takes the Data Identifier to create a new, empty Data object.

## Understanding Properties and Serialization
VERA allows you to preconfigure Components via public properties. This way you can use the [Pipeline Definition File](https://github.com/neurotechcenter/VERA/wiki/Understanding-the-Pipeline-Definition-File) to pre configure Components. Simply put, all public Properties can be set via the Pipeline Definition File and will be stored if the project is stored. To ensure that all data can be stored, Properties will be serialized using MatLabs jsonencode function.

### Defining your own serialization
Sometimes you would like to store some of the Properties in a different fromat. VERA allows you to completely customize how objects are serialized by overriding the Serialize and Deserialize methods. These methods are defined in Serializable.m. Additionally, you can add the name of a Properity to a property called ignoreList. A property name that is part of that list will not be serialized. Similarly, there also exists an acStorage list that allows you to add non-public properties for serialization. This is especially useful if you dont want to expose the Data directly, but through accessors.

# A Simple Example

# A More Complex Example
