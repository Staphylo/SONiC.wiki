## NOTE: This page is currently under development; contents subject to change

## Description
This guide describes requirements and general guidelines to follow when porting SONiC to a new device.

## Device-Specific Files
All files that contain configuration or diagnostic information that are specific to a particular platform or hardware SKU should reside in the [sonic-buildimage](https://github.com/Azure/sonic-buildimage) repository under the `device/` subdirectory. The heierarchy of which is described in the next section.

### Device-Specific File Directory Structure

- The `device/` directory contains one subdirectory per switch vendor, named `<VENDOR_NAME>/` (e.g., `dell`, `mellanox`).
  - Each `<VENDOR_NAME>/` directory contains one subdirectory per unique ONIE platform string, named `<ONIE_PLATFORM_STRING>/` (e.g., `x86_64-dell_s6000_s1220-r0`, `x86_64-mlnx_msn2700-r0`)
    - Each `<ONIE_PLATFORM_STRING>/` directory contains one subdirectory per unique hardware SKU, named `<HARDWARE_SKU>/` (e.g., `Force10-S6000`, `ACS-MSN2700`)

```
device/
|-- <VENDOR_NAME>/
|   |-- <ONIE_PLATFORM_STRING>/
|   |   |-- plugins/
|   |   |   |-- eeprom.py
|   |   |   |-- sfputil.py
|   |   |-- <HARDWARE_SKU>/
|   |   |   |-- port_config.ini
|   |   |   |-- sai.profile
|   |   |-- sensors.conf
```

* Files that are specific to a specific hardware SKU (port_config.ini, etc.) should be placed under the appropriate `<HARDWARE_SKU>/` directory.
* Files that are specific to a specific platform but are shared among all hardware SKU variations of said platform should be placed directly under the appropriate `<ONIE_PLATFORM_STRING>/` directory.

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
