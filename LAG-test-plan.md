## [DRAFT, UNDER DEVELOPMENT]

[LG] why test are in wiki? shouldn't it be in https://github.com/Azure/sonic-mgmt? 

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
[LG] I believe you test plan is base on teamd which we have documentation for it. Please provide links as well.
N/A

##Overview
[LG] Please add test overview and the purpose. For example what is the motivation of this test, etc.

###Scope
---------
[LG] Please add test scope. You should also specify this test can only run on LAG testbed. I assume there is a testbed .md file for LAG so you should link to it. If there is nothing like that available please ask MSFT to provide.

###Scale / Performance
-------------------

###Related **DUT** CLI commands
----------------------------
DUT configuration is done via minigraph. See more information below

###Related SAI APIs
----------------
[LG] This should be part of the overview/scope. Here you can just say N/A as this is SONiC and not SAI PTF test.

The test is targeting a running SONIC system with fully functioning configuration.
The purpose of the test is not to test specific SAI API, but functional testing of LAG, making sure that Traffic flows correctly, according to BGP routes advertised by BGP peers of SONIC switch. 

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

[**workitem**] j2 to generate port-to-LAG mapping.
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

We'll introduce lag.yml playbook, which will perform setups specific for each test case, and then invoke  [LG]? looks like missing info.

lag.yml will
 
