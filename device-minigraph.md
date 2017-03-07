# SONiC Configuration and Minigraph

## Minigraph

SONiC is using device minigraph as a single entry to configure the box. The minigraph file is at ```/etc/sonic/minigraph.xml```. The actually configuration for each docker is automatically generated based on this file. 

Device mini graph contains all the information about a given device in particularly it has all the information need to generate the device configuration as well as other data plan and control plane related information. 

Sample minigraphs could be found at [sonic-mgmt repo](https://github.com/Azure/sonic-mgmt/tree/master/ansible/minigraph): 
- [Leaf setting](https://github.com/Azure/sonic-mgmt/blob/master/ansible/minigraph/OCPSCH01040DDLF.xml)
- [Tor setting](https://github.com/Azure/sonic-mgmt/blob/master/ansible/minigraph/OCPSCH0104001MS.xml)

In detail, the device minigraph contains following information. 

### Device information
  - Type/Role
  - SKU

```
    <Devices>
      <Device i:type="LeafRouter">
        <Hostname>switch1</Hostname>
        <HwSku>AS7512</HwSku>
      </Device>
    </Devices>
```
  - Loopback address (IPV4 and IPV6)
  - Management address (IPV4 and IPV6)

### Device Metadata 
In the device metadata session the server addresses of several services are defined as a properties, named
  - Syslog servers
  - DHCP servers
  - NTP servers

Multiple addresses in a semicolon-delimited list similar to the following:
```
<MetadataDeclaration>
  <Devices xmlns:a="http://schemas.datacontract.org/2004/07/Microsoft.Search.Autopilot.Evolution">
    <a:DeviceMetadata>
      <a:Name>switch1</a:Name>
      <a:Properties>
        <a:DeviceProperty>
          <a:Name>DhcpResources</a:Name>
          <a:Reference i:nil="true"/>
          <a:Value>192.0.0.1;192.0.0.2;192.0.0.3;192.0.0.4</a:Value>
        </a:DeviceProperty>
        <a:DeviceProperty>
          <a:Name>NtpResources</a:Name>
          <a:Reference i:nil="true"/>
          <a:Value>0.debian.pool.ntp.org;1.debian.pool.ntp.org;2.debian.pool.ntp.org;3.debian.pool.ntp.org</a:Value>
        </a:DeviceProperty>
        <a:DeviceProperty>
          <a:Name>SyslogResources</a:Name>
          <a:Reference i:nil="true"/>
          <a:Value>192.0.0.1</a:Value>
        </a:DeviceProperty>
      </a:Properties>
    </a:DeviceMetadata>
  </Devices>
</MetadataDeclaration>
```

### Device Links
  - All the links start and end at the device.
  - Link Metadata 
     - Metadata associated with all the links (name value pairs).

### DeviceDataPlaneInfo
  - Port channel
  - Vlan
  - ACL
  - IP addresses

### BGP information 
  - BGP AS Number
  - Peers and Peering sessions 


### Verify Minigraph Integrity
Minigraph is thus a broken minigraph could lead to multiple or all SONiC feature not functioning correctly.
The following command line tool can be used to verify the integrity of current minigraph after manual editing:

```sonic-cfggen -m /etc/sonic/minigraph.xml --print-data```

## Configuration Generation

## Minigraph Auto Update