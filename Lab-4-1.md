# Setting up the network:
## Planning IP's/Subnet
| **VLAN ID** | **Hosts** | **Network Address** | **Subnet Mask** | **Host Ranges** | **Gateway Router** | **DHCP Pool Range** |
| ------ | ------- | ----------- | ---------- | ----- | ------- | -------- |
| VLAN 1 (100) | 150 | 10.1.7.0/24 | 255.255.255.0 | 10.1.7.1 - 10.1.7.254 | 10.1.7.1 | 10.1.7.10 - 10.1.7.254 |
| Clinic (110) | 300 | 10.1.0.0/23 | 255.255.254.0 | 10.1.0.1 - 10.1.1.254 | 10.1.0.1 | 10.1.0.10 - 10.1.1.254 |
| Visitor (120) | 300 | 10.1.2.0/23 | 255.255.254.0 | 10.1.2.1 - 10.1.3.254 | 10.1.2.1 | 10.1.2.10 - 10.1.3.254 |
| Office (130) | 300 | 10.1.4.0/23 | 255.255.254.0 | 10.1.4.1 - 10.1.5.254 | 10.1.4.1 | 10.1.4.10 - 10.1.5.254 |
| Counseling (140) | 150 | 10.1.6.0/24 | 255.255.255.0 | 10.1.6.1 - 10.1.6.254 | 10.1.6.1 | 10.1.6.10 - 10.1.6.254 |

## Setting up Hospital Router
* Enable Routing with ("IP routing") in CLI
* Set up VLANs in config
* In configure mode, "interface vlan 100" + "IP address 10.1.7.1 255.255.255.0"
* Set ports 1 + 2 to trunk ports

## Setting up North Core
* Add the VLANs in config
* Trunk ports on 1 + 2 ports

## Setting up North Edge
* Eth1 to trunk
* Eth2-7 to Clinic
* Eth8-11 to Visitor
* Eth12-17 to Office

## Setting up DHCP
* Give it address 0f 10.0.1.2
* Go to services and turn on DHCP and create pools
* interface vlan 100-140
* IP helper-address 10.1.7.2 (DHCP Server Address)
* An issue I came across was that DHCP wasn't assigning IP's because the hospital router wasn't connected through vlan 100 from eth3 to data center core
*