## RW01
* logger -t test whattimeisit (test command)
* sudo cat /var/log/messages | grep (test name)
* edit /etc/rsyslog.conf file (Comment out ActionFile Line)

## WEB01
* logger -t test time1onweb01
* sudo cat /var/log/messages | grep (test name)
* edit conf file (sudo vi /etc/rsyslog.conf)
* comment out RSYSLOG_TradtionalFileFormat line
* restart (systemctl restart rsyslog or syslog)

## LOG01
* logger -t test time10onlog01
* sudo cat /var/log/messages | grep (test name)
* edit conf file (sudo vi /etc/rsyslog.conf)
* comment out RSYSLOG_TradtionalFileFormat line
* restart (systemctl restart rsyslog or syslog)

