# Jump - Wazuh Server Configuration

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

### Configure System IP Using Netplan (Linux)
> In order to set up the system IP on a Linux system (ex. Ubuntu Server), a Netplan configuration may be used.

To add a new Netplan configuration onto your system, edit the `/etc/netplan/00-installer-config.yaml` config file as sudo while using `vim` or `nano` similar to below:

```bash


```

From here, run a `sudo netplan apply` to apply the network adapter changes made to the netplan config file.

Lastly, verify that your new IP has been assigned using `ip a` and that network connectivity is working by pinging an external host (ex. "google.com")

(Screenshot Here)

