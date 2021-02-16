## Remove the default install
sudo apt-get remove --purge openssh-server
## Update
sudo apt update
sudo apt upgrade -y
## Install OpenSSH Server
sudo apt install -y openssh-server
Set the following in ssh config:
## Configure OpenSSH
`sudo nano /etc/ssh/sshd_config`
```
Port 222
X11Forwarding yes
X11DisplayOffset 10
```