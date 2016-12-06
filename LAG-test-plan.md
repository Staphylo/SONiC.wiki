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
The purpose of the test is not to test specific SAI API, but functional testing of routes, making sure that routes pre-configured on SONIC start-up function properly. 

### D.U.T Requirement
--------------------


##Test structure 
===============

###Setup configuration
-------------------
8 lags per switch from the DUT to 8 EOS devices. Each of the lag contains 2 members and the min-links is set to 2.
Each of the LAGs will need to be configured using the JSON input file, passed to swssconfig tool.

BGP sessions: 16 front panel ports north bound towards spine devices, 16 front panel ports combine each two to have 8 lags south bound towards TORs.

All TORs advertise 6 routes and all spine routers advertise 6402 routes. It is similar to the test environment set up for leaf devices without lags.


#### Ansible infrastructure to test bed

sonic-mgmt uses minigraph files to described VM set and the DUT switch.
We will need to create a new minigraph file, describing VMs and the switch, with LAGs.
The switch file will be named switch_lag.yml, and located at https://github.com/Azure/sonic-mgmt/blob/master/ansible/minigraph.


##### Minigraph file


###### Switch related minigraph data

New file will contain correct description of LAGs, placed in PortChannelInterfaces section.
This information will be consumed by teamd.j2 template introduced inhttps://github.com/Azure/sonic-mgmt/pull/23/files (port_channel variable).


###### VM set related minigraph data

TODO - details.

###### BGP related minigraph data

TODO - details.


##### Setup of DUT switch


##### J2 template to generate LAG configuration on SONIC

We will have a j2 script will generate JSON content to define the LAG structure for DUT.
File will be invoked by an ansible playbook during test setup.

Generated JSON file File will be placed by the ansible on DUT and will be consumed by swssconfig on SONIC startup.
The content will be written into Redis DB on running SONIC DUT system and consumed by orchagent.

The file will describe the 8 LAGs, each containing 2 ports.
min-link will be set == 2, which means if 1 or both of ports become nonoperational - the whole LAG will be non-operational as well.
TODO - file details

##### Ansible file to generate LAG configuration on SONIC


There will be ansible file (new or modified existing - tbd.) which will invoke the J2 file, obtain JSON LAG configuration,
place it on the DUT switch.

TODO - file details

##### Setup of VMs
-------------------

VMs need to have LAGs setup on them.
TODO - details.

#### Ansible infrastructure to configure BGP sessions


TODO - details.


### Configuration scripts
---------------------

#PTF Test
---------------------


## Input files for PTF test
--------------------------

PTF test will be provided with a text input file, which describes the LAG setup on the switch.
This data will be used by PTF test to have knowledge of LAGs and perform proper validations.
File will be named lag_info.txt

Additionally PTF test will be provided with route_info.txt file which contains information about all BGP routes.
The information will contain following:
1. IP4/IP6 prefix
2. List of port indices which are ECMP group members for given route.

##Test cases
----------

The test assumes there is a mechanism to validate logs on the DUT where we should be able to analyze /var/log/syslog for error and warning messages related to the current test. 
In case such messages are detected, the test is considered failed.


### Test case \#1

#### Test objective
Verify traffic between legs evenly distributed.
PTF host will send packets according to the route_info.txt.
PTF test will verify (using lag_info.txt) that packet came from expected LAG member ports.
Also it'll count packets from each LAG member port individually and then compare for even distribution.
Comparison will be done to have counters differ not more than (TBD)% range for all LAG member ports.


#### Test configurations 
#### Test description


### Test case \#2
#### Test objective

Verify min-link functionality.

#### Test configurations 
TODO - Admin down interface on DUT - using swssconfig or have PTF test call saithrift?
TODO - VM port shutdown. Should be done using cisco command
  - cisco command details, for both shutdown/up.
  - how to invoke the command from PTF test? is ssh possible from PTF host to the VMs?

####Test description
1. Admin down one interface on DUT switch and verify that on both end the lag interface is down.
2. Bring back the link again and verify that the lag interface is back to normal.
3. Shutdown one interface on VM and verify lag on both end is down.
4. Bring back the link again and verify that the lag interface is back to normal.


### Test case \#3
#### Test objective
Verify LACP packet slow/fast modes.

#### Test configurations 
TODO - 
Should modify LACP rate by pushing swssconfig json and setting fast_rate = true/false?
Or should use saithrift to make SAI calls on DUT and change the rate?

####Test description
Set LACP mode to slow.
Send LACP packets to DUT.
Configure DUT to trap LACP packets to CPU.
Packets trapped to CPU will be captured by ptf_nn and forwarded back to the PTF host.
PTF host will count the timing and amount of packets.

In Fast mode, the rate of LACP packets should be 1 packet/second.
In Slow mode, the rate is - 1 packet/30 seconds.

## Open Questions
### Port speeds
Are all tests to be re-ran with different port speed settings, i.e. once for 40G, once for 50G, and for 100G?
Or will different LAGs have different speeds setup?

