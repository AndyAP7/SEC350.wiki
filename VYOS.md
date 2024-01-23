## Setting Hostname
* configure
* set system host-name fw01-andy
* commit 
* save
* exit

## Interfaces
* to show interfaces (show interfaces)
* configure
* set interfaces ethernet eth0 (depending on the interface you want to set) description SEC350-WAN (whatever description you want)
* commit
* save
* exit

## Setting IP's for interfaces
* configure
* set interfaces ethernet eth0 (whatever interface you want to assign) address IP ADDRESS/MASK
* commit 
* save

## Setting Gateway and DNS
* configure
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* commit
* save
* exit

## Setting NAT
* configure
* set nat source rule 10 description "NAT FROM DMZ to WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade
* commit
* save

## Setting DNS forwarding
* set service dns forwarding listen-address 172.16.50.2
* set service dns forwarding allow-from 172.16.50.0/29
* set service dns forwarding system
* commit
* save
* exit
