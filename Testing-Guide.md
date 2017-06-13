## Testlab/Testbed
* ### Ansible Files to Manage Testlab
  * **Ansible Inventory File**: 
    * ansible/lab

       include all lab DUTs, fanout switches and testbed server topologies
    * ansible/veos:


       all servers vmset vms


* ### Testbed Fanout Graph Files
  * ansible/files/sonic_lab_devices.csv

     Helper file helps you create lab_connection_graph.xml, list all devices that are physically connected to fanout testbed (all devices should be in ansible/lab)  
  * ansible/files/sonic_lab_links.csv

     Helper file helps you to create lab_connection_graph.xml, list all physical links between DUT, Fanoutleaf and Fanout root switches, servers and vlan configurations for each link
  * ansible/files/creategraph.py

     Helper file helps you generate a lab_connection_graph.xml based on the device file and link file specified above.   
  * **ansible/files/lab_connection_graph.xml** 

     This is the lab graph file for library/conn_graph_facts.py to parse and get all lab fanout switch connections information

     Based on ansible_facts,  you may write ansible playbooks to deploy fanout switches or run test which requires to know the DUT physical connections to fanout switch

  * ### **Testbed**
    
      [Testbed Design, Deploy and Examples](https://github.com/Azure/sonic-mgmt/blob/master/ansible/README.testbed.md)

  * ### **Tests One Should Run to Validate SONiC on Your Platform **
      [Test List](https://github.com/Azure/sonic-mgmt/blob/master/ansible/roles/test/tasks/sonic.yml)

## Test Design
Here are some examples
  * [[ ACL Test Plan ]]
  * [[ DHCP Relay Agent Test Plan ]]
  * [[ Everflow Test Plan ]]
  * [[ FIB Scale Test Plan ]]
  * [[ IPv4 Decapsulation Test ]]
  * [[ LAG Feature Test Suite ]]
  * [[ VLAN Feature Test Suite ]]
  * [Other Tests](https://github.com/Azure/sonic-mgmt/blob/master/ansible/README.test.md)
