# Segmentation

## Purpose:
* In this lab, we learn how to implement network segmentation onto our Student Enterprise Environment through the use of a new Vyos FW-Mgmt VM which will serve as an internal network firewall to separate our LAN and Mgmt networks.
* Additionally, we will be setting up a new Wazuh SIEM server onto our "Jump" VM which will replace Log01 (soon to be decommissioned)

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

### Deliverable 1:

![image](https://github.com/user-attachments/assets/749ba21f-a2f6-4078-a5f6-fa33bf85894a)

Figure 1: Screenshot of me using a CMD Terminal on WKS01 to show the outputs for the “whoami” and “hostname” commands, as well as a successful ping to “champlain.edu”.

### Deliverable 2:

![image](https://github.com/user-attachments/assets/a79e59c8-5a3f-4d38-a64e-687cc97e435b)

Figure 2: Screenshot of me successfully browsing to the webserver on my Web01 [172.16.50.3]  from Wks01.

### Deliverable 3:

![image](https://github.com/user-attachments/assets/6413cccf-28a6-4262-9a93-0656d77afe93)

Figure 3: Screenshot of me using a Powershell terminal on Mgmt02 to show the outputs for the “whoami” and “hostname” commands, as well as a successful ping to “champlain.edu”.

### Deliverable 4:

![image](https://github.com/user-attachments/assets/3601e0bc-0abc-454a-899f-791ab99b78d0)

Figure 4: Screenshot of me using my named admin user on my Wazuh Server to successfully pinging “google.com” as well as curl the contents of my Web01 web server [172.16.50.3].

### Deliverable 5:

![image](https://github.com/user-attachments/assets/69bab20f-4513-4cc3-bb12-4b9b87ba8378)

Figure 5: Screenshot of me using SSH to access my Wazuh Server from Mgmt01, successfully pinging “google.com” as well as running a traceroute to “champlain.edu”.

### Deliverable 6:

![image](https://github.com/user-attachments/assets/25557268-c20e-4e61-86fd-b61d315e4ce8)

Figure 6: Screenshot of a successful ping from Web01 to my Wazuh Server.

### Deliverable 7:

![image](https://github.com/user-attachments/assets/e196a3da-de2f-48be-b580-852c1c784b9a)

![image](https://github.com/user-attachments/assets/623fe9e8-84ce-4f7b-9bef-765cc7fce655)

Figures 7.1 + 7.2: Screenshots of my Vyos Configurations for my “FW01” and “FW-Mgmt” Firewall/Router VMs.

