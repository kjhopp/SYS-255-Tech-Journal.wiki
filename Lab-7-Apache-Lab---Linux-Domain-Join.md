# Install realmd
* make sure you are in root for web01 through the web01 or ssh
* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

# Join the domain
* realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local realm list
* logout and log back in

* under server manager - active directory users and computers - computers - web01 should be there
