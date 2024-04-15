## Set Zone Policies
* set zone-policy zone WAN interface eth0
* set zone-policy zone DMZ interface eth1
* set zone-policy zone LAN interface eth2
* commit 
* save

## Configuring Default Drops and Log Rules
* set firewall name WAN-to-DMZ default-action drop
* set firewall name DMZ-to-WAN default-action drop
* set firewall name WAN-to-DMZ enable-default-log 
* set firewall name DMZ-to-WAN enable-default-log

### Assigning Firewalls to Zones
* set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
* set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
* commit
* save

### Allowing HTTP inbound for WAN-to-DMZ
* set firewall name WAN-to-DMZ rule 10 action 'accept'
* set firewall name WAN-to-DMZ rule 10 destination port '80'
* set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
* set firewall name WAN-to-DMZ rule 10 protocol 'tcp'

### DMZ-to-WAN
* set firewall name WAN-to-DMZ rule 10 state established 'enable'
* set firewall name WAN-to-DMZ rule 1 action 'accept'

## LAN-to-DMZ
* set firewall name LAN-to-DMZ default-action drop
* set firewall name DMZ-to-LAN default-action drop
* set firewall name LAN-to-DMZ enable-default-log 
* set firewall name DMZ-to-LAN enable-default-log
* set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from LAN to web01'
* set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
* set firewall name LAN-to-DMZ rule 10 destination port '80'
* set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
* set firewall name LAN-to-DMZ rule 20 action 'accept'
* set firewall name LAN-to-DMZ rule 20 description 'Allow SSH from mgmt01 to DMZ'
* set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
* set firewall name LAN-to-DMZ rule 20 destination port '22'
* set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
* set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'

## Wazuh Communications
* set firewall name DMZ-to-LAN rule 10 action 'accept'
* set firewall name WAN-to-DMZ rule 10 destination port '1514,1515'
* set firewall name WAN-to-DMZ rule 10 destination address '172.16.200.10'
* set firewall name WAN-to-DMZ rule 10 protocol 'tcp'

## LAN TO WAN
* set firewall name LAN-to-WAN default-action 'drop'
* set firewall name LAN-to-WAN enable-default-log
* set firewall name LAN-to-WAN rule 1 action 'accept'









