The FreesurferDeface component makes use of the [Freesurfer de-facing algorithm](https://surfer.nmr.mgh.harvard.edu/fswiki/mri_deface). Importantly, note that this component will also overwrite the data from the loading location (e.g. if you de-face the loaded MRI, the FreesurferDeface project folder AND the MRILoader folder will both contain the de-faced MRI).


# Dependencies

* Freesurfer

# Inputs and Outputs

* Inputs: Input volume

* Outputs: De-faced volume

# Settings

### Identifier
Default: MRI


## XML Example

```
<Component Type="FreesurferDeface">
    <Identifier>"MRI"</Identifier>
</Component>
```