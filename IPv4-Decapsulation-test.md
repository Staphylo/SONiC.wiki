#SONiC Test Plan

**Related documents**

N/A

##Overview

This test case is aimed at testing the DUTs ability to do de-capsulation of IP encapsulated packets, and verify that each decapsulated packet is with the right properties in each field, and forward with the corresponding underlay destination IP to the correct route.
The test assumes all routes and decapsulation are set prior by to test, so no configuration is required to be done by the test itself, and the test will correspond only to the right IPs that is configured in the test.

The validation to the routes and the decapsulation is done by sending packets with the corresponding IPs both, in the overlay and underlay. If the test fails, it is the test responsibility to provide all the debug information which can be retrieved in order to shade more light to the failure for offline debug as much as possible.

###Scope
---------
The scope if this test plan is only the PTF test. 

###Scale / Performance
-------------------
The Setup will be configured to have IPv4 routes and decapsulation commands



###Related **DUT** CLI commands
----------------------------
No CLI commands will be needed for this test.

###Related DUT configuration files
-----------------------------------
No DUT configuration test files are needed on the test switch.

###Related SAI APIs
----------------
The test is targeting a running SONIC system with fully functioning configuration.
The purpose of the test is not to test specific SAI API, but functional testing of routes, making sure that routes pre-configured on SONIC start-up function properly. 

##Test structure 
===============

###Setup configuration
-------------------
The setup tests assume to have single SONiC (DUT) connected to a switch connected to a server running 32 Arista VMs. 

There will be 32 BGP peers connected to the switch. Each peer will have 2 BGP sessions open with the switch: single IPV4 connection and single IPV6 connection. The peers will advertise routes that switch needs to become aware of.

PTF host needs to be connected to a port through which it will send packets to the switch and needs to have a connection via ports through which the switch will send forward received packet back to the host for validation.

###Configuration scripts
---------------------
The peers and SONIC (DUT) will be deployed by an Ansible script. As part of the deployment, the script will generate the routes and decapsulation commands.


Test cases
----------

The test assumes there is a mechanism to validate logs on the DUT where we should be able to analyze /var/log/syslog for error and warning messages related to the current test. 
In case such messages are detected, the test is considered failed.

The test should have standardized summary section in the following format:

*TEST SUMMARY:*

*TEST*: OK/FAIL

*LOGS*: OK/FAIL


### Test case \#1

Test objective

The objective is to validate that each route has been added to the switch and is functioning properly.

Test description

1. From the PTF docker, craft a double encapsulated IP packet as follows:
* `outer IP header [S:2.2.2.0,D:1.1.1.1]`
* `inner IP header [S:1.1.1.1,D:2.2.2.0]`
* `ECN and DSCP will be randomized, for the overlay and the underlay.`

2.When the double encapsulated packet arrives at the Sonic it gets de-capsulated by the tunnel interface.
As a results the de-capsulated packet gets routed back to the interface where it came from. Confirm this on the capture on the PTF. Verify the ECN 2-bits in the de-capsulated packet is the same as the outer packet sent out. Verify the DSCP 6-bits in the de-capsulated packet is the same as the outer packet DSCP. Verify the TTL in the de-capsulated packet is the same as the previous inner header or minus - 1.

3. Verify the Sonic does not see the encapsulated packet. the IP-in-IP packet should not go to CPU, the packet should not be seen on the DUT.

4.Repeat steps 1 through 4 with another IP encapsulated packet, like this:
* `outer IP header [S:2.2.2.0,D:3.3.3.3]`
* `inner IP header [S:3.3.3.3,D:2.2.2.0]`
* `ECN and DSCP will be randomized, for the overlay and the underlay.`

5.Confirm that the packet that comes back to PTF Docker decapsulated.

6.Repeat steps 1 through 3 with a triple IP encapsulated packet, like this:
* `outer IP header [S:2.2.2.0,D:1.1.1.1]`
* `inner IP header [S:1.1.1.1,D:2.2.2.0]`
* `inner IP header [S:4.4.4.4,D:4.4.4.3]`
* `ECN and DSCP will be randomized, for the overlay and the underlay.`

7.Confirm that the packet that comes back to the traffic generator still has the following two IP headers:
i. `inner IP header [S:1.1.1.1,D:2.2.2.0]`
ii. `inner IP header [S:4.4.4.4,D:4.4.4.3]`