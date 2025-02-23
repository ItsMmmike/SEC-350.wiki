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

(check to see if dns forward is needed here)
maybe just add an "allow-from" here?

```

### FW-Mgmt Basic Configuration

Configuring Hostname:
```bash
# Command used to configure hostname on a Vyos firewall router
configure
set system host-name fw-mgmt-michael
commit
save
exit
```

Configuring Network Interfaces:
```bash
# Configures a descriptive name for each network adapter
configure
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth1 description SEC350-MGMT

# Configures the IP Address for the specified Network Interface (Also repeat as necessary)
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28

# Apply + Save Configuration
commit
save
```

After completing this configuration of FW-Mgmt, the interfaces should look similar to below:

![image](https://github.com/user-attachments/assets/7f953877-52a6-4a04-8e86-d98707ee84dc)

Configure Default GW + DNS:
```bash
# Configures the default gateway for FW-Mgmt
configure
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
commit
save
```

Configure NAT + DNS Forwarding:
```bash


# Configures DNS Forwarding on FW01 (allows DNS requests to be forwarded from DMZ interface)
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
```


### Configuring RIP Routing from FW-Mgmt to FW01
