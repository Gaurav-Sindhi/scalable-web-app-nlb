# 🚀 Scalable Web Application using NLB and Auto Scaling

## 📌 Overview

This project demonstrates a scalable and high-performance web application architecture using AWS Network Load Balancer (NLB) and Auto Scaling Group (ASG).

The infrastructure automatically distributes incoming traffic across multiple EC2 instances while dynamically scaling based on demand.

---

# 🧰 AWS Services Used

* Amazon EC2
* Network Load Balancer (NLB)
* Auto Scaling Group (ASG)
* Target Groups
* Security Groups

---

# 🏗️ Architecture

```text id="4d1aok"
User
  ↓
Network Load Balancer (NLB)
  ↓
Target Group
  ↓
Auto Scaling EC2 Instances
```

---

# ⚙️ Features

✅ High-performance Layer 4 load balancing
✅ TCP-based traffic distribution
✅ Dynamic Auto Scaling
✅ Health check monitoring
✅ Highly available infrastructure

---

# 💻 User Data Script

```bash id="jlwmnq"
#!/bin/bash
apt update -y
apt install -y apache2
systemctl start apache2
systemctl enable apache2
echo "<h1>NLB Instance: $(hostname)</h1>" > /var/www/html/index.html
```

---

# ⚙️ Deployment Workflow

## 1️⃣ Launch EC2 Instance

* Ubuntu EC2 instance
* Apache installation using user-data script

---

## 2️⃣ Create AMI

* Create custom AMI from configured EC2

---

## 3️⃣ Create Launch Template

* Use AMI and instance configuration

---

## 4️⃣ Create Target Group

* Protocol: TCP
* Port: 80
* Configure health checks

---

## 5️⃣ Create Network Load Balancer

* Internet-facing NLB
* Attach target group

---

## 6️⃣ Create Auto Scaling Group

* Attach launch template
* Configure desired/min/max capacity

---

## 7️⃣ Configure Scaling Policy

* CPU utilization based scaling

---

# 📸 Screenshots

## 🔹 NLB Instance Response

![NLB Response](Screenshots/Screenshot%202026-04-24%20094845.png)

---

## 🔹 Multiple Instance Load Balancing

![Load Balancing](Screenshots/Screenshot%202026-04-24%20094930.png)

---

## 🔹 NLB Target Group Health Status

![Target Group](Screenshots/Screenshot%202026-04-24%20094955.png)

---

## 🔹 NLB Load Balancer Configuration

![NLB Config](Screenshots/Screenshot%202026-04-24%20095427.png)

---

## 🔹 Auto Scaling & Healthy Targets

![Healthy Targets](Screenshots/Screenshot%202026-04-24%20095625.png)

---

# 📊 Results

✅ Network Load Balancer configured successfully
✅ Multiple EC2 instances load balanced
✅ Auto Scaling working dynamically
✅ Health checks passing successfully
✅ High availability architecture achieved

---

# 💡 Key Learnings

* Network Load Balancer setup
* Layer 4 load balancing
* Auto Scaling configuration
* EC2 health checks
* High-performance AWS architecture

---

# 🚀 Future Improvements

* Add HTTPS/TLS support
* Add CloudWatch monitoring
* Add Route53 custom domain
* Add Terraform automation
* Add CI/CD integration

---

# 📂 Project Structure

```text id="2jlwmnq"
scalable-web-app-nlb/
│── user-data.sh
│── README.md
│── screenshots/
│     ├── Screenshot 2026-04-24 094845.png
│     ├── Screenshot 2026-04-24 094930.png
│     ├── Screenshot 2026-04-24 094955.png
│     ├── Screenshot 2026-04-24 095427.png
│     └── Screenshot 2026-04-24 095625.png
```

---

# 🔗 GitHub Commands

```bash id="3jlwmnq"
cd "D:\AWS Projects\scalable-web-app-nlb"

echo *.pem > .gitignore

git init
git add .
git commit -m "Scalable Web Application using NLB and Auto Scaling"

git branch -M main

git remote add origin https://github.com/Gaurav-Sindhi/scalable-web-app-nlb.git

git push -u origin main
```

---

# 🎯 Interview Summary

> Built a scalable and highly available web application architecture using Network Load Balancer and Auto Scaling Group on AWS. Implemented TCP-based load balancing, health checks, and dynamic scaling across EC2 instances.

---
