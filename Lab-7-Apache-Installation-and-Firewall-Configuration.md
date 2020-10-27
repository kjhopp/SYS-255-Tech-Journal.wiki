# Setting up web01
* set IP, default gateway, DNS, and hostname through nmtui
* add user katie
* add user katie to wheel - to get sudo access

# SSH Security
* disable remote ssh access by typing in web01: vi /etc/ssh/sshd_config
* change PermitRootLogin to yes

# Running Apache
* first install httpd by typing the command yum install httpd
* enable httpd by typing the command systemctl enable httpd
* configure firewall by typing the command firewall-cmd --permanent --add-service=dhcp --permanent
* reload firewall by typing the command firewall-cmd --reload
* add port 80 by typing the command firewall-cmd --permanent --add-port=80/tcp

# Edit Apache Website
* in web01 - type vi var/www/html/index.html and add "Katie's Web Server!"

# PHP
* yum install php
* create file in index.php
* vi /var/www/html/index.php
* add code from lab:
[https://ibb.co/0FdVTmq](https://ibb.co/0FdVTmq)



