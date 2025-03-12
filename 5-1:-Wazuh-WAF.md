# Wazuh WAF

## Purpose:
* In this lab, we learn how to implement a Web Application Firewall (WAF) onto our Web01 Server in order to learn how to better secure our web server as well as forward Apache error logs to Wazuh.

## Materials:
* Web01 (Rocky VM)
* Wazuh/Jump (Ubuntu Server VM)
* FW01 (Vyos VM)

===
## Working Notes/Documentation:

### Modifying DMZ-to-WAN Firewall For Temporary Web01 Internet Access (FW01)
> In order for Web01 to be able to install the necessary packages needed for this activity, we must first temporarily open the DMZ-to-WAN firewall on FW01 to allow Web01 access to the internet.

```bash
# Enter Vyos Config Mode
configure

# Firewall rule to allow all outbound WAN network traffic from Web01
set firewall name DMZ-to-WAN rule 999 description "Allow Web01 to WAN"
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3

# Save Configuration
commit
save

```
> [!NOTE] 
> Make sure to disable this rule once configuration is complete in order to lock down our firewall again.
> This can be done via `set firewall name DMZ-to-WAN rule 999 disable` and `commit + save`.

### Installing Mod_Security, Core Rule Set, and PHP onto Web01 (Web01)
> Here we install the packages needed to implement our WAF and PHP webshell used for this lab activity.

On Web01, Install the following packages:

```bash
# Install packages for WAF and PHP webshell
sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y

```

Once complete, run the follwoing command to apply the new security settings:
* `sudo systemctl restart httpd` --> Restarts web server with new mod_security config

Lastly, we can use the following commands to verify that the Mod_Security `security2_module` has been applied to Web01's web server
* `sudo httpd -M | grep security2`
* `cat /etc/httpd/logs/error_log | grep ModSecurity`

![image](https://github.com/user-attachments/assets/83cf3843-2278-4c93-b97e-a864ff431c91)

![image](https://github.com/user-attachments/assets/fe9c4b03-2527-4734-aea3-552e0f2f3186)

### Downloading php webshell file for Lab Activity
> Note: I found that you may run into permissions issues with downloading the sample php file using curl, the below command should ensure that curl download the sample php file with the correct permissions to run on system.

```bash
# Download php webshell and save file output to webserver
sudo curl -L https://gist.githubusercontent.com/joswr1ght/22f40787de19d80d110b37fb79ac3985/raw/c871f130a12e97090a08d0ab855c1b7a93ef1150/easy-simple-php-webshell.php > /var/www/html/shell.php

```

From here, you should now be able to browse to the web shell hosted on Web01 via "<ip-address-here>/shell.php"

![image](https://github.com/user-attachments/assets/95f97cd2-e37f-44c0-b856-1c610200b30e)


### Verifying Security Event Detection on Wazuh Agent
> From here, we can verify functionality of Mod_Security in detecting suspicious queries using the web shell our Web01 web server. Additionally we will test to see if our Wazuh Agent is successfully able to detect and send a security alert to our Wazuh Server.

To generate a suspicious query on our Web01 web server, first navigate to the previous web shell page (ex. Same as above ^^ - "<ip-address-here>/shell.php") and type "cat /etc/passwd".

This should generate a new security log on Web01 that can be viewed at `/etc/httpd/logs/error_log` (*also shown below)

![image](https://github.com/user-attachments/assets/3b2a41ce-6638-4304-9553-8b952cf68036)

Lastly, we can check on the Wazuh Dashboard to see if the Web01 Agent successfully detected and recorded the security event:

![image](https://github.com/user-attachments/assets/863b9c8b-f7c2-441c-ab33-6d098957ffc0)

> ^^ Screenshot of my Wazuh Agent successfully detecting the "cat /etc/passwd" command injection HTTP Security Event on Web01.

## Deliverables:

### Deliverable 1:
![image](https://github.com/user-attachments/assets/eb5c0458-f2bc-4faf-a20c-3d10f2e5621f)

![image](https://github.com/user-attachments/assets/ccd57347-fdd6-4688-9569-6c0c116b4e39)


Figures 1.1 + 1.2: Screenshots of Mod_Security and “security2_module” successfully installed and loaded onto Web01’s httpd server.

### Deliverable 2:
![image](https://github.com/user-attachments/assets/47800a1f-2308-4f80-b5ff-ee3182002e94)

Figure 2: Screenshot showing a successful “curl” from RW01 to the webpage on Web01.

### Deliverable 3:
![image](https://github.com/user-attachments/assets/bc5bbbc1-c726-4862-a1eb-4010086dc900)

Figure 3: Screenshot of me browsing to my Web01’s “shell.php” web shell and successfully executing the command “/sbin/ifconfig”.

### Deliverable 4:
![image](https://github.com/user-attachments/assets/096838fa-a08e-4e2b-ab13-397f14a60380)

Figure 4: Screenshot of me attempting to run “cat /etc/passwd” via the Web01 web shell, resulting in a HTTP 403 forbidden error. (*Due to Mod_security)

### Deliverable 5:
![image](https://github.com/user-attachments/assets/c61edb3d-a402-4601-99da-b103c38898b8)

Figure 5: Screenshot of the Web01 Apache error_log message associated with warning in Deliverable 4.

### Deliverable 6:

![image](https://github.com/user-attachments/assets/863b9c8b-f7c2-441c-ab33-6d098957ffc0)


Figure 6: Screenshot of the Wazuh Dashboard being used to show the HTTP 403 Error security alert successfully detected on Web01.

