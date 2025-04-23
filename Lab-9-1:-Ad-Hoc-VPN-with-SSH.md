# Ad Hoc VPN with SSH

## Purpose:
* In this lab, we learn how to create an Ad Hoc VPN using SSH and Port Forwarding in order to allow secure remote access into our student enterprise networks.

## Materials:
* Traveler (Win10)
  * Remote Desktop Protocol
  * SSH
* Jump (CentOS 7)
* Mgmt02 (WinSrv19)
* Edge02 (Vyos)
* FW-Mgmt (Vyos)

===
## Working Notes/Documentation:

### Command used to Access Mgmt02 via VPN from Traveler
Command essentially uses the SSH command to connect to the Jump System, which can then be used to open a RDP connection to Mgmt02

```powershell
# SSH from Traveler to Jump, then RDP into Mgmt02
ssh -N -L 13389:<Windows-Server-IP>:3389 <jump-user@<edge02-IP> -p 22

```

> [!NOTE]
> Make sure to enable RDP on your Windows Mgmt02 Server before testing command, else you will not be able to connect to this host via RDP

* Once you run the command, you can then open the RDP client on Traveler and connect to Mgmt02 using the following IP and port:

![{7C808339-60D7-477B-A6DA-C55160075E67}](https://github.com/user-attachments/assets/14234979-ccbe-4789-ba82-3b7b7a5a5b23)

![{79019D91-D7E7-4171-AA9E-FDBA987E9513}](https://github.com/user-attachments/assets/e478eb04-1a46-43d2-b854-bf471e2f677f)


### Firewall Rules (Edge02)

```bash
# Enter config mode
config

## Allow RDP to Mgmt02 from Jump
set firewall name DMZ-to-LAN rule 15 action 'accept'
set firewall name DMZ-to-LAN rule 15 description 'jump RDP access to Mgmt02'
set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.11'
set firewall name DMZ-to-LAN rule 15 destination port '3389'
set firewall name DMZ-to-LAN rule 15 protocol 'tcp'
set firewall name DMZ-to-LAN rule 15 source address '172.16.50.4'

# Save config
commit save
```

### Firewall Rules (FW-Mgmt)

```bash
# Enter config mode
config

## Allow RDP to Mgmt02 from Jump
set firewall name LAN-to-MGMT rule 13 action 'accept'
set firewall name LAN-to-MGMT rule 13 description 'jump RDP access to Mgmt02'
set firewall name LAN-to-MGMT rule 13 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 13 destination port '3389'
set firewall name LAN-to-MGMT rule 13 protocol 'tcp'
set firewall name LAN-to-MGMT rule 13 source address '172.16.50.4'

# Save config
commit save
```

### Command used to test tcp RDP Network connection from Jump to Mgmt02

```bash
# Command used to test tcp connection
(echo > /dev/tcp/<target-host-ip>/<target-port>) >/dev/null 2>&1 && echo "up" || echo "down"
```

If the tcp connection is successful, you will see "up" --> Else if the progress hangs or your see "down" > The TCP port is not open or available on the target host system