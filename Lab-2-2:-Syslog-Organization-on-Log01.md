# Syslog Organization on Log01

## Purpose:
In this lab, we learn how to configure and implement additional infrastructure (such as Mgmt01 and LAN Subnet) as well as security controls on our Log01 server onto our student enterprise network environments to better monitor and organize syslog information.

## Materials:
* Mgmt01 (Xubuntu VM)
* FW01 (Vyos VM)
* Web01 (Rocky VM)
* Log01 (Centos7 VM)

## Objective:
The completed network diagram should look similar to below:

![image](https://github.com/user-attachments/assets/9aa4aa87-f7ca-42ad-a05e-fd5c8d1b83f8)

===
## Working Notes/Documentation:
* [[FW01 - Vyos LAN Configuration]]
* [[Mgmt01 - SSH Keybased Authentication]]
* [[Log01 - Additional Rsyslog Configuration]]

===
## Deliverables:

### Deliverable 1:

![image](https://github.com/user-attachments/assets/f27d7846-1d7d-4cc6-8a7a-5ee74552910a)

Figure 1: Screenshot of me using a Chrome Remote Desktop Session on Mgmt01, showing a successful SSH Session (w/ SSH Key Authentication) onto Log01.

### Deliverable 2:

![image](https://github.com/user-attachments/assets/a628c66b-a91e-46c2-83ea-f57d678951ac)

![image](https://github.com/user-attachments/assets/7dcf6432-b231-497d-9003-8de83fa89ec8)

Figures 2.1 + 2.2: Screenshots of me successfully receiving/capturing Web01 syslogs on my Log01 system.

### Deliverable 3:

![image](https://github.com/user-attachments/assets/a53a118c-7620-4d25-8353-5a57102e48bf)

Figure 3: Screenshot of me capturing unsuccessful Web01 SSH login attempts on Log01.

### Deliverable 4:

![image](https://github.com/user-attachments/assets/def1caaf-7ba1-4209-ac09-e1f174d147c9)

Figure 4: Screenshot of me using the “tree” command on Log01 to show the file directory structure of “/var/log/remote-syslog”, as well as displaying the failed SSH login messages from FW01.
