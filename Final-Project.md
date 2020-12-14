# Creating a Network with Packet Tracer:
## Network Assignments

## Configuration
### Configure Interfaces
* Connect everything with cables
* On router Interfaces just go into config and manually type the IP and Subnet Mask
* On the switches configure in CLI with "interface vlan 100" and "IP address (IP) (subnet)" and then "no shut"
* IP helper-address (gateway)
* Create Vlans based on Network Assignments
### Configure OSPF
* router ospf 1
* network (network address) (subnet mask) area 0
* exit
* interface vlan 100-180
* ip ospf message-digest-key 1 md5 secret
* exit
* router ospf 1
* area 0 authentication message-digest
### Setting up DHCP
* Create a server and put it in Central Data Edge
* Give it an IP on the network
* In services turn on DHCP and create pools
* For each vlan interface on each router type "IP helper-address (DHCP address)"
* Change to dhcp on workstations
### ISP Routing
* On each border router type "IP route 0.0.0.0 0.0.0.0 (ip_of_ISP_interface_for_network)"
