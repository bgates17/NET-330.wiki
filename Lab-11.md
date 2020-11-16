# Lab 11-1: HAProxy Load Balancer:
## Set-Up
* Download HAProxy VM and 2 CentOS simple web servers
### Web Servers
* Start VM's on bridged
* dhclient to get ip's
* Make sure the 2 VM's can ping each other
* Create a simple text file /var/www/html/index.html that says the server name (server1/server2)
* systemctl start httpd
* From workstation browse to the web servers
### HAProxy
* Start VM on bridged
* dhclient
* Ping the 2 web servers
## Configuring Load Balancer
### Edit /etc/haproxy/haproxy.cfg
* frontend web-srv-pool-1
* bind *:80
* default_Backend web_servers
* backend web_servers
* balance roundrobin
* server server1 (IP):80
* server server2 (IP):80
* Save the file
* systemctl restart haproxy
### Testing HAProxy
* From workstation: browse to the HAProxy IP and refresh to see both web pages
## Enable HAProxy Logging
### Edit /etc/rsyslog.conf
* $ModLoad imudp
* $UDPServerRun 514
* $AllowedSender UDP, 127.0.0.1
* *.info;mail.none;authpriv.none;cron.none,local2.none /var/log/messages
* local2.* /var/log/haproxy.log