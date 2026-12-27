# Linux Mint Home Server Setup

A personal Home Server built using **Linux Mint, Docker, SSH, and Portainer**. This project converts an old laptop into a self-hosted server for remote access, container management, application deployment, and future automation workflows.

## 🚀 Project Overview

The goal of this project is to transform a personal laptop into a home server that can host applications and services locally.

### Hardware & Environment

| Component | Configuration |
|---|---|
| Laptop | HP 348 G5 |
| Processor | Intel Core i3-8145U |
| RAM | 8 GB |
| Storage | 256 GB SSD |
| Operating System | Linux Mint |
| Network | Wi-Fi |

## 🛠️ Technologies Used

- **Linux Mint** – Server Operating System
- **OpenSSH** – Remote server access
- **Docker** – Containerization platform
- **Portainer CE** – Docker container management
- **Docker Compose** – Multi-container application management

## 🏗️ Server Architecture

```mermaid
flowchart TD
    A[Client Devices] --> B[Wi-Fi Router]
    B --> C[Linux Mint Home Server]

    C --> D[SSH Server]
    C --> E[Docker Engine]

    E --> F[Portainer CE]
    E --> G[Future n8n Automation]
    E --> H[Future PostgreSQL]
    E --> I[Future Spring Boot Apps]
```

## 1. System Update

Update the Linux Mint system:

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. SSH Server Installation

Install OpenSSH Server:

```bash
sudo apt install openssh-server -y
```

Enable and start SSH:

```bash
sudo systemctl enable --now ssh
```

Check SSH service status:

```bash
sudo systemctl status ssh
```

Expected status:

```text
Active: active (running)
```

### Remote SSH Connection

Find the server IP address:

```bash
hostname -I
```

Connect from another device on the same accessible network:

```bash
ssh shamshad@SERVER_IP
```

Replace `SERVER_IP` with your server's current IP address.

## 3. Docker Configuration

Check Docker installation:

```bash
docker --version
```

Check Docker service:

```bash
sudo systemctl status docker
```

Check running containers:

```bash
sudo docker ps
```

## 4. Portainer Installation

Portainer CE is used to manage Docker containers through a web interface.

The Portainer container is running using:

```text
Image: portainer/portainer-ce:lts
Container: portainer
```

### Portainer Ports

| Port | Purpose |
|---|---|
| 8000 | Edge Agent communication |
| 9443 | Portainer HTTPS dashboard |
| 9000 | Legacy HTTP interface (not published) |

Access the dashboard locally:

```text
https://localhost:9443
```

For access from another device on the same network:

```text
https://SERVER_IP:9443
```

A browser security warning may appear because Portainer uses a self-signed certificate by default.

## 5. Docker Container Verification

List running containers:

```bash
sudo docker ps
```

Check container logs:

```bash
sudo docker logs portainer
```

## 📂 Current Server Components

| Service | Status |
|---|---|
| Linux Mint | Installed |
| OpenSSH Server | Running |
| Docker Engine | Running |
| Portainer CE | Running |
| n8n | Planned |
| PostgreSQL | Planned |
| Spring Boot Deployment | Planned |

## 🔐 Security Considerations

- Use strong passwords for server accounts.
- Keep Linux Mint and Docker updated.
- Restrict SSH access to trusted devices.
- Do not expose Docker management ports directly to the public internet.
- Use a firewall and secure remote access methods.
- Configure HTTPS and authentication for hosted applications.
- Back up important Docker volumes and configuration files.

**Note:** The current SSH and Portainer configuration is intended for controlled network access. Internet-facing deployment requires additional security configuration.

## 🎯 Future Improvements

- [ ] Install and configure n8n for workflow automation.
- [ ] Configure PostgreSQL database server.
- [ ] Deploy Java Spring Boot applications.
- [ ] Configure Nginx as a reverse proxy.
- [ ] Set up automated backups.
- [ ] Configure server monitoring.
- [ ] Configure secure remote access.
- [ ] Set up automated container updates.

## 📚 Learning Outcomes

Through this project, I am learning:

- Linux Server Administration
- SSH and Remote Access
- Docker Containerization
- Portainer Management
- Network Configuration
- Self-hosted Application Deployment
- Automation Infrastructure

## 👨‍💻 Author

**Shamshad Ansari**

- GitHub: [@shamshad2315](https://github.com/shamshad2315)
- LinkedIn: [shamshad4321](https://linkedin.com/in/shamshad4321/)

---

⭐ If you find this project useful, feel free to explore or contribute!