- Generate BGP route_info.txt file with information about all BGP routes - see /test/files/template/fib.j2
- Generate [lag_info.txt](#lag-information-file) once and pass to each test run.
- perform test-case-specific setup 
	- and invoke [lag.common.yml](#lagcommonyml)

[LG] Not sure I totally understand how the common part will be used. Will you forward it the testcase itself and there will be such a switch case on this input value?

[LG] this is not related to this part of the document. if this is a test case it should be provided as test case.
Please remove and make sure you  cover this during the test cases.
IMO the test starts only after FIB test passed on this setup, it is assumed BGP sessions were running and that all is set correctly, now you need to invoke new test case on LAG event and see that traffic is affected correctly if related.
 
Examples of test-case-specific setups:

- Shutdown, or bring UP, port on vEOS VM, before running PTF test
- Shutdown/bring up port on DUT
- change LACP rate on vEOS VM (by running Arista commands, TBD).
- change LACP rate on SONIC DUT (by pushing json teamd configuration)

For test case specific setups refer to corresponding test-case section in [Test cases](#test-cases) section.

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

### Setup of fanout switch

**important** No changes need to be done on the fanout switch. Fanout switch is setup once and its setup does not change across testbed setups.
[LG] still the configuration of the fanout switch should be defined somehow. It should be in the LAG testbed md file (also mentioned as missing above)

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
* properly validate traffic is passing through valid LAGs  physical ports.(using .txt and route_info.txt) [LG] what is the first .txt file?

##Validation of traffic
Each LAG will be mentioned in route_info.txt, as member of ECMP group.
For each port we'll have port-to-lag mapping, see [lag_info.txt example](#lag_infotxt-example)

### Traffic validation

For each route (src__ip):

- validate that physical port through which packet was received belongs to one of the LAG ports, mentioned as ECMP members in the route_info.txt for given src__ip.
	1. using lag_info.txt find mapping from port index to LAG index
	2. using route_info.txt check LAG index is in the ECMP group for the src__ip 
- traffic distributed evenly between LAG member ports - by keeping packet counters in PTF test for each port
- traffic is distributed evenly between LAGs - by keeping counters in PTF for each LAG

[LG] Are you planning to have counters in the PTF test, can you elaborate how you will maintain them? do we have any counters support on LAG that can be ready from the SONiC and be used by the test for compare?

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

[**TODO**][**CLARIFY**] - Do we need to, and *how*, to test traffic *incoming* to DUT switch, i.e. TCP traffic sent from VM peers to the DUT?


### Test case \#2 - min-link verification
#### Test objective

Verify min-link functionality.

#### Test configurations 

[**TODO**][**WORKITEM**][**clarify**] - vEOS VM port shutdown/UP. Should be done using Arista command, from **Ansible**.
  - Arista command details, for both shutdown/up.
  - ssh possible from PTF host to the VMs?

####Test description
[**workitem**]
1. Admin down one interface on DUT switch and verify that on both end the lag interface is down.
  - [lag.yml](#lagyml) will pass --dut-port-down-cnt=val to lag_test.py which indicates how many LAG member ports to shutdown on DUT.
	  - lag_test.py will make saithrift call to shutdown the port [LG] don't we have a way to do port admin down/up via SONiC CLI / DB? i would recommend to do it as i am not sure how this flow will work if you have mismatch between DB and SAI REDIS. [LG] how do you verify the LAG status? Are you planning to run traffic test at least on few routes via this LAG and expect them all the fail?
	  - **note** syncd will need to be ran with -r option, i.e. in 'saiserver' mode.
2. Bring back the link again and verify that the lag interface is back to normal. [LG] how do you verify the LAG status? Are you planning to run traffic test at least on few routes via this LAG and expect them all the pass?
  - On cleanup PTF test will call saithrift to UP the port.
3. Shutdown one interface on VM and verify lag on both end is down.
  [**workitem**] Ansible will need to perform this, then call LAGTest, and pass a information to it indicating 'VM port_i is down' [LG] same as above regarding validation
4. Bring back the link on VM and verify that the lag interface is back to normal.
  - [**workitem**] Ansible will need to perform this, then call LAGTest, and pass a information to it indicating 'VM port_i is up' [LG] same as above regarding validation

### Test case \#3 - LACP verification
#### Test objective
Verify LACP packet slow/fast modes.

In Fast mode, the rate of LACP packets should be 1 packet/second.
In Slow mode, the rate is - 1 packet/30 seconds.

#### Test configurations 
[**workitem**][**clarify**]
Should modify LACP rate by pushing teamcynd json and setting fast_rate = true/false?
Or should use saithrift to make SAI calls on DUT and change the rate?

[LG] this test plan is not clear. IMO the requirements suggested we validate only that packets are received in the rate they are configured, so no configuration change is required. If this is not the case any more then we need to verify each of the configuration and make sure configuration is returned to the testbed rate definition

####Test description

**Validate LACP packets incoming to the DUT** [LG] do you want to validate the behavior of teamd? if so, how the rate configuration is relevant to this one? What kind of packet do you plan to send to DUT to trigger it and what is the expectation?

-  Set LACP mode to slow.
-  Send LACP packets to DUT. 
-  Configure DUT to trap LACP packets to CPU.
-  PTF test sends LACP packets to DUT.
-  On the switch packets are trapped to CPU, captured by ptf_nn and forwarded back to the PTF host.
-  PTF host will count the timing and amount of packets.

**Validate LACP packet sent by DUT**

After temsyncd is configured with json file, the DUT will start emitting LACP packets according to fast_rate setting.
LACP packet will be received PTF test which will measure the timing of each LACP packet received from the DUT and validate that time interval corresponds to fast_rate.
[LG] Could it be that teamd does not send the packets exactly on the same time? what is the time diff assumes to be legal in the test?

## Open Questions
### Port speeds
In general we need to test LAG with 40G/50G/100G speeds.
Port speed will be set during test bed setup, and will not change.
This means we will have 3 different testbed setups for each port speed.
All ports will have same speed in a given testbed setup.

[LG] having 3 different testbed for that is almost not possible, why not having the port speed as part of the test and rerun the test 3 times on the same testbed?

### Tests affected by LAG testbed setup

### FIB Test
FIB test needs modification to be able to run in LAG test bed setup. [LG] the test should be agnostic to the setup. the test exptect route info so not clear to me why the test need to be changed. Please elaborate.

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
