# Wazuh - Windows Logging

## Purpose:
* In this lab we learn how to add Windows Clients onto Wazuh in order to increase visibility of security events as well as enable monitoring of Windows related events. Additionally, we research how to enable Windows AD traffic through a firewall to allow workstations across the firewall to authenticate/login to the Active Directory Domain.

## Materials:
* WKS01 (Win10)
* Mgmt02 (WinSrv19)
* Wazuh/"Old-Jump" (Ubuntu)
* FW-Mgmt (Vyos)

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

### Configuring DNS Reverse Lookup Scopes for multiple Subnets + WKS01 AD Domain Join
> Note: Pre-Req for this task is to first configure the Firewall Rules for FW-Mgmt mentioned above - otherwise you will not be able to join WKS01 to the domain.

In the event that you have devices that need to be domain joined on multiple different subnets, you must first

This can be done by completing the following steps:
* On your Domain's ADDS + DNS server --> Open Server Manager > Select Tools > Open DNS Manager
* Navigate to your Domain's Reverse Lookup Zone Records
* Create 2 new Reverse Lookup Scope (Specifying the subnets for both the LAN (172.16.150.0) and MGMT (172.16.200.0) networks.

Your new Reverse Lookup Zone Scopes should look similar to below:

![image](https://github.com/user-attachments/assets/b0fa98df-38be-49ec-8663-b14e5fe6f859)

==
Now that our DNS server is setup on Mgmt02, we can now proceed with joining WKS01 to the domain.

>[!NOTE]
> You will first need to modify the IP configuration for WKS01 to point to Mgmg02's DNS server (172.16.200.11) in order to be able to join WKS01 to the Domain.

Once WKS01 is domain joined, you should now be able to log into a Domain Account similar to below:

![image](https://github.com/user-attachments/assets/34196d05-6045-4e7d-8f09-8bb674d85467)


===
## Deliverables:

### Deliverable 1:

^^ Screenshot of Active Directory Domain Services successfully installed on Mgmt02 as well as me successfully joining WKS01 to my "michael.local" AD domain as my named "michael" AD Domain User.

### Deliverable 2:


^^ Screenshot of me successfully installing Wazuh Agents to both WKS01 and Mgmt02 and viewing their registration in the Wazuh Dashboard.

### Deliverable 3:

^^ Screenshot of me viewing a successful WKS01 login event for my "michael@michael.local" user on the Wazuh Dashboard.

### Deliverable 4:

^^ Screenshot of me viewing an unsuccessful WKS01 login event for "eviluser@michael.local" on the Wazuh Dashboard.

### Deliverable 5:

^^ Screenshot of me viewing a successful Mgmt02 RDP login event for my "michael@michael.local" user on the Wazuh Dashboard.

### Deliverable 6:

^^ Screenshot of me viewing an unsuccessful Mgmt02 RDP login event for my "michael@michael.local" user on the Wazuh Dashboard due to incorrect credentials.