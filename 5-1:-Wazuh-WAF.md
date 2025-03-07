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
### Applying Mod_Security to Apache Server on Web01
* Need to update section Here VVV
* add more info to section
* `sudo systemctl restart httpd` --> Restarts web server with new mod_security config
* Verify config (add screenshot)


### Downloading php webshell file for Lab Activity
> Note: I found that you may run into permissions issues with downloading the sample php file using curl, the below command should ensure that curl download the sample php file with the correct permissions to run on system.

```bash
# Download php webshell and save to local file
sudo curl -L https://gist.githubusercontent.com/joswr1ght/22f40787de19d80d110b37fb79ac3985/raw/c871f130a12e97090a08d0ab855c1b7a93ef1150/easy-simple-php-webshell.php | tee ./easy-simple-php-webshell.php

```
