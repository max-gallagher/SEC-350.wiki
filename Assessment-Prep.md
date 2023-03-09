## Assessment Description

For the assessment, you will be given a 3 zone network to configure that consists of:

traveler.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)

edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)

nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)

dhcp01.  A LAN based dhcp server running Ubuntu

## Nginx Web Server

sudo apt update

sudo apt install nginx -y

cd /var/www/html

nano index.html

sudo systemctl enable nginx

sudo systemctl start nginx

## DHCP

sudo apt update

sudo apt install isc-dhcp-server -y

cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.backup

nano /etc/dhcp/dhcpd.conf

vim /etc/dhcp/dhcpd.conf

subnet 172.16.150.0 netmask 255.255.255.0 {
    option routers 172.16.150.2;
    option subnet-mask 255.255.255.0;
    option domain-name-servers 172.16.150.2;
    range 172.16.150.100 172.16.150.150;
    default-lease-time 3600;
    max-lease-time 14400;
    }


systemctl enable dhcpd
systemctl start dhcpd


systemctl enable dhcpd

systemctl start dhcpd

## Firewall Config

> `set firewall name DMZ-to-LAN default-action 'drop'`

> `set firewall name DMZ-to-LAN enable-default-log`

> `set firewall name DMZ-to-LAN rule 1 action 'accept'`

> `set firewall name DMZ-to-LAN rule 1 state established 'enable'`

> `set firewall name DMZ-to-LAN rule 10 action 'accept'`

> `set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server'`

> `set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'`

> `set firewall name DMZ-to-LAN rule 10 destination port '1514-1515'`

> `set firewall name DMZ-to-LAN rule 10 protocol 'tcp'`

> `set firewall name DMZ-to-WAN default-action 'drop'`

> `set firewall name DMZ-to-WAN enable-default-log`

> `set firewall name DMZ-to-WAN rule 1 action 'accept'`

> `set firewall name DMZ-to-WAN rule 1 state established 'enable'`

> `set firewall name DMZ-to-WAN rule 999 action 'accept'`

> `set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'`

> `set firewall name LAN-to-DMZ default-action 'drop'`

> `set firewall name LAN-to-DMZ enable-default-log`

> `set firewall name LAN-to-DMZ rule 1 action 'accept'`

> `set firewall name LAN-to-DMZ rule 1 state established 'enable'`

> `set firewall name LAN-to-DMZ rule 10 action 'accept'`

> `set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from LAN to web01'`

> `set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'`

> `set firewall name LAN-to-DMZ rule 10 destination port '80'`

> `set firewall name LAN-to-DMZ rule 10 protocol 'tcp'`

> `set firewall name LAN-to-DMZ rule 20 action 'accept'`

> `set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'`

> `set firewall name LAN-to-DMZ rule 20 destination port '22'`

> `set firewall name LAN-to-DMZ rule 20 protocol 'tcp'`

> `set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'`

> `set firewall name LAN-to-WAN default-action 'drop'`

> `set firewall name LAN-to-WAN enable-default-log`

> `set firewall name LAN-to-WAN rule 1 action 'accept'`

> `set firewall name WAN-to-DMZ default-action 'drop'`

> `set firewall name WAN-to-DMZ enable-default-log`

> `set firewall name WAN-to-DMZ rule 1 action 'accept'`

> `set firewall name WAN-to-DMZ rule 1 state established 'enable'`

> `set firewall name WAN-to-DMZ rule 10 action 'accept'`

> `set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'`

> `set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'`

> `set firewall name WAN-to-DMZ rule 10 destination port '80'`

> `set firewall name WAN-to-DMZ rule 10 protocol 'tcp'`

> `set firewall name WAN-to-DMZ rule 20 action 'accept'`

> `set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'`

> `set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'`

> `set firewall name WAN-to-DMZ rule 20 destination port '22'`

> `set firewall name WAN-to-DMZ rule 20 protocol 'tcp'`

