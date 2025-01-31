# Routing & DMZ

## Purpose:
* In this lab we configure the basic network infrastructure for our SEC-350 student environment. This network consists of a Vyos FW01 VM (EXT Router/Firewall), a Xubuntu RW01 VM (EXT Client), a Rocky Web01 VM (DMZ Web Server), and a Centos 7 Log01 VM (DMZ Logging Server) which will be configured for use in future labs.

## Materials:
* x1 Vyos VM (FW01)
* x1 Xubuntu VM (RW01)
* x1 Rocky VM (Web01)
* x1 Centos7 VM (Log01)

## Objective:
The completed network configuration should look similar to below:

![image](https://github.com/user-attachments/assets/7d0c99b2-1b04-4dc4-ad86-8e08f9bf277d)

===
## Working Notes/Documentation:

* [[FW01 - Vyos Configuration]]
* [[Log01 - Rsyslog Server/Client Configuration]]

### Configuring a Static Route on RW01
> Note: A static route is needed on RW01 in order to be able to connect to devices on our DMZ Net
* In order to configure a new static route on RW01, I first opened a new terminal and ran `nmtui`
* From here, I selected: `Edit a Connection` > `Wired connection 1` > `IPv4 Configuration` > `Routing`, then added the static route as shown below VV

![image](https://github.com/user-attachments/assets/78123d7a-b8f0-486c-b940-8be59c05d4c5)

![image](https://github.com/user-attachments/assets/6131fa0d-b6ac-458f-a340-dc4a807eff19)

* Lastly, make sure to connect and disconnect the Ethernet Connection in the nmtui menu to ensure that the new network config is appled to the system.

### Enabling "yum" Updates on CentOS7 (Post EOL)
> In order to install/update new packages on our CentOS7, we need to update the system's yum repository lists to point to CentOS Vault as the built-in repo lists are outdated and no-longer work.
To update your system repository lists, run the follow the instructions below:
* Nav to CentOS Box + Log into User w/ sudo
* Run the following commands:

```bash
# Nav to package repo directory
cd /etc/yum.repos.d

# Copy configs to system
sudo wget "https://raw.githubusercontent.com/ItsMmmike/SEC-350/refs/heads/main/test/CentOS.repo"
sudo cat CentOS.repo > CentOS-Base.repo
sudo rm -f CentOS.repo

### ^^^ Strongly reccomend making a backup of "/etc/yum.repos.d/CentOS-Base.Repo" before overwriting file

# Update New Repo Configs
yum clean all
yum makecache
```

From here, you should now should be able to run `yum update`,  then `yum install <package-here>`


===
## Deliverables:

### Deliverable 1:

![image](https://github.com/user-attachments/assets/e223a934-3d1d-4d95-a171-bc5ace1e2366)

Figure 1: Screenshot of me successfully browsing to “champlain.edu” on RW01, showing that networking was properly configured.

### Deliverable 2:

![image](https://github.com/user-attachments/assets/6af8ffa7-988e-439c-a8c8-feac34d48314)

Figure 2: Screenshot of me successfully pinging “google.com” on my FW01 VM.

### Deliverable 3:

![image](https://github.com/user-attachments/assets/fc379c45-3fd3-444b-b535-d8dfef39c9bb)

Figure 3: Screenshot of a successful ping from Web01-Michael to “8.8.8.8” and a failed DNS lookup to “google.com”.

### Deliverable 4:

![image](https://github.com/user-attachments/assets/b5df0e6c-0101-452c-943d-0adace219521)

Figure 4: Screenshot of a successful ping to “google.com” from Web01.

### Deliverable 5:

![image](https://github.com/user-attachments/assets/4f0b4490-9dbf-4b8b-bbb9-099c012be100)

Figure 5: Screenshot of me on Log01 showing my ifconfig results as well as a successful ping to “google.com”.

### Deliverable 6:

![image](https://github.com/user-attachments/assets/e7f1b9ec-7e2e-46aa-b6d2-8e49df02f4b9)

Figure 6: Screenshot of me on RW01 successfully browsing to the HTTP test page on my Web01 Server (http://172.16.50.3). 

### Deliverable 7:

![image](https://github.com/user-attachments/assets/9ed70ce8-8a7c-4cc0-96aa-43a218734a7f)

Figure 7: Screenshot of the rsyslog test message arriving in Log01’s /var/log/messages file from Web01.

### Deliverable 8:

![image](https://github.com/user-attachments/assets/cca4749a-bc14-4a83-a2ef-b08339e1cc72)

Figure 8: Screenshot of my layered SSH Session showing me using RW01 to connect to Web01 to connect to Log01.