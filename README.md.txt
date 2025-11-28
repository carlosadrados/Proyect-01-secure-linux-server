🚀 Secure NGINX Deployment on AWS EC2

Author: Carlos Adrados Benítez
Public URL: http://18.203.135.43

📌 Project Overview

This project demonstrates the deployment, configuration, and security hardening of an NGINX web server running on an AWS EC2 instance (Ubuntu 22.04 LTS).
It showcases essential Cloud/DevOps skills including server provisioning, SSH security, firewall configuration, and basic web deployment.

The goal was to create a fully functioning public web server while ensuring secure access via a custom SSH port and key-based authentication.

🛠️ Technologies & Tools

AWS EC2 (Ubuntu 22.04 LTS)

NGINX

OpenSSH

UFW Firewall

Linux CLI / Bash

Security Groups

🔐 Security Enhancements Implemented
1. Custom SSH Port (2222)

To reduce exposure to automated attacks, SSH access was moved from port 22 to 2222.

Key configuration inside /etc/ssh/sshd_config:

Port 2222
PasswordAuthentication no
PubkeyAuthentication yes
ChallengeResponseAuthentication no
UsePAM no


Service restarted with:

sudo systemctl restart sshd


SSH access to the instance is now performed using:

ssh -i <private-key.pem> -p 2222 carlosadmin@18.203.135.43

2. UFW Firewall Rules

UFW was configured to explicitly allow only necessary ports and block all others.
Final settings:

Port	Purpose	Rule
80/tcp	HTTP (NGINX)	ALLOW
443/tcp	HTTPS (future use)	ALLOW
2222/tcp	SSH (custom port)	ALLOW
22/tcp	Default SSH port	DENY

Rules were applied using:

sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 2222/tcp
sudo ufw deny 22/tcp
sudo ufw enable

3. AWS Security Group Configuration

Inbound rules configured:

Port	Source	Description
80	0.0.0.0/0	Public access to NGINX
443	0.0.0.0/0	HTTPS traffic
2222	<MY_PUBLIC_IP>/32	Secure SSH access

The default SSH port (22) is completely closed at the cloud level.

🌐 Web Server Deployment

NGINX was installed and configured to serve a custom HTML file:

sudo apt update
sudo apt install nginx -y


The deployed webpage is publicly accessible at:

👉 http://18.203.135.43

The custom HTML file was placed in:

/var/www/html/index.html


Example content:

<h1>NGINX server configured by Carlos 🚀</h1>
<p>This is my first Cloud/DevOps project running on AWS EC2.</p>

📚 Key Learning Outcomes

Provisioning and administering an EC2 instance

Installing and configuring NGINX

Enforcing secure SSH access using a custom port

Managing firewall policies with both UFW and AWS Security Groups

Editing system configuration files safely

Understanding cloud networking, ports, and security layers

Deploying a publicly available web service

🔧 Future Improvements

Add HTTPS using Let’s Encrypt

Automate the deployment using Bash scripts

Add IaC templates (Terraform)

Implement monitoring (Prometheus + Grafana)

Build a CI/CD pipeline for automated deployment

🏁 Conclusion

This project validates my ability to deploy a secure, production-ready Linux web server on AWS following Cloud/DevOps best practices.
It lays the foundation for more advanced automation, containerization, and infrastructure projects.