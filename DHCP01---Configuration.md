# DHCP01 - Configuration

## Working Notes/Documentation:

### Basic System + Network Configuration
* IP: 172.16.150.5/24
* Default_GW: 172.16.150.2
* DNS: 172.16.150.2
* Hostname: dhcp01-michael
* Priv_User: michael

### Add Named Priv User to system

```bash
# Create new named user + add to sudo
adduser michael
sudo usermod -aG sudo michael

```

### Netplan Configuration
```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 172.16.150.5/24
      nameservers:
        addresses: [172.16.150.2]
      routes:
        - to: default
          via: 172.16.150.2

```

Use `sudo netplan apply` to save config

### Run dhcp01 config Script via Mgmt01
> Note: This script will be run via the MGMT01 "assessment_setup.bash" script.
* Once the script has completed, verify that the dhcpd service is running on dhcp01 and that it has the correct dhcpd conf file settings.
* Also verify that the Wazuh Agent was added to dashboard and that it is running properly.


![image](https://github.com/user-attachments/assets/595b5a77-3cf5-4a30-b76e-a38440de727d)

(Screenshot of dhcp01 successfully added to wazuh)

### Verify DHCP functionality with Wks01
Once the DHCP server on DHCP01 is configured, verify that Wks01 is able to obtain a DHCP IP via the new DHCP01 server.

![image](https://github.com/user-attachments/assets/53e4d0dc-199c-4fed-b755-29210c65c5d3)

### Useful Resource:
* https://medium.com/@sydasif78/setting-up-a-dhcp-server-on-ubuntu-a-guide-for-network-engineer-d620c5d7afb2