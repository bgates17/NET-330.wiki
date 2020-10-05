# Lab 5-1:
## Configuring a Router
* enable
* configure terminal
* hostname R1
* interface fastethernet 0/0
* IP address 10.0.0.1 255.0.0.0
* no shut
* exit
* interface serial 0/0/0
* IP address 20.0.0.2 255.0.0.0
* no shut
* exit

## Routing
* R0: IP route 50.0.0.0 255.0.0.0 20.0.0.2
* R1: IP route 30.0.0.0 255.0.0.0 20.0.0.1
## NAT
* interface fastethernet 0/0
* IP nat inside
* exit
* interface serial 0/0/0
* IP nat outside
* exit
* IP nat inside source static 10.0.0.2 50.0.0.1

# Lab 5-2:
* Use commands from lab 5-1
* R1: ip route 0.0.0.0 0.0.0.0 30.0.0.2
* R1: IP nat pool test 30.0.0.120 30.0.0.120 255.0.0.0
* R1: access-list 1 permit 192.168.0.0 0.0.0.255
* R1: IP nat inside source list 1 pool test overload

# Lab 5-3:
* Set all the IP's/Gateways

## Setting up PAT on CC Border Router
* Ethernet 0/0 is inside
* Ethernet 0/1 is outside
* IP nat pool test 192.168.100.50 192.168.100.50 netmask 255.255.255.0
* access-list 1 permit 192.168.1.0 0.255.255.255
* access-list 1 permit 192.168.3.0 0.255.255.255
* IP nat inside source list 1 pool test overload

## Configuring Static NAT on Border Router
* IP nat inside source static 192.168.7.20 219.93.144.20