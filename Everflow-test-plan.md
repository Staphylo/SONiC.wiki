## [DRAFT, UNDER DEVELOPMENT]

- [Overview](#overview)
    - [Scope](#scope)
    - [Related **DUT** CLI commands](#related-dut-cli-commands)
- [Setup configuration](#setup-configuration)
    - [Scripts for generating configuration on SONIC](#Scripts-for-generating-configuration-on-SONIC)
    - [Ansible scripts to setup and run test](#Ansible scripts to setup and run test)
        - [everflow_testbed.yml](#everflow-testbed-yml)
    - [Setup of DUT switch](#Setup-of-DUT-switch)
        - [J2 templates](#j2-templates)
- [PTF Test](#ptf-test)
    - [Input files for PTF test](#input-files-for-ptf-test)
    - [Traffic validation in PTF](#traffic-validation-in-ptf)
- [Test cases](#test-cases)
- [TODO](#todo)
- [Open Questions](#open-questions)

##Overview
The purpose is to test functionality of Everflow on the SONIC switch DUT with and without LAGs configured, closely resembling production environment.
The test assumes all necessary configuration, including Everflow session and ACL rules, LAG configuration and BGP routes, are already pre-configured on the SONIC switch before test runs.

###Scope
The test is targeting a running SONIC system with fully functioning configuration.
The purpose of the test is not to test specific SAI API, but functional testing of Everflow on SONIC system, making sure that traffic flows correctly, according to BGP routes advertised by BGP peers of SONIC switch, and the LAG configuration.

NOTE: Everflow+LAG test will be able to run **only** in the testbed specifically created for LAG.

###Related **DUT** CLI commands
Manual Everflow configuration can be done using swssconfig utility in swss container.

    swssconfig <json-file to apply>

##Test structure 
###Setup configuration
Everflow configuration should be created on the DUT before running the test. Configuration could be deployed using ansible sonic test playbook with the tag **TODO specify tag here**.
