# FW01 FW Mgmt - Vyos MGMT Configuration

## Working Notes/Documentation:

### Configuring NAT Rules for MGMT Network on FW01

```bash
# Configures NAT Forwarding on FW01 (MGMT NAT to WAN)
configure
set nat source rule 12 description "NAT FROM MGMT to WAN"
set nat source rule 12 outbound-interface eth0
set nat source rule 12 source address 172.16.200.0/28
set nat source rule 12 translation address masquerade
commit 
save


```


### Configuring RIP Routing from FW-Mgmt to FW01
