# Port Forwarding and Jump Boxes

## Purpose:
* In this lab, we learn how to configure Port Forwarding on our FW01 to allow public WAN access to services hosted on our DMZ Network
* Additionally we learn how to setup and secure a new "Jump" box on our network to allow remote management of our network environment from WAN

## Materials:
* RW01
* FW01
* Web01
* Log01 (Jump)
* Wazuh

## Objective:
The completed/updated network configuration should look similar to below:

![image](https://github.com/user-attachments/assets/c6095c01-1d98-4626-abfe-55321f5df4bb)

===
## Working Notes/Documentation:

* [[Web01 Web Server Port Forwarding]]
* [[Jump Box Configuration]]

### Removing Static Route on RW01
> For this lab activity, we need to remove the DMZ Net static route on RW01 in order to configure port forwarding for Web01 and Jump.

To do this, open a new terminal on RW01 and run the following command:

```bash
# Shows current static routes on system
ip route

# Removes a static route
ip route del <Network-IP/CIDR-Subnet>

```

> [!NOTE]
> If you configured your static route via NetworkManager (nmtui), you will need to remove your static route using that utility to ensure that the network changes take place on your system. (Also make sure to restart your NetworkManager to ensure the new changes apply)

Screenshot of me using `nmtui` to remove the configured static route to our DMZ Net (172.16.50.0/29):

![image](https://github.com/user-attachments/assets/6db36741-3512-40d5-bac7-d08a26e3be75)

As shown below, we have successfully removed the static route to our DMZ Network on RW01:

![image](https://github.com/user-attachments/assets/a217948b-33a9-4a55-a009-f3e3fb150d67)

===
## Deliverables:

### Deliverable 1:

![image](https://github.com/user-attachments/assets/4f5e8f6c-f4b4-46dd-a086-88e76ab0095f)

Figure 1: Screenshot of the “ip route” command being used on RW01 to show that the DMZ Network static route is no longer present.

### Deliverable 2:

![image](https://github.com/user-attachments/assets/1c90684f-91b9-4aef-bccb-61b4efd51885)

Figure 2: Screenshot of a successful curl from RW01 to my FW01’s eth0 interface IP Address [10.0.17.160].

### Deliverable 3:

![image](https://github.com/user-attachments/assets/84367c99-1b65-498f-9f35-8a3eea5de92f)

Figure 3: Screenshot of me successfully configuring the hostname and IP address for my Jump system. Additionally, Jump is able to curl web01 [172.16.50.3].

### Deliverable 4:

![image](https://github.com/user-attachments/assets/dbc21445-dd60-48b4-953e-c3a5c1cc783c)

Figure 4: Screenshot of a successful passwordless login from RW01 to Jump, which is being port forwarded from FW01 via tcp/22.

### Deliverable 5:

![image](https://github.com/user-attachments/assets/68ee2a85-d91a-4dcd-b1bc-f916b833c1f2)

Figure 5: Screenshot of me using my Wazuh Server Dashboard to verify the successful registration of my jump server’s agent.