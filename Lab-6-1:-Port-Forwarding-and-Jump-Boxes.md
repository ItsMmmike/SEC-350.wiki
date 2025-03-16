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