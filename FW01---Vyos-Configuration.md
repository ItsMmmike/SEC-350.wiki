# FW01 - Vyos Configuration

## Notes/Documentation:

### Configuring Hostname
```bash
# Command used to configure hostname on a Vyos firewall router
configure
set system host-name <hostname-here>
commit
save
exit
```

### Configuring Interfaces
```bash
# Command used to show Vyos network interfaces
configure
show interfaces
```
The output should look similar to below:

![image](https://github.com/user-attachments/assets/8b39f1be-6ed7-4669-ac0e-2c7126e1679a)

```bash
# In the event that DHCP is enabled, run the following commands below to remove the DHCP configuration from the interfaces
configure
delete interfaces ethernet <eth#> address dhcp ## Repeat for each affected adapter as necessary
```

From here, we can now configure the network adapters for use in our SEC-350 student environment:
```bash
# Configures a descriptive name for each network adapter (Repeat for each interface as necessary)
configure
set interfaces ethernet <eth#> description <Interface-Name-Goes-Here>

# Configures the IP Address for the specified Network Interface (Also repeat as necessary)
set interfaces ethernet <eth#> address <IP-Address/MASK>

# Apply + Save Configuration
commit
save
```

The resulting configuration should look similar to below:

![image](https://github.com/user-attachments/assets/4e04dca4-fa8b-4138-a44b-afbf61da48de)


### Configuring Gateway + DNS
```bash
# Configures the default gateway for the FW01
configure
set protocols static route 0.0.0.0/0 next-hop <Upstream-GW> ## (ex. 10.0.17.2)
set system name-server <Upstream-GW> ## Same as above ^^
commit
save
```
From here you can verify if the configuration was successful by pinging an external hosts such as "google.com":

![image](https://github.com/user-attachments/assets/28f129b3-6cc8-4ce6-803d-19e6ac2d25e4)

### Configuring NAT + DNS Forwarding
For this network environment, we need to configure NAT and DNS forwarding to allow network connectivity onto our DMZ Network:

```bash
# Configures NAT Forwarding on FW01 (DMZ NAT to WAN)
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit 
save

# Configures DNS Forwarding on FW01 (allows DNS requests to be forwarded from DMZ interface)
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```
To verify working config, hosts on the DMZ Net should now be able to ping out to "google.com" (ex. Web01 or Log01):

![image](https://github.com/user-attachments/assets/624a4a4e-6043-4e19-9a27-cfc28d53cee8)

***
## Other Notes

### Clearing Terminal Screen
* Press "`Ctrl + L`" in the event that you need to clear the output on your current vyos terminal screen
