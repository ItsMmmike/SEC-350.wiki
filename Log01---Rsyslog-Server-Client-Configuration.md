# Log01 - Rsyslog Server/Client Configuration

## Notes/Documentation:

### Rsyslog Server Configuration - Log01
* To configure rsyslog on Log01, we need to first allow TCP/UDP port 514 traffic through the firewall

```bash
# Commands used to allow port 514 TCP/UDP through the firewall (firewalld)
sudo firewall-cmd --allow-port=514/tcp --permanent
sudo firewall-cmd --allow-port=514/udp --permanent
sudo firewall-cmd --reload

```
* Additionally, we need to edit the `/etc/rsyslog.conf` file to allow Log01 to receive syslog messages over TCP/UDP ports 514 (to do so, just uncomment the lines similar to below)
* From here, we can run `sudo systemctl restart rsyslog` to restart and apply the new configuration to the rsyslog service

![image](https://github.com/user-attachments/assets/314dd94d-0139-4b52-bdf2-7aa52715b088)


* Lastly, we can verify if rsyslog is properly listening through these ports by running the command below (Results should also be similar):

![image](https://github.com/user-attachments/assets/f2368727-4701-4a12-b0fa-ce8ed4815426)

### Rsyslog Client Configuration - Web01
* To enable the rsyslog client on Web01, we need to first install rsyslog onto the system if it isn't already installed:
```bash
# Updates/Installs rsyslog onto the system
sudo yum update
sudo yum install rsyslog

```

* From here, we can create a new configuration file on Web01 to send log files to Log01
  * The new file `/etc/rsyslog.d/sec350.conf` should look similar to below

![image](https://github.com/user-attachments/assets/8e75fff1-2518-4172-9884-8e34d2de4006)

* Following this we can run `sudo systemctl restart rsyslog` to restart rsyslog with the new configuration

### Rsyslog Message Test (Web01 to Log01)
* To verify if the new rsyslog configuration is successful, we can run the following command on Web01 to send a test syslog message to Log01:
  * `logger -t test TESTFROMWEB01TOLOG01`

![image](https://github.com/user-attachments/assets/a8d79608-3fe1-4318-8786-ef442654d4e8)

* On Log01, we can verify if the test message is successful by running the command:
  * `sudo tail -f /var/log/messages`

![image](https://github.com/user-attachments/assets/8342c749-8c9b-465c-b07d-ab909478677e)


