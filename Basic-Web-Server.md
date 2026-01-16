## Creating the general Rocky Linux setup

- Going through the normal steps, Create new user with new password. In my case: 
sudo useradd -m Victoria && sudo passwd Victoria
insert password as needed
- Add new user to wheel group, into Rocky's admin circle. sudo usermod -aG wheel Victoria
- Change default password and dont forget it
sudo passwd root

Change system hostname permanently
`sudo hostnamectl set-hostname BychkovVM`
exit and come back to test if it worked.

# Setup Apache/HTTPD
- Run "ip addr" to confirm the internet works and you have a non-loopback ipv4.
- ping "-`c1 google.com`" just to make sure it works. (Didnt for me, initially, check network devices if this is the case)

-If it works, continue to download Apache
`sudo dnf install -y httpd` (this will take a minute or two.) You should get a created symlink message and the active(running) message.
<img width="919" height="70" alt="image" src="https://github.com/user-attachments/assets/e3898680-7d8f-47f8-9c2a-607729f7b404" />


Once this is done,  you will need to enable the HTTPD Daemon service on boot. Follow this one liner:
`sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i “active”`
You then need to continue to allow HTTP through the firewall.

`sudo firewall-cmd --permanent --add-port=80/tcp`

Then you should reload and see if the firewall is open: 
`sudo firewall-cmd --query-port=80/tcp`
You should get a "yes" report. It looks like this:
<img width="561" height="43" alt="image" src="https://github.com/user-attachments/assets/625478fc-2b7d-4beb-adf2-7d11b319202d" />

