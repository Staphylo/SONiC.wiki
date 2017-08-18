Following is the list of platforms that support SONiC. Last updated Feb 2017. 

| Switch Vendor  | Switch SKU  | ASIC Vendor       | Swich ASIC        | Port Configuration  | SONiC Image | 
|----------|-------------------|-------------------|-------------------|---------------------|------------------------|
| Arista   | 7050QX-32         | Broadcom          | Trident2          |  32x40G             | [SONiC-Aboot-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-aboot-all/lastSuccessfulBuild/artifact/target/sonic-aboot-broadcom.swi)<sup>2</sup>             |
| Arista   | 7050QX-32S        | Broadcom         | Trident2          |  32x40G             | [SONiC-Aboot-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-aboot-all/lastSuccessfulBuild/artifact/target/sonic-aboot-broadcom.swi)             |
| Arista   | 7060CX-32S        | Broadcom         | Tomahawk          |  32x100G            | [SONiC-Aboot-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-aboot-all/lastSuccessfulBuild/artifact/target/sonic-aboot-broadcom.swi)             |
| Barefoot | Wedge 100BF-65X   | Barefoot         | Tofino-T10-064Q   | 65x100G        | |
| Barefoot | Wedge 100BF-32X   | Barefoot         | Tofino-T10-032D   | 32x100G        | |
| Barefoot | SONiC-P4          | Barefoot         | P4 Emulated       | Configurable        | [SONiC-P4](https://sonic-jenkins.westus.cloudapp.azure.com/job/p4/job/buildimage-p4-all/)
| Centec   | E582-48x6q        | Centec           |Goldengate          | 6x40G + 48x10G     | [SONiC-ONIE-Centec](https://sonic-jenkins.westus.cloudapp.azure.com/job/centec/job/buildimage-centec-all/lastSuccessfulBuild/artifact/target/sonic-centec.bin)
| Dell     | S6000-ON<sup>3</sup>  | Broadcom          | Trident2          |  32x40G             | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)      |
| Dell     | S6100-ON<sup>3</sup>  | Broadcom          | Tomahawk          |  64x40G <sup>1</sup>| [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)             |
| Dell     | Z9100-ON<sup>3</sup>  | Broadcom          | Tomahawk          |  32x100G            | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)             |
| Edge-core| AS7512-32X        | Cavium            | XPliant CNX880**  |  32X100G            | [SONiC-ONIE-Cavium](https://sonic-jenkins.westus.cloudapp.azure.com/job/cavium/job/buildimage-cavm-all/lastSuccessfulBuild/artifact/target/sonic-cavium.bin)             |
| Embedway | ES6428A-X48Q2H4   | Centec            | Goldengate        | 4x100G + 2x40G + 48x10G | [SONiC-ONIE-Centec](https://sonic-jenkins.westus.cloudapp.azure.com/job/centec/job/buildimage-centec-all/lastSuccessfulBuild/artifact/target/sonic-centec.bin)
|Facebook  | Wedge 100-32X     | Broadcom          | Tomahawk          |  32x100G            | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)              |
| Ingrasys | S9100-32X         | Broadcom          | Tomahawk          |  32x100G            | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)             |
| Ingrasys | S8900-54XC         | Broadcom          | Tomahawk          |  48x25G+6x100G     | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)             |
| Ingrasys | S8900-64XC         | Broadcom          | Tomahawk          |  48x25G+16x100G     | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)             |
| Inventec | D7032-32X<sup>5</sup>        | Broadcom          | Tomahawk          |  32x100G            | [SONiC-ONIE-Broadcom](https://sonic-jenkins.westus.cloudapp.azure.com/job/broadcom/job/buildimage-brcm-all/lastSuccessfulBuild/artifact/target/sonic-broadcom.bin)  
| Inventec | D7054<sup>5</sup>        | Broadcom          | Tomahawk          |  48x25G-6x100G            |
| Marvell  | RD-BC3-4825G6CG-A<sup>4</sup> | Marvell           | Prestera 98CX84xx |  6x100G+48x25G      |            |
| Marvell  | RD-ARM-48XG6CG-A<sup>4</sup>  | Marvell           | Prestera 98EX54xx |  6x100G+48x10G      |            |
| Mellanox | SN2700            | Mellanox          | Spectrum          |  32x100G            |  [SONiC-ONIE-Mellanox](https://sonic-jenkins.westus.cloudapp.azure.com/job/mellanox/job/buildimage-mlnx-all/lastSuccessfulBuild/artifact/target/sonic-mellanox.bin)            |


Note:

 1. Dell S6100-ON is a modular switch that has different port configurations. Currently only the 64x40G port configuration is supported.
 2. Arista devices use the Aboot boot loader instead of ONIE. It is normally pre-installed. To learn more about Aboot, please refer to their documentation [here](https://www.arista.com/en/um-eos-4180f/eos-section-6-1-boot-loader--aboot).  
 3. ONIE images are normally pre-installed. For DELL switches, you can find their ONIE images and instructions on Dell's website, [S6000-ON](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=H8TWD&fileId=3477666073&osCode=NAA&productCode=force10-s6000-on&languageCode=en&categoryId=SM), [S6100-ON](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=XP77D&fileId=3538637982&osCode=NAA&productCode=networking-s6100-on&languageCode=en&categoryId=OS), [Z9100-ON](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=4T5CJ&fileId=3500562904&osCode=NAA&productCode=networking-z9100&languageCode=en&categoryId=OS).
 4. Please contact Marvell for details of the SKU information.
 5. Please contact Inventec support at swsp@inventec.com for support and SKU information.