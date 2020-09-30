# Objective:
install and configure Linux DHCP services on dhcp01.kathryn.local

# Install DHCP Services
* Disable IE Enhanced Security Configuration - on server manager
* Install puTTY - 64-bit version Windows
* Under puTTY configuration add hostname dhcp01-kathryn, port 22, and under saved sessions load
* Once opened - enter password used for dhcp
* Sudo - elevated user
* sudo yum install dhcp - and type y

# Configuring DHCP Services
* To become system user - use sudo -i command
* Open dhcp configuration file - vi/etc/dhcp/dhcpd.conf
* Change domain name to kathryn.local
* Subnet 10.0.5.0 netmask 255.255.255.0 {
Option routers 10.0.5.2;
Option subnet-mask 255.255.255.0;
Option domain-name “kathryn.local”;
option domain-name-servers 10.0.5.5;
Range 10.0.5.100 10.0.5.150;
}
* :wq - saves and quits

# Starting DHCP Services
* Start dhcp - under root - systemctl start dhcpd
* Should show active status
* Enable service to start at boot - systemctl enable dhcpd

# Configuring the Firewall to allow incoming DHCP requests
* Show default firewall - firewall-cmd --list-all
* Make sure DHCP has been added

# Windows 10 DHCP Client
* Under ethernet properties on wks01 to obtain IP address automatically and obtain DNS server address automatically

# Wireshark
* As admin, release DHCP and renew it - ipconfig /release then ipconfig /renew
* Before this, start a wireshark capture

# Change default lease time ([source](https://www.brennan.id.au/10-DHCP_Server.html))
Log onto DHCP and then sudo vi /etc/dhcpd.conf

![image](https://user-images.githubusercontent.com/56058382/94509699-d738e980-01e2-11eb-97fe-0b20845f4a70.png)

# Items Related to DHCP
* 

# Issues I had during the Lab:
I had to guess and check to see if what I found online would work for what I needed, but I would up getting to work after tweaking the commands a little bit

# Securing SSH ([source](https://www.youtube.com/watch?v=tKWkCIIAno0&ab_channel=Darren%27sTechTutorials))
* Once in root - type in visudo
* Add username kathryn  ALL=(ALL) ALL under Allows people in group wheel to run all commands 
* esc :wq
* su kathryn changes to user from root
* In root - vi  /etc/ssh/sshd_config
* PermitRootLogin - remove comment and change to no
* esc :wq
* restart ssh service - service sshd restart
* Exit ssh window - ssh kathryn@10.0.5.3
* Check if sudo commands work there
* ssh root #10.0.5.3 - should not work (permission denied)



