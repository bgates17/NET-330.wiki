# Setting up serverPool:
* services (on dhcp server)
* DHCP (Turn on)
* Pool Name: FacStaff
* Default Gateway: 10.1.11.1
* Start IP: 10.1.11.20
* Subnet: 255.255.255.0
* Max Users: 200

# Setting up DHCP on vlan's:

* enable
* config t
* interface vlan 100
* ip helper-address 10.1.100.1