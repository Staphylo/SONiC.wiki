There will be periodic SONiC Roadmap planning sessions.  These will define the new capabilities to be delivered by the SONiC project in its next release.  It's expected that new feature contributions will be aligned with the roadmap.  

Pull requests for features that are not in the roadmap may not be accepted into the project.  This is to help ensure the project can produce a stable, reliable release and make progress.  

| Release      | Release Date | SAI version | Features Included                  |
|--------------|--------------|-------------|------------------------------------|
| SONiC.201705 | 5/15/2017    | 0.9.4       | BGP                                |
|              |              |             | ECMP                               |
|              |              |             | LAG                                |
|              |              |             | LLDP                               |
|              |              |             | QoS - ECN                          |
|              |              |             | QoS - RDMA                         |
|              |              |             | Priority Flow Control              |
|              |              |             | WRED                               |
|              |              |             | COS                                |
|              |              |             | SNMP                               |
|              |              |             | Syslog                             |
|              |              |             | Sysdump                            |
|              |              |             | NTP                                |
|              |              |             | COPP                               |
|              |              |             | DHCP Relay Agent                   |
|              |              |             | SONiC to SONiC upgrade             |
|              |              |             | Multiple Images support            |
|              |              |             | One Image                          |
| SONiC.201709 | 9/15/2017    | 0.9.4       | VLAN                               |
|              |              |             | ACL permit/deny                    |
|              |              |             | IPv6                               |
|              |              |             | Tunnel Decap                       |
|              |              |             | Mirroring                          |
|              |              |             | Post Speed Setting                 |
|              |              |             | BGP Graceful restart helper        |
|              |              |             | BGP MP                             |
|SONiC.201712  | 12/15/2017   | 1.0         | Fast Reload                        |
|              |              |             | SONiC Support SAI 1.0              |
|              |              |             | TACACS+                            |
|              |              |             | LACP Fallback                      |
|              |              |             | MTU Setting                        |
|              |              |             | Vlan Trunk                         |
|              |              |             | Static Port breakout<sup>1<sup>    |
|              |              |             | Dynamic ACL Upgrade                |
|              |              |             | SWSS Unit Test Framework           |
|              |              |             | CobfigDB framework                 |
| SONiC.201803 | 03/15/18     | 1.2         |                                    |
|              |              |             | [Critical Resource Monitoring](https://github.com/Azure/SONiC/wiki/Critical-Resource-Monitoring-High-Level-Design)       |
|              |              |             | MAC Aging                          |
|              |              |             | [IPv6 ACL](https://github.com/Azure/SONiC/blob/gh-pages/doc/ACL-enhancements-on-SONIC.docx) |
|              |              |             | [BGP/Neighbor-down fib-accelerate](https://github.com/Azure/SONiC/blob/gh-pages/doc/sonic-ecmp-acceleration.docx)   |
|              |              |             | [PFC WD](https://github.com/Azure/SONiC/wiki/PFC-Watchdog-Design)                             |
| SONiC.201807 | 07/30/18     | 1.3         |                   |
|              |              |             | [gRPC](https://github.com/Azure/SONiC/pull/207)|
|              |              |             | [Dtel support](https://github.com/Azure/SONiC/pull/182)|
|              |              |             | SONiC Architecture and User Manual (Documentation)| 
|              |              |             | [Sensor transceiver monitoring](https://github.com/Azure/SONiC/pull/202)|
|              |              |             |LLDP extended MIB: lldpremtable, lldplocporttable, lldpremmanaddrtable, lldplocmanaddrtable, lldplocporttable, lldpLocalSystemData|
| SONiC.201811 | 11/30/18     | 1.3         |                                    |
|              |              |             | [Debian Kernel Upgrade to 4.9](https://github.com/Azure/SONiC/wiki/Upgrading-SONiC-kernel-to-3.16.0‐5-or-later-versions)       |
|              |              |             | [Warm Reboot](https://github.com/Azure/SONiC/pull/187) |
|              |              |             | [Incremental Config (IP, LAG, Port shut/unshut)](https://github.com/Azure/SONiC/blob/7ae7106fd3106cfc9a6a60a81d3b8f5ebd9ebab5/doc/Incremental%20IP%20LAG%20Update.md)|
|              |              |             | [Asymmetric PFC](https://github.com/Azure/SONiC/wiki/Asymmetric-PFC-High-Level-Design)|
|              |              |             | [PFC Watermark](https://github.com/Azure/SONiC/blob/master/doc/watermarks_HLD.md) |
|              |              |             | [Routing Stack Graceful Restart](https://github.com/Azure/SONiC/blob/dcac72377f23521a394694214678ea4450f6f70a/doc/routing-warm-reboot/Routing_Warm_Reboot.md)|
|              |              |             | [Basic VRF and L3 VXLAN](https://github.com/Azure/SONiC/blob/master/doc/vxlan/Vxlan_hld.md)             |
| SONiC.201903 | 03/30/2019   |   TBD       |                                   |
|              |              |             | FRR as default routing stack      |
|              |              |             | Upgrade each docker to stretch version   |
|              |              |             | Upgrade docker engine to 18.09     |
|              |              |             | Everflow enhancement               |
|              |              |             | RDMA CLI enhancement               |
|              |              |             | Virtual path for streaming telemetry|
|              |              |             | BGP-EVPN support (type 5)  |
|              |              |             | Transceiver parameter tuning |
|              |              |             | Port and Vlan configuration and validation|
|              |              |             | BGP-EVPN support (type 5)  |
|              |              |             | Performance enhancement on Redis DB |
|              |              |             | Egress ACL bug fix and ACL CLI enhancement|
|              |              |             | [L3 RIF counter support](https://github.com/Azure/SONiC/pull/310 )  |
|              |              |             | [PMon Refactoring] (https://github.com/Azure/SONiC/tree/master/doc/pmon )|
|              |              |             | Management VRF (TBD)|
| Backlog      |              |             |                                    |
|              |              |             | [CLI framework](https://github.com/Azure/SONiC/pull/205)|
|              |              |             | Port breakout (more platform support) |                                
|              |              |             | FRR                                |
|              |              |             | IPv6 Link Local                    |
| Call for Contribution|      |             |                                    |
|              |              |             | sFlow (Taken)                      |
|              |              |             | VRF (Taken)                        |
|              |              |             | L3 MLAG (Taken)                    |
|              |              |             | EVPN                               |



**NOTE**
1. Not available on Broadcom platform