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
(Screenshot-of-updated-network-diagram)

===
## Working Notes/Documentation:

### Note-Title-Goes-Here
(info here)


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

===
## Deliverables: