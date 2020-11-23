# Lab 12-2 - IPv6 PT:
## Addresses
* 2620:E4:C000::/64 assigned prefix to Champlain College
* 2001:1890:139D::/64 assigned prefix to Middlebury College
* 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.
## Assigning Prefix
* ipv6 general-prefix champ-pre 2620:E4:C000::/64 (on Champlain Router)
* ipv6 address champ-pre ::0:0:0:1/64 (config interface FastEthernet0/1)
* ipv6 unicast-routing (from global config on router)
* Repeat for Middlebury
