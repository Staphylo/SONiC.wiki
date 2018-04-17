SONiC switches are normally operated in Layer 3 Switch mode, however, they could also be operated as L2 Switch. This document will describe the basic features supported in L2 Switch mode.

### L2 Switch Configuration Workflow
#### 1. Generate a configuration file
Below is a sample command line. User should provide a SKU parameter. The output file is l2.json in current directory. 

```
sonic-cfggen -k Mellanox-SN2700-D48-C8 -t l2.j2 > l2.json
```
##### TODO:
- Write a template in JSON format for L2 Switch mode
- Add -k / --sku to specify a HWSKU. Output data should contains this SKU in DEVICE_METADATA and PORT information read from port_config.ini
- -p should works with either -k or -m

#### 2. Reload the management configuration from a file
Existing ConfigDB will be cleared when reloading.
The management configuration includes loopback address/prefix, management port address/prefix, hostname and hwsku.
```
sudo config load_mgmt_config <filename>
```
##### TODO:
- Provide a sample input file at /etc/sonic/device_desc.xml

#### 3. Load the configuration file into ConfigDB
```
sudo config load l2.json
```

#### 4. Save ConfigDB for persistence
```
sudo config save
```

### Port Speed Configuration CLI
Port speed is initially specified in the minigraph and load into ConfigDB. During runtime, we could config port speed by CLI. Below is a sample.
```
sudo config interface speed --Gbps 100 Ethernet72
```
We could verify the port speed by CLI.
```
show interface status
```
##### TODO:
- Implement this CLI