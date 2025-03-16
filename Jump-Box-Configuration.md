# Jump Box Configuration

## Working Notes/Documentation:

> [!IMPORTANT]
> For this lab activity, we will be repurposing the decommissioned `Log01` VM for our Jump System as there are no other available systems to be used for this purpose.


### Basic Config Jump Box System (Log01)

**Pre-Reqs:**
* Change IP: `172.16.50.5/29` --> `172.16.50.4/29`
* Change Hostname: `Log01-michael` --> `Jump-michael`

==

The completed pre-config should look similar to below:

![image](https://github.com/user-attachments/assets/21e80ecc-0c23-4500-a009-4ce2759de632)


### Update FW01 Vyos settings to only allow SSH login via the LAN interface

```bash
# Enter config mode
configure

# Remove default config (Listen to SSH on all ports)
delete service ssh listen-address 0.0.0.0

# Configure FW01 SSH listen address to use LAN interface
set service ssh listen-address 172.16.150.2

# Save Config
commit
save
```

After applying the config above, WAN SSH connections (RW01) to FW01 should now be refused, while LAN SSH connections (Mgmt01) should still work:

![image](https://github.com/user-attachments/assets/9dd43914-b361-4fb2-8725-7a9b954bedf3)

![image](https://github.com/user-attachments/assets/b29f1752-9493-40b6-bfca-bd36dd29b5e7)






