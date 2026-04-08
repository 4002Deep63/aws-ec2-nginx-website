# 🚀 AWS EC2 Static Website Deployment using NGINX

## 📌 Project Overview

This project demonstrates the deployment of a static website on an AWS EC2 instance using the NGINX web server. It highlights hands-on experience with cloud infrastructure, Linux server management, and real-world application hosting.

---

## 🏗️ Architecture Overview

* AWS EC2 instance (Ubuntu Server)
* NGINX web server
* Public IP access via HTTP (Port 80)
* Secure access via SSH (Port 22)

---

## 🚀 AWS Setup & Configuration

### 🔹 EC2 Instance Configuration

* Instance Type: **t3.micro (Free Tier)**
* OS: **Ubuntu Server 22.04 LTS**
* Storage: **8 GB**
* Key Pair: **.pem file for SSH authentication**

### 🔹 Security Group Configuration

Enabled inbound rules:

* SSH (Port 22) → For remote access
* HTTP (Port 80) → For website access
* HTTPS (Port 443) → For secure communication

---

## ⚙️ Implementation Steps

### 1️⃣ Connect to EC2 Instance

```bash
ssh -i deep-key.pem ubuntu@your-public-ip
```

### 2️⃣ Update System Packages

```bash
sudo apt update
```

### 3️⃣ Install NGINX Web Server

```bash
sudo apt install nginx -y
```

### 4️⃣ Start & Enable NGINX

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

### 5️⃣ Deploy Website Files

```bash
cd /var/www/html
sudo rm index.nginx-debian.html
sudo nano index.html
```

### 6️⃣ Restart NGINX

```bash
sudo systemctl restart nginx
```

---

## 🌐 Output

The website is successfully hosted and accessible via the public IP address of the EC2 instance:

👉 http://your-public-ip

---

## 📚 Key Learning Outcomes

* Understanding of cloud computing fundamentals
* Hands-on experience with AWS EC2
* Linux server management using CLI
* Web server setup using NGINX
* Networking concepts (ports, security groups)
* Real-world deployment workflow

---

## 📷 Screenshots

* EC2 Instance Dashboard (Running State)
  <img width="1898" height="686" alt="Screenshot 2026-04-08 151101" src="https://github.com/user-attachments/assets/651f1ede-589c-4b4c-a691-9aeb1edfdd64" />

* SSH Connection Terminal
  <img width="1466" height="741" alt="Screenshot 2026-04-08 151508" src="https://github.com/user-attachments/assets/2292d1b4-1281-42ba-be81-592bb2ef1f07" />

* Final Deployed Website
  <img width="1908" height="951" alt="Screenshot 2026-04-08 150500" src="https://github.com/user-attachments/assets/0b9a83f5-7c71-4135-92e5-4ac94d9d7647" />


---

## 💡 Future Improvements

* Attach custom domain (Route 53)
* Enable HTTPS using SSL (Let's Encrypt)
* Automate deployment using scripts
* Containerize application using Docker

---

## 👨‍💻 Author

**Deep Lad**
Aspiring Cloud Engineer

---

This project is part of my journey towards becoming a Cloud & DevOps Engineer.
