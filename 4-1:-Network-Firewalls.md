# Network Firewalls

## Purpose:
* In this lab, we learn how to configure Firewall Rules and Zones to restrict network traffic between the WAN, DMZ, LAN, and MGMT segments within our student enterprise networks.

## Materials:
* FW01 (Vyos VM)
* FW-Mgmt (Vyos VM)

## Objective:
(brief lab details here)
(Screenshot)

===
## Working Notes/Documentation:



==

### Configuring Firewall Zones (FW01)
> In order to be able to implement firewall policies onto our VYOS firewall/routers, we must first create the necessary Firewall Zones for the WAN, DMZ, and LAN Networks on FW01.

```bash
# Configuring Firewall Zones to FW01 Interfaces
configure
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

# Save Configuration
commit
save

```

### Configuring Default Drop & Logging Rules for WAN + DMZ (FW01)

```bash
# Configuring Firewalls for WAN + DMZ
configure
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log

# Assign Firewalls to Zones
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save

```


===
## Deliverables: