On host Ubuntu server install OpenSSH Server, verify service, open firewall port.
```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl status sshd
sudo ufw allow sshd
```

Root access is disabled by default, so login using main user account.