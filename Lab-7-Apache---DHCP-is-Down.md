# Setting up a DHCP Server through AD02

# Add DHCP
* go under Server Manager
* click on manage and then add Roles and Features
* use server ad02 as the server
* add all DHCP servers

# DHCP shows up in Server Manager
* click on the yellow bar at the top
* complete the DHCP configuration
* In the wizard, use the administrator's credentials 
* continue and finish and commit

# DHCP Configuration
* under tools, select DHCP
* in IPv4, right click new scope
* put in name - anything you want and then add correct IP and subnet
* add default gateway and lease time
* finish and activate scope

* make sure that the IPv4 on ad02 is set to obtain IP address and DNS automatically
* then in cmd get/ask for new DHCP address by typing the command - ipconfig /renew

