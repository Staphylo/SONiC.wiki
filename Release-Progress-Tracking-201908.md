We track the progress of 201908 release in detail here. 

| Feature      | HLD Review Date | Code PR ETA and Links  |Contributor   |Code Review Owner| PR Link|
|--------------|-----------------|------------------------|--------------|-----------------|--------|
|[ZTP](https://github.com/Azure/SONiC/blob/master/doc/ztp/ztp.md) | 4/17/19         |9/3/19 |Broadcom|Dell|[3227](https://github.com/Azure/sonic-buildimage/pull/3227) [3298](https://github.com/Azure/sonic-buildimage/pull/3298)  [1000](https://github.com/Azure/sonic-swss/pull/1000) [3299](https://github.com/Azure/sonic-buildimage/pull/3299) [12](https://github.com/Azure/sonic-ztp/pull/12) [599](https://github.com/Azure/sonic-utilities/pull/599)|
|[BFD SW 100ms interval from FRR](https://github.com/Azure/SONiC/pull/383)|5/21/19|8/26/19|Broadcom|Mellanox|https://github.com/Azure/sonic-buildimage/pull/3385 |
|[NAT](https://github.com/Azure/SONiC/pull/390)|6/4/19|9/28/19|Broadcom|Mellanox|https://github.com/Azure/sonic-buildimage/pull/3494; https://github.com/Azure/sonic-swss/pull/1059; https://github.com/Azure/sonic-utilities/pull/645; https://github.com/Azure/sonic-linux-kernel/pull/100; https://github.com/Azure/sonic-swss-common/pull/304; https://github.com/Azure/sonic-sairedis/pull/519|
|[STP/PVST](https://github.com/Azure/SONiC/pull/386)|6/4/19|9/17/19|Broadcom||https://github.com/Azure/sonic-stp/pull/19; https://github.com/Azure/sonic-swss-common/pull/305; https://github.com/Azure/sonic-swss/pull/1058; https://github.com/Azure/sonic-utilities/pull/648; https://github.com/Azure/sonic-buildimage/pull/3463|
|[Mgmt VRF](https://github.com/Azure/sonic-utilities/pull/463/commits/d6d14929ef1f1d27f92e4bb5db30fba8b39dcfd4)|Done|In Review|Dell|Broadcom| 
|[Multi-DB optimization](https://github.com/Azure/SONiC/blob/ed69d427dcf358299b2c1b812e59a1e26a4ef4a5/doc/database/multi_database_instances.md) |Done| In Review|Alibaba|Broadcom, LinkedIn|
|[sFlow](https://github.com/Azure/SONiC/pull/389) |6/11/19|TBD|Dell|Broadcom,Mellanox|https://github.com/Azure/sonic-linux-kernel/pull/94; https://github.com/Azure/sonic-swss-common/pull/299; https://github.com/Azure/sonic-sairedis/pull/498; https://github.com/Azure/sonic-swss/pull/1012; https://github.com/Azure/sonic-swss/pull/1011; https://github.com/Azure/sonic-buildimage/pull/3251; https://github.com/Azure/sonic-utilities/pull/592|
|[Error handling enhancements](https://github.com/Azure/SONiC/pull/391)|9/8/19|On Hold|Broadcom|Alibaba||
|[L2 functional and performance enhancements](https://github.com/Azure/SONiC/pull/379) |5/21/19|9/07/19|Broadcom|Alibaba, Aviz|https://github.com/Azure/sonic-swss/pull/885; https://github.com/Azure/sonic-sairedis/pull/510; https://github.com/Azure/sonic-swss-common/pull/303; https://github.com/Azure/sonic-utilities/pull/529|
|[L3 perf enhancement](https://github.com/Azure/SONiC/pull/399)|7/2/19|9/8/19|Broadcom|Alibaba, LinkedIn|https://github.com/Azure/sonic-swss/pull/1048|
|[VRF](https://github.com/Azure/SONiC/pull/392)|6/25|ETA: 9/14/19|Nephos/Broadcom | Dell, Mellanox, Tencent||
|Platform test |Done|6/30/19|Mellanox|Dell|https://github.com/Azure/sonic-mgmt/pull/915; https://github.com/Azure/sonic-mgmt/pull/980; https://github.com/Azure/sonic-mgmt/pull/1079| 
|[SSD diagnostic tolling](https://github.com/Azure/SONiC/pull/378)|Done|7/30/19|Mellanox|Broadcom, Dell|https://github.com/Azure/sonic-utilities/pull/587; https://github.com/Azure/sonic-buildimage/pull/47; https://github.com/Azure/sonic-buildimage/pull/3218|   
|[Management Framework](https://github.com/Azure/SONiC/pull/436) |8/13/19|9/19/19|Broadcom/Dell|Alibaba, Microsoft, Aviz|https://github.com/Azure/sonic-mgmt-framework/pull/18; https://github.com/Azure/sonic-telemetry/pull/23; https://github.com/Azure/sonic-buildimage/pull/3488; https://github.com/Azure/sonic-utilities/pull/659|
|[Platform Driver Development Framework](https://github.com/Azure/SONiC/pull/406)|7/9/19|8/27/19|Broadcom|Dell|https://github.com/Azure/sonic-buildimage/pull/3387; https://github.com/Azure/sonic-platform-common/pull/57; https://github.com/Azure/sonic-utilities/pull/624|
| Build Improvements      |N/A|8/6/19|Broadcom|Dell|https://github.com/Azure/sonic-buildimage/pull/3292 |
|[Dynamic Break Out](https://github.com/Azure/SONiC/pull/450)|July |TBD|Linkedin|Mellanox, Dell, Aviz|
|[Sub-port support](https://github.com/Azure/SONiC/pull/420)|End of July | TBD| Microsoft |Alibaba,Mellanox, Dell|
|[Threshold(BST)](https://github.com/Azure/SONiC/pull/429)|7/30|ETA: 9/23/19|Broadcom|Dell|https://github.com/Azure/sonic-buildimage/pull/3501; https://github.com/Azure/sonic-tam/pull/12; https://github.com/Azure/sonic-swss/pull/1067; https://github.com/Azure/sonic-utilities/pull/665; https://github.com/Azure/sonic-swss-common/pull/310|
|[Inband Flow Analyzer](https://github.com/Azure/SONiC/pull/427)|7/30|On Hold|Broadcom|Dell||
|[Debug Framework](https://github.com/Azure/SONiC/pull/398)|7/23|8/23/19|Broadcom|Dell| https://github.com/Azure/sonic-swss-common/pull/300; https://github.com/Azure/sonic-utilities/pull/618 |
|[Platform Development Environment](https://github.com/Azure/SONiC/pull/407)|7/9|9/4/19|Broadcom|Dell|https://github.com/Azure/sonic-buildimage/pull/3408; https://github.com/Azure/sonic-platform-pdk-pde/pull/27|
|[Build time improvements](https://github.com/Azure/SONiC/pull/419)|7/16/19|7/30/19|Mellanox||
|ONIE FW tools|7/2/19|7/30/19|Mellanox||
|[Egress mirroring and ACL action support check via SAI](https://github.com/Azure/SONiC/pull/411)|7/16/19|7/30/19|Mellanox|||
|Egress mirroring support||8/30/19|Mellanox|||
|[Configurable drop counters](https://github.com/Azure/SONiC/pull/434)|9/3|10/1/19|Microsoft|Aviz|https://github.com/Azure/sonic-swss/pull/1075;https://github.com/Azure/sonic-swss-common/pull/308;https://github.com/Azure/sonic-sairedis/pull/520|
|Core File Manager|10/15/19|9/13/19|Broadcom||https://github.com/Azure/sonic-buildimage/pull/3447; https://github.com/Azure/sonic-utilities/pull/643; https://github.com/Azure/sonic-buildimage/pull/3499; https://github.com/Azure/sonic-utilities/pull/663| 
