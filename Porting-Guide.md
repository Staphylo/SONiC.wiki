## NOTE: This page is currently under development; contents subject to change

## Description
This guide describes requirements and general guidelines to follow when porting SONiC to a new device.

## Device-Specific Files
All files that contain configuration or diagnostic information that are specific to a particular platform or hardware SKU should reside in the [sonic-buildimage](https://github.com/Azure/sonic-buildimage) repository under the device/ subdirectory.

### Device-Specific File Directory Structure
```
device/
|-- <vendor-name>/
|   |-- <ONIE-platform-string>/
|   |   |-- plugins/
|   |   |   |-- eeprom.py
|   |   |   |-- sfputil.py
|   |   |-- <Hardware-SKU>/
|   |   |   |-- port_config.ini
|   |   |   |-- sai.profile
|   |   |-- sensors.conf
```

* Files that are specific to a specific hardware SKU (port_config.ini, etc.) should be placed under the appropriate \<Hardware-SKU\>/ directory.
* Files that are specific to a specific platform but are shared among all hardware SKU variations of said platform should be placed directly under the appropriate \<ONIE-platform-string\>/ directory.

### Common Device-Specific File Descriptions
* **sensors.conf**
  * Platform-specific file for configuring sensord (sensor information logging daemon)
* **port_config.ini**
  * Text file providing a SKU-specific mapping between ports, lanes and SONiC port aliases
* **sai.profile**
  * Profile for initializing SAI
* **eeprom.py**
  * Python module providing a platform-specific class for retrieving information from the system EEPROM
* **sfputil.py**
  * Python module providing a platform-specific class for retrieving SFP-related information
