# Overview

VERA projects are folders that contain a pipeline.pwf file. This pipeline file is a copy of the original file which was used to create the project. The name of the folder is used as the project name. The information about each component is stored within a subfolder whos' the components name (Spaces are replaced by underscores). 

## Component Folder
Each Component is stored in its own folder. The folder contains a componentInformation.xml file. This xml file contains the serialized information of the Component as well as information about the current state of the component (xml tag <ComponentInformation>). 

## Data Folder
In addition, Component folders contain a subfolder called Data containing the Components output data. Similar to ComponentInformation.xml, the folder contains the serialized Data information. Each Data object will be stored as 'dataname'.xml. In addition, some Data objects also store additional files. Volume information is stored as nifti, while surfaces are stored as gifti. 
  