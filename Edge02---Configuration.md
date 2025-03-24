# Edge02 Configuration

## Working Notes/Documentation:

### Overview:
In this reference guide/note, I cover the setup process for my Vyos Edge02 system for use during the SEC-350 Assessment (Networking + Firewalls).

### Initial Network Configuration
> Login to Edge02 Vyos and run the following commands to setup basic networking

```bash
# Basic Vyos Network Config
config
set interfaces ethernet eth0 address 10.0.17.160/24 # Set up IP
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 # Default Gateway
set system name-server 10.0.17.2 # Configure upstream DNS

# Save Configuration
commit
save

# Return to standard mode
exit # Needed to run next section's scripts properly
```

From here, verify that you have internet access by successfully running:
`ping google.com`

### Run Edge02 Config Script (Pt.1 - Networking)
> Here I download and run a Custom Script to setup the necessary networking for my Class Network Lab Environment.

In order to configure my Edge02 Vyos system, I ran the following commands on the system (using standard mode):

```bash
# Download Network Config Script
wget -P /home/vyos/ "https://raw.githubusercontent.com/ItsMmmike/SEC-350/refs/heads/main/Week7/edge02/edge02_install.sh"

# Run Script
bash /home/vyos/edge02_install.sh

```

> [!NOTE]
> Make sure that you are running the script in `$ - Standard Mode` as using the script in `# - Config mode` can cause the script to break!

Following this, networking should be restored to a state similar to FW01:
* At this point, REF to the Config guides for `Nginx01`, `DHCP01`, and `Traveler`
* Once complete, continue with the guide below VVV

### Run Edge02 Config Script (Pt.2 - Firewalls)
> Once you complete the tasks above, you can run this script to setup the remaining Firewall Rules for Edge02

```bash
# Download Network Config Script
wget -P /home/vyos/ "https://raw.githubusercontent.com/ItsMmmike/SEC-350/refs/heads/main/Week7/edge02/edge02_firewall.sh"

# Run Script
bash /home/vyos/edge02_firewall.sh

```

> [!NOTE]
> (Again) Make sure that you are running the script in `$ - Standard Mode`, using the script in `# - Config mode` will cause things to break...

From here, double-check to see if the necessary firewall rules are working as intended.

### Retrieving Edge02 Configuration Commands
In order to retrieve the commands used to configure Edge02, use the following command below:

```bash
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"

```


### References/Resources:
* https://docs.vyos.io/en/equuleus/automation/command-scripting.html#executing-configuration-scripts