# Routing & DMZ

## Purpose:
* In this lab we configure the basic network infrastructure for our SEC-350 student environment. This network consists of a Vyos FW01 VM (EXT Router/Firewall), a Xubuntu RW01 VM (EXT Client), a Rocky Web01 VM (DMZ Web Server), and a Centos 7 Log01 VM (DMZ Logging Server) which will be configured for use in future labs.

## Materials:
* x1 Vyos VM (FW01)
* x1 Xubuntu VM (RW01)
* x1 Rocky VM (Web01)
* x1 Centos7 VM (Log01)

## Objective:
The completed network configuration should look similar to below:
(Screenshot)

===
## Working Notes/Documentation:

* [[FW01 - Vyos Configuration]]
* [[Log01 - Rsyslog Server/Client Configuration]]

### Configuring a Static Route on RW01
> Note: A static route is needed on RW01 in order to be able to connect to devices on our DMZ Net
* In order to configure a new static route on RW01, I first opened a new terminal and ran `nmtui`
* From here, 

(Screenshot)

### Enabling "yum" Updates on CentOS7 (Post EOL)
> In order to install/update new packages on our CentOS7, we need to update the system's yum repository lists to point to CentOS Vault as the built-in repo lists are outdated and no-longer work.
To update your system repository lists, run the following commands below:
```bash
# Downloads + Updates your
wget 

```

===
## Deliverables: