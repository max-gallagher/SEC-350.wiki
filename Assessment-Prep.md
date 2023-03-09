## Assessment Description

For the assessment, you will be given a 3 zone network to configure that consists of:

traveler.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)

edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)

nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)

dhcp01.  A LAN based dhcp server running Ubuntu


## Firewall Config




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
