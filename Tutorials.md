# Tutorial 1 - Manual Electrode Localization using SPM12 and FreeSurfer
This tutorial explains how to hand-write a pipeline file in HTML, which can be extremely useful/versatile. However, there is also a [PipelineDesigner](https://github.com/neurotechcenter/VERA/wiki/PipelineDesigner) tool, a GUI to help with designing and modifying pipelines. 

In this tutorial, we will use SPM12 and FreeSurfers 3D reconstruction to localize the Electrodes in an ECoG patient manually.
For this tutorial, we will require the following information.
* Information about the implanted Grids (Grid Name, Number of Electrodes, Spacing and Electrode Volume)
* The MRI used for the Freesurfer reconstruction
* The Freesurfer segmentation folder
* A Post-op CT

CT and MRI can be provided as NiFti or DICOM. VERA is also able to unpack DICOMS containing multiple studies.

## Dependencies
In this section, we will discuss the Dependencies for the Tutorial Pipeline.
### SPM12 
In this tutorial, we will use the [Coregistration](https://github.com/neurotechcenter/VERA/wiki/Coregistration) Component. This Component requires SPM12 to be available on your system. For this purpose, please download SPM12 from [here](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/) and unpack it into an appropriate directory. 

### FreeSurfer
We will use the FreeSurfer segmentation to show the electrode locations on a 3D Brain model. If you are using Windows 10, you can use WSL to work with FreeSurfer. We recommend [this script](https://github.com/neurotechcenter/Freesurfer4Windows) to install FreeSurfer via WSL on Windows 10.  

## 1. Creating the Pipeline Definition File
The first step is to create the [Pipeline Definition File](https://github.com/neurotechcenter/VERA/wiki/Understanding-the-Pipeline-Definition-File). This file will tell VERA what Inputs, Processing Steps, and Outputs our pipeline has. The PWF file is a simple XML file. 

#### 1. Create a new Pipeline Definition File in the _PipelineDefinitions_ folder of your VERA directory.    
VERA is only able to find pwfs stored in this path. Name the file _MySimplePipeline.pwf_. A _SimplePipeline.pwf_ is provided as a reference implementation. 

#### 1. Open your _MySimplePipeline.pwf_ with any Text editor.

#### 2. Create a simple xml body for your Pipeline:
```xml
<PipelineDefinition Name="My Simple Pipeline">
    
</PipelineDefinition>
```

#### 3. Add a FileLoader Component to load the CT and MRI.   
You can add components to a Pipeline via the _<Component>_ Element. Each Component Element requires a _Type_ attribute specifying the Component you want to add. Besides, you can also change the component properties. You can find more detailed information about this [here](https://github.com/neurotechcenter/VERA/wiki/Components). We will add two new [FileLoader](https://github.com/neurotechcenter/VERA/wiki/FileLoader) components, one to load the CT and one to load the MRI. VERA has to distinguish the MRI from the CT, which means we have to give the resulting data unique identifiers. For this purpose, we will set the _Identifier_ to MRI or CT, respectively, and the IdentifierType to [Volume](https://github.com/neurotechcenter/VERA/wiki/Volume) for both. Additionally, we will also set the component name necessary to differentiate the Components from each other.

The Resulting Pipeline Definition should look like this:
```xml
<PipelineDefinition Name="My Simple Pipeline">
    
    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

</PipelineDefinition>
```
#### 4. Add an Electrode Definition

We will use this Component together with a View to define the type of Electrodes implanted in this subject. We will later see how we associate a View to this component to enter the appropriate information. For now, we just add the _ElectrodeDefinitionConfiguration_ Component. For this tutorial, we want to assign a different name to the Component and Specify the Identifier of the output data. We will name the Component**My Electrode Definition** and set the Output data identifier to **ElectrodeDefinition**. The output data identifier is actually also the default.

Our Pipeline will look now like this:

```xml
<PipelineDefinition Name="My Simple Pipeline">
    
    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
	<Identifier>"ElectrodeDefinition"</Identifier>
	<Name>"My Electrode Definition"</Name>
    </Component>

</PipelineDefinition>
```


#### 5. Add a Component to load the Freesurfer Segmentation
In this tutorial, we will use an already existing Freesurfer Segmentation. If you would like to use VERA to run the FreeSurfer segmentation for you, you can use the [FreesurferModelGeneration](https://github.com/neurotechcenter/VERA/wiki/FreesurferModelGeneration) component instead. For now, we will use the [FreesurferSurfaceLoader](https://github.com/neurotechcenter/VERA/wiki/FreesurferSurfaceLoader). By default, the _FreesurferSurfaceLoader_ will create three different [Surfaces](https://github.com/neurotechcenter/VERA/wiki/Surface). The _Surface_ surface represents the 3D Brain model, while the _L_Sphere_ and _R_Sphere_ are the Spherical coregistration for each hemisphere. These spheres can be used to project the electrodes onto a standardized 3D model like MNI. Since the default parameters will be sufficient, you just need to add the component to the pipeline.

Your Pipeline Definition file should now look like the one below. At this point, the order of Component elements doesn't matter since all of these components only provide inputs and don't have any data dependencies.

```xml
<PipelineDefinition Name="My Simple Pipeline">
    
    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
	<Identifier>"ElectrodeDefinition"</Identifier>
	<Name>"My Electrode Definition"</Name>
    </Component>

    <Component Type="FreesurferSurfaceLoader"/>

</PipelineDefinition>
```

#### 6. Coregistration Component
Next, we want to use SPM12 to Coregister the CT and the MRI. In this step, we ensure that the CT is in the same coordinate system as the MRI and the 3D Model. Before we do the Coregistration, we want to move the CT's RAS origin; if we do not do this, we can run into issues for CTs where (0/0/0) is located outside of the skull. This might cause the Coregistration algorithm to get stuck in a local minimum, leading to a bad coregistration result. We will, therefore, add two additional components, _MoveRASOrigin_ and _Coregistration_. By default, the _MoveRASOrigin_ is configured to accept a Volume with the Identifier _CT_.  Please ensure that you insert the _MoveRASOrigin_ after the CT FileLoader component; Otherwise, VERA will generate an error since the data for _MoveRASOrigin_ isn't available.

```xml
<PipelineDefinition Name="My Simple Pipeline">
    
    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
	<Identifier>"ElectrodeDefinition"</Identifier>
	<Name>"My Electrode Definition"</Name>
    </Component>

    <Component Type="FreesurferSurfaceLoader"/>

    <Component Type="MoveRASOrigin"/>
    
    <Component Type="Coregistration"/>

</PipelineDefinition>
```
#### 7. Manual Electrode Localization
In this tutorial, we will localize the electrodes manually using FreeView, a Viewer application within FreeSurfer. We just need to add the _FreesurferElectrodeLocalization_ component to our pipeline.

```xml
<PipelineDefinition Name="My Simple Pipeline">

    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
	<Identifier>"ElectrodeDefinition"</Identifier>
	<Name>"My Electrode Definition"</Name>
    </Component>

    <Component Type="FreesurferSurfaceLoader"/>

    <Component Type="MoveRASOrigin"/>
    
    <Component Type="Coregistration"/>

    <Component Type="FreesurferElectrodeLocalization"/>

</PipelineDefinition>
```

#### 8. Reordering Electrodes
The last step before we can export our results is to reorder our electrodes. We need this because we want to make sure that the list of ECoG electrodes matches the recording system's channel number. For this purpose we can use the [ReorderElectrodes](https://github.com/neurotechcenter/VERA/wiki/ReorderElectrodes) component.

```xml
<PipelineDefinition Name="My Simple Pipeline">

    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
	<Identifier>"ElectrodeDefinition"</Identifier>
	<Name>"My Electrode Definition"</Name>
    </Component>

    <Component Type="FreesurferSurfaceLoader"/>

    <Component Type="MoveRASOrigin"/>
    
    <Component Type="Coregistration"/>

    <Component Type="FreesurferElectrodeLocalization"/>

    <Component Type="ReorderElectrodes"/>

</PipelineDefinition>
```

#### 9. Generating an Output File
The last step in our pipeline will be to create a Matlab .mat file, which we can easily share with others or integrate with existing code. The _MatOutput_ will save a mat file containing the 3D Model, Electrode Locations, and the Grid information. The data structure is based on the one used by [NeuralAct](https://www.nitrc.org/projects/neuralact/).

Your final Pipeline Definition file should look like this:

```xml
<PipelineDefinition Name="My Simple Pipeline">

    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
	<Identifier>"ElectrodeDefinition"</Identifier>
	<Name>"My Electrode Definition"</Name>
    </Component>

    <Component Type="FreesurferSurfaceLoader"/>

    <Component Type="MoveRASOrigin"/>
    
    <Component Type="Coregistration"/>

    <Component Type="FreesurferElectrodeLocalization"/>

    <Component Type="ReorderElectrodes"/>

    <Component Type="MatOutput"/>

</PipelineDefinition>
```
## 3. Creating Views

Now that we defined our Pipeline, we also want to define Views. By default, VERA will not show you any visual information about your data. For now, we want to view the MRI and CT, the 3D Model, and we want to add a view that allows us to configure the _ElectrodeDefinition_ component.

We can store this information in our PipelineDefinition. This will allow us to port everything to another System without changes.

### 1. 3D Model View
Similar to adding a Component, we can add views with a View element. VERA has a view component called _Model3DView_ that allows us to view a 3D Model together with Electrode Locations. The Name of this view element will show up in VERA, we will rename it to **3D Model View**.

For this purpose, we will add the following element to our existing XML (Within the <PipelineDefinition>; the rest of the XML will be omitted for clarity):
```xml
.
.
.
<View Type="Model3DView">
   <Name>"3D Model View"</Name>
</View>
</PipelineDefinition>
```
### 2. Adding a Viewer for MRI and CT
We want to be able to View the MRI and CT. This is especially useful to see if the coregistration was successful. For this purpose, the _SliceViewerView_ allows the overlapping of an arbitrary amount of Volumes. To show both CT and MRI, we need to specify a list of Identifiers. The example below shows how to correctly set the ImageIdentifiers' property to overlap multiple Volumes. The order of Identifiers will determine their z-order, with the Volume specified first being on top.

```xml
.
.
.
<View Type="SliceViewerView">
    <Name>"Volume View"</Name>
    <ImageIdentifiers>["MRI","CT"]</ImageIdentifiers>
</View>
</PipelineDefinition>
```

### 3. Associate a View with the ElectrodeDefinition Component
Some Views need to be associated with a Component. These views can be used to configure Components. Today we will use the **ElectrodeDefinitionView** to configure the ElectrodeDefinitionConfiguration component. Views that need to be associated with a component require an additional Component attribute. The Component attribute needs to be set to the **Name** of the component it should be associated with. This allows the use of multiple instances of the same components and views.

Below you can find the final Pipeline with the ElectrodeDefinitionView at the end:

```xml
<PipelineDefinition Name="My Simple Pipeline">

    <Component Type="FileLoader">
        <Name>"MRI Loader"</Name>
        <Identifier>"MRI"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="FileLoader">
        <Name>"CT Loader"</Name>
        <Identifier>"CT"</Identifier>
        <IdentifierType>"Volume"</IdentifierType>
    </Component>

    <Component Type="ElectrodeDefinitionConfiguration">
        <Identifier>"ElectrodeDefinition"</Identifier>
        <Name>"My Electrode Definition"</Name>
    </Component>

    <Component Type="FreesurferSurfaceLoader"/>

    <Component Type="MoveRASOrigin"/>
    
    <Component Type="Coregistration"/>

    <Component Type="FreesurferElectrodeLocalization"/>

    <Component Type="ReorderElectrodes"/>

    <Component Type="MatOutput"/>

    <View Type="Model3DView">
        <Name>"3D Model View"</Name>
    </View>

    <View Type="SliceViewerView">
        <Name>"Volume View"</Name>
        <ImageIdentifiers>["MRI","CT"]</ImageIdentifiers>
    </View>

    <View Type="ElectrodeDefinitionView" Component="My Electrode Definition">
        <Name>"Electrode Definition"</Name>
    </View>

</PipelineDefinition>
```

## 4. Running your Pipeline

### 1. Create a new Project
Now that we are done specifying our pipeline, we can start VERA. To start VERA, run the _startup_off.m_. After VERA has started, select File->New Project. Create a new folder (the folder name will be the Project Name) select and press open. If more than one Pipeline is available, VERA will ask you which Pipeline you would like to use for this Project. Select the Pipeline we just created.

![Create New Project](https://github.com/neurotechcenter/VERA/blob/master/images/tutorial1/initial_screen.png)

VERA will now create the new Project and initialize the file structure. Since this is the first time you are using VERA, you will need to define the dependencies for SPM12, FreeSurfer, and if you are on Windows define the standard path for WSL (this is usually /mnt/). 

![New project started](https://github.com/neurotechcenter/VERA/blob/master/images/tutorial1/new_project.png)

### 1. Configure your Dependencies

To configure your dependencies, go to Configuration->Settings and select the folders for Freesurfer and SPM12. If you previously used VERA with other dependencies, they will also show up, as VERA saves dependency paths between sessions. 

![New project started](https://github.com/neurotechcenter/VERA/blob/master/images/tutorial1/configured_dependencies.png)

Now that all dependencies are configured, you can configure your components. Go to Configure->Configure All Components. Similarly, you can also right-click on a specific component to individually configure components.

As you can see, the icons next to the components have changed, showing their current status. While a red X marks a problem during configuration or an error during execution, a circled yellow checkmark means that this component can be executed. A yellow wrench means that the component can be executed but lacks data because an upstream component has not been executed. 

![Configured Project](https://github.com/neurotechcenter/VERA/blob/master/images/tutorial1/proj_configured.png)

If you want to get more information about the execution tree, you can open up the Graph view in Configuration->View Pipeline Graph. This shows you each Component and its Data dependencies. 

![Comp Dependenices](https://github.com/neurotechcenter/VERA/blob/master/images/tutorial1/comp_dependencies.png)

### 2. Running Components
Before running the Components, you want to configure the Electrode Definitions. If you select **My Electrode Definition ** on the left, the associated view tab will show up on the right. Associated views are only visible while the Component is selected. You can now add the Information about your ECoG grid. In this tutorial, we will add one 64 channel Grid with 10mm spacing and an Electrode Volume of 60mm^3.

There are 2 ways to run components. You can either go to **Configuration->Run All Components**, and VERA will run one component after each other. You can also run a specific Component by right-clicking the component and press Run.





