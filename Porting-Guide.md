## Description/Scope

SONiC is designed to be portable to a variety of network devices. Among devices, the majority of platform-dependent code involves controlling the ASIC, which SONiC handles via the [Switch Abstraction Interface (SAI)](https://github.com/opencomputeproject/SAI).
However, many devices share the same ASIC platform, and only differ in other device-specific hardware components which require custom device drivers and/or configuration files which are loaded when the system is initialized.
This guide describes requirements and general guidelines to follow when porting SONiC to a new device *that contains a supported ASIC platform*. Therefore, the remainder of this document assumes the device you are porting for contains an ASIC platform that SONiC currently supports.


## Introduction

As mentioned above, to port SONiC to a new device, you will need to provide device-specific hardware drivers as well as device-specific configuration files to initialize your device properly. All device-specific changes will be made in the [sonic-buildimage](https://github.com/Azure/sonic-buildimage) repository.


## Platform Drivers

You are required to provide drivers to expose your device-specific hardware via sysfs to allow SONiC to communicate with them. Below is a list of drivers that are required along with their required feature sets.

- QSFP transceivers
  - Read/write from/to EEPROMs
  - Enable/disable low-power mode
  - Reset transceiver
  - Query transceiver module presence
  - Detect interrupt
- Sensors
  - Generate alarms at critical values
- Front panel port status LEDs
  - Control LED state

These modules should be placed in the appropriate directory under the `platform/` directory [here](https://github.com/Azure/sonic-buildimage/tree/master/platform).

SONiC images are compiled by ASIC manufacturer, and as such are designed to be installed on any supported device running that ASIC. Therefore, all platform modules for all devices running that ASIC are compiled into one image. The appropriate platform drivers are installed on the first boot of the device upon detection of the device's SKU.

In your module's .mk makefile you are able to specify which Debian package(s) are built and compiled into the images for which platform (by ONIE platform string). Also note that the same platform driver can be installed on multiple platforms; simply specify each platform in your module's .mk makefile.

Device-specific platform drivers added to SONiC must abide by the following rules:

1. Drivers must be packaged into one or more Debian packages (.deb)
1. All dependencies of the module must be specified in the Debian package, as they will be downloaded and compiled into the SONiC image, *not* at install time
1. Drivers must **not** require a reboot after installation
1. Drivers must support both initialization **and** deinitialization (required to allow for updating drivers on a running system in the future)


## Device-Specific Files

All files that contain configuration or diagnostic information that are specific to a particular platform or hardware SKU reside under the `device/` subdirectory [here](https://github.com/Azure/sonic-buildimage/tree/master/device). The hierarchy of which is described in the following section.

### Device-Specific File Directory Structure

SONiC distinguishes devices by a hierarchy of two levels, _Platform_ and _Hardware SKU_. Some devices share the majority of the same hardware and only differ in, for example, the number/type of front panel ports (due to breakout configurations, etc.). In other words, multiple _hardware SKUs_ can be built on top of the same _platform_. While the front panel port configurations of these devices may differ, they still share common platform hardware like fans, sensors and system EEPROMs. The SONiC directory structure for device-specific files reflects this hierarchy and is designed to reduce the need for duplicate files as follows:

- The `device/` directory contains one subdirectory per switch vendor, named `<VENDOR_NAME>/` (e.g., `dell`, `mellanox`).
  - Each `<VENDOR_NAME>/` directory contains one subdirectory per unique ONIE platform string, named `<ONIE_PLATFORM_STRING>/` (e.g., `x86_64-dell_s6000_s1220-r0`, `x86_64-mlnx_msn2700-r0`) and contains configuration files shared by _all_ hardware SKUs built upon that platform.
    - Each `<ONIE_PLATFORM_STRING>/` directory contains one subdirectory per unique hardware SKU, named `<HARDWARE_SKU>/` (e.g., `Force10-S6000`, `ACS-MSN2700`) and contains configuration files specific to that individual hardware SKU.

 ```
 device/
 |-- <VENDOR_NAME>/
 |   |-- <ONIE_PLATFORM_STRING>/
 |   |   |-- <HARDWARE_SKU>/
 |   |   |   |-- port_config.ini
 |   |   |   |-- sai.profile
 |   |   |-- plugins/
 |   |   |   |-- eeprom.py
 |   |   |   |-- led_control.py
 |   |   |   |-- sfputil.py
 |   |   |-- fancontrol
 |   |   |-- installer.conf
 |   |   |-- led_proc_init.soc
 |   |   |-- sensors.conf
 ```

* Files that are specific to a unique platform as recognized by ONIE but are shared among all hardware SKU variations of said platform should be placed directly under the appropriate `<ONIE_PLATFORM_STRING>/` directory.
* Files that are specific to a unique hardware SKU (port_config.ini, etc.) should be placed under the appropriate `<HARDWARE_SKU>/` directory within the appropriate `<ONIE_PLATFORM_STRING>/` directory. The hardware SKU is determined at boot time via the `<HwSku>` tag in the minigraph file.

### Common Device-Specific File Details

- **fancontrol**
  - Configuration file for system fans used by fancontrol daemon.
    - NOTE: This file is optional. If your device uses an an entirely hardware-based fan control solution or you intend to use your own software for fan control, you can omit this file for your device.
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
  - Testing: Testing is device-specific. You will need to devise a way to test your temperature thresholds and related fan speeds.

--------------------------------------------------------------------------------

- **installer.conf**
  - Configuration file for ONIE installer; allows for configuration of console device, port and speed as well as appending to the kernel command line
  - Requirements:
    - Must configure console port appropriately
  - Format: Key/value pairs in the form `<KEY>=<VALUE>`, one per line
    - `VAR_LOG_SIZE` (unit MB) can change the default VAR LOG SIZE to 100MB.
  - Example:
    ```
    CONSOLE_PORT=0x2f8
    CONSOLE_DEV=1
    CONSOLE_SPEED=9600
    ONIE_PLATFORM_EXTRA_CMDLINE_LINUX="acpi_enforce_resources=lax acpi=noirq"
    VAR_LOG_SIZE=100
    ```
  - Testing: Build and install a SONiC image to confirm the installer was configured as expected.

--------------------------------------------------------------------------------

- **led_proc_init.soc**
  - Initialization file for Broadcom LED microprocessors
    - NOTE: This file is optional. If your platform does not contain Broadcom LED microprocessors, this file may be omitted
  - Example:
    - https://github.com/Azure/sonic-buildimage/blob/master/device/dell/x86_64-dell_s6000_s1220-r0/led_proc_init.soc
  - Testing: Upon system restart, ensure LED microprocessors are initialized properly

--------------------------------------------------------------------------------

- **sensors.conf**
  - Libsensors configuration file. Used to configure sensor output from sensord daemon.
  - Requirements:
    - Provide clear and understandable labels for each sensor
	- Define critical values for each sensor. These can be defined either in this file or in hardware, as long as alarms are generated
  - Format: Specified in the [sensors.conf documentation](https://linux.die.net/man/5/sensors.conf)
  - Example:
    ```
    # libsensors configuration file 
    # ----------------------------------------------
    #   
        
    bus "i2c-2" "SCD SMBus master 0 bus 0"
    bus "i2c-3" "SCD SMBus master 0 bus 1"
    bus "i2c-5" "SCD SMBus master 0 bus 3"
    bus "i2c-6" "SCD SMBus master 0 bus 4"
    bus "i2c-7" "SCD SMBus master 0 bus 5"
    
    chip "k10temp-pci-00c3"
        label temp1 "Cpu temp sensor"
    
    chip "lm73-i2c-3-48"
        label temp1 "Rear Temp Sensor"
        set temp1_max 65 
        #set temp1_max_alarm 75 # read-only
    
    chip "lm86-i2c-2-4c"
        label temp1 "Board Temp Sensor"
        set temp1_max 65 
        set temp1_crit 75
    
        label temp2 "Front-panel Temp Sensor"
        set temp2_max 65
        set temp2_crit 75
        
    chip "pmbus-i2c-3-4e"
        label temp1 "Power Controller Sensor 1"
        set temp1_max 60
        set temp1_crit 70
        
        label temp2 "Power Controller Sensor 2"
        set temp2_max 60
        set temp2_crit 70
    
        ignore curr1
        
    chip "pmbus-i2c-5-58"
        label temp1 "Power Supply 1 Sensor 1"
        set temp1_max 60
        set temp1_crit 70
    
        label temp2 "Power Supply 1 Sensor 2"
        set temp2_max 60
        set temp2_crit 70
    
        ignore temp3
    
        set in1_max 250
        set in1_crit 255
        set power1_max 525
        set power2_max 460
        set power2_crit 462
        set curr1_max 5.28
        set curr1_crit 5.30
        set curr2_max 36
        set curr2_crit 37
        
    chip "pmbus-i2c-6-58"
        label temp1 "Power Supply 2 Sensor 1"
        set temp1_max 60
        set temp1_crit 70
    
        label temp2 "Power Supply 2 Sensor 2"
        set temp2_max 60
        set temp2_crit 70
        
        ignore temp3
    
        set in1_max 250
        set in1_crit 255
        set power1_max 525
        set power2_max 460
        set power2_crit 462
        set curr1_max 5.28
        set curr1_crit 5.30
        set curr2_max 36
        set curr2_crit 37
    ```
  - Testing: Testing is device-specific. You will need to adjust your thresholds and confirm that alarms are generated accordingly.

--------------------------------------------------------------------------------

- **port_config.ini**
  - Text file providing a SKU-specific mapping between SONiC port names, ASIC lanes and vendor port aliases.
  - Format: One line per port; Two or three columns, each separated by whitespace, as described below:
    - Column 1: SONiC port name (required - Naming convention is at your discretion; just note that minigraph files must reference ports by these names)
    - Column 2: Comma-delimited list of the ASIC lanes connected to port (required)
    - Column 3: Vendor's alias for port (optional - this is helpful if converting an active switch from OEM software to SONiC. If the device was previously responding to SNMP queries using vendor port names, adding this alias will allow the device to continue responding to the SNMP queries)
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
  - Testing: TODO

--------------------------------------------------------------------------------
  
- **sai.profile**
  - Profile for initializing SAI
  - Format: Key/value pairs in the form `<KEY>=<VALUE>`, one per line
  - NOTE: Platforms based on Broadcom ASICs require a specific **config.bcm** file which is specified in the `sai.profile` file by the `SAI_INIT_CONFIG_FILE` property. The `config.bcm` file is located inside the [`saibcm_*.deb` package](https://github.com/Azure/sonic-buildimage/blob/master/platform/broadcom/sai.mk) which is provided by Microsoft. In order to add support for a new Broadcom-based platform, please refer to the `README.msft` file in this Debian package and follow the instructions there to use the `config_checker` to check your `config.bcm` file meets the specified requirements.
    Once your `config.bcm` file meets the requirements, send the file to Microsoft (<shuche@microsoft.com>) and request that your file be added to the package.
  - Example:
    - [device/mellanox/x86_64-mlnx_msn2700-r0/ACS-MSN2700/sai.profile](https://github.com/Azure/sonic-buildimage/blob/master/device/mellanox/x86_64-mlnx_msn2700-r0/ACS-MSN2700/sai.profile)
    - [device/dell/x86_64-dell_s6000_s1220-r0/Force10-S6000/sai.profile](https://github.com/Azure/sonic-buildimage/blob/master/device/dell/x86_64-dell_s6000_s1220-r0/Force10-S6000/sai.profile)
  - Testing: Ensure SAI is inititalized properly upon booting your device

 
--------------------------------------------------------------------------------
 
- **eeprom.py**
  - Python module providing a unified API for interfacing with your system EEPROM driver
  - Format: Python module that must implement the class `board` which must inherit from `eeprom_tlvinfo.TlvInfoDecoder`, which communicates with your system EEPROM driver
  - Example:
    ```
    #!/usr/bin/env python
    
    #############################################################################
    # Mellanox
    #
    # Platform and model specific eeprom subclass, inherits from the base class,
    # and provides the followings:
    # - the eeprom format definition
    # - specific encoder/decoder if there is special need
    #############################################################################
    
    try:
        import exceptions
        import binascii
        import time
        import optparse
        import warnings
        import os
        import sys
        import eeprom_base
        import eeprom_tlvinfo
        import subprocess
    except ImportError, e:
        raise ImportError (str(e) + "- required module not found")
    
    class board(eeprom_tlvinfo.TlvInfoDecoder):
    
        _TLV_INFO_MAX_LEN = 256
    
        def __init__(self, name, path, cpld_root, ro):
            self.eeprom_path = "/bsp/eeprom/sys_eeprom"
            super(board, self).__init__(self.eeprom_path, 0, '', True)
    ```
  - Testing: Call the `decode-syseeprom` application and confirm the output is as expected.

--------------------------------------------------------------------------------

- **led_control.py**
  - Python module providing a unified API for updating front-panel LED state. It is used by the SONiC LED control daemon.
    - NOTE: This file is optional. If your device uses an an entirely hardware-based LED control solution you can omit this file for your device.
    - NOTE: This module is currently a work-in-progress.
  - Format: Python module that must implement the class `LedControl` which must inherit from `sonic_led.led_control_base.LedControlBase`. This class receives notifications when changes in link state occur and must update front panel LED state according to your platform-specific implementation.
  - Example:
    ```
    #!/usr/bin/env python
    #
    # led_control.py
    # 
    # Platform-specific LED control functionality for SONiC
    #
    
    try:
        from sonic_led.led_control_base import LedControlBase
    except ImportError, e:
        raise ImportError (str(e) + " - required module not found")
    
    
    class LedControl(LedControlBase):
        """Platform specific LED control class"""
    
        SONIC_PORT_NAME_PREFIX = "Ethernet"
    
        LED_SYSFS_PATH_BREAKOUT_CAPABLE = "/sys/class/leds/qsfp{0}_{1}/brightness"
        LED_SYSFS_PATH_NO_BREAKOUT = "/sys/class/leds/qsfp{0}/brightness"
    
        QSFP_BREAKOUT_START_IDX = 1
        QSFP_BREAKOUT_END_IDX = 24
        QSFP_NO_BREAKOUT_START_IDX = 25
        QSFP_NO_BREAKOUT_END_IDX = 32
    
        LED_COLOR_OFF = 0
        LED_COLOR_GREEN = 1
        LED_COLOR_YELLOW = 2
    
        # Helper method to map SONiC port name to Arista QSFP index
        def _port_name_to_qsfp_index(self, port_name):
            # Strip "Ethernet" off port name
            if not port_name.startswith(self.SONIC_PORT_NAME_PREFIX):
                return -1
    
            sonic_port_num = int(port_name[len(self.SONIC_PORT_NAME_PREFIX):])
    
            # SONiC port nums are 0-based and increment by 4
            # Arista QSFP indices are 1-based and increment by 1
            return ((sonic_port_num/4) + 1)
    
        # Concrete implementation of port_link_state_change() method
        def port_link_state_change(self, port, state):
            qsfp_index = self._port_name_to_qsfp_index(port)
            
            # Ignore invalid QSFP indices
            if qsfp_index <= 0:
                return
    
            # QSFP indices 1-24 are breakout-capable and have four LEDs,
            # whereas indices 25-32 are not breakout-capable, and only have one
            if qsfp_index <= self.QSFP_BREAKOUT_END_IDX:
                led_sysfs_path = self.LED_SYSFS_PATH_BREAKOUT_CAPABLE.format(qsfp_index, 1)
            else:
                led_sysfs_path = self.LED_SYSFS_PATH_NO_BREAKOUT.format(qsfp_index)
    
            led_file = open(led_sysfs_path, "w")
    
            if state == "up":
                led_file.write("%d" % self.LED_COLOR_GREEN)
            else:
                led_file.write("%d" % self.LED_COLOR_OFF)
    
            led_file.close()
    
        # Constructor
        def __init__(self):
            # Initialize: Turn all front panel QSFP LEDs off
            for qsfp_index in range(self.QSFP_BREAKOUT_START_IDX, self.QSFP_BREAKOUT_END_IDX + 1):
                for lane in range(1, 5):
                    led_sysfs_path = self.LED_SYSFS_PATH_BREAKOUT_CAPABLE.format(qsfp_index, lane)
                    with open(led_sysfs_path, 'w') as led_file:
                        led_file.write("%d" % self.LED_COLOR_OFF)
    
            for qsfp_index in range(self.QSFP_NO_BREAKOUT_START_IDX, self.QSFP_NO_BREAKOUT_END_IDX + 1):
                led_sysfs_path = self.LED_SYSFS_PATH_NO_BREAKOUT.format(qsfp_index)
                with open(led_sysfs_path, 'w') as led_file:
                    led_file.write("%d" % self.LED_COLOR_OFF)
    ```
  - Testing:
    1. Disconnect all cables from QSFP ports. All link status LEDs should indicate a "link down" state.
    2. Enter the Redis shell on the switch by running `redis-cli`
    3. Manually toggle link states in the Redis database and ensure the link status LEDs react accordingly. For example:
        - To set the link state for port Ethernet24 to "up": `127.0.0.1:6379> hset PORT_TABLE:Ethernet24 oper_status up`
        - To set the link state for port Ethernet24 to "down": `127.0.0.1:6379> hset PORT_TABLE:Ethernet24 oper_status down`

--------------------------------------------------------------------------------

- **sfputil.py**
  - Python module providing a unified API for interfacing with your SFP platform module. Class should support all features described above, such as the ability to reset transceivers, check for presence of a transceiver module and configure transceivers for low-power mode, etc.
  - Format: Python module that must implement the class `sfputil` which must inherit from `sfputilbase`, which communicates with your QSFP device driver
  - Example:
    ```
    #!/usr/bin/env python
    
    try:
        from sonic_sfp.sfputilbase import sfputilbase
    except ImportError, e:
        raise ImportError (str(e) + "- required module not found")
    
    
    class sfputil(sfputilbase):
        """Platform specific sfputil class"""
    
        port_start = 0
        port_end = 31
        ports_in_block = 32
    
        eeprom_offset = 20
    
        port_to_eeprom_mapping = {}
    
        _qsfp_ports = range(0, ports_in_block + 1)
    
        def __init__(self, port_num):
            # Override port_to_eeprom_mapping for class initialization
            eeprom_path = '/sys/class/i2c-adapter/i2c-{0}/{0}-0050/eeprom'
            for x in range(0, self.port_end + 1):
                self.port_to_eeprom_mapping[x] = eeprom_path.format(x + self.eeprom_offset)
            sfputilbase.__init__(self, port_num)
    ```
  - Testing: Call the `sfputil` application and confirm the functionality is as expected.
    - NOTE: The `sfputil` application is currently a work-in-progress. Some QSFP functionality is not yet implemented.
