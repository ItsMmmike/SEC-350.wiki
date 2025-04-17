# Remote Access Applied Research Project

## Purpose:
In this research project, we work together in groups in order to test and implement a VPN solution to allow remote access from our Traveler system into our internal Mgmt02 system via RDP. Specifically for my group, we decided to use Wireguard (on our jump box) as this met the requirements for our needs and seemed relatively simple to setup.

## Materials:
* Edge02 (Vyos)
* Jump/"Log01" (CentOS 7)
* Traveler
* Wireguard (CMD/GUI)

## Objective:
The completed configuration should look similar to below:

![image](https://github.com/user-attachments/assets/c64cf5af-e695-4f8c-a1d2-e47cf3d1a55b)


===
## Working Notes/Documentation:

### Add Firewall Rules to Allow and Port Forward Wireguard (Edge02)
> Firewall Rules needed in order to ensure Wireguard VPN network traffic can be reached outside of the network by Traveler Client

```bash

# Enter Config Mode
configure

# Allow Wireguard traffic from WAN to JUMP
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 description 'Allow Wireguard from WAN to JUMP'
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 20 destination port 51820
set firewall name WAN-to-DMZ rule 20 protocol udp

# Add NAT Forward Rule for Wireguard
set nat destination rule 20 description 'WG->JUMP'
set nat destination rule 20 destination port 51820
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol udp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 51820

# Save Configuration
commit
save
```

### Update Jump Host Firewall Rules to allow Wireguard Traffic

```bash
# Commands used to allow WG traffic through Firewalld
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --permanent --zone=public --add-masquerade
sudo firewall-cmd --reload

# Verify results
sudo firewall-cmd --list-all
```

Results should look similar to below:

![image](https://github.com/user-attachments/assets/2e35dc79-7bea-42a8-a5c5-563a1d96608e)


***
## Troubleshooting:

### Enable WAN Access for Jump

> **You may need to enable WAN access for Jump via Firewall Rule on Edge02 in order to download the necessary packages needed to install/run wireguard on the system.

Below are the firewall rules necessary to enable WAN access for Jump on the DMZ Network:

```bash
# Enter Config Mode
configure

# Firewall Rule used to give WAN access to Jump
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 description "Allow Jump to WAN"
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4

# Set Config
commit
```

>[!NOTE]
> Remember to disable the rule above once you have configured everything!

```bash
# Enter Config Mode
configure

# Command used to disable temp rule above
set firewall name DMZ-to-WAN rule 999 disable

# Save Config
commit
save
```

## Useful Resources:
* https://unix.stackexchange.com/questions/270008/retrieve-name-of-the-active-network-interface-only

===
## Deliverables: