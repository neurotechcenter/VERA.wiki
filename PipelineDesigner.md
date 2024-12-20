The [pipeline designer](https://github.com/neurotechcenter/VERA/blob/master/PipelineDesigner/PipelineDesigner.m) is a simple tool to create or modify pipeline files. It parses the VERA/Components and VERA/classes/GUI/Views folders (as well as any other folders on the MATLAB path) to locate available components and views and the various properties associated with them. Simply select a component, modify the properties to suit your needs, and then copy the code in the "current" window to the pipeline window. Existing pipelines can be loaded to edit, and new pipelines can be saved. If you want to assemble a pipeline from scratch you can also use the add component and add view buttons. These will add the current component or view to the bottom of the pipeline. Note that pipelines will only appear for VERA to use (when creating a new project) if the pipeline is saved to the VERA/PipelineDefinitions folder. 

The pipeline designer can be launched from the VERA file dropdown menu.

The most effective way to use this tool is to load an existing pipeline and modify it to suit your needs. 

<img width="1512" alt="PipelineDesigner" src="https://github.com/user-attachments/assets/cd65791d-877a-48a4-82c7-cf2c413b9b76" />
