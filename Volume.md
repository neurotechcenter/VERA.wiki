# Volume

The Volume object contains information about MRI/CT or similar 3D imaging data. The volume class implements the [IFileLoader](https://github.com/neurotechcenter/VERA/wiki/IFileLoader) interface, making it easy to be used in conjunction with the [FileLoader](https://github.com/neurotechcenter/VERA/wiki/FileLoader). Volume information is automatically resampled if the voxel coordinate spaces is not parallel to to the RAS space and stored in nifti format.

## Properties

### Image

### Path

## Methods

### Vox2Ras

### Ras2Vox

### GetRasAxis