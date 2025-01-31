# Standardizing on Timezone

## Purpose:
* In this lab we learn how to configure standardized time logs for devices on our SEC-350 Student Network Environments. This is important as it can allow us to build out a more cohesive timeline of events as long as the time on our logs are synced up with one another.

## Materials:
* RW01 (Xubuntu VM)
* Web01 (Rocky VM)
* Log01 (CentOS7 VM)

===
## Working Notes/Documentation:

### Configuring Standardized Time Logs on Xubuntu (RW01)

By default, the logging information on our Ubuntu system does not indicate time zone or year:

![{C4A5EC95-E342-4523-BCBA-87DCB6D70C60}](https://github.com/user-attachments/assets/0cd17cfe-0377-4b18-bf7e-7d5e29c9c22d)

To fix this, we need to comment out the following line in the `/etc/rsyslog.conf` file:

![{3F692B3C-5A43-4BA2-9C68-F910CC796615}](https://github.com/user-attachments/assets/f87cd5e1-b194-49d5-9021-f104598976a5)

* From here, make sure to run `sudo systemctl restart rsyslog` in order to apply our new syslog configuration

Following this, we should now be able to receive more accurate time logs along with timezone offset information

![{2A185891-7682-4624-AB0E-B3C7E8679647}](https://github.com/user-attachments/assets/dfffd2bb-9df1-4d5c-ab38-285f78f4bcf3)

### Configuring Standardized Time Logs on Rocky/Centos (Web01 + Log01)
To configure more accurate time and timezone log information on Web01, comment out the following line in the `/etc/rsyslog.conf` file:

![{85B32CC1-CFF3-46A1-932A-D5080D609D3B}](https://github.com/user-attachments/assets/47092d30-9326-4ec9-8a1e-2ff472eb8a7c)

To configure more accurate time and timezone log information on Log01, comment out the following line in the `/etc/rsyslog.conf` file:

![image](https://github.com/user-attachments/assets/14044885-d7e9-4c18-b0a5-445405479393)

Following this, run `sudo systemctl restart rsyslog` to update the syslog config for the system. From here we can now verify that we are receiving more accurate time logs along with timezone information.

To test log time information functionality, we can run the following command (run before and after modifying + restarting rsyslog config):
* `logger -t test <test-message-goes-here>`

To verify if our configuration is successful, we can use the next command to retrieve our generated test logs:
* `sudo cat /var/log/messages | grep <test-message-goes-here>`

A successful rsyslog configuration on Web01 should look similar to below:

![image](https://github.com/user-attachments/assets/6b297ca1-fbfc-457d-84b4-561888c7dbe3)





===
## Deliverables:

### Deliverable 1:

![{2A185891-7682-4624-AB0E-B3C7E8679647}](https://github.com/user-attachments/assets/09cc503a-b70b-445c-8491-4b959a9aa88f)

Figure 1: Screenshot showing increased time information as well as time zone information successfully configured on RW01.

### Deliverable 2:

![image](https://github.com/user-attachments/assets/e631e56f-79c0-4f0a-8d01-4d8a5a89686d)

Figure 2: Screenshot showing increased time information as well as time zone information successfully configured on Web01.

### Deliverable 3:

![image](https://github.com/user-attachments/assets/9867187e-9605-4844-8114-af403f06e2d2)

Figure 3: Screenshot showing increased time information as well as time zone information successfully configured on Log01.
