# **Point of the Lab** 
To create a DNS server so each individual hostname does not need to be associated with an IP address. DNS server and directory lookup services are combined and are called an active directory on Windows. In the lab I will configure that system on Windows Server 2019 VM for the network 10.0.5.0/24 that will give domain name and active directory services.

# **Server 2019** 
* Go under the VM properties for ad01 on the vcenter and adjust the first network adapter as the LAN        
* Server 2019 is already installed    
* Start ad01 VM in web console
* Password for Admin is Domain Administrator’s password

# Host and Network Configuration 
* Under server manager on local server - properties the following information is changed to this:
  * IP Address:  10.0.5.5
  * Netmask: 255.255.255.0
  * Gateway 10.0.5.2 (Make sure fw01 is running).
  * DNS 10.0.5.2
* Reboot after the edits
* Whoami - gives you name of computer
* Ping - used to test if connection is made

# **Installing the ADDS Role**






# Issues I Had During the Lab
* At the point of the lab where we use powershell for nslookup and the other commands. I kept getting an error of Unknown Server, but my PTR was setup for both the ad01 and fw01 - I missed a step and did not end up changing the IP address, default gateway, and DNS on the ad01
* When I set up the password for the admin I did not uncheck the box that said that the password must be changed before signing in. I kept getting an error message that said “the user's password must be changed before signing in”. I had to go under account settings and account password and change the password and uncheck that box.
* When I tried to connect the wks01 to the domain it would not take the password I had set and my name for my admin was correct. 