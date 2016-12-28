## [DRAFT, UNDER DEVELOPMENT]

[LG] why test are in wiki? shouldn't it be in https://github.com/Azure/sonic-mgmt? 
[answer] Darren requested while ago to put test plans in wiki.

- [Overview](#overview)
- [Test structure](#test-structure)
	- [Setup configuration](#setup-configuration)
	- [Ansible infrastructure changes](#ansible-infrastructure-changes)
		- [Minigraph file](#minigraph-file)
			- [LAG related minigraph data](#lag-related-minigraph-data)
			- [LAG information file](#lag-information-file)
			- [Scripts for generating LAG configuration on SONIC](#scripts-for-generating-lag-configuration-on-sonic)
			- [Ansible scripts to setup and run LAG test](#ansible-scripts-to-setup-and-run-lag-test)
				- [lag.common.yml](#lagcommonyml)
				- [lag.yml](#lagyml)
- [PTF Test](#ptf-test) 
	- [Input files for PTF test](#input-files-for-ptf-test)
	- [Validation of traffic](#validation-of-traffic)
	- [Test cases](#test-cases)
		- [Test case \#1 - Verify TCP traffic](#test-case-1---verify-tcp-traffic)
		- [Test case \#2 - min-link verification](#test-case-2---min-link-verification)
		- [Test case \#3 - LACP verification](#test-case-3---lacp-verification)
	

**Related documents**
[Teamd documentation](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/ch-Configure_Network_Teaming.html)
N/A

##Overview
The purpose to test functionality of the SONIC switch DUT when LAG is configured, closely resembling production environment.
The test assumes all necessary configuration, including LAG configuration, BGP routes, are already pre-configured on the SONIC switch before test runs.

The test will validate that traffic is properly routed, according to the routes and LAG setup, i.e. packets are forwarded through expected LAG-member-ports.

###Scope
---------

The test is targeting a running SONIC system with fully functioning configuration.
The purpose of the test is not to test specific SAI API, but functional testing of LAG on SONIC system, making sure that traffic flows correctly, according to BGP routes advertised by BGP peers of SONIC switch, and the LAG configuration. 

NOTE: Test will be able to run **only** in the testbed specifically created for LAG.

###Scale / Performance
-------------------

###Related **DUT** CLI commands
----------------------------
DUT configuration is done via minigraph. See more information below

###Related SAI APIs
----------------

### DUT Requirement
--------------------


#Test structure 
----------

##Setup configuration

- 8 LAGs per switch from the DUT to 8 EOS devices. 
- Each of the lag contains 2 members and the min-links is set to 2.
- BGP sessions: 
	- 16 front panel ports north bound towards spine devices
	- 16 front panel ports combine each two to have 8 LAGs south bound towards TORs.
- All TORs advertise 6 routes and all spine routers advertise 6402 routes. It is similar to the test environment set up for leaf devices without lags.

See related [issue on github](https://github.com/Azure/SONiC/issues/30)

## Ansible infrastructure changes

### Minigraph file

sonic-mgmt uses minigraph files to described VM set (Arista vEOS devices) and the DUT switch.
We will need to create a new minigraph file, describing VMs and the switch, with LAGs.
The switch file will be named switch_lag.yml, and located at https://github.com/Azure/sonic-mgmt/blob/master/ansible/minigraph.

#### LAG related minigraph data

The LAG related data will be built from minigraph XML (minigraph_facts), namely from <PortChannelInterfaces> section.

Sample:

    <PortChannelInterfaces>
        <PortChannel>
            <ElementType>PortChannelInterface</ElementType>
            <Name>PortChannel0</Name>
            <AttachTo>fortyGigE0/0;fortyGigE0/4</AttachTo>
            <SubInterface/>
        </PortChannel>
    </PortChannelInterfaces>

This information will be consumed by teamd.j2 template introduced in [LAG testbed Pull Reqeust](https://github.com/Azure/sonic-mgmt/pull/69 ) (see port_channel variable) to produce LAG json configuration for teamd.
see [Setup of DUT switch](#setup-of-dut-switch) for details on teamd json.

####LAG information file
To properly validate LAGs for traffic flow, PTF test will need to have data describing LAG configuration:

- [front panel port index: LAG_port index, to which PF port belongs to]

#####lag_info.txt example

    0:0 // physical port 0 is member of LAG port 0
    1:0 // physical port 1 is member of LAG port 0
    2:1 // physical port 2 is member of LAG port 1
    3:1 // physical port 3 is member of LAG port 1

Ansible test setup script for LAG will generate lag_info.txt file containing information mentioned above.
When invoking LAG PTF test, Ansible script will pass this file to the test.

#### Scripts for generating LAG configuration on SONIC

j2 to generate port-to-LAG mapping.
There will be new lag.test.info.j2 script which will iterate over minigraph_facts and generate lag_info.txt.
lag.test.info.j2 will be invoked by Ansible playbook which will setup and start LAG PTF test.

#### Ansible scripts to setup and run LAG test

##### lag.common.yml

We'll introduce lag.common.yml ansible playbook to setup and run LAG test case.

In high level description, the script will perform following steps:

1. Run lognanalyzer 'init' phase
2. Run LAGTest and pass to it route_info.txt lag_info.txt
3. Run loganalyzer 'analyze' phase

##### lag.yml

We'll introduce lag.yml playbook, which will perform setups specific for each test case, and invoke the testtest.

lag.yml will:
 
- Generate BGP route_info.txt file with information about all BGP routes - see /test/files/template/fib.j2
- Generate [lag_info.txt](#lag-information-file) once and pass to each test run.
- perform test-case-specific setup 
	- and invoke [lag.common.yml](#lagcommonyml)

[LG] Not sure I totally understand how the common part will be used. Will you forward it the testcase itself and there will be such a switch case on this input value?
[answer] you're right, inside will have a switch.



### Setup of DUT switch
Setup of SONIC DUT will be done by Ansible scripts. During setup Ansible will push json file containing configuration for LAG. Data will be consumed by teamd.

Sample:

    {
	     "device": "team0",
	     "runner": {
	         "name": "lacp",
	         "active": true,
	         "min_ports": 2,
	         "tx_hash": ["eth", "ipv4", "ipv6"]
	     },
	     "link_watch": {
	         "name": "ethtool"
	     },
	     "ports": {
				Ethernet0:{},
				Ethernet4:{}
	     }
	}

Here `team0` is the name of LAG port.
`Ethernet0, Ethernet4` are the front panel ports-members of the `team0` lag port.

**NOTE**
 
- According to current implementation in SONIC, there will be 1 json file for each LAG port.
- For each LAG a separate teamd process will be started 1 json file.


#### J2 template to generate LAG configuration on SONIC

LAG testbed anbisle playbooks are using j2 scripts to generate JSON content to define the LAG structure for DUT.
For each LAG port on DUT there be 1 json file is generated.
So, in case of the setup with 8 LAGs, there will be 8 json files generated, each describing LAG and its member ports.
Dedicated instance of teamd will be started with each json file.

An ansible playbook will push these files to the DUT during testbed setup.

JSON file settings:
* min-link will be set == 2, which means if 1 or both of ports become nonoperational - the whole LAG will be non-operational as well.
* fast_rate will be set to false always.

[LG] in the demo as well as in the emails it was mentioned this configuration linke from the json file will be moved and we will be with slow rate always. What changed?
[answer] this section basicaly describes that - slow rate will be used.

### Setup of fanout switch

**important** No changes need to be done on the fanout switch. Fanout switch is setup once and its setup does not change across testbed setups.
**todo** Clarify with MS team details of fanout switch setup, place link to describing document here.


### Setup of VMs
-------------------

vEOS VMs will be setup during testbed setup with proper LAG layout.

#PTF Test
---------------------

## Input files for PTF test
--------------------------

PTF test will be provided with a text input files describing the LAG layout and BGP routes on the DUT switch, [lag_info.txt](#lag-information-file) and route_info.txt. Please see [Ansible infrastructure changes](#ansible-infrastructure-changes) section for description of both files.

Data in the files will be used to 
* generate traffic (using route_info.txt)
* properly validate traffic is passing through valid LAGs  physical ports.(using lag_info.txt and route_info.txt)

##Validation of traffic
Each LAG will be mentioned in route_info.txt, as member of ECMP group.
For each port we'll have port-to-lag mapping, see [lag_info.txt example](#lag_infotxt-example)

### Traffic validation

For each route (src_ip):

- validate that physical port through which packet was received belongs to one of the LAG ports, mentioned as ECMP members in the route_info.txt for given src__ip.
	1. using lag_info.txt find mapping from port index to LAG index
	2. using route_info.txt check LAG index is in the ECMP group for the src__ip 
- traffic distributed evenly between LAG member ports - by keeping packet counters in PTF test for each port
- traffic is distributed evenly between LAGs - by keeping counters in PTF for each LAG

[LG] Are you planning to have counters in the PTF test, can you elaborate how you will maintain them? do we have any counters support on LAG that can be ready from the SONiC and be used by the test for compare?

[answer]The PTF test will keep per-port counter variables for counting packets arriving on different ports. The counters for LAG member ports will be used to compare for event traffic distribution.
SONIC doesn't have LAG counters.


### Address types to validate
PTF test will send traffic for both IPV4 and IPV6 routes.

##Test cases
----------

The test assumes there is a mechanism to validate logs on the DUT where we should be able to analyze /var/log/syslog for error and warning messages related to the current test. 
In case such messages are detected, the test is considered failed. See lognalyzer related comments in [lag.common.yml section](#lagcommonyml)


### Test case \#1 - Verify TCP traffic

#### Test objective
Verify traffic between legs evenly distributed. Traffic is forwarded by SONIC DUT.

- PTF host will send packets according to the route_info.txt - will create packets with dst_ip according to route prefixes.
- When packet reaches to SONIC DUT, it will route packet according to BGP routes, and send it to one of vEOS BGP peers.
- PTF test will receive a copy of the packet and perform validations described in [Validation of Traffic](#validation-of-traffic)

NOTE: We are not targeting testing traffic coming into the DUT from BGP peers.


### Test case \#2 - min-link verification
#### Test objective

Verify min-link functionality.

#### Test configurations 

[**TODO**][**WORKITEM**][**clarify**] - vEOS VM port shutdown/UP. Should be done using Arista command, from **Ansible**.
  - Arista command details, for both shutdown/up.
  - ssh possible from PTF host to the VMs?

####Test description

1. Admin down one interface on DUT switch and verify that on both end the lag interface is down.
For each LAG interface following steps will be done:
  - [lag.yml](#lagyml) constructs json file to put 1 member port of the LAG to 'down' state.
  - [lag.yml](#lagyml) passes --lag-index=val to lag_test.py indicating which LAG has member port shutdown on DUT.
  - lag_test.py will send packets and validate that no packets arrive via specified LAG.
[LG] don't we have a way to do port admin down/up via SONiC CLI / DB? i would recommend to do it as i am not sure how this flow will work if you have mismatch between DB and SAI REDIS. 
[answer] I think it can be done on sonic startup, I'm double checking with Shuotian if it can be done after sonic startup, during run-time. I changed the steps to use CLI.

[LG] how do you verify the LAG status? Are you planning to run traffic test at least on few routes via this LAG and expect them all the fail?
[answer] yes, send packets, make sure don't arrive.
Is your suggestion

2. Bring back the link again and verify that the lag interface is back to normal. 
[LG] how do you verify the LAG status? Are you planning to run traffic test at least on few routes via this LAG and expect them all the pass?
[answer] by sending traffic and checking packets arrive.
  - On cleanup ansible will push json configuration to DUT to change port state to 'up'
3. Shutdown one interface on VM and verify lag on both end is down.
  Ansible will need to perform this, by pushing json config to DUT, then call LAGTest, and pass a information to it indicating 'VM port_i is down' [LG] same as above regarding validation
4. Bring back the link on VM and verify that the lag interface is back to normal.
  - Ansible will push teamd json config to DUT, then call LAGTest, and pass a information to it indicating 'VM port_i is up' [LG] same as above regarding validation

### Test case \#3 - LACP verification
#### Test objective
Verify LACP packet slow mode.

In Slow mode, the rate is - 1 packet/30 seconds.

#### Test configurations 

[LG] this test plan is not clear. IMO the requirements suggested we validate only that packets are received in the rate they are configured, so no configuration change is required. If this is not the case any more then we need to verify each of the configuration and make sure configuration is returned to the testbed rate definition.
[answer] clarified, only 'slow' will be used.

####Test description

**Validate LACP packets incoming to the DUT** 
[LG] do you want to validate the behavior of teamd? if so, how the rate configuration is relevant to this one? What kind of packet do you plan to send to DUT to trigger it and what is the expectation?
[answer] I think one thing we want to validate is make sure arriving LACP packet is trapped to the CPU on DUT.
Let me please clarify the other questions with Shuotian and update.


-  Set LACP mode to slow.
-  Send LACP packets to DUT. 
-  Configure DUT to trap LACP packets to CPU.
-  PTF test sends LACP packets to DUT.
-  On the switch packets are trapped to CPU, captured by ptf_nn and forwarded back to the PTF host.
-  PTF host will count the timing and amount of packets.

**Validate LACP packet sent by DUT**

After temsyncd is configured with json file, the DUT will start emitting LACP packets according to fast_rate(==false) setting.
LACP packet will be received PTF test which will measure the timing of each LACP packet received from the DUT and validate that time interval corresponds to fast_rate.
[LG] Could it be that teamd does not send the packets exactly on the same time? what is the time diff assumes to be legal in the test?
[answer] the timing should be 'slow', i.e. 1 pakcet per 30 seconds. To validate this, PTF test will need to record time intervals for each arriving LACP packet and compare to 30 second.
If the questions is - what is valid deviation from 30 second interval - we should decide and agree with MS team.

## Open Questions
### Port speeds
In general we need to test LAG with 40G/50G/100G speeds.
Port speed will be set during test bed setup, and will not change.
This means we will have 3 different testbed setups for each port speed.
All ports will have same speed in a given testbed setup.

[LG] having 3 different testbed for that is almost not possible, why not having the port speed as part of the test and rerun the test 3 times on the same testbed?
[anwser] This is what MS team replied to me. Shuotian had mentioned after setting speed at testbed creation they can't change it, I don't remember the reason in detail. I'll clarify one more time and update.

### Tests affected by LAG testbed setup

### FIB Test
FIB test needs modification to be able to run in LAG test bed setup. 
[LG] the test should be agnostic to the setup. the test exptect route info so not clear to me why the test need to be changed. Please elaborate.
[answer] In LAG testbed the route information will contain LAG-port indices inside ECMP group. However PTF is only aware of physical ports. we need to introduce mapping of physical-port-to-LAG port to validate packets properly. Fib test needs to change to use this mapping. Another option is to have 2 different versions of fib.j2 - one for fib testbed, another for LAG testbed.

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
