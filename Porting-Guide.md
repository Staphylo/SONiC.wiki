# Porting Guide

## Description
This guide describes requirements and general guidelines to follow when porting SONiC to a new device.

## Device-Specific Configuration Files
All files that contain configuration or diagnostic information that are specific to a particular platform or hardware SKU should reside in the [sonic-buildimage](https://github.com/Azure/sonic-buildimage) repository under the device/ subdirectory.

### Device-Specific File Directory Structure
```
device/
|-- <vendor-name>/
|   |-- <ONIE-platform-string>/
|   |   |-- <Hardware-SKU>/
|   |   |   |-- bin/
|   |   |   |   |-- eeprom.py
|   |   |   |   |-- sfputil.py
|   |   |   |-- port_config.ini
|   |   |-- sensors.conf
|   |   |-- ...
```

* Files that are specific to a specific hardware SKU (port_config.ini, etc.) should be placed under the appropriate \<Hardware-SKU\>/ directory.
* Files that are specific to a specific platform but are shared among all hardware SKU variations of said platform should be placed directly under the appropriate \<ONIE-platform-string\>/ directory.

### Common Device-Specific File Descriptions
* **sensors.conf**
  * Platform-specific file for configuring sensord (sensor information logging daemon)
* **port_config.ini**
  * Text file providing a platform/SKU-specific mapping between ports, lanes and SONiC port aliases
* **eeprom.py**
  * Python module providing a platform/SKU-specific class for retrieving information from the system EEPROM
* **sfputil.py**
  * Python module providing a platform/SKU-specific class for retrieving SFP-related information
