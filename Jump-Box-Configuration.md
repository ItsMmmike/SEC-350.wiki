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



