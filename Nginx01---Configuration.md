# Nginx01 - Configuration

## Working Notes/Documentation:

### Basic System + Network Configuration
* IP: 172.16.50.3/29
* Default_GW: 172.16.50.2
* DNS: 172.16.50.2
* Hostname: nginx01-michael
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
        - 172.16.50.2/29
      nameservers:
        addresses: [172.16.50.2]
      routes:
        - to: default
          via: 172.16.50.2

```

Use `sudo netplan apply` to save config

### Run Nginx01 config Script via Mgmt01
> Note: This script will be run via the MGMT01 "assessment_setup.bash" script.
* Once the script has completed, verify that the nginx service is running on Nginx01 and that it has the correct nginx.conf settings + html files downloaded.
* Also verify that the Wazuh Agent was added to dashboard and that it is running properly.