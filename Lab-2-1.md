## Useful Commands:

### Setting VLAN ports:
* interface range DastEthernet 4-12
* switchport access vlan 100

### Routing:
* ip routing (turns on routing in the core switch CLI)
* interface vlan 130 (in the CLI core switch)
* ip address 10.1.12.1 255.255.255.192 (set's the interface IP and subnet for vlan 130)
* exit (goes back to config mode)