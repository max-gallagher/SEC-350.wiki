#Syslog commands

sudo yum install rsyslog

### Open ports in firewall

firewall-cmd --permanent --zone=public --add-port=514/tcp

firewall-cmd --permanent --zone=public --add-port=514/udp

firewall-cmd --reload


### Configure rsyslog

sudo nano /etc/rsyslog.conf (edit as needed)

