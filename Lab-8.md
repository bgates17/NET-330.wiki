# Lab 8-1:
## Configuring Interfaces
* Set up interfaces on BTW-Router and MTL-Router and then turn them on
* On the multi-layer-switch assign 0/1 to core, 0/2 to users, and 0/3 to data ctr Vlans
* In CLI for users: "interface vlan 5" and "ip address 172.16.5.1 255.255.255.0"
* Do the above for data and core

## Setting up Routing
* Enable routing with "IP routing" in CLI on switch
* For each interface type "router ospf 1" and then "network (Net IP) (Subnet) area 0"

# Lab 8-2:
## Configuring Interfaces
* Set up the interfaces from BTV to ISP with correct IP's and masks
### On BTV Router
* "IP route 0.0.0.0 0.0.0.0 192.168.2.1"
* On the ISP-BTV interface "router ospf 1"
* "network 192.168.2.0 255.255.255.252 area 0"
* "default-information originate"
* "router bgp 1"
* "redistribute ospf 1"

## Setting up BGP
### On Vermont ISP
* router bgp 1010
* neighbor 192.168.1.2 remote-as 2054
* neighbor 192.168.2.2 remote-as 1
* network 192.168.1.0 mask 255.255.255.252
### On Pacific ISP
* router bgp 2054
* neighbor 192.168.1.1 remote-as 1010
* neighbor 192.168.3.2 remote-as 34908
* neighbor 192.168.4.2 remote-as 5132
* network 192.168.3.0 mask 255.255.255.252
* network 192.168.4.0 mask 255.255.255.252
### On Partner
* router bgp 34908
* neighbor 192.168.3.1 remote-as 2054
* network 10.15.6.1 mask 255.255.255.0
### On Customer
* router bgp 5132
* neighbor 192.168.4.1 remote-as 2054
* network 10.200.24.1 mask 255.255.255.0