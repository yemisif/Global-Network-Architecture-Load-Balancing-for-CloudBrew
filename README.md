# CloudBrew: Global Network Architecture & Load Balancing

![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?style=for-the-badge&logo=digitalocean&logoColor=white)
![SSL](https://img.shields.io/badge/SSL-003366?style=for-the-badge&logo=letsencrypt&logoColor=white)
![UFW](https://img.shields.io/badge/UFW_Firewall-2E8B57?style=for-the-badge&logo=gnu-bash&logoColor=white)

![Load Balancing](https://img.shields.io/badge/Load_Balancing-FF6C37?style=for-the-badge&logo=cloudflare&logoColor=white)
![CIDR](https://img.shields.io/badge/CIDR_Subnetting-004B87?style=for-the-badge&logo=cisco&logoColor=white)

## Project Overview
This project demonstrates a real-world network architecture for a startup, showcasing how a web application is made accessible globally. I built it on an Ubuntu 24.4 DigitalOcean Droplet using Nginx, this infrastructure incorporates essential networking fundamentals including IP addressing, CIDR, DNS resolution, HTTP/HTTPS encryption, firewall security, and load balancing

## Learning Objectives (Networking Fundamentals)
- **IP Addressing & CIDR:** Public/private IP allocation and subnetting.
- **DNS & Internet Routing:** How domain names map to IP addresses.
- **HTTP/HTTPS:** Secure traffic with SSL/TLS and enforcing encryption.
- **Firewalls, NAT & Load Balancing:** Securing access, proxying traffic, and distributing server loads.


---
## Architecture Design
### 1. The Infrastructure
- **Cloud provider:** DigitalOcean (Ubuntu 24.04 Droplet)
- **Public IPv4 Address:** 134.122.105.104/20
- **Private Internal IP:** 10.16.0.5/16 (Assigned by the VPC for internal routing).
![IP Addressing](Screenshots/ip-addr-output.png)
*Figure 1: Output of 'ip addr' showing the public internet-facing IP and the internet private VPC IP.*

### 2. The Application layer(Load Balancing)
Instead of a single point of failure, traffic is distributed across two isolated backend application servers:
- **Backend App 1:** Runs on localhost port 8081
- **Backend App 2:** Runs on localhost port 8082

  An Nginx `upstream` block acts as a **Reverse Proxy and Load Balancer**, distributing incoming requests between these two servers using a round-robin algorithm.


  ---

  ## Configuration Walkthrough

  ### IP Addressing & CIDR
  To simulate a real-world security posture, SSH access was restricted using **CIDR (Classless Inter-Domain Routing).**
- Instead of leaving port 22 open to the entire internet (0.0.0.0/0), I restricted it to my specific ISP's subnet block using the UFW firewall.
- **Applied Rule:** `sudo ufw allow from 102.91.93.0/24 to any port 22`
  ![UFW CIDR](Screenshots/ufw-cidr-rule.png)
  *Figure 2: UFW firewall status showing the active IPv4 and IPv6 rules, including the implemented CIDR block restriction for SSH access.*

  ### Firewall (UFW)
  The **Uncomplicated firewall (UFW)** was configured with a "default deny" policy, ensuring no external ports are open accidentally.
  **Allowed Ports:**
  - `22/tcp` (SSH - restricted by CIDR)
  - `80/tcp` (HTTP - public internet)
  - `443/tcp` (HTTPS - public internet)
 
    ### HTTP to HTTPS Redirect & SSL (Self-Signed)
    To ensure secure data transmission over the internet, Nginx was configured to enforce HTTPS.
    1. **Self-Signed Certificate:** Generated using OpendSSL (`openssl req -x509...).
    2. **Redirect Rule:** The Nginx server block listening on port 80 immediately returns a `301` redirect to `https://$host$request_uri`, forcing all users to use the encrypted connection.
    3. **SSL Termination:** The `server` block listening on port 443 terminates the SSL session, decrypts the traffic, and passes it to the backend applications.

    ### Load Balancing Configuration (/etc/nginx/sites-available/default)
    ![Backend Servers](Screenshots/backend-servers.png)
    *Figure 3: Repeated curl requests to loalhost confirming Nginx load balances traffic in a round-robin sequence between server 1 and server 2.**
    ```Nginx
    upstream backend {
        server localhost:8081;
        server localhost:8082;
    }

    server {
        listen 80 default_server;
        listen [::]:80 default_server;
        server_name _;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
        server_name _;

        ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
        ssl_certificate_key
    /etc/ssl/private/nginx-selfsigned.key;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real_IP
    $remote_addr;
        }
    }
    ```

    ---
## Testing & verification

### 1. Load Balancing (Round-Robin)
![Load balancing](Screenshots/load-balancing-test.png)
*Figure 4: Repeated curl requests to localhost confirming Nginx load blanaces traffic in a round-robin sequence between server 1 and server 2.*
Repeated  curl request to the load balancer demonstrate it alternates between the two backend servers successfully.

bash

$ curl http://localhost
<h1>Server 1 (8081)</h1>
$ curl http://localhost
<h1>Server 2 (8082)</h1>

### 2. HTTPS Encforcement


