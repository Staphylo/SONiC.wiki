- [Overview](#overview)
    - [Scope](#scope)
    - [Related **DUT** CLI commands](#related-dut-cli-commands)
- [Setup configuration](#setup-configuration)
    - [Scripts for generating configuration on SONIC](#scripts-for-generating-configuration-on-SONIC)
    - [Ansible scripts to setup and run test](#ansible-scripts-to-setup-and-run-test)
        - [everflow_testbed.yml](#everflow-testbed-yml)
    - [Setup of DUT switch](#Setup-of-DUT-switch)
        - [J2 templates](#j2-templates)
- [PTF Test](#ptf-test)
    - [Input files for PTF test](#input-files-for-ptf-test)
    - [Traffic validation in PTF](#traffic-validation-in-ptf)
- [Test cases](#test-cases)
- [TODO](#todo)
- [Open Questions](#open-questions)

## Overview
The purpose is to test the functionality of PFC Watchdog on the SONIC switch DUT on Tor and Spine ports, closely resembling production environment.
The test assumes all necessary configuration, PFC Watchdog, and BGP routes, are already pre-configured on the SONIC switch before test runs.

### Scope
The test is targeting a running SONiC system with fully functioning configuration.
Purpose of the test is to verify a SONiC switch system correctly detecting PFC storm, reacting on it according to the configuration.

### Related **DUT** CLI commands
Manual PFC WD configuration can be done using swssconfig utility in swss container.

    swssconfig <json-file to apply>

## Test structure 
### Setup configuration
PFC WD configuration should be created on the DUT before running the test. The test itself can be run using SONiC test.yml playbook with tag **pfc_wd**.

#### Scripts for generating configuration on SONIC

For the cases which test configuration, there will be a wfc_wd.json.j2 template.

#### Ansible scripts to setup and run test

##### pwd_wd.yml

pfc_wd.yaml will do the following:

1. Generate JSON files and apply them on the switch.
2. Run test.
3. Clean up dynamic configuration and temporary configuration on the DUT.

PFC WD test consists of a number of subtests, and each of them will include the following steps:

1. Run lognanalyzer 'init' phase
2. Run PFC WD Sub Test
3. Run loganalyzer 'analyze' phase

Subtests will test either a configuration or watchdog functionality.

#### Setup of DUT switch
Setup of SONIC DUT will be done by Ansible script. During setup, Ansible will copy JSON file containing configuration for Everflow to the swss container on the DUT. the swssconfig utility will be used to push the configuration to the SONiC DB. Data will be consumed by orchagent.

JSON Sample:

pfc_wd.json
```
[
    {
        "PFC_WD_TABLE:Ethernet0": {
            "action": "drop",
            "mitigation_time": "4000",
            "restoration_time": "5000"
        },
        "OP": "SET"
    }
]
```

## Traffic test

In order to verify both actions (drop/forward), Traffic will be sent through a stormed port and expected to be forwarded or dropped respectively.

##Test cases

Each test case will be additionally validated by the loganalizer utility.

Some cases will add PFC WD configuration at the beginning and remove them at the end.

### Test case \#1 - Configure forward action

#### Test objective

Verify that watchdog with forwarding action will be successfully configured and then removed from the specified port.

#### Test steps

- Initialize log analyzer.
- Apply JSON file with WD configuration with forwarding action.
- Verify that log has the message saying that WD started on specified port.
- Initialize log analyzer.
- Apply JSON file with removal of WD configuration with forwarding action.
- Verify that log has the message saying that WD stopped on specified port.

### Test case \#2 - Invalid action

#### Test objective

Verify orchagent correctly handles invalid WD action field.

- Initialize log analyzer.
- Apply JSON file with WD action other than "drop"/"forward".
- Verify error in logs saying "Invalid PFC WD action".

### Test case \#3 - Invalid mitigation time

#### Test objective

Verify orchagent correctly handles invalid "mitigation_time" field.

- Initialize log analyzer.
- Apply JSON file with WD mitigation_time other than unsigned int.
- Verify error in logs saying "Invalid PFC WD action".

### Test case \#4 - Invalid restoration time

#### Test objective

Verify orchagent correctly handles invalid "restoration_time" field.

- Initialize log analyzer.
- Apply JSON file with WD restoration_time other than unsigned int.
- Verify error in logs saying "Invalid PFC WD action".

### Test case \#5 - Trigger forward action

#### Test objective

Verify that WD is triggered under PFC storm and packets are forwarded from the interface.

- Initialize log analyzer.
- Apply JSON file with WD configuration with forwarding action.
- Verify that log has the message saying that WD started on specified port.
- Start sending traffic via the specified port.
- Initiate PFC storm on the specified port.
- Verify that traffic is forwarded.
- Stop PFC storm.
- Verify that logs contain the message that PFC WD was triggered on specified port/queue.
- Verify that logs contain the message that queue was restored from queue.
- Remove PFC WD configuration from port.

### Test case \#6 - Trigger drop action

#### Test objective

Verify that WD is triggered under PFC storm and packets are drop on the interface.

- Initialize log analyzer.
- Apply JSON file with WD configuration with the drop action.
- Verify that log has the message saying that WD started on specified port.
- Start sending traffic via the specified port.
- Verify that traffic is forwarded.
- Initiate PFC storm on the specified port.
- Verify that traffic is dropped.
- Stop PFC storm.
- Verify that logs contain the message that PFC WD was triggered on specified port/queue.
- Verify that logs contain the message that queue was restored from queue.
- Remove PFC WD configuration from port.

### Test case \#6 - Trigger drop action

#### Test objective

Verify that WD is triggered under PFC storm and packets are drop on the interface.

- Initialize log analyzer.
- Apply JSON file with WD configuration with the drop action.
- Verify that log has the message saying that WD started on specified port.
- Start sending traffic via the specified port.
- Verify that traffic is forwarded.
- Initiate PFC storm on the specified port.
- Verify that traffic is dropped.
- Stop PFC storm.
- Verify that logs contain the message that PFC WD was triggered on specified port/queue.
- Verify that logs contain the message that queue was restored from queue.
- Remove PFC WD configuration from port.

### Test case \#6 - Timers 

#### Test objective

Verify that WD detects storm and restores queue within specified time constraints.

- Initialize log analyzer.
- Apply JSON file with WD configuration.
- Initiate PFC storm on the specified port.
- Stop PFC storm.
- Verify that WD was triggered within "mitigation_time".
- Verify that queue was restored after "restoration_time".

### Test case \#7 - Configure on all ports 

#### Test objective

Verify that PFC WD can be enabled on all ports

- Initialize loganalyzer.
- Apply JSON file with WD configuration for all ports.
- Verify that no error occurred.
- Traffic test here?

## Open Questions