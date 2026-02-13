# 🚀 Containerized NGINX Behind Traefik

<!-- ## B.Tech Final Year Project -->

A production-grade reverse proxy architecture built using **Docker Compose**, featuring:

- ✅ Secure Routing with Traefik
- ✅ HTTPS Termination (ACME / Let's Encrypt Ready)
- ✅ Service Isolation via Docker Networks
- ✅ Automatic Service Discovery
- ✅ Cloud-Native Deployment Architecture

---

# 📌 Project Overview

This project demonstrates how to deploy a containerized NGINX web server behind Traefik using Docker Compose.

Traefik acts as a modern reverse proxy and load balancer, automatically discovering Docker services and securely routing traffic to backend containers.

The system follows DevOps and cloud-native principles suitable for production deployment.

---

# 🏗️ Architecture

```
Client Browser
      ↓
Traefik (Reverse Proxy & TLS Termination)
      ↓
Docker Internal Network
      ↓
NGINX Web Server (Containerized)
      ↓
Response to Client
```

---

# 🔧 Technologies Used

- Docker Engine
- Docker Compose
- Traefik v3
- NGINX
- Linux (Ubuntu 24.04 LTS)

---

# 🔐 Key Features Explained

## 1️⃣ Secure Routing

Traefik dynamically routes traffic using Host-based rules defined via Docker labels.

Example:

```
traefik.http.routers.nginx.rule=Host(`localhost`)
```

---

## 2️⃣ HTTPS Termination

Traefik handles TLS termination.

This means:

Client → HTTPS → Traefik → HTTP → NGINX

The backend NGINX service does not manage SSL certificates.

For production, Let's Encrypt ACME can automatically issue certificates for valid domains.

---

## 3️⃣ Service Isolation

- Only Traefik exposes ports to the host.
- NGINX is not directly accessible.
- Communication happens through a dedicated Docker network.

This improves security and follows Zero-Trust principles.

---

## 4️⃣ Automatic Service Discovery

Traefik monitors Docker events and dynamically updates routing when:

- Containers start
- Containers stop
- Containers are rebuilt

No manual configuration reload is required.

---

# 📁 Project Structure

```
project-root/
│
├── docker-compose.yml
├── traefik/
│   └── traefik.yml (optional static config)
├── nginx/
│   └── index.html
├── acme.json
└── README.md
```

---

# ⚙️ Setup & Installation

## 1️⃣ Clone the Repository

```
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

## 2️⃣ Ensure Docker & Docker Compose Are Installed

Check:

```
docker --version
docker compose version
```

---

## 3️⃣ Start the Application

```
docker compose up -d --build
```

---

## 4️⃣ Access the Application

For local development:

```
http://localhost
```

---

# 🐛 Troubleshooting

## 404 Not Found
- Check router Host rule
- Ensure service labels are correct

## Gateway Timeout
- Ensure containers share the same Docker network
- Confirm internal port is set to 80

## ACME Certificate Error
- Let's Encrypt does not issue certificates for `localhost`
- Use a valid public domain for production

---

# 🔒 Production Deployment Notes

To enable HTTPS with Let's Encrypt:

1. Purchase or configure a public domain
2. Point DNS A record to your server IP
3. Update router rule:

```
Host(`yourdomain.com`)
```

4. Enable certresolver in labels

---

# 🎓 Learning Outcomes

This project demonstrates understanding of:

- Reverse Proxy Architecture
- TLS Termination
- Container Networking
- DevOps Automation
- Cloud-Native Deployment Patterns


# 📜 License

This project is for academic and educational purposes.

---

⭐ If you find this helpful, consider giving the repository a star.
