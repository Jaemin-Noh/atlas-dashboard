# Atlas Dashboard

> A unified dashboard for managing multiple pfSense and Proxmox instances

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

Atlas Dashboard provides a centralized web interface to monitor and manage multiple pfSense firewalls and Proxmox VE clusters from a single location.

## ✨ Features

- 🖥️ **Multi-Instance Management** - Control multiple pfSense and Proxmox servers
- 📊 **Real-time Monitoring** - CPU, Memory, Network, and Storage metrics
- 🔐 **WireGuard VPN Management** - Add/remove VPN users across instances
- 🌐 **Network Overview** - Monitor firewall rules and traffic
- 🔔 **Alerts & Notifications** - Get notified about system issues
- 🎨 **Modern UI** - Built with Next.js and shadcn/ui

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose
- pfSense 2.7+ with [REST API package](https://github.com/pfrest/pfSense-pkg-RESTAPI)
- Proxmox VE 7.0+

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/atlas-dashboard.git
cd atlas-dashboard

# Copy environment template
cp .env.example .env

# Edit .env with your credentials
nano .env

# Start services
docker compose up -d
```

Access the dashboard at `http://localhost:3000`

## 📋 Configuration

Edit `.env` file:
```env
# Database
DATABASE_URL=mysql://atlas:password@mysql:3306/atlas_dashboard

# Redis/Valkey
VALKEY_URL=redis://valkey:6379

# Application
SECRET_KEY=your-secret-key-here
```

Add your pfSense and Proxmox instances through the web UI:
1. Navigate to Settings → Services
2. Add Proxmox/pfSense instances with API credentials
3. Start monitoring!

## 🏗️ Architecture
```
┌─────────────┐
│   Next.js   │  Frontend (Port 3000)
└──────┬──────┘
       │
┌──────▼──────────────────┐
│      FastAPI            │  Backend (Port 8000)
│  ┌────────┬─────────┐   │
│  │ MySQL  │ Valkey  │   │
│  └────────┴─────────┘   │
└──────┬─────────┬────────┘
       │         │
   Proxmox    pfSense
```

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, TypeScript, shadcn/ui, Tailwind CSS
- **Backend**: FastAPI, Python 3.11+
- **Database**: MySQL 8
- **Cache**: Valkey (Redis-compatible)
- **Deployment**: Docker, Docker Compose

## 📖 API Integration

### pfSense
Install the [pfSense REST API package](https://github.com/pfrest/pfSense-pkg-RESTAPI):
```bash
pkg-static add https://github.com/pfrest/pfSense-pkg-RESTAPI/releases/latest/download/pfSense-2.7.2-pkg-RESTAPI.pkg
```

### Proxmox
Enable API access and generate tokens in Proxmox VE: