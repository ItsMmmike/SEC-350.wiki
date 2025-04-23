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

Useful Resource Article:
* [Link Here](https://www.reddit.com/r/sysadmin/comments/vlwjtn/which_ports_are_required_for_a_ad_over_a_vlans/)

### Configuring DNS Reverse Lookup Scopes for multiple Subnets + WKS01 AD Domain Join
> Note: Pre-Req for this task is to first configure the Firewall Rules for FW-Mgmt mentioned above - otherwise you will not be able to join WKS01 to the domain.

In the event that you have devices that need to be domain joined on multiple different subnets, you must first

This can be done by completing the following steps:
* On your Domain's ADDS + DNS server --> Open Server Manager > Select Tools > Open DNS Manager
* Navigate to your Domain's Reverse Lookup Zone Records
* Create 2 new Reverse Lookup Scope (Specifying the subnets for both the LAN (172.16.150.0) and MGMT (172.16.200.0) networks.

Your new Reverse Lookup Zone Scopes should look similar to below:

![image](https://github.com/user-attachments/assets/b0fa98df-38be-49ec-8663-b14e5fe6f859)

==\
Now that our DNS server is setup on Mgmt02, we can now proceed with joining WKS01 to the domain.

>[!NOTE]
> You will first need to modify the IP configuration for WKS01 to point to Mgmg02's DNS server (172.16.200.11) in order to be able to join WKS01 to the Domain.

Once WKS01 is domain joined, you should now be able to log into a Domain Account similar to below:

![image](https://github.com/user-attachments/assets/34196d05-6045-4e7d-8f09-8bb674d85467)


===
## Deliverables:

### Deliverable 1:
![image](https://github.com/user-attachments/assets/99adb393-737a-41ba-b6c1-453975e2fb10)

^^ Screenshot of Active Directory Domain Services successfully installed on Mgmt02 as well as me successfully joining WKS01 to my "michael.local" AD domain as my named "michael" AD Domain User.

### Deliverable 2:
![image](https://github.com/user-attachments/assets/93b7981a-1e09-43a4-85ec-c498ee73ca7b)

^^ Screenshot of me successfully installing Wazuh Agents to both WKS01 and Mgmt02 and viewing their registration in the Wazuh Dashboard.

### Deliverable 3:
![image](https://github.com/user-attachments/assets/14a035b7-0d55-4ebe-981b-68a84193e0fa)

^^ Screenshot of me viewing a successful WKS01 login event for my "michael[at]michael.local" user on the Wazuh Dashboard.

### Deliverable 4:
![image](https://github.com/user-attachments/assets/2419c154-0ae4-40ac-a55c-62a2efd04512)

![image](https://github.com/user-attachments/assets/8ca3ecd6-4825-45a8-978e-a0a821da640d)

^^ Screenshots of me viewing an unsuccessful WKS01 login event for "eviluser[at]michael.local" on the Wazuh Dashboard.

### Deliverable 5:
![image](https://github.com/user-attachments/assets/d3817911-8338-47a3-9c18-eee36af8cf59)

![image](https://github.com/user-attachments/assets/c0992ad1-fbf9-4b19-a6ed-94c15199e7c4)

^^ Screenshots of me viewing a successful Mgmt02 RDP login event for my "michael[at]michael.local" user on the Wazuh Dashboard.

### Deliverable 6:
![image](https://github.com/user-attachments/assets/3c79c81a-10f4-4c64-ba74-fb2c673b7a0d)

![image](https://github.com/user-attachments/assets/ca1547f7-651d-4e69-a0df-3a293aa21b20)

^^ Screenshots of me viewing an unsuccessful Mgmt02 RDP login event for my "michael[at]michael.local" user on the Wazuh Dashboard due to incorrect credentials.