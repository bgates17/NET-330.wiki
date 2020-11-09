# Lab 10-1 Cisco Access-List:

## Part 1
* Try pinging everything

## Part 2
### On R3
* enable
* config t
* IP access-list standard STND-1
* permit IP 0.0.0.0 255.255.255.255
* deny 192.168.11.0 0.0.0.255
* interface Serial0/0/0
* ip access-group STND-1 in
* exit out of config
* show access-list

## Part 3
### On R2
* enable
* config t
* ip access-list extended EXTEND-1
* deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
* permit ip any any
* exit
* interface Serial0/0/0
* ip access-group EXTEND-1 out

## Part 4
* SKIP THIS PART

## Part 5 (Bonus Round)
### ISP to File Server (Router1)
* ip access-list extended ISPFILE-1
* deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
* permit ip any any
* exit
* interface Serial0/2/0
* ip access-group ISPFILE-1 in
### Allow Web Access to Web Server (Port 80 and 443 for HTTP and HTTPS)
* On router1
* ip access-list extended WEB-1
* permit tcp any any host 192.168.20.201 eq 80
* permit tcp any any host 192.168.20.201 eq 443
* deny ip any any
* exit
* interface FastEthernet0/0
* ip access-group WEB-1 out
