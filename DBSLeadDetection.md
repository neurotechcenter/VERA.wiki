The DBSLeadDetection Component uses [PaCER](https://github.com/adhusch/PaCER) to localize DBS electrodes. In its current implementation it uses the PaCER implementation that is part of [LeadDBS](https://github.com/netstim/leaddbs).


# Inputs and Outputs

* Inputs: Post-OP CT, ElectrodeDefinition

* OptionalInput: ElectrodeLocation

* Outputs: ElectrodeLocation

# Settings


### CTIdentifier
Default: CT

### ElectrodeDefinitionIdentifier
Default: ElectrodeDefinition

### ElectrodeLocationInIdentifier
Default: ElectrodeLocation

### ElectrodeLocationOutIdentifier
Default: ElectrodeLocation

