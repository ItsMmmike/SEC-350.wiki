# Segmentation

## Purpose:
* In this lab, we learn how to implement network segmentation onto our Student Enterprise Environment through the use of a new Vyos FW-Mgmt VM which will server as an internal network firewall to separate our LAN and Mgmt networks.
* Additionally, we will be setting up a new Wazuh SIEM server onto our "Jump" VM which will server as a replacement for Log01 (which will be decommissioned)

## Materials:
* FW01 (Vyos VM) 
* FW-Mgmt (Vyos VM)
* WKS01 (Win10 VM)
* Mgmg02 (WinSrv19 VM)
* Jump/"Wazuh" (Ubuntu Server VM)

## Objective:
The completed network diagram should look similar to below:

![image](https://github.com/user-attachments/assets/aaab0b19-cc8e-4e28-b6b8-ad76c4471765)

===
## Working Notes/Documentation:

* [[FW01/FW-Mgmt - Vyos MGMT Configuration]]
* [[Jump - Wazuh Server Configuration]]
* 

### WKS01 Configuration
> 1.) System is connected to the LAN Network in vCenter
>
> 2.) IP Config Setup:
> * IP: [172.16.150.50/24]
> * GW: [172.16.150.2]
> * DNS [172.16.150.2]
>
> 3.) Hostname: "WKS01-Michael"
>
> 4.) Created/Added named user to Local Admin


### Mgmt02 Configuration
> 1.) System is connected to the MGMT Network in vCenter
>
> 2.) IP Config Setup:
> * IP: [172.16.200.11/28]
> * GW: [172.16.200.2]
> * DNS [172.16.200.2]
>
> 3.) Hostname: "Mgmt02-Michael"
>
> 4.) Created/Added named user to Local Admin

===
## Deliverables: