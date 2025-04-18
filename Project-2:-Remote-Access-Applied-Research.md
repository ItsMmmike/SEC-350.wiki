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

### Jump Host Firewall Rules to allow Wireguard Traffic
> Note: This is already configured through running the install script

```bash
# Commands used to allow WG traffic through Firewalld
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --permanent --zone=public --add-masquerade
sudo firewall-cmd --reload

# Verify results
sudo firewall-cmd --list-all
```

Results should look similar to below:

![image](https://github.com/user-attachments/assets/c65ac213-6791-4337-a329-4acb0e819841)

### Install Wireguard via Custom Install Script
* For this project, I created a script in order to install Wireguard onto my Jump system.

* The install script can be found --> [Here](https://github.com/ItsMmmike/SEC-350/blob/main/Week9/wireguard_install.bash)

Install Instructions for Log01/Jump (CentOS 7) works as follows:

```bash
# Download install script
sudo wget https://raw.githubusercontent.com/ItsMmmike/SEC-350/refs/heads/main/Week9/wireguard_install.bash

# Run install script
sudo bash wireguard_install.bash
```

Once the script completes, verify functionality by using the "`sudo wg`" command - which can be used to indicate whether our Wireguard server is up. The results should look similar to below:

![image](https://github.com/user-attachments/assets/09e80b04-5b57-4353-83b3-6ff957e07e87)


### Connecting a Client to the Wireguard VPN Server
In order to connect Traveler to our Wireguard VPN server on Jump, we must first download the Wireguard Client. 
* Downloads for the Wireguard clients can be found on this site: https://www.wireguard.com/install/

Screenshot of the Windows Wireguard GUI Client installed on the Traveler system.

Once we have installed the Wireguard client onto our Traveler system, we then need to transfer the "`client01.conf`" file from our Wireguard Server into our client on Traveler:
* This can be done by first using SSH to connect from Traveler to Jump
* Running the "`cat`" command to display the contents of the "client01.conf" file
* Then copy + pasting the contents of the "client02.conf" file into a "new tunnel" config file on Traveler's Wireguard Client

![image](https://github.com/user-attachments/assets/b24ddd6b-a770-49c5-9d24-53f6f32526bb)

^^ Screenshot of me copying the client config into the Traveler's Wireguard GUI

* From here, you should now be able to activate the connection using the Wireguard GUI Client Panel and verify connectivity to Jump via ping

![image](https://github.com/user-attachments/assets/2eb2fecc-f561-4665-bfcf-ef46f247a42e)

^^ Screenshot of a successful Wireguard connection and pings from Traveler to Jump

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

### Deliverable 1:
![image](https://github.com/user-attachments/assets/ea6c4861-5e1a-4fc5-8b76-f6cfb5cb1537)

^^ Screenshot of me successfully accessing Mgmt02 through Traveler via a Wireguard VPN tunnel.
