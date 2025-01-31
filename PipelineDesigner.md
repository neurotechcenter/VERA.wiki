## Pipeline Designer

The [Pipeline Designer](https://github.com/neurotechcenter/VERA/blob/master/PipelineDesigner/PipelineDesigner.m) is a versatile tool for creating and modifying pipeline files within VERA. It scans the `VERA/Components` and `VERA/classes/GUI/Views` directories to identify available components and views, and their associated properties.

### Key Features:
- **Component Selection**: Choose a component from the available list, modify its properties to fit your requirements, and then add it to the pipeline.
- **Edit Existing Pipelines**: Load an existing pipeline, make necessary changes, and save it with a new configuration.
- **Pipeline Validation**: Check if the pipeline is compatible with VERA, ensuring that it will function as expected when used in a project.
- **Pipeline Graph**: Visualize and inspect the pipeline workflow by opening the pipeline graph.
- **Save Pipelines**: To make a pipeline available for VERA to use when creating a new project, ensure it is saved to the `VERA/PipelineDefinitions` folder.

### Launching the Pipeline Designer
You can launch the Pipeline Designer from the **VERA file dropdown menu**.

### Best Practices
The most efficient way to use the Pipeline Designer is to **load an existing pipeline** and modify it according to your needs. This approach saves time and ensures you're working with a tested structure, which you can tweak as necessary.


<img width="1512" alt="PipelineDesigner" src="https://github.com/user-attachments/assets/50144b70-cdfc-4651-b103-c8f62718825d" />
