## NOTE: This page is currently under development; contents subject to change

## Description/Scope

SONiC is designed to be portable to a variety of network devices. Among devices, the majority of platform-dependent code involves controlling the ASIC, which SONiC handles via the [Switch Abstraction Interface (SAI)](https://github.com/opencomputeproject/SAI).
However, many devices share the same ASIC platform, and only differ in other device-specific hardware components which may require custom device drivers and/or configuration files which are loaded when the system is initialized.
This guide describes requirements and general guidelines to follow when porting SONiC to a new device *that contains a supported ASIC platform*. Therefore, the remainder of this document assumes the device you are porting for contains an ASIC platform that SONiC currently supports.


## Introduction

As mentioned above, to port SONiC to a new device, you will need to provide device-specific configuration files and optionally, any device-specific hardware drivers necessary to initialize your device properly.
All device-specific changes will be made in the [sonic-buildimage](https://github.com/Azure/sonic-buildimage) repository.


## Platform Drivers

If the device you're porting requires custom device drivers in order to configure sysfs for device specific components, these modules should be placed in the appropriate directory under the `platform/` directory [here](https://github.com/Azure/sonic-buildimage/tree/master/platform).
Device drivers added to SONiC must abide by the following rules:

1. Drivers must **not** require a reboot after installation
1. Drivers must support both initialization **and** deinitialization (required to allow for updating drivers on a running system in the future)


## Device-Specific Files

All files that contain configuration or diagnostic information that are specific to a particular platform or hardware SKU reside under the `device/` subdirectory [here](https://github.com/Azure/sonic-buildimage/tree/master/device). The heierarchy of which is described in the following section.

### Device-Specific File Directory Structure

Some devices share the majority of the same hardware and only differ in the number/type of front panel ports (due to breakout configurations, etc.).
While the front panel port configurations of these devices may differ, they still share common hardware like fans, sensors and system EEPROMs. The SONiC directory heierarchy for device-specific files is designed to reduce the need for duplicate files by reflecting this as follows:

- The `device/` directory contains one subdirectory per switch vendor, named `<VENDOR_NAME>/` (e.g., `dell`, `mellanox`).
  - Each `<VENDOR_NAME>/` directory contains one subdirectory per unique ONIE platform string, named `<ONIE_PLATFORM_STRING>/` (e.g., `x86_64-dell_s6000_s1220-r0`, `x86_64-mlnx_msn2700-r0`)
    - Each `<ONIE_PLATFORM_STRING>/` directory contains one subdirectory per unique hardware SKU, named `<HARDWARE_SKU>/` (e.g., `Force10-S6000`, `ACS-MSN2700`)

    ```
    device/
    |-- <VENDOR_NAME>/
    |   |-- <ONIE_PLATFORM_STRING>/
    |   |   |-- <HARDWARE_SKU>/
    |   |   |   |-- port_config.ini
    |   |   |   |-- sai.profile
    |   |   |-- plugins/
    |   |   |   |-- eeprom.py
    |   |   |   |-- sfputil.py
    |   |   |-- fancontrol
    |   |   |-- sensors.conf
    ```

* Files that are specific to a specific platform but are shared among all hardware SKU variations of the same platform as recognized by ONIE should be placed directly under the appropriate `<ONIE_PLATFORM_STRING>/` directory.
* Files that are specific to a specific hardware SKU (port_config.ini, etc.) should be placed under the appropriate `<HARDWARE_SKU>/` directory within the appropriate `<ONIE_PLATFORM_STRING>/` directory.

### Common Device-Specific File Details

- **fancontrol**
  - Configuration file for system fans used by fancontrol daemon.
    NOTE: If you intend to use your own software for fan control, omit this file for your device.
  - Format: Specified in the [fancontrol documentation](https://linux.die.net/man/8/fancontrol)
  - Example:
  
    ```
    INTERVAL=10
    DEVPATH=hwmon2=devices/pci0000:00/0000:00:1f.3/i2c-0/0-002f
    DEVNAME=hwmon2=w83795adg
    FCTEMPS=hwmon2/device/pwm2=hwmon2/device/temp2_input hwmon2/device/pwm1=hwmon2/device/temp2_input
    FCFANS=hwmon2/device/pwm2=hwmon2/device/fan8_input hwmon2/device/pwm2=hwmon2/device/fan7_input hwmon2/device/pwm2=hwmon2/device/fan6_input hwmon2/device/pwm2=hwmon2/device/fan5_input hwmon2/device/pwm1=hwmon2/device/fan4_input hwmon2/device/pwm1=hwmon2/device/fan3_input hwmon2/device/pwm1=hwmon2/device/fan2_input hwmon2/device/pwm1=hwmon2/device/fan1_input
    MINTEMP=hwmon2/device/pwm2=20 hwmon2/device/pwm1=20
    MAXTEMP=hwmon2/device/pwm2=60 hwmon2/device/pwm1=60
    MINSTART=hwmon2/device/pwm2=75 hwmon2/device/pwm1=75
    MINSTOP=hwmon2/device/pwm2=22 hwmon2/device/pwm1=22
    ```

- **sensors.conf**
  - Libsensors configuration file. Used to configure sensor output from sensord daemon.
  - Format: Specified in the [sensors.conf documentation](https://linux.die.net/man/5/sensors.conf)
  - Example:
  
    ```
	# libsensors configuration file
    # --------------------------------------------------
    #
    
    # tmp75-i2c-11-4c has sensors close to Networking ASIC.
    # tmp75-i2c-11-4d has sensors close to NIC.
    # tmp75-i2c-11-4e is an ambient temperature sensor.
    
    chip "tmp75-*"
         set temp1_max 50
         set temp1_max_hyst 25
    
    # emc1403-i2c-10-4d has following temperature sensors:
    # temp1: CPU0 external Temp Sensor
    # temp2: CPU1 external Temp Sensor
    # temp3: CPU Internal DTS (Internal die, max of all die readings)
    
    chip "emc1403-*"
         set temp1_crit 85
         set temp1_max 50
         set temp2_crit 85
         set temp2_max 50
         set temp3_crit 85
         set temp3_max 50
    
    chip "max6620-i2c-*-2a"
         ignore fan3
         ignore fan4
    
    chip "w83627dhg-*"
         label in0 "VCore 1"
         label in1 "VCore 2"
         set in0_min 0
         set in0_max 1.74
         set in1_min 0
         set in1_max 1.74
         ignore fan1
         ignore fan2
         ignore fan3
         ignore fan4
         ignore fan5
         ignore in4
         ignore in5
         ignore in6
         ignore temp1
         ignore temp2
         ignore temp3
         ignore cpu0_vid
         ignore intrusion0
    
    chip "jc42-*"
         set temp1_max 50
         set temp1_crit 85
    
    chip "dni_dps460-*"
         set temp1_max 50
         set temp2_max 50
	 ```

- **port_config.ini**
  - Text file providing a SKU-specific mapping between SONiC port names, ASIC lanes and vendor port aliases.
  - Format: One line per port; Three columns, each separated by whitespace. First column provides SONiC name for port. Second column is a comma-delimited list of the ASIC lanes connected to port. Third column provides vendor's alias for port.
  - Example:
  
    ```
	# name          lanes             alias
    Ethernet0       29,30,31,32       fortyGigE0/0
    Ethernet4       25,26,27,28       fortyGigE0/4
    Ethernet8       37,38,39,40       fortyGigE0/8
    Ethernet12      33,34,35,36       fortyGigE0/12
    Ethernet16      41,42,43,44       fortyGigE0/16
    Ethernet20      45,46,47,48       fortyGigE0/20
    Ethernet24      5,6,7,8           fortyGigE0/24
    Ethernet28      1,2,3,4           fortyGigE0/28
    Ethernet32      9,10,11,12        fortyGigE0/32
    Ethernet36      13,14,15,16       fortyGigE0/36
    Ethernet40      21,22,23,24       fortyGigE0/40
    Ethernet44      17,18,19,20       fortyGigE0/44
    Ethernet48      49,50,51,52       fortyGigE0/48
    Ethernet52      53,54,55,56       fortyGigE0/52
    Ethernet56      61,62,63,64       fortyGigE0/56
    Ethernet60      57,58,59,60       fortyGigE0/60
    Ethernet64      65,66,67,68       fortyGigE0/64
    Ethernet68      69,70,71,72       fortyGigE0/68
    Ethernet72      77,78,79,80       fortyGigE0/72
    Ethernet76      73,74,75,76       fortyGigE0/76
    Ethernet80      105,106,107,108   fortyGigE0/80
    Ethernet84      109,110,111,112   fortyGigE0/84
    Ethernet88      117,118,119,120   fortyGigE0/88
    Ethernet92      113,114,115,116   fortyGigE0/92
    Ethernet96      121,122,123,124   fortyGigE0/96
    Ethernet100     125,126,127,128   fortyGigE0/100
    Ethernet104     85,86,87,88       fortyGigE0/104
    Ethernet108     81,82,83,84       fortyGigE0/108
    Ethernet112     89,90,91,92       fortyGigE0/112
    Ethernet116     93,94,95,96       fortyGigE0/116
    Ethernet120     97,98,99,100      fortyGigE0/120
    Ethernet124     101,102,103,104   fortyGigE0/124
    ```
  
- **sai.profile**
  - Profile for initializing SAI
  - Format:
  - Example:
  
- **plugins/eeprom.py**
  - Python module providing a platform-specific class for retrieving information from the system EEPROM
  - Format: Python module that must implement the class `board`
  - Example:
  
- **plugins/sfputil.py**
  - Python module providing a platform-specific class for retrieving and modifying SFP transceiver-related state, including the ability to reset transceivers, check for presence of a transceiver and configure transceivers for low-power mode
  - Format: Python module that must implement the class `sfputil`
  - Example:
