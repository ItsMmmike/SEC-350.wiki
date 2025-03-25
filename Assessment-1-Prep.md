# Assessment 1 Prep

## Purpose:
* In this activity, our FW01, Web01, and RW01 VMs get replaced with new Edge02, Nginx01, DHCP01, and Traveler VMs. Additionally, we practice implementing a variety of new systems and services within the updated Class Network Environment in order to better prepare for our upcoming Assessment Activity.

## Materials:
* Edge02 (Vyos VM)
* Nginx01 (Ubuntu Server VM)
* DHCP01 (Ubuntu Server VM)
* Traveler (Win10 VM)
* Wazuh/"Jump" (Ubuntu Server VM)
* Mgmt01 (Xubuntu VM)
* Wks01 (Win10 VM)

## Objective:
The completed network diagram should look similar to below:

![image](https://github.com/user-attachments/assets/c7526c24-39c8-4fc0-a984-acb60ce4d65b)

===
## Working Notes/Documentation:
* [[Edge02 - Configuration]]
* [[Traveler- Configuration]]
* [[Nginx01 - Configuration]]
* [[DHCP01 - Configuration]]

### ToDo for All Systems:
* vCenter --> Connect each VM to correct Network
* Take Pre-Config Snapshot (!No Live Snaps)

### ToDo for Nginx01 + DHCP01 (Ubuntu Server):
Add Named Priv User to system

```bash
# Create new named user + add to sudo
adduser michael
sudo usermod -aG sudo michael

```

### Mgmt01 SSH Troubleshooting (Removing old host info)
In the event that you attempt to ssh into a host whose info has ssh fingerprint has changed, you can use the following command below to reset the values for that host and re-enable ssh.

```bash
# Clears SSH Host Fingerprint for specified hosts -- Recommended to do this before assessment for Nginx01 + Dhcp01
ssh-keygen -f "/home/michael/.ssh/known_hosts" -R "<IP_of_remote-host_here>"

```

### Removing Agents from Wazuh Server
> Useful in the event that you need to clear out old or unresponsive Agents from your Wazuh Server. 
> Useful REF Resource --> [Here](https://documentation.wazuh.com/4.7/user-manual/agent/agent-management/remove-agents/remove.html)

In order to remove an agent from your Wazuh Server (Wazuh-Manager) complete the following steps:
* Run `sudo /var/ossec/bin/manage_agents`
* Select the "R" option to remove an Agent
* Specify the Agent ID Number (ex. 001)
* Select "Y" to confirm deletion

![image](https://github.com/user-attachments/assets/c17a1f60-aa9f-4b02-b0c5-2465f96e68bb)

* Verify Agent Removal
  * Can use the "L" option in the agent mgmt script to list all available agents (Deleted agent should no longer appear)

![image](https://github.com/user-attachments/assets/94930169-e8f1-4217-b2b3-852e11c1230d)


Before Agent Removal:

![image](https://github.com/user-attachments/assets/302d2d16-c9ef-4765-ac60-c9c5300f24bf)


After Agent Removal:

![image](https://github.com/user-attachments/assets/07bcb4ff-3cf2-4577-9a25-70c8cf707d11)

===
## Deliverables:

### Deliverable 1:
![image](https://github.com/user-attachments/assets/07c8645f-f65a-454e-861f-de20b43e66d0)

Figure 1: Screenshot of me successfully uploading my FW01 Vyos configuration commands onto GitHub | Link --> [Here](https://github.com/ItsMmmike/SEC-350/blob/main/Week7/edge02/FW01_Config.txt).

### Deliverable 2:
![image](https://github.com/user-attachments/assets/057c707f-ef57-4585-9034-7df683b4d563)

Figure 2: Screenshot of me using a web browser on Mgmt01 to successfully navigate to my custom Nginx01 web server (172.16.50.3).

### Deliverable 2.5: - DHCP Practice
![image](https://github.com/user-attachments/assets/ed6de1ab-d223-43b5-b1dc-c4a93bb16001)

![image](https://github.com/user-attachments/assets/1a630f6d-672e-4540-b314-b08c424992d6)

Figure 3.1 + 3.2: Screenshots of my DHCP server successfully setup on DHCP01 (172.16.150.5) as well as WKS01 successfully receiving its IP via DHCP01.

### Deliverable 3:
![image](https://github.com/user-attachments/assets/17d89d37-145a-4c4b-a820-016d4a667c32)

Figure 4: Screenshot of my Win10 Traveler successfully using a passwordless Key-Based SSH to log into my “michael-jump” user on Jump.