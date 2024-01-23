## Allowing UDP ports through firewall
* sudo firewall-cmd --permanent --add-port=514/tcp
* sudo firewall-cmd --permanent --add-port=514/udp

## Editing the config file
* /etc/rsyslog.conf 
* change to receive syslog messages over ports 514 tcp and udp
* uncomment the lines that start with module (listed right under Provided TCP and UDP)
* check if rsyslog is listening to the ports (netstat -tupan | grep 514)

## Create a config file
* /etc/rsyslog.d/sec350.conf
* restart syslog (systemctl restart rsyslog)
* user.notice @172.16.50.5
