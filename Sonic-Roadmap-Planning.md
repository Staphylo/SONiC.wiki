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
|              |              |             | [IPv6 ACL](https://github.com/Azure/SONiC/blob/gh-pages/doc/ACL-enhancements-on-SONIC.docx)                           |
|              |              |             | [BGP/Neighbor-down fib-accelerate](https://github.com/Azure/SONiC/blob/gh-pages/doc/sonic-ecmp-acceleration.docx)   |
|              |              |             | [PFC WD](https://github.com/Azure/SONiC/wiki/PFC-Watchdog-Design)                             |
| SONiC.201806 | 06/15/18     | 1.3         |                                    |
|              |              |             | Port Break out base on init config |
|              |              |             | Debian Kernel Upgrade              |
|              |              |             | gRPC                               |
|              |              |             | CLI framework                      |
|              |              |             | Debian Kernel Upgrade              |
|              |              |             | BGP Graceful Restart               |
|              |              |             | Incremental Config (IP, LAG, Port shut/unshut|                                
|              |              |             | TBD                                |
|  Queue       |              |             |                                    |
|              |              |             | Warm Reboot                        |
|              |              |             | FRR                                |
|              |              |             | IPv6 Link Local                    |
| Call for Contribution|      |             |                                    |
|              |              |             | sFlow                              |
|              |              |             | TBD                                |



**NOTE**
1. Not available on Broadcom platform