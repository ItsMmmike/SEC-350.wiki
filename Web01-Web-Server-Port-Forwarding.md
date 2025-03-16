# Web01 Web Server Port Forwarding

## Working Notes/Documentation:

### Configuring Web01 Port Forwarding on FW01
> Here we set a new NAT Destination Rule to allow external devices on the WAN to access Web01's Web Server via FW01's Address on Port 80.

To configure Web01 Port Forwarding on FW01, use the following commands below:

```bash
# Enter Config Mode
configure

# Add new NAT Destination Rule
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80

# Save Configuration
commit
save

```

This should now look similar to below:

![image](https://github.com/user-attachments/assets/4400d2a6-e5a4-4804-92d3-5a17b4b73894)

From here, we can verify successful configuration by using RW01 to browse to Web01, which should now be port forwarded through FW01 (10.0.17.160):

![image](https://github.com/user-attachments/assets/62805bec-0d65-42b9-a5c9-2cfe049c1cf1)

