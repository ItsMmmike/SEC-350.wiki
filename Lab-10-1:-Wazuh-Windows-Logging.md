# Wazuh - Windows Logging

## Purpose:
* In this lab we learn how to add Windows Clients onto Wazuh in order to increase visibility of security events as well as enable monitoring of Windows related events. Additionally, we research how to enable Windows AD traffic through a firewall to allow workstations across the firewall to authenticate/login to the Active Directory Domain.

## Materials:
* WKS01 (Win10)
* Mgmt02 (WinSrv19)
* Wazuh/"Old-Jump" (Ubuntu)
* FW-Mgmt (Vyos)

## Objective:
(brief lab details here)
(Screenshot)

===
## Working Notes/Documentation:

### Configuring Firewall Rules to allow WKS AD Join and Authentication (FW-Mgmt)
On FW-Mgmt, the following Firewall Rule will need to be created to allow AD communication between and Active Directory Domain Server and Client device:

```bash
# Enter config mode
configure

# Allow AD Communication from LAN to MGMT (TCP)
set firewall name LAN-to-MGMT rule 14 action 'accept'
set firewall name LAN-to-MGMT rule 14 description 'Allow AD comms to MGMT NET TCP'
set firewall name LAN-to-MGMT rule 14 destination port '53,88,135,137,139,389,445,464,636,3268-3269,5722,9389,49152-65535'
set firewall name LAN-to-MGMT rule 14 protocol 'tcp'

# Allow AD Communication from LAN to MGMT (UDP)
set firewall name LAN-to-MGMT rule 15 action 'accept'
set firewall name LAN-to-MGMT rule 15 description 'Allow AD comms to MGMT NET UDP'
set firewall name LAN-to-MGMT rule 15 destination port '53,88,123,137-138,389,445,464,49152-65535'
set firewall name LAN-to-MGMT rule 15 protocol 'udp'


# Save configuration
commit
save

```


===
## Deliverables: