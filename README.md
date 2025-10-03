# SSH Remote Server Setup

This project demonstrates how to configure a remote Linux server for SSH access with multiple keys.

## Steps I Took
1. Provisioned a new Ubuntu server(EC2 Instance) on AWS.
![EC2 Instance](img/ec2-instace.png)

2. Created two SSH key pairs on my local machine using `ssh-keygen`.
![SSH Keys](img/ssh-keys.png)

3. Added both public keys to `~/.ssh/authorized_keys` on the server under a non-root user.
![Non-root User](img/non-root-user.png)

4. Tested SSH login with both keys using:
   ```bash
   ssh -i ~/.ssh/id_rsa_server1 queen@<server-ip>
   ssh -i ~/.ssh/id_rsa_server2 queen@<server-ip>
   ```
5. Configured ~/.ssh/config for easier access using ssh myserver1 and ssh myserver2.
![SSH Config](img/ssh-config.png)

## Stretch Goal
- Installed and configured fail2ban to protect against brute-force attacks.
![fail2ban](img/fail2ban.png)

## Outcome

- I can now securely connect to my server with two SSH keys and simplified SSH aliases.
![Easy login](img/easy-login.png)