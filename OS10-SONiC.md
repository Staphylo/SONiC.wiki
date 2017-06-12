SONiC is available in two different versions — ACS-SONiC and OS10-SONiC. While both versions differ under the hood in architecture — switch state services (Microsoft) and network adaptation services (Dell EMC OS10) — they both share a common goal in providing the community with a reliable, scalable, robust, and open source networking operating system. Both versions are supported by the community.

## ACS-SONiC
_MSFT insert description here_

_MSFT insert architecture drawing here_

_insert link to ACS-SONiC page_

## OS10-SONiC
SONiC currently offers two ASIC switch control software components. OS10-SONiC offers a new object model schema, along with platform abstraction services (PAS), and network adapatation services (NAS). The PAS interacts with the hardware components of the switch (power, fan trays, and LEDs), and the NAS provides APIs to program the NPU/ASIC which support SAI standard ASIC SDKs.

The NAS has a number of models for VLAN, LAG, ACL, port management, hashing, and switch attributes. These models are exposed through the NAS — the NAS uses the network device interface (NDI) to communicate directly with the ASIC.