# Jump Box Configuration

## Working Notes/Documentation:

> [!IMPORTANT]
> For this lab activity, we will be repurposing the decommissioned `Log01` VM for our Jump System as there are no other available systems to be used for this purpose.


### Basic Config Jump Box System (Log01)

**Pre-Reqs:**
* Change IP: `172.16.50.5/29` --> `172.16.50.4/29`
* Change Hostname: `Log01-michael` --> `Jump-michael`

==

The completed pre-config should look similar to below:

![image](https://github.com/user-attachments/assets/21e80ecc-0c23-4500-a009-4ce2759de632)


### Update FW01 Vyos settings to only allow SSH login via the LAN interface

```bash
# Enter config mode
configure

# Remove default config (Listen to SSH on all ports)
delete service ssh listen-address 0.0.0.0

# Configure FW01 SSH listen address to use LAN interface
set service ssh listen-address 172.16.150.2

# Save Config
commit
save
```

After applying the config above, WAN SSH connections (RW01) to FW01 should now be refused, while LAN SSH connections (Mgmt01) should still work:

![image](https://github.com/user-attachments/assets/9dd43914-b361-4fb2-8725-7a9b954bedf3)

![image](https://github.com/user-attachments/assets/b29f1752-9493-40b6-bfca-bd36dd29b5e7)


### Passwordless SSH login from RW01 to Jump
> In this section, we configure Jump to be accessible by RW01 via SSH key login. 

Before configuring Paswordless SSH logins from RW01 to Jump, we must first generate a new SSH Key pair to be used to secure our SSH login to Jump.

To do this:
* Please refer to the guide --> [here](https://github.com/ItsMmmike/SEC-350/wiki/Mgmt01---SSH-Keybased-Authentication)
* Do not proceed to copy the ssh key to Jump as RW01 cannot access this device yet (due to FW01 firewall rules)

> [!NOTE]
> Since Jump is not configured to be accessible via WAN, we must transfer its public SSH key onto the Jump system using a different method.

In order to add RW01's Public SSH key onto Jump, we can first upload the SSH key onto GitHub from RW01.

![image](https://github.com/user-attachments/assets/20694885-8487-4aee-9f9a-6e39be69a34a)


From here, we can complete the following tasks on Mgmt01:
* Copy the Public SSH Key from GitHub
* SSH into the Jump System
* Add RW01's Public Key information to local system to allow passwordless logins
  * To do this use the following commands below:

```bash
# Add RW01 Pub Key info to Jump
echo "<paste-PUB-SSH-Key-Info-Here>" >> /home/michael/.ssh/authorized_keys

```

Diagram outlining process above:

![image](https://github.com/user-attachments/assets/0155cca2-5c23-4390-bfb3-c8f8e98df18e)


From here, you should now be able to view the newly added SSH key on Jump:

![image](https://github.com/user-attachments/assets/faf1144d-3a46-4b68-a6f6-8a7bba25365a)

### Port Forward Jump SSH to WAN via FW01
Here we add a new NAT Destination and WAN-to-DMZ Firewall rule to allow WAN devices (RW01) to SSH onto Jump

To do this, run the following commands below on FW01:

```bash
# Enter Config Mode
configure

# Add new NAT Destination Rule
set nat destination rule 15 description SSH->JUMP
set nat destination rule 15 destination port 22
set nat destination rule 15 inbound-interface eth0
set nat destination rule 15 protocol tcp
set nat destination rule 15 translation address 172.16.50.4
set nat destination rule 15 translation port 22

# Add new WAN-to-DMZ Firewall Rule to allow SSH into Jump
set firewall name WAN-to-DMZ rule 15 action accept
set firewall name WAN-to-DMZ rule 15 description "Allow SSH from WAN to Jump"
set firewall name WAN-to-DMZ rule 15 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 15 destination port 22
set firewall name WAN-to-DMZ rule 15 protocol tcp

# Save Configuration
commit
save

```

After configuring the following NAT and Firewall rules on FW01, RW01 should now be able to SSH into Jump as shown below:

![image](https://github.com/user-attachments/assets/fab85904-a267-46f6-a45b-a17884787faf)


### Add New Passwordless Standard User on Jump
> This important as it allows remote users to login to Jump on a non-privelaged user account using their SSH Key Login

To create a new passwordless Standard user on Jump, I used the following commands below:

```bash
# Add new standard user on Jump
sudo adduser michael-jump

# Lock User Acct to prevent Password Login
sudo passwd -l michael-jump

# Switch to standard user acct and add SSH Keys for passwordless login
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# Paste the RW01's Public SSH Key into the authorized_keys file
echo "<paste-PUB-SSH-Key-Info-Here>" >> /home/michael/.ssh/authorized_keys
exit

## Useful Resource:
# https://dev.to/pablo74/creating-users-with-ssh-access-only-in-linux-3hm1

```

From here, you should now be able to verify successful config by initiating a passwordless login from RW01 to Jump via the standard jump user (similar to below):

![image](https://github.com/user-attachments/assets/f1ac24a5-c971-4e44-a2e6-08152ff706ac)


### Install Wazuh Agent onto Jump

For this task, I decided to use Mgmt01 to login to my Wazuh Server Dashboard to retrieve the RPM amd64 Agent Installer Script for Jump

The Agent Install Script commands are shown below:

```bash
# Script used to download and run agent installer or Wazuh 4.7
curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm


# Commands used to initialize and start Wazuh Agent
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

> [!NOTE]
> In order to install the Wazuh Agent on Jump, can download the install packages onto Mgmt01 > then SCP the installer file onto Jump to avoid having to create unnecessary openings in the DMZ-to-WAN firewall.

Lastly, I was able to verify successful Wazuh Agent Deployment on Jump via the Wazuh Dashboard:

![image](https://github.com/user-attachments/assets/c6f0b233-95ba-4da5-8391-48098cf63cc8)

