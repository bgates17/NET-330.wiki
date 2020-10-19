# Lab 8-1:
## Configuring Interfaces
* Set up interfaces on BTW-Router and MTL-Router and then turn them on
* On the multi-layer-switch assign 0/1 to core, 0/2 to users, and 0/3 to data ctr Vlans
* In CLI for users: "interface vlan 5" and "ip address 172.16.5.1 255.255.255.0"
* Do the above for data and core

## Setting up Routing
* Enable routing with "IP routing" in CLI on switch
* For each interface type "router ospf 1" and then "network (Net IP) (Subnet) area 0"
