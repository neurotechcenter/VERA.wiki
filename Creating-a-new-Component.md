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

### Process

## Understanding Properties and Serialization

# A Simple Example

# A More Complex Example

