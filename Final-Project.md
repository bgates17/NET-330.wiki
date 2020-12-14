# Creating a Network with Packet Tracer:
## Network Assignments
* [Excel Sheet](https://github.com/bgates17/NET-330)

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

### NAT Config on Main Border
* Router(config)#ip nat inside source static 172.16.13.210 152.16.10.10
* Router(config)#interface GigabitEthernet0/0
* Router(config-if)#ip nat outside
* Router(config-if)#exit
* Router(config)#interface GigabitEthernet0/1
* Router(config-if)#ip nat inside
* Router(config-if)#exit

* Router(config)#access-list 1 permit 172.16.0.0 0.0.255.255
* Router(config)#ip nat pool server 152.16.10.2 152.16.10.2 netmask 255.255.255.0
* Router(config)#ip nat inside source list 1 pool server overload

### PAT on North
* Switch(config)#access-list 1 permit 172.16.0.0 0.0.255.255
* Switch(config)#ip nat pool north 89.25.202.2 89.25.202.2 netmask 255.255.255.0
* Switch(config)#ip nat inside source list 1 pool north overload

* Switch(config)#interface vlan 1
* Switch(config-if)#ip nat outside

* Switch(config)#interface vlan 300
* Switch(config-if)#ip nat inside
* Switch(config-if)#exit

* Switch(config)#interface vlan 310
* Switch(config-if)#ip nat inside
* Switch(config-if)#exit

* Switch(config)#interface vlan 320
* Switch(config-if)#ip nat inside
* Switch(config-if)#exit

### PAT on South
* Switch(config)#access-list 1 permit 172.16.0.0 0.0.255.255
* Switch(config)#ip nat pool south 212.232.16.2 212.232.16.2 netmask 255.255.255.0
* Switch(config)#ip nat inside source list 1 pool south overload

* Switch(config)#interface vlan 1
* Switch(config-if)#ip nat outside
* Switch(config-if)#exit

* Switch(config)#interface vlan 200
* Switch(config-if)#ip nat inside
* Switch(config-if)#exit

* Switch(config)#interface vlan 210
* Switch(config-if)#ip nat inside
* Switch(config-if)#exit

* Switch(config)#interface vlan 220
* Switch(config-if)#ip nat inside
* Switch(config-if)#exit