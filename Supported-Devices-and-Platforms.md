Following is the list of platforms that support SONiC. Last updated Feb 2017. 

| Switch Vendor  | Switch SKU  | ASIC Vendor       | Swich ASIC        | Port Configuration  | Download Image
|----------|-------------------|-------------------|-------------------|---------------------|-------------------------|
| Arista   | 7050QX-32         | Broadcom<sup>2</sup>          | Trident2          |  32x40G             |              |
| Arista   | 7050QX-32S        | Broadcom<sup>2</sup>          | Trident2          |  32x40G             |              |
| Arista   | 7060CX-32S        | Broadcom<sup>2</sup>          | Tomahawk          |  32x100G            |              |
| Barefoot | SONiC-P4          | Barefoot                      | P4 Emulated       | Configurable        | [SONiC-P4](https://sonic-jenkins.westus.cloudapp.azure.com/job/p4/job/buildimage-p4-all/)
| Dell     | S6000-ON          | Broadcom<sup>3</sup>          | Trident2          |  32x40G             |[ONIE](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=H8TWD&fileId=3477666073&osCode=NAA&productCode=force10-s6000-on&languageCode=en&categoryId=SM)              |
| Dell     | S6100-ON          | Broadcom<sup>3</sup>          | Tomahawk          |  64x40G <sup>1</sup>| [ONIE](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=XP77D&fileId=3538637982&osCode=NAA&productCode=networking-s6100-on&languageCode=en&categoryId=OS)             |
| Dell     | Z9100-ON          | Broadcom<sup>3</sup>          | Tomahawk          |  32x100G            | [ONIE](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=4T5CJ&fileId=3500562904&osCode=NAA&productCode=networking-z9100&languageCode=en&categoryId=OS)             |
| Ingrasys | S9100-32X         | Broadcom<sup>3</sup>          | Tomahawk          |  32x100G            |              |
| Edge-core| AS7512-32X        | Cavium<sup>4</sup>            | XPliant CNX880**  |  32X100G            |              |
| Edge-core  | RD-BC3-4825G6CG-A | Marvell<sup>5</sup>         | Prestera 98CX84xx |  6x100G+48x25G      |            |
| Edge-core  | RD-ARM-48XG6CG-A  | Marvell<sup>5</sup>         | Prestera 98EX54xx |  6x100G+48x10G      |            |
| Mellanox | SN2700            | Mellanox<sup>6</sup>          | Spectrum          |  32x100G            |              |


    Note:
      1. Dell S6100-ON is a modular switch that has different port configurations. 
         Current only 64x40G port configuration is supported.
     2. Arista devices uses Aboot instead of ONIE as boot loader. It is normally pre-installed. To learn more about Aboot, please refer to their documentation [here](https://www.arista.com/en/um-eos-4180f/eos-section-6-1-boot-loader--aboot)  
     3. ONIE image are normally pre-installed. But you may want to update to the latest ONIE image on Dell's website. 
     