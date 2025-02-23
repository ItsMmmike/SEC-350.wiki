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

Configure DNS Forwarding:
> Note: NAT Configuration is not needed on FW-Mgmt as the Mgmt NAT will be configured through FW01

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
> In order to allow network connectivity between the two Firewall/Routers (FW01 + FW-Mgmt), we will be using RIP to share information on each router's connected networks.

On FW01, run the following commands:
```bash
# RIP Routing Configuration on FW01
configure
set protocols rip interface eth2

# Share routes to DMZ Net
set protocols rip network 172.16.50.0/29

# Save Config
commit
save
```

The completed FW01 Config should look similar to below:

![image](https://github.com/user-attachments/assets/13fd14ad-867a-436e-8865-c13112fbcb7a)


On FW-Mgmt, run the following commands:
```bash
# RIP Routing Configuration on FW-Mgmt
set protocols rip interface eth0

# Share routes to Mgmt Net
set protocols rip network 172.16.200.0/28

# Save Config
commit
save
```

The completed FW-Mgmt Config should look similar to below:

![image](https://github.com/user-attachments/assets/11ec3dff-7235-49ed-8e70-66239d91b85d)


