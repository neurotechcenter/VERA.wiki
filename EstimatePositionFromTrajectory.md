The EstimatePositionFromTrajectory Component estimates the resulting electrode locations based on information about the Trajectory.



# Inputs and Outputs

* Inputs: Trajectories, Electrode Definition


* Outputs: Estimated Electrode Locations

# Settings


### TrajectoryIdentifier
ElectrodeLocation represents a trajectory specified by start and endpoint.

Default: Trajectory

### ElectrodeDefinitonIdentifier

Default: ElectrodeDefiniton

### ElectrodeLocationIdentifier
Identifier of the outgoing ElectrodeLocation data containing estimated electrode locations.

Default: EstimatedElectrodeLocation

## XML Example



```
<Component Type="EstimatePositionFromTrajectory">
  <Name>"Estimate Electrode Locations"</Name>
    <TrajectoryIdentifier>"Trajectory"</TrajectoryIdentifier>
    <ElectrodeLocationIdentifier>"EstimatedElectrodeLocation"</ElectrodeLocationIdentifier>
</Component>
```
