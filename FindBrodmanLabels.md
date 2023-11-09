The FindBrodmanLabels Component assumes that the input data is converted into Talairach space (for example by using the [TalairachProjection](https://github.com/neurotechcenter/VERA/wiki/TalairachProjection) Component). It will use [TalairachDemon](http://talairach.org/daemon.html) to assign Brodmann labels. Note that to use this component you will need to install a [Java Runtime Environment](https://www.java.com/en/download/)


# Inputs and Outputs

* Inputs: Surface or ElectrodeLocation


* Outputs: Labeled Surface or ElectrodeLocation

# Settings


### TalairachLocationIdentifier
Identifier for ElectrodeLocation or TalairachSurface
Default: TailairachElectrodeLocation

### LocationTypeIdentifier
Type of data (ElectrodeLocation or Surface)
Default: ElectrodeLocation


## XML Example
In this example we label a Talairach projected surface.

```
<Component Type="FindBrodmanLabels">
  <Name>"Label Talairach Surface"</Name>
    <TalairachLocationIdentifier>"TalairachSurface"</TalairachLocationIdentifier>
    <LocationTypeIdentifier>"Surface"</LocationTypeIdentifier>
</Component>
```
