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
### Restart HAProxy
* systemctl restart rsyslog
* systemctl restart haproxy
### Test
* tail -f /var/log/haproxy.log
* Connect to HAProxy frontend
## Health Checks
### Edit haproxy.cfg
* server server1 (IP):80 check
* server server2 (IP):80 check
### Test
* systemctl restart haproxy
* tail -f /var/log/haproxy.log
* turn off server2
* try to connect to frontend
* restart server2 and do a dhclient and systemctl restart httpd
## Additional HAProxy Configurations
### Edit httpd.conf on web servers
* change the listen ports to 8008 instead of 80
### Edit haproxy.cfg
* Under backend servers:
* option httpchk HEAD /index.html HTTP/1.1\r\nHost:server1
### Test
* tail -f /var/log/haproxy.log
* rename index.html on server1
* rename it back to index.html
