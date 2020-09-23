# Goal of Lab: Configure CentOS

# Networking dhcp01
* Vsphere - on dhcp VM configure network to LAN
* Log onto the dhcp VM
* Use nmtui application to setup hostname and IP address
* Make sure to include /24 at the end of the ip address or it will not be configured correctly

# Configuration
* IP Address and Netmask: 10.0.5.3/24
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
* Search Domain: yourname.local
* Hostname: dhcp01-yourname

# Adding a privileged user
* While logged in as root
* useradd kathryn
* passw1 kathryn - set password
* usermod -aG wheel kathryn -- gives admin privileges
* wheel = admin group on centOS

# DNS
* Server Manager - DNS - DNS Manager
* Right click kathryn.local - new host (A or AAAA)
* Add that new host as the dhcp01 to include it in the domain
* Double check this by looking in the reverse and forward lookup zones

# Remote Access from ad01
* Used PuTTY in my lab and I installed it onto the VM
* Log into putty and get into the ~ aka the logged-in users home directory






