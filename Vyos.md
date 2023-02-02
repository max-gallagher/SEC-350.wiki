#  VYOS Commands


set system host-name <HOSTNAME>

### Interface Commands

set interfaces ethernet <ADAPTER> description <DESCRIPTION>


set interfaces ethernet <ADAPTER> address <IP ADDRESS>/<SUBNET>


set protocols static route 0.0.0.0/0 next-hop <GATEWAY>

### DNS Config

set system name-server <NAME SERVER IP>

set service dns forwarding listen-address <LISTENING IP>

set service dns forwarding allow-from <IP OR NETWORK>/<SUBNET>

set service dns forwarding system

### NAT Config

set nat source rule 10 description <DESCRIPTION>

set nat source rule 10 outbound-interface <ADAPTER>

set nat source rule 10 source address <IP OR NETWORK>/<SUBNET>

set nat source rule 10 translation address masquerade