# Mgmt01 - SSH Keybased Authentication

## Working Notes/Documentation:

### Configuring SSH Keybased Authentication 
For Lab 2.2, I used Keybased SSH Authentication on Mgmt01 in order to connect to Log01. To configure this, I used the following commands below:
```bash
# Navigate to User's SSH Directory
cd ~/.ssh

# Generate New SSH Keys on Mgmt01
ssh-keygen -t ed25519 -C "email_address@email.com"

# Add Public SSH Key To Remote System
ssh-copy-id <username@hostname-or-ip-here>

```
After configuring the following commands below, you should now be able to use you new SSH Key to Authenticate to your specified remote host system.

![image](https://github.com/user-attachments/assets/546b4f51-cd6b-4823-be6e-fef90a3091e9)

==\
**Useful Resource:**
* https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server

