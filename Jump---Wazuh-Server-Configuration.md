# Jump - Wazuh Server Configuration Pt.1 (Initial Setup)

## Working Notes/Documentation:

### "Jump" VM Configuration
> 1.) System is connected to the MGMT Network in vCenter
>
> 2.) IP Config Setup:
> * IP: [172.16.200.10/28]
> * GW: [172.16.200.2]
> * DNS [172.16.200.2]
>
> 3.) Hostname: "wazuh-michael"
>
> 4.) Created/Added named sudo priv user

### Adding A New Priv User on Ubuntu
```bash
# Creates new user
sudo adduser <name>

# Adds new user to "sudo" group
sudo usermod -aG sudo <name>

```

### Changing System Hostname (linux)
```bash
# Changes current system hostname
sudo hostnamectl set-hostname <new-hostname-here>

```

### Configure System IP Using Netplan (Linux)
> In order to set up the system IP on a Linux system (ex. Ubuntu Server), a Netplan configuration may be used.

To add a new Netplan configuration onto your system, edit the `/etc/netplan/00-installer-config.yaml` config file as sudo while using `vim` or `nano` similar to below:

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 172.16.200.10/28
      nameservers:
        addresses: [172.16.200.2]
      routes:
        - t0: default
          via: 172.16.200.2

```

![image](https://github.com/user-attachments/assets/984dff39-303a-4287-8d88-a337fd387165)

> Screenshot of the completed Netplan configuration

From here, run a `sudo netplan apply` to apply the network adapter changes made to the netplan config file.

Lastly, verify that your new IP has been assigned using `ip a` and that network connectivity is working by pinging an external host (ex. "google.com")

![image](https://github.com/user-attachments/assets/d092a969-5a0d-4132-afa3-69807171b7d5)

> Screenshot of me successfully configuring an IP via Netplan and pinging "Google.com"