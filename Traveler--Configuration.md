# Traveler Configuration

## Working Notes/Documentation:

### Basic System Config + Information:
* IP: 10.0.17.60/24
* Default_GW: 10.0.17.2
* DNS: 10.0.17.2
* Hostname: `traveler-michael`
* Priv_User: `michael`


### Windows SSH Keygen & Key-Based Authentication to Jump

**Pre-Reqs:**
* Edge02, Wks01, and Jump are setup and accessible
* Verify that you have OpenSSH Client installed on your Win10 System
* You can use the following commands below to check or download OpenSSH Client for Win10/11 if necessary.

```powershell
# Make sure to run with admin PowerShell terminal

# Checks if OpenSSH is Installed on Win10/11
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'

# Adds OpenSSH Client Feature to Windows10/11
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0

```

==

**Setup:**
* To Generate a new SSH keypair on Win10 and transfer the public key to the target system, run the following PowerShell commands below:

```powershell
# Make sure to run PowerShell with Admin

# Generate SSH keypair
ssh-keygen -t ed25519 -C "email_address@email.com" # Make sure to name new SSH key along the lines of `jump-michael' + Password protected

## Save to: C:\Users\michael\.ssh\jump-michael --> Note: .ssh directory needs to be created first (can just specify key name, then move if that is the case)

# Copy Key pair to target system

## View Traveler's SSH Pub Key + Copy Pub Key String
cat C:\Users\michael\.ssh\jump-michael.pub

## SSH into Jump + copy public key into michael-jump's authorized_key file
ssh michael@10.0.17.160

sudo echo "Pub_key-goes-here" >> /home/michael-jump/.ssh/authorized_keys

```

### Testing Key-Based SSH Authentication from Traveler to Jump
Lastly, test + verify that we can now login to Jump via Keyless SSH Authentication.

To Login to Jump from Traveler, use the following Admin PowerShell commands below:

```powershell

# Enable SSH Agent 
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent

# Add SSH Key to Agent
ssh-add C:\Users\michael\.ssh\jump-michael

# SSH to Jump 
ssh michael-jump@10.0.17.160

```
Screenshot of a successful Key-Based SSH login from Traveler to Jump

![image](https://github.com/user-attachments/assets/6b10b5a2-78af-4aeb-b0de-462b27695740)

