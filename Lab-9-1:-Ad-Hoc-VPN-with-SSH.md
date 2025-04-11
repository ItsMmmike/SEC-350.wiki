# Ad Hoc VPN with SSH

## Purpose:
(info here)

## Materials:
(materials-here)

## Objective:
(brief lab details here)
(Screenshot)

===
## Working Notes/Documentation:

### Command used to Access Mgmt02 via VPN from Traveler
Command essentially uses the SSH command to connect to the Jump System, which can then be used to open a RDP connection to Mgmt02

```powershell
# SSH from Traveler to Jump, then RDP into Mgmt02
ssh -N -L 13389:<Windows-Server-IP>:3389 <jump-user@<edge02-IP> -N -p 22

```

> [!NOTE]
> Make sure to enable RDP on your Windows Mgmt02 Server before testing command, else you will not be able to connect to this host via RDP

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