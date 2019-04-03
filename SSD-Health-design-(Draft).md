## Motivation
Add to SONiC an ability to check storage health state. Basic functionality will be implemented as a CLI command. Optionally pmon daemon could be added for constant disk state monitoring.

## CLI

### Syntax
    show platform ssdhealth [verbose]

### Output example
#### Brief
    admin@sonic-switch: ~$ show platform ssdhealth
    Device Model : InnoDisk Corp. - mSATA 3ME
    Device Health: 72.900%
    admin@sonic-switch: ~$

#### Verbose
    admin@sonic-switch: ~$ show platform ssdhealth verbose
    
    ********************************************************************************************
    * Innodisk iSMART V3.9.41                                                       2018/05/25 *
    ********************************************************************************************
    Model Name: InnoDisk Corp. - mSATA 3ME
    FW Version: S140714
    Serial Number: 20160429AA1134000035
    Health: 72.900%
    Capacity: 29.818199 GB
    P/E Cycle: 3000
    Lifespan : 1576 (Years : 4 Months : 3 Days : 26)
    Write Protect: Disable
    InnoRobust: Enable
    --------------------------------------------------------------------------------------------
    ID    SMART Attributes                            Value           Raw Value
    --------------------------------------------------------------------------------------------
    [09]  Power On Hours                              [18304]         [090200646480470000000000]
    [0C]  Power Cycle Count                           [  130]         [0C0200646482000000000000]
    [AA]  Total Bad Block Count                       [   15]         [AA0300646400000F00000000]
    [AD]  Erase Count Max.                            [  883]         [AD020064642D037303000000]
    [AD]  Erase Count Avg.                            [  813]         [AD020064642D037303000000]
    [C2]  Temperature                                 [    0]         [000000000000000000000000]
    [EB]  Later Bad Block                             [    0]         [EB0200640000000000000000]
    [EB]  Read Block                                  [    0]         [EB0200640000000000000000]
    [EB]  Write Block                                 [    0]         [EB0200640000000000000000]
    [EB]  Erase Block                                 [    0]         [EB0200640000000000000000]
    [EC]  Unstable Power Count                        [    0]         [EC0200646400000000000000]
    admin@sonic-switch: ~$

#### Generic (if not implemented by vendor)
    smartctl 6.6 2016-05-31 r4324 [x86_64-linux-4.9.0-8-2-amd64] (local build)
    Copyright (C) 2002-16, Bruce Allen, Christian Franke, www.smartmontools.org

    === START OF INFORMATION SECTION ===
    Device Model:     InnoDisk Corp. - mSATA 3ME
    Serial Number:    20160404AA140000004B
    Firmware Version: S140714
    User Capacity:    32,017,047,552 bytes [32.0 GB]
    Sector Size:      512 bytes logical/physical
    Rotation Rate:    Solid State Device
    Form Factor:      2.5 inches
    Device is:        Not in smartctl database [for details use: -P showall]
    ATA Version is:   ACS-2 (minor revision not indicated)
    SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 6.0 Gb/s)
    Local Time is:    Mon Mar 25 12:55:21 2019 UTC
    SMART support is: Available - device has SMART capability.
    SMART support is: Enabled
    
    SMART Attributes Data Structure revision number: 16
    Vendor Specific SMART Attributes with Thresholds:
    ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
      1 Raw_Read_Error_Rate     0x0000   000   000   000    Old_age   Offline      -       0
      2 Throughput_Performance  0x0000   000   000   000    Old_age   Offline      -       0
      3 Spin_Up_Time            0x0000   000   000   000    Old_age   Offline      -       0
      5 Reallocated_Sector_Ct   0x0002   100   100   000    Old_age   Always       -       0
      7 Unknown_SSD_Attribute   0x0000   000   000   000    Old_age   Offline      -       0
      8 Unknown_SSD_Attribute   0x0000   000   000   000    Old_age   Offline      -       0
      9 Power_On_Hours          0x0002   100   100   000    Old_age   Always       -       21560
     10 Unknown_SSD_Attribute   0x0000   000   000   000    Old_age   Offline      -       0
     12 Power_Cycle_Count       0x0002   100   100   000    Old_age   Always       -       172
    168 Unknown_Attribute       0x0000   000   000   000    Old_age   Offline      -       0
    169 Unknown_Attribute       0x0000   000   000   000    Old_age   Offline      -       0
    175 Program_Fail_Count_Chip 0x0000   000   000   000    Old_age   Offline      -       0
    192 Power-Off_Retract_Count 0x0000   000   000   000    Old_age   Offline      -       0
      1 Raw_Read_Error_Rate     0x0000   000   000   000    Old_age   Offline      -       2199023255552
    197 Current_Pending_Sector  0x0000   000   000   000    Old_age   Offline      -       0
    240 Unknown_SSD_Attribute   0x0000   000   000   000    Old_age   Offline      -       0
    225 Unknown_SSD_Attribute   0x0000   000   000   000    Old_age   Offline      -       0
    170 Unknown_Attribute       0x0003   100   100   ---    Pre-fail  Always       -       917504
    173 Unknown_Attribute       0x0002   100   100   ---    Old_age   Always       -       106366448
    229 Unknown_Attribute       0x0002   100   100   ---    Old_age   Always       -       88470212370072
    236 Unknown_Attribute       0x0002   100   100   ---    Old_age   Always       -       0
    235 Unknown_Attribute       0x0002   100   000   ---    Old_age   Always       -       0
    176 Erase_Fail_Count_Chip   0x0000   100   000   ---    Old_age   Offline      -       0
    admin@sonic-switch: ~$

## Implementation
### Generic part
#### 'show' utility update
New item under menu `platform` in `show/main.py`  
It will execute "ssdhealth -d /dev/sdX".

#### ssdhealth utility
New utility in `sonic-utilities/scripts/`  
It will import device plugin and print the output returned by API get_disk_stats()

### Vendor specific part
#### ssdutil plugin
Plugin located in `device/vendor/platform/plugins/ssdutil.py`
Vendors can implement ssdutil.py plugin to provide detailed info about the disk installed.
If not implemented, base class will be used.

## Plugin detailed design
### API
* **get\_disk\_smart(**diskdev, verbose**)**
	* Accepts:
		* diskdev:string  - disk device name (e.g. /dev/sda)
		* verbose:boolean - verbose flag
	* Returns:
		* res:string - User readable string (e.g. see output example "Brief", "Verbose" or "Generic")
* **get\_disk\_health(**diskdev**)**
	* Accepts:
		* diskdev:string  - disk device name (e.g. /dev/sda)
	* Returns:
		* res:float - Floating point in range 0-100 representing disk health in percentages.

### Class structure
#### Class SsdBase
Location: sonic-buildimage/src/sonic-platform-common/build/lib/sonic_psu/ssd_base.py  
Pseudo implementation:  

    class SsdBase:
      def get_disk_smart(diskdev, verbose):
        return << "smartctl -a diskdev"
      def get_disk_health(**diskdev**)
        return N or 100;

Base implementation of get_disk_smart() will return the output of disk vendor utilities for known disks and smartctl output for others.  
Base implementation of get_disk_health() will return health value in % for known disks or 100% for others.

#### Class SsdUtil
Location: sonic-buildimage/device/vendor/platform/plugins/ssdutil.py  
Pseudo implementation:  

    class SsdUtil(SsdBase):
      def get_disk_smart(diskdev, verbose):
        return <vendor specific>
      def get_disk_health(**diskdev**)
        return <vendor specific>;

## Utilities and packages
Some packages and utilities (binary, no sources) need to be added to SONiC
#### smartctl
Part of smartmontools package (1.9M)  
PR: [https://github.com/Azure/sonic-buildimage/pull/2703](https://github.com/Azure/sonic-buildimage/pull/2703)

#### iSmart
Utility for InnoDisk Corp. SSDs (<120K)
https://www.innodisk.com/en/iService/utility/iSMART  
Need to be added as binary.

#### SmartCmd
Utility for StorFly and Virtium (2.2M)  

## (Optional) Daemon for monitoring
Daemon in Pmon (ssdmond) which will periodically query disk health (get_disk_health) and raise alarm when value decides  to some critical value.  

## Open questions
1. Devices with several physical disks?
2. Devices with HDD instead of SSD? (show platform diskhealth?)
3. Daemon and monitoring?
4. SNMP needed?
5. Plan to integrate with new platform API (in lieu of ssdutil.py plugin)?
