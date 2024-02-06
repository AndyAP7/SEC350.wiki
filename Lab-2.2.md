## Setting NAT Rules for LAN
* set nat source rule 20 description "NAT FROM DMZ to LAN"
* set nat source rule 20 outbound-interface eth0
* set nat source rule 20 source address 172.16.150.0/24
* set nat source rule 20 translation address masquerade
* commit
* save

## Setting DNS forwarding
* set service dns forwarding listen-address 172.16.150.2
* set service dns forwarding allow-from 172.16.150.0/29
* set service dns forwarding system
* commit
* save
* exit
