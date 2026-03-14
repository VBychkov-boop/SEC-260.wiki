### Pre lab setup

# Removing the "123 Testing page"

* edit the file in the web server `/etc/httpd/conf.d/welcome.conf/`

* Comment out all the lines



### Installing mod_evasive


* Install EPEL repository

`sudo dnf install epel-release -y`


* Verify that EPEL is enabled:

`dnf repolist`

<img width="949" height="123" alt="image" src="https://github.com/user-attachments/assets/d7519a05-d36a-4d5d-80e8-5a7c82718c5a" />

You should see it here.


### Install mod_evasive

As the regular command, `sudo dnf install mod_evasive -y` does not work, instead, run:

`sudo dnf install fail2ban -y`

This is likely already in your local repo, and does not need internet to install.

It likely will not be running, so run it as any normal service.
<img width="914" height="261" alt="image" src="https://github.com/user-attachments/assets/df37ce58-b5d4-4c48-ba2e-dabc011582e6" />

### Configure and enable fail2ban

`sudo systemctl enable fail2ban --now
sudo ssystemctl status fail2ban`

sudo vi /etc/fail2ban/jail.local




Add this content to configure: 

bash
`[DEFAULT]
bantime  = 600
findtime = 300
maxretry = 100

[apache-req]
enabled  = true
port     = http,https
filter   = apache-req
logpath  = /var/log/httpd/access_log
maxretry = 100
findtime = 300
bantime  = 600
`





