# Network Firewalls

## Purpose:
* In this lab, we learn how to configure Firewall Rules and Zones to restrict network traffic between the WAN, DMZ, LAN, and MGMT segments within our student enterprise networks.

## Materials:
* FW01 (Vyos VM)
* FW-Mgmt (Vyos VM)

===
## Working Notes/Documentation:



==

### Configuring Firewall Zones (FW01)
> In order to be able to implement firewall policies onto our VYOS firewall/routers, we must first create the necessary Firewall Zones for the WAN, DMZ, and LAN Networks on FW01.

```bash
# Configuring Firewall Zones to FW01 Interfaces
configure
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

# Save Configuration
commit
save

```

### Configuring Default Drop & Logging Rules for WAN + DMZ (FW01)

```bash
# Configuring Firewalls for WAN + DMZ
configure
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log

# Assign Firewalls to Zones
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save

```

### Adding Firewall Rule to allow HTTP Inbound (FW01)
> In order to allow http traffic to travel from the WAN to DMZ network, we would need to configure a new firewall rule to allow this traffic to travel through our network.

```bash
# Add/Create firewall rule to allow HTTP inbound from WAN to DMZ
configure
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp

# Save Config
commit
save

```

### Adding Firewall Rule to allow Established Outbound traffic
> Rule needed to allow enabled connections to be able to send traffic back outside the network, needed for services such as HTTP to work properly.

```bash
# Add/Create firewall rule to allow Outbound Established traffic (DMZ to WAN)
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable

# Save Config
commit
save

```

### Configuring DMZ to LAN Firewalls

```bash
# Create firewall rules for DMZ + LAN traffic w/ default drop and logging enabled
configure
set firewall name LAN-to-DMZ default-action drop
set firewall name LAN-to-DMZ enable-default-log 
set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN enable-default-log

# Assign Firewalls to Zones
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN 
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ 

# Save Config
commit
save

```

### Allow Wazuh agent network traffic through DMZ-to-LAN firewall

```bash
# Create Firewall rule to allow Wazuh agent network traffic from DMZ to LAN
configure
set firewall name DMZ-to-LAN rule 10 description "wazuh agent communications with wazuh server"
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 protocol tcp

# Save Config
commit
save

```

### Allow established Wazuh agent Connection Outbound Traffic

```bash
# Add/Create firewall rule to allow Outbound Established traffic (LAN to DMZ)
configure
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 state established enable

# Save Config
commit
save

```

### Allow LAN users to connect to WAN

```bash
# Configure default drop and logging for LAN to WAN firewall
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log 

# Configure LAN to WAN firewall rule to allow all outbound traffic
set firewall name LAN-to-WAN rule 1 action accept

# Configure default drop and logging for WAN to LAN firewall
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log 

# Allow established connections to travel back from WAN to LAN
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable

# Assign Firewalls to Zones
set zone-policy zone WAN from LAN firewall name LAN-to-WAN 
set zone-policy zone LAN from WAN firewall name WAN-to-LAN 

# Save Config
commit
save

```

### Configure Additional Firewall rules to allow LAN Traffic to DMZ (FW01)

```bash
# Enter Vyos Config Mode
configure

# Firewall Rules to allow LAN HTTP Traffic to Web01
set firewall name LAN-to-DMZ rule 10 description "Allow LAN HTTP to Web01"
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp

# Firewall Rules to allow LAN SSH Traffic from Mgmt01 to DMZ
set firewall name LAN-to-DMZ rule 11 description "Allow LAN to DMZ SSH from Mgmt01"
set firewall name LAN-to-DMZ rule 11 action accept
set firewall name LAN-to-DMZ rule 11 source address 172.16.150.10
set firewall name LAN-to-DMZ rule 11 destination port 22
set firewall name LAN-to-DMZ rule 11 protocol tcp

# Firewall Rule to allow Outbound Established traffic on DMZ to return to LAN
set firewall name DMZ-to-LAN rule 1 description "Allow Outbound Established traffic to LAN"
set firewall name DMZ-to-LAN rule 1 action accept
Set firewall name DMZ-to-LAN rule 1 state established enable

# Save Config
commit
save

```

### FW-Mgmt Config

