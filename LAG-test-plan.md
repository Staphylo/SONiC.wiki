## [DRAFT, UNDER DEVELOPMENT]

**Related documents**

N/A

##Overview

###Scope
---------

###Scale / Performance
-------------------

###Related **DUT** CLI commands
----------------------------

###Related SAI APIs
----------------
The test is targeting a running SONIC system with fully functioning configuration.
The purpose of the test is not to test specific SAI API, but functional testing of LAG, making sure that Traffic flows correctly, according to BGP routes advertised by BGP peers of SONIC switch. 

### D.U.T Requirement
--------------------


#Test structure 
===============

##Setup configuration
-------------------
8 lags per switch from the DUT to 8 EOS devices. Each of the lag contains 2 members and the min-links is set to 2.
Each of the LAGs will need to be configured using the JSON input file, passed to teamsyncd.

BGP sessions: 16 front panel ports north bound towards spine devices, 16 front panel ports combine each two to have 8 lags south bound towards TORs.

All TORs advertise 6 routes and all spine routers advertise 6402 routes. It is similar to the test environment set up for leaf devices without lags.
See related issue - https://github.com/Azure/SONiC/issues/30


## Ansible infrastructure changes

### Minigraph file
sonic-mgmt uses minigraph files to described VM set (Arista vEOS devices) and the DUT switch.
We will need to create a new minigraph file, describing VMs and the switch, with LAGs.
The switch file will be named switch_lag.yml, and located at https://github.com/Azure/sonic-mgmt/blob/master/ansible/minigraph.


#### LAG related minigraph data

To properly validate LAGs for traffic flow, PTF test will need to have data describing LAG configuration:
* [LAG_port, list of member ports on SONIC switch DUT]
* [LAG_port, list of member ports on vEOS device] - for each EOS device.

Ansible test setup script for LAG will generate lag_info.txt file containing information mentioned above.
When invoking LAG PTF test, Ansible script will pass this file to the test.

The LAG related data will be built by using data from  minigraph XML file (minigraph_facts). Namely data from <PortChannelInterfaces> section.
* [TODO] - place sample <PortChannelInterfaces/> here

#### Scripts for generating LAG configuration on SONIC

There will be new lag.test.info.j2 script which will iterate over minigraph_facts and generate lag_info.txt described above.
lag.test.info.j2 will be invoked by Ansible script which will setup and start LAG PTF test.


This information will be consumed by teamd.j2 template introduced in https://github.com/Azure/sonic-mgmt/pull/23/files (port_channel variable).

#### Ansible scripts to setup and run LAG test

We'll introduce lag.common.yml ansible playbook setup and run LAGTest.

In high level description, the script will perform following steps:
1. Generate BGP route_info.txt file with information about all BGP routes - see /test/files/template/fib.j2
2. Generate lag_info.txt - [**workitem_1**]
3. Run lognanalyzer 'init' phase
4. Run LAGTest and pass to it route_info.txt lag_info.txt
5. Run loganalyzer 'analyze' phase

These steps are similar for test/tasks/fib.yml

Additionally we'll introduce lag.tests.yml playbook.
This playbook will perform setups specific for each test case, and then invoke lag.common.yml.
Briefly, for different test cases lag.tests.yml will need to:
* Shutdown, or bring UP, port on vEOS VM, before running PTF test
* Shutdown/bring up port on DUT.
* change LACP rate on vEOS VM (by running cisco commands, TBD).
* change LACP rate on SONIC DUT (by pushing json teamsyncd configuration)

For test case specific setups refer to each Test case described below in this document.

### Setup of DUT switch
Setup of SONIC DUT will be done by Ansible scripts. During setup Ansible will push json file containing configuration for LAG. Data will be consumed by teamsyncd.
NOTE: According to current implementation in SONIC, there will 1 json file for each LAG port. For each LAG a separate teamsyncd process will be started which will accept LAG related configuration file.
See below for more details.

#### J2 template to generate LAG configuration on SONIC

There will be a j2 script to generate JSON content to define the LAG structure for DUT.
For each LAG port on DUT there will be 1 json file generated. So, in case of the setup with 8 LAGs, there will be 8 json files generated, each describing LAG and its member ports.
Dedicated instance of teamsyncd will be started with each json file.

An ansible playbook will push these files to the DUT during testbed setup.

JSON file settings:
* min-link will be set == 2, which means if 1 or both of ports become nonoperational - the whole LAG will be non-operational as well.
* fast_rate will be set to false always.

### Setup of fanout switch
[**CLARIFY**]
* What, if any, changes need to be applied to *fanout* switch?
* How to make such changes - from Ansbile?
* What are commands?
* How to address the case of different fanout switches in different labs? Each lab can have arbitrary switch used as fanout.

[**WORKITEM**] [**proposal**]
* Different labs can use different types of switches for fanout switch. 
* Introduce Ansible variable similar to 'sonic_hwsku' e.g. 'fanout_hwsku'. 
* For each fanout_hwsku introduce Ansible/j2 scripts for configuring fanout switch. 
* In LAG test Ansible script invoke appropries fanout scripts based on the value of fanout_hwsku.