> `set firewall name WAN-to-LAN default-action 'drop'`

> `set firewall name WAN-to-LAN enable-default-log`

> `set firewall name WAN-to-LAN rule 1 action 'accept'`

> `set firewall name WAN-to-LAN rule 1 state established 'enable'`

> `set interfaces ethernet eth0 address '10.0.17.120/24'`

> `set interfaces ethernet eth0 description 'SEC350-WAN'`

> `set interfaces ethernet eth1 address '172.16.50.2/29'`

> `set interfaces ethernet eth1 description 'SEC350-DMZ'`

> `set interfaces ethernet eth2 address '172.16.150.2/24'`

> `set interfaces ethernet eth2 description 'SEC350-LAN'`

> `set nat destination rule 10 description 'HTTP->WEB01'`

> `set nat destination rule 10 destination port '80'`

> `set nat destination rule 10 inbound-interface 'eth0'`

> `set nat destination rule 10 protocol 'tcp'`

> `set nat destination rule 10 translation address '172.16.50.3'`

> `set nat destination rule 10 translation port '80'`

> `set nat destination rule 20 description 'WAN->JUMP'`

> `set nat destination rule 20 destination port '22'`

> `set nat destination rule 20 inbound-interface 'eth0'`

> `set nat destination rule 20 protocol 'tcp'`

> `set nat destination rule 20 translation address '172.16.50.4'`

> `set nat destination rule 20 translation port '22'`

> `set nat source rule 10 description 'NAT FROM DMZ to WAN'`

> `set nat source rule 10 outbound-interface 'eth0'`

> `set nat source rule 10 source address '172.16.50.0/29'`

> `set nat source rule 10 translation address 'masquerade'`

> `set nat source rule 11 description 'NAT FROM LAN to WAN'`

> `set nat source rule 11 outbound-interface 'eth0'`

> `set nat source rule 11 source address '172.16.150.0/24'`

> `set nat source rule 11 translation address 'masquerade'`

> `set nat source rule 15 description 'NAT FROM LAN to WAN'`

> `set nat source rule 15 outbound-interface 'eth0'`

> `set nat source rule 15 source address '172.16.150.0/24'`

> `set nat source rule 15 translation address 'masquerade'`

> `set nat source rule 20 description 'NAT FROM MGMT to WAN'`

> `set nat source rule 20 outbound-interface 'eth0'`

> `set nat source rule 20 source address '172.16.200.0/28'`

> `set nat source rule 20 translation address 'masquerade'`

> `set protocols rip interface eth2`

> `set protocols rip network '172.16.50.0/29'`

> `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

> `set service dns forwarding allow-from '172.16.50.0/29'`

> `set service dns forwarding allow-from '172.16.150.0/24'`

> `set service dns forwarding listen-address '172.16.50.2'`

> `set service dns forwarding listen-address '172.16.150.2'`

> `set service dns forwarding listen-address '172.16.150.10'`

> `set service dns forwarding system`

> `set service ssh listen-address '172.16.150.2'`

> `set system host-name 'fw1-max'`

> `set system name-server '10.0.17.2'`

> `set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'`

> `set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'`

> `set zone-policy zone DMZ interface 'eth1'`

> `set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'`

> `set zone-policy zone LAN from WAN firewall name 'LAN-to-WAN'`

> `set zone-policy zone LAN interface 'eth2'`

> `set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'`

> `set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'`

> `set zone-policy zone WAN interface 'eth0'`




## Hints

You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.


Get all communications working BEFORE creating zones and locking down the firewalls.  It's terribly difficult to debug both services and network firewalls at the same time.


Make sure to link your firewalls to the appropriate From and To zones.


Make sure you have the correct netmask on all Linux systems.


Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…).


Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.


Check every VM's network settings to make sure they are on the correct segment.


Don't forget to look at /var/log/messages to debug firewall issues.


Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.
