# IPSEC Packet Tracer:
## Initial Setup
* Assign IP's to all routers and servers and turn on interfaces

## On Champlain Router
* IP route 0.0.0.0 0.0.0.0 216.93.144.1
* access-list 110 permit ip 172.16.84.0 255.255.255.0 192.168.25.0 255.255.255.0
* crypto isakmp policy 10
* encryption aes 256
* authentication pre-share
* group 5
* exit
* crypto isakmp key NET330 address 140.230.18.2
* crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
* crypto map VPN-MAP 10 ipsec-isakmp
* description VPN connection to Middlebury
* set peer 140.230.18.2
* set transform-set VPN-SET
* match address 110
* exit
* interface FastEthernet 0/0
* crpyto map VPN-MAP

## On Middlebury Router
* IP route 0.0.0.0 0.0.0.0 140.230.18.1
* Do the same as Champlain Router but with different IP's
