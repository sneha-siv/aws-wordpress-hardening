# Cloud Architecture and Security: Securing a WordPress Site on AWS

> MSc Cybersecurity project, National College of Ireland. Full original PDF (with screenshots) included alongside this file. Sensitive details — the EC2 instance's public IP, the private domain name, the SSL private key, and account credentials — have been redacted or replaced with placeholders below, since the original PDF included them in plaintext. **The EC2 instance, domain and SSL certificate in this project are no longer active.**

## Overview

This project demonstrates a practical approach to securing a web application hosted on cloud infrastructure. An AWS EC2 instance was provisioned, configured with a LAMP stack (Linux, Apache, MariaDB, PHP), and used to host a WordPress site. Security measures were then applied at both the infrastructure level (firewall, monitoring, SSH hardening) and the application level (SSL/TLS, security plugins), followed by vulnerability testing with Nikto and Nmap.

**Objectives covered:**
1. Launching an EC2 instance on AWS
2. Configuring the LAMP stack and WordPress
3. Securing and monitoring the instance
4. Securing the WordPress site
5. Testing and validation

## 1. Launching the EC2 Instance

An EC2 instance was launched with a security group configured so that:
- Ports 80 and 443 (HTTP/HTTPS) accept connections from any source
- Port 22 (SSH) only accepts connections from the home device's IP

Connecting to the instance via SSH:
```
ssh -i "<keyfile>.pem" ec2-user@<instance-public-dns>
```

After connecting, the system was updated:
```
sudo dnf update -y
```

## 2. Configuring the LAMP Stack and WordPress

### LAMP Stack

Installing Apache, PHP and MariaDB:
```
sudo dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel
sudo dnf install mariadb105-server
```

Apache's document root permissions were adjusted so the `ec2-user` could manage files, and the user was added to the `apache` group:
```
sudo usermod -a -G apache ec2-user
sudo chown -R ec2-user:apache /var/www
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
find /var/www -type f -exec sudo chmod 0664 {} \;
```

**Testing the LAMP server:** a test PHP file was created in the document root (`phpinfo.php`), accessed via the browser to confirm PHP was working, then **deleted immediately afterward** since a `phpinfo()` page exposes server configuration details that shouldn't be left publicly accessible.

**Securing MariaDB:** `mysql_secure_installation` was run to set a root password, remove anonymous accounts, disable remote root login, and remove the default test database.

### WordPress

WordPress was downloaded and extracted:
```
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
```

A dedicated database and user were created for WordPress (not the MariaDB root account):
```sql
CREATE USER '<db_user>'@'localhost' IDENTIFIED BY '<db_password>';
CREATE DATABASE `wordpress-db`;
GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "<db_user>"@"localhost";
FLUSH PRIVILEGES;
```

`wp-config.php` was configured with the database credentials, and the WordPress Authentication Unique Keys and Salts were replaced with freshly generated values (rather than left as placeholders), which strengthens the security of cookies and session data.

WordPress files were copied into the Apache document root, `AllowOverride All` was enabled in the Apache config (required for WordPress permalinks to work), and file ownership/permissions were set so Apache could write to the directory as needed:
```
sudo chown -R apache /var/www
sudo chgrp -R apache /var/www
sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} \;
find /var/www -type f -exec sudo chmod 0644 {} \;
```

Apache and MariaDB were set to start on boot:
```
sudo chkconfig httpd on && sudo chkconfig mariadb on
```

The WordPress setup wizard was then completed through the browser, and the admin dashboard was accessible.

## 3. Securing and Monitoring the Instance

Baseline practices applied:
- Regular OS and package updates
- SSH key-pair authentication instead of passwords (harder to brute-force)

### Firewalld

Firewalld was installed and configured to explicitly allow only the needed services:
```
sudo yum install firewalld
sudo systemctl start firewalld
sudo systemctl enable firewalld

sudo firewall-cmd --zone=public --permanent --add-service=http
sudo firewall-cmd --zone=public --permanent --add-service=https
sudo firewall-cmd --zone=public --permanent --add-service=ssh
sudo firewall-cmd --reload
```

### CloudWatch

AWS CloudWatch was configured to monitor instance health, tracking metrics like CPU utilization. An alarm was set to trigger if CPU utilization stayed above 80% for a sustained period, giving early warning of abnormal load (which could indicate anything from a traffic spike to a compromise).

## 4. Securing the WordPress Site

### SSL/TLS Certificate

Certbot (EFF's free Let's Encrypt automation tool) was used to generate and install an SSL certificate:
```
sudo dnf install certbot python3-certbot-apache -y
sudo certbot --apache
```

This enforced HTTPS on the site and encrypted traffic between visitors and the server. (This certificate and its associated domain are no longer active.)

### Security Plugins

Six plugins were installed to harden the WordPress installation:

| Plugin | Purpose |
|---|---|
| **Limit Login Attempts Reloaded** | Blocks an IP after repeated failed logins, mitigating brute-force attacks |
| **Login Lockdown** | Logs failed login IPs/timestamps and locks out after too many bad attempts |
| **Akismet** | Anti-spam filtering for comments and form submissions |
| **Solid Security Basic** | Two-factor authentication, file-change detection, security logging |
| **UpdraftPlus** | Scheduled backups, with support for storing them in remote/off-site locations |
| **Wordfence Security** | Firewall, malware scanner, and login/traffic monitoring in one plugin |

Two-factor authentication was enabled for the admin account via Solid Security, and login attempts were capped and monitored through both Limit Login Attempts Reloaded and Login Lockdown.

## 5. Testing and Validation

### Nikto (web server scanner)
```
nikto -h http://<instance-ip>
```
Findings included: the HTTP TRACE method enabled (a known vector for Cross-Site Tracing attacks, should be disabled), and some files that could leak application/system details.

### Nmap (network/vulnerability scanner)
```
nmap -sV -Pn <instance-ip>
nmap --script vuln <instance-ip>
```
Findings included: open ports 22, 53, 80, 443 as expected; TRACE confirmed enabled on ports 80/443; several WordPress admin paths (`/wp-login.php`, `/wp-json`) and version-disclosing files detectable, which is common for WordPress sites and worth restricting further.

## Conclusion

The project successfully deployed a working, monitored, and partially hardened WordPress site on AWS infrastructure, covering firewall configuration, intrusion-resistant login handling, SSL encryption, backup strategy, and vulnerability scanning. The testing phase (Nikto/Nmap) surfaced real, actionable findings — disabling HTTP TRACE and restricting access to certain admin paths and informational files would be the next concrete hardening steps. More broadly, this reflects a realistic cycle for securing any web application: deploy, harden, test, and iterate based on what the scanners find, since no single configuration step guarantees full protection on its own.

## References

1. AWS, "Tutorial: Install a LAMP server on AL2023," 2023.
2. AWS, "Tutorial: Host a WordPress blog on AL2023," 2023.
3. Firewalld.org, "Firewalld," 2023.
4. AWS, "What is Amazon CloudWatch?," 2021.
5. EFF, "Certbot."
6–11. WordPress.org plugin pages: Limit Login Attempts Reloaded, Login Lockdown, Akismet, Solid Security, UpdraftPlus, Wordfence.
12. CIRT.net, "Nikto 2.5," 2024.
13. Nmap.org, "Nmap 7.95," 2024.
