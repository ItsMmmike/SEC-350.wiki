# FW01 - Vyos LAN Configuration

## Working Notes/Documentation:

### Configuring LAN NAT + DNS Forwarding
For Lab 2.2, we need to configure NAT and DNS Forwarding to allow network connectivity into our LAN Network:

```
# Configures NAT Forwarding on FW01 (LAN NAT to WAN)
configure
set nat source rule 11 description "NAT FROM LAN to WAN"
set nat source rule 11 outbound-interface eth0
set nat source rule 11 source address 172.16.150.0/24
set nat source rule 11 translation address masquerade
commit 
save

# Configures DNS Forwarding on FW01 (allows DNS requests to be forwarded from LAN interface)
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system
commit
save
```

* From here, devices on the LAN Network should now be able to resolve external DNS and ping the internet:

![image](https://github.com/user-attachments/assets/3360d48c-0978-4ac0-85a1-2ddea358c666)
> Screenshot of Mgmt01 successfully pinging "google.com" while on the LAN Network