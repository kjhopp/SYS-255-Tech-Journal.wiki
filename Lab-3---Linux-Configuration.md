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

# Sudo Commands
* 

# Sudo commands that I found
* 

# Issues I had during the lab:
I did not run into any major problems with this lab as I did with previous labs, everything ran smoothly, only a few typos here and there, but I realized my mistake almost immediately after.

# Vocab Terms
* [**PuTTY**](https://www.computerhope.com/jargon/p/putty.htm): software terminal for Windows and Linux and is a user interface used to remote computers with protocols in SSH and Telnet
* [CentOS](https://www.openlogic.com/blog/what-centos): (Community Enterprise Operating System) a Linux distribution that is often used with Red Hat Enterprise Linux (RHEL)
* [nmtui](https://www.unixarena.com/2015/04/rhel-7-network-management-nmcli-or-nmtui.html/#:~:text=nmtui%20is%20an%20alternative%20command,doesn't%20require%20graphical%20display.): alternative command to nmcli and uses text user interface and is used to configure network profiles on RHEL








