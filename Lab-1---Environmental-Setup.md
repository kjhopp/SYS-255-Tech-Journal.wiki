# **Lab 1 - Environmental Setup**

# **Setting up PfSense**
* Make sure to go through the VMware Horizon through Champlain with the address: [https://viewportal.champlain.edu](https://viewportal.champlain.edu)
* Once logged into the VM go to this website: [https://vcenter01.cyber.local](https://vcenter01.cyber.local)
* Make sure to click on the second icon with the little post it and you can find my cyber.local VM

# **Assign Interfaces**
* Go under setting of the vm in vsphere to change the network adapter to WAN and LAN
![](https://postimg.cc/7b1s9nsY)
* If the cabling is done correctly:
  * WAN = em1
  * LAN = em0
    * _typo in lab_

# **Set Interface IP Address**
* Assigned IP address: 10.0.17.108 - can be found on class’s Canvas homepage
* LAN IP - 10.0.5.2 
* 24 bit subnet - subnet mask 255.255. 255.0

# **Windows 10 Workstation - wks01**
* In network configuration make sure to put the first network adapter as LAN
* To change hostname go to settings - system - info - rename PC
![](https://postimg.cc/6yk8QCKn)
* To check new hostname got ot terminal and type either whoami or hostname

# **Add New Local Administrative User**
* Open account system settings
* Add new local user ending with -loc
* Make sure the password never expires
* Add the user to local administrator’s groups
* Object type: groups
* From WKS01-KATHRYN
* Enter the object names to select - WKS01-KATHRYN\Administrators - check names

# **fw01 GUI Configuration**
* Use pfsense login
* System Wizard: General Information
  * Hostname: fw1-kathryn
  * Domain: kathryn.local
  * Primary DNS: 8.8.8.8
* System Wizard:  Configure WAN Interface
  * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
* System / User Manager:  Set Root Password

# **Issues I Had During the Lab:**
* Typo on step 1 of the lab caused a bit of a hiccup but I figured out that it was a typo after checking on the fw01 screen.
* Had trouble at first on how to change the name of the PC, but then I realized it can be changed right through settings on Windows.
* When I was checking the names of the object names to select it kept bringing me an error message, but I put a “/” instead of a “\” in the name and that caused the error message.
* Was unable to upload photos to GitHub

# **Vocab Terms**
* **DHCP** - A DHCP server automatically gives and assigns IP addresses, default gateways and other network services to the devices of the clients. The server relies on Dynamic Host Configuration (DHCP) to respond to the broadcast queries made by the clients.
* **Subnet** - Essentially a network inside of a network that makes the network more efficient since the traffic in the network travels a shorter distance without passing through a larger amount of routers to reach its final destination.
* **DNS Server** - Domain Name System’s job is to find the correct IP address when a user types in domain names like champlain.edu. The web browser uses the correct IP address to communicate with the origin servers to get the information from the website. DNS servers are dedications to DNS queries.

# **Works Cited**
[https://www.infoblox.com/glossary/dhcp-server/#:~:text=A%20DHCP%20Server%20is%20a,to%20broadcast%20queries%20by%20clients](https://www.infoblox.com/glossary/dhcp-server/#:~:text=A%20DHCP%20Server%20is%20a,to%20broadcast%20queries%20by%20clients)

[https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)

[https://www.cloudflare.com/learning/dns/what-is-a-dns-server/](https://www.cloudflare.com/learning/dns/what-is-a-dns-server/)