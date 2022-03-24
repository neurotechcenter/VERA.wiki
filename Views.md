# What are Views
Views can be used to visualize data within VERA. Views are associated with pipelines, allowing you to customize not only the Components but also the data visualization. 

# Creating your own Views

To create your own View, create a new class and inherit from [AView](https://github.com/neurotechcenter/VERA/blob/master/classes/GUI/AbstractClasses/AView.m). We also recommend to inherit from uix.Grid or uix.Panel, both of which are part of the [GUI Layout Toolbox](https://www.mathworks.com/matlabcentral/fileexchange/47982-gui-layout-toolbox) which is part of VERA. A view has to be a GUI element that can be embedded into Matlabs [uitab](https://www.mathworks.com/help/matlab/ref/uitab.html). 

Next, override the **dataUpdate **method. This function will called every time data within the pipeline has changed. You can always access all the available pipeline data through the Available data property, which is a [map container](https://www.mathworks.com/help/matlab/map-containers.html).

## Creating contextual Views
VERA also allows you to create a contextual view, which is only visible if a specific component is selected. This allows you to alter the component at runtime. To enable this functionality you have to inherit your View from [IComponentView](https://github.com/neurotechcenter/VERA/blob/master/classes/GUI/AbstractClasses/IComponentView.m) in addition to AView. To associate the Context of the view, set the Component property to the name of the component. 

Next, override the **componentChanged** method which will be called after the component is associated with the View. You can use obj.comp to access the component object.  
