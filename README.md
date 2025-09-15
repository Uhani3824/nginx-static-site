# Nginx Static Website Deployment with GitHub Actions

This project demonstrates deploying a **static website (`index.html`)** on an **AWS EC2 instance** using **Nginx** and automating the process w>
---

## Features
- Simple static website (`index.html`)
- Hosted on AWS EC2 with **Nginx**
- Automated deployment via **GitHub Actions**
- Secure SSH deployment using GitHub Secrets

## How It Works
1. Push changes to the `main` branch on GitHub.
2. GitHub Actions workflow connects to EC2 via SSH.
3. Website files are copied to `/var/www/mywebsite/`.
4. **Nginx** serves the updated site automatically.