### Setup of VMs
-------------------

vEOS VMs will be setup during testbed setup with proper LAG layout.
[**TODO**] When testbed is published, put reference to VMs setup here.

#PTF Test
---------------------


## Input files for PTF test
--------------------------

PTF test will be provided with a text input files describing the LAG layout and BGP routes on the DUT switch, lag_info.txt and route_info.txt. Please see 'Ansible infrastructure changes' section for description of both files.


Data in the files will be used to 
* generate traffic (using route_info.txt)
* properly validate traffic is passing through valid LAGs/ports.(using lag_info.txt and route_info.txt)

##Validation of traffic
Each LAG will be mentioned in route_info.txt, as member of ECMP group.
For each LAG, lag_info.txt will contain [LAG_i, list_of_member_ports].

### Traffic validation
We will validate:
* packet went through one of ECMP member LAG ports, according to route_info.txt
* packet went through one of member ports of given LAG port.
* traffic distributed evenly between LAG member ports - by keeping packet counters in PTF test for each port.
* traffic is distributed evenly between LAGs - by keeping counters in PTF for each LAG.

### Address type validation
PTF test will sent traffic for both IPV4 and IPV6 routes.

##Test cases
----------

The test assumes there is a mechanism to validate logs on the DUT where we should be able to analyze /var/log/syslog for error and warning messages related to the current test. 
In case such messages are detected, the test is considered failed.


### Test case \#1 - Verify TCP traffic

#### Test objective
Verify traffic between legs evenly distributed. Traffic is forwarded by SONIC DUT.
* PTF host will send packets according to the route_info.txt - will create packets with dst_ip according to route prefixes.
* When packet reaches to SONIC DUT, it will route packet according to BGP routes, and send it to one of vEOS BGP peers.
* PTF test will receive a copy of the packet and perform validations described in [Validation of Traffic](https://github.com/Azure/SONiC/wiki/LAG-test-plan/_edit#validation-of-traffic)

[**TODO**][**CLARIFY**] - Do we need to, and *how*, to test traffic *incoming* to DUT switch, i.e. TCP traffic sent from VM peers to the DUT?


### Test case \#2
#### Test objective

Verify min-link functionality.

#### Test configurations 
[**TODO**][**WORKITEM**][**clarify**] - Admin down interface on DUT - using saithrift?

[**TODO**][**WORKITEM**][**clarify**] - vEOS VM port shutdown. Should be done using cisco command, from **Ansible**.
  - cisco command details, for both shutdown/up.
  - ssh possible from PTF host to the VMs?

####Test description
1. Admin down one interface on DUT switch and verify that on both end the lag interface is down.
  * [**CLARIFY**] Will this be done from Ansible?
  * by PTF test calling saithrift?
2. Bring back the link again and verify that the lag interface is back to normal.
  * same questions as above.
3. Shutdown one interface on VM and verify lag on both end is down.
  * [**workitem**] Ansible will need to perform this, then call LAGTest, and pass a information to it indicating 'VM port_i is down'
4. Bring back the link again and verify that the lag interface is back to normal.
  * [**workitem**] Ansible will need to perform this, then call LAGTest, and pass a information to it indicating 'VM port_i is up'


### Test case \#3
#### Test objective
Verify LACP packet slow/fast modes.

In Fast mode, the rate of LACP packets should be 1 packet/second.
In Slow mode, the rate is - 1 packet/30 seconds.

#### Test configurations 
[**workitem**][**clarify**]
Should modify LACP rate by pushing teamcynd json and setting fast_rate = true/false?
Or should use saithrift to make SAI calls on DUT and change the rate?


####Test description


**Validate LACP packets incoming to the DUT**

* Set LACP mode to slow.
* Send LACP packets to DUT.
* Configure DUT to trap LACP packets to CPU.
* PTF test sends LACP packets to DUT.
* On the switch packets are trapped to CPU, captured by ptf_nn and forwarded back to the PTF host.
* PTF host will count the timing and amount of packets.

**Validate LACP packet sent by DUT**
After temsyncd is configured with json file, the DUT will start emitting LACP packets according to fast_rate setting.
LACP packet will be received PTF test which will measure the timing of each LACP packet received from the DUT and validate that time interval corresponds to fast_rate.



## Open Questions
### Port speeds
In general we need to test LAG with 40G/50G/100G speeds.
Port speed will be set during test bed setup, and will not change.
This means we will have 3 different testbed setups for each port speed.
All ports will have same speed in a given testbed setup.

### Tests affected by LAG testbed setup

### FIB Test
FIB test needs modification to be able to run in LAG test bed setup.
It's required to run in this setup, so we could validate the BGP routes setup.

### Other tests
TBD

## FAQ
### Investigating issues in VM 
To ssh into VM peers:

1. To find out peers, run on DUT
  * docker exec -it bgp bash
  * vtysh -c 'sh ip bgp summ' - will print IPs of peers

2. ssh into the needed peer IP with credentials.