```bash
# Enter Vyos Config Mode
configure

# Configuring Firewall Zones to FW-Mgmt Interfaces
configure
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1

# Assign Firewalls to Zones
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT

# Default Drop and Logging for MGMT to LAN
set firewall name MGMT-to-LAN default-action drop
set firewall name MGMT-to-LAN enable-default-log 

# Default Drop and Logging for LAN to MGMT
set firewall name LAN-to-MGMT default-action drop
set firewall name LAN-to-MGMT enable-default-log 

### == Firewall Rules ==

# Allow established connections to travel back from LAN to MGMT
set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable

# Create Firewall rule to allow Wazuh agent network traffic from LAN to MGMT
configure
set firewall name LAN-to-MGMT rule 10 description "wazuh agent communications with wazuh server"
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall name LAN-to-MGMT rule 10 protocol tcp

# Create Firewall rule to allow SSH Mgmt01 network traffic to Wazuh Server from LAN to MGMT
configure
set firewall name LAN-to-MGMT rule 11 description "Allow Mgmt01 SSH to Wazuh Server"
set firewall name LAN-to-MGMT rule 11 action accept
set firewall name LAN-to-MGMT rule 11 source address 172.16.150.10
set firewall name LAN-to-MGMT rule 11 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 11 destination port 22
set firewall name LAN-to-MGMT rule 11 protocol tcp

# Create Firewall rule to allow HTTPS Mgmt01 network traffic to Wazuh Server from LAN to MGMT
configure
set firewall name LAN-to-MGMT rule 12 description "Allow Mgmt01 HTTPS to Wazuh Server"
set firewall name LAN-to-MGMT rule 12 action accept
set firewall name LAN-to-MGMT rule 12 source address 172.16.150.10
set firewall name LAN-to-MGMT rule 12 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 12 destination port 443
set firewall name LAN-to-MGMT rule 12 protocol tcp

# Allow established connections to travel back from MGMT to LAN
set firewall name MGMT-to-LAN rule 1 action accept
set firewall name MGMT-to-LAN rule 1 state established enable

# Create Firewall rule to allow MGMT devices to initiate any connection to LAN
set firewall name MGMT-to-LAN rule 10 description "Allow all MGMT to LAN traffic"
set firewall name MGMT-to-LAN rule 10 action accept
set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24

# Create Firewall rule to allow MGMT devices to initiate any connection to DMZ
set firewall name MGMT-to-LAN rule 11 description "Allow all MGMT to DMZ traffic"
set firewall name MGMT-to-LAN rule 11 action accept
set firewall name MGMT-to-LAN rule 11 destination address 172.16.50.0/24

```

===
## Deliverables:

### Deliverable 1:
![image](https://github.com/user-attachments/assets/2491b717-d375-4a76-a3b4-588bfaa6af7a)

Figure 1: Screenshot of me viewing a [WAN-TO-DMZ-default-D] log entry on my FW01.

### Deliverable 2:
![image](https://github.com/user-attachments/assets/32994005-f0d1-4adc-8842-15b4ffa227d2)

Figure 2: Screenshot of a failed wget connection to my Web01 server from RW01 followed by a successful http connection to Web01 via web browser.

### Deliverable 3:
![image](https://github.com/user-attachments/assets/94b8867b-7bf4-4943-8d3a-cd74c4ccb273)

Figure 3: Screenshot of the logs on FW01 showing a drop message from Web01 to the Wazuh Server on Port TCP 1514.

### Deliverable 4:
![image](https://github.com/user-attachments/assets/22b550f2-a537-4cfe-b76a-1b4cb46ff1b1)

Figure 4: Screenshot of my new LAN-to-DMZ rule 1 allowing established connection back through my LAN-to-DMZ firewall.

### Deliverable 5:
![image](https://github.com/user-attachments/assets/6b3f04fb-c4f5-4ab9-a78d-52f2c5bc2067)

Figure 5: Screenshot showing a successful LAN-to-WAN browsing session from Wks01 to “champlain.edu”.

### Deliverable 6:
![image](https://github.com/user-attachments/assets/c04b0612-88f2-4ee3-9ab9-3b18d1b6ee2b)

Figure 6: Screenshot showing a successful web session between Wks01 and Web01 (172.16.50.3).

### Deliverable 7:
![image](https://github.com/user-attachments/assets/9d1ac781-98da-4662-acd9-a68ce4afdd41)

![image](https://github.com/user-attachments/assets/97dc855b-673a-4a3c-948e-37eb15718e7f)

Figures 7.1 + 7.2: Screenshots showing the Wazuh Server successfully receiving logs for a ssh fail-login event on Web01 for the “testwazuhafterfirewall” user. This shows that the Wazuh Agent on Web01 can still reach the server after FW01 was configured.

### Deliverable 8:
![image](https://github.com/user-attachments/assets/1a9ff08c-9eb1-4594-9f03-e913a928d394)

Figure 8: Screenshot of me on Mgmt02 following my FW-Mgmt configuration, showing a successful “wget” of the Web01 webpage, pings to Mgmt01 (172.16.150.10), as well as an unsuccessful ping to “champlain.edu” due to the new firewall rules.

### Deliverable 9:
![image](https://github.com/user-attachments/assets/378595a8-4e22-469f-a8b4-433cd38c6667)

Figure 9: Screenshot of the output of the “show zone” command on FW-Mgmt.

### Deliverable 10:
![image](https://github.com/user-attachments/assets/13faf0d2-a069-4d4b-ac31-d61d6c08214c)

Figure 10: Screenshot of the output for the “show firewall name LAN-to-MGMT” command on FW-Mgmt.

### Deliverable 11:
![image](https://github.com/user-attachments/assets/4a7735b9-1029-4468-a13b-400da85c3efb)

Figure 11: Screenshot of the output for the “show firewall name MGMT-to-LAN” command on FW-Mgmt.

### Deliverable 12:
![image](https://github.com/user-attachments/assets/f115b516-016c-451b-bb77-f8484280d3f7)

![image](https://github.com/user-attachments/assets/a1ac39f4-bc13-438e-a7c6-c1a9660dbc9d)

Figures 12.1 + 12.2: Screenshots of an unsuccessful ssh login from Mgmt01 to Web01 using the “fw-mgmt-test” user as well as the Wazuh Server successfully logging the security event.