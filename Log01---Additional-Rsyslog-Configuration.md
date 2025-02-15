# Log01 - Additional Rsyslog Configuration

## Working Notes/Documentation:

### Disabling Rsyslog Configuration from Lab 1.1
In order to setup rsyslog with organized remote log messages, we first need to revert some rsyslog settings applied in the previous lab. 
> If this does not apply to your use case, proceed to the next section.

To do this:
* Log into Log01
* `sudo vim /etc/rsyslog.conf`
* Comment out the following lines below then restart rsyslog using `sudo systemctl restart rsyslog`

![image](https://github.com/user-attachments/assets/29534da7-98d4-4b39-b3a9-b87bb404ee5d)

### Applying Custom Rsyslog Configuration File
For this lab, we utilize a custom rsyslog configuration file which takes incoming log data coming from remote systems and dynamically creates and stores that information into their own log directories based on hostname, date, and process name. Additionally this setup will receive log information over port UDP 514 and uses the "DynFile" template configuration to create/organize entries for each remote host system.

To Implement this on Log01, run the following commands below:

```bash
# Elevate user Privs
sudo -i

# Navigate to rsyslog config file directory
cd /etc/rsyslog.d

# Download the new rsyslog config file onto the local system
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.c

# Verify that the configuration file exists + information is correct
cat 03-sec350.conf

# Restart rsyslog service
systemctl restart rsyslog
```

Once you complete the setup above, we can now test the new rsyslog configuration by generating a test log message on Web01

```bash
# Command used to generate a custom syslog message on Web01
logger -t SEC350 Testing Web01 -> Log01 custom rsyslog configuration
```

From here, we can verify the results on Log01 by running the following commands:
* `sudo ls -lR --color /var/log/remote-syslog/`
* `sudo cat /var/log/remote-syslog/web01-michael/<log file name here>`

![image](https://github.com/user-attachments/assets/35c366d1-9e63-48f9-9a04-e5a372e47142)

![image](https://github.com/user-attachments/assets/83029224-932d-43d3-82a3-fabc7b0a285b)

> Screenshots of a successful organized remote rsyslog test

### Configuring Authorization Logging on Web01
To configure authorization logging on Web01 to be sent to Log01, we need to first modify the following rsyslog client config file. 

To do this:
* Log into Web01
* `sudo vim /etc/rsyslog.d/sec350.conf`--> (If there is an existing config file from the previous lab, modify that file instead)
* Enter the following lines below, then restart rsyslog to apply the new configuration using `sudo systemctl restart rsyslog`

![image](https://github.com/user-attachments/assets/46b8ce93-be87-4828-927d-9e4950f6b903)

To verify functionality of this new configuration, generate some failed SSH login attempts on Web01

![image](https://github.com/user-attachments/assets/f03d5977-afce-4d1c-b6d5-073f34506a64)

If successful, we should be able to see the unsuccessful login attempts on Log01

![image](https://github.com/user-attachments/assets/51efdce7-5114-4147-8ba9-1ad2c1d2e4d6)

### Configuring Authorization Logging on FW01
On FW01 or a Vyos system, run the following commands to enable authorization logging on the local system (this will also forward logs to the specified Log01 remote hosts):

```bash
# Enter edit mode
configure

# Apply new log setting
set system syslog host 172.16.50.5 facility authpriv level info

# Save configuration
commit
save
```

This should look similar to below:

![image](https://github.com/user-attachments/assets/16760603-e612-45cc-8bbc-c6503365fcfc)


To verify functionality of this new configuration, generate some failed SSH login attempts on FW01

![image](https://github.com/user-attachments/assets/23744148-3dc4-41a2-bc16-be420f55c29d)

If successful, we should be able to see the unsuccessful login attempts on Log01

![image](https://github.com/user-attachments/assets/9c651b0d-e6eb-475e-8e09-11eae73e3bf6)