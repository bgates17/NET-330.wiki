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