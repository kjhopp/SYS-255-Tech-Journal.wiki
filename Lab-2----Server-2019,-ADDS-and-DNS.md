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
* whoami - gives you name of computer
* ping - used to test if connection is made

# **Installing the ADDS Role**
* When installing the Active Directory Domain Services - select all defaults 

# **Promotion**
* Configure the server to be primary domain controller for kathryn.local - server manager - flag - promote this server to a domain controller
* DSRM password created in case there is any error or anything went wrong

# **DNS Error**
* Error will appear that says DNS server cannot be created - doesn’t matter since it is local domain
* Log in as DOMAIN admin credentials stored in active directory  not LOCAL admin credentials

# **Adding a DNS Record**
* Server Manager - DNS - DNS Manager
* Right click kathryn.local - new host (A or AAAA)
* Add that new host as the fw01 to include it in the domain

# **Reverse DNS**
* To add new PTR record add new zone on reverse lookup zones and make sure to refresh once done

# **Create Named Domain Users on ad01**
* Add new user under users on the active directory users and computers under server manager 
* This will be another user on the admin account for the wks01
* Add to group domain admins 

# **Preparing wks01 to join yourname.local**
* Make sure that the wks01 has:
  * IP address of 10.0.5.100
  * Default gateway of 10.0.5.2
* Preferred DNS server is 10.0.5.5
* wks01 has not joined the domain so it will not be able to be pinged by “fw01” hostname yet

# **Joining WKS01 to your new domain**
* Adding to the domain “kathryn”
* Enter password used for domain and will prompt screen that says welcome to domain kathryn
* Make sure to restart computer after this
* Now the wks01 is a part of the domain

# Issues I Had During the Lab
* At the point of the lab where we use powershell for nslookup and the other commands. I kept getting an error of Unknown Server, but my PTR was setup for both the ad01 and fw01 - I missed a step and did not end up changing the IP address, default gateway, and DNS on the ad01
* When I set up the password for the admin I did not uncheck the box that said that the password must be changed before signing in. I kept getting an error message that said “the user's password must be changed before signing in”. I had to go under account settings and account password and change the password and uncheck that box.
* When I tried to connect the wks01 to the domain it would not take the password I had set and my name for my admin was correct. 

# **Vocab Terms**
* **Domain Administrator:** a user account that can modify information, content, and settings in the active directory. They can create new users, delete them, and controlling what permissions they have
* **DSRM (Directory Services Restore Mode):** In Windows, it is a safe mode boot option that is there just in case an administrator needs to repair, recover, or restore an active directory database
* **PTR (Pointer Record):** resolves an IP address to a FQDN (fully-qualified domain name) and are also known as reverse DNS records

# **Works Cited**
[https://www.ssh.com/iam/user/domain-administrator](https://www.ssh.com/iam/user/domain-administrator)
[https://searchwindowsserver.techtarget.com/definition/Directory-Services-Restore-Mode-DSRM#:~:text=Directory%20Services%20Restore%20Mode%20(DSRM)%20is%20a%20safe%20mode%20boot,to%20choose%20a%20DSRM%20password.](https://searchwindowsserver.techtarget.com/definition/Directory-Services-Restore-Mode-DSRM#:~:text=Directory%20Services%20Restore%20Mode%20(DSRM)%20is%20a%20safe%20mode%20boot,to%20choose%20a%20DSRM%20password.)
[https://kb.intermedia.net/article/1317](https://kb.intermedia.net/article/1317)