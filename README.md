# 🤖 Zero Trust Secured Local AI Study Assistant

> A private, self-hosted AI study assistant secured with a Zero Trust access model built on personal hardware for $0.

![Zero Trust](https://img.shields.io/badge/Architecture-Zero%20Trust-blue)
![ZTNA](https://img.shields.io/badge/Security-ZTNA-darkblue)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel%20%2B%20Access-orange)
![Ollama](https://img.shields.io/badge/AI-Ollama%20%2B%20qwen3%3A8b-green)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)
![Cost](https://img.shields.io/badge/Cost-%240-brightgreen)

---

**Start here:** [Architecture diagram](Diagram.png) · [How to replicate this](#-how-to-replicate-this)

## 📌 Overview

This documents a build of a personal AI study assistant secured with a Zero Trust access model: accessible from any device, with no open ports, no static IP exposed, and no inbound firewall rules. It describes the documented architecture, not necessarily a currently live setup; access methods can change over time.

The same Zero Trust architecture enterprises pay six figures to implement, running on personal hardware for $0.

Turns out deploying it once taught me more than I expected.

---

## 🏗️ Architecture
 
![Architecture Diagram](Diagram.png)

```
[User / PWA]
     │  HTTPS request via any device
     ▼
[Cloudflare Edge: Global Network]
     │  Bot Fight Mode    : blocks automated scanners
     │  Page Shield       : monitors client-side scripts
     │  Cloudflare Access: identity-based gate (email OTP)
     │                      unauthenticated traffic blocked here
     ▼
[Secure Transport]
     │  Cloudflare Tunnel: encrypted, outbound-only
     │  No open ports. No inbound rules. No static IP.
     ▼
[Local Hardware: Homelab]
     │
     ├── Open WebUI        (self-hosted chat interface, Docker)
     └── Ollama + qwen3:8b (local AI inference)
```

---

## 🛠️ Stack

| Component | Role |
|---|---|
| [Ollama](https://ollama.com) + qwen3:8b | Local AI inference on personal hardware |
| [Open WebUI](https://github.com/open-webui/open-webui) | Self-hosted chat interface (Docker container) |
| [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) | Encrypted outbound-only connection, zero inbound exposure |
| [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/) | Identity-based access control, email OTP verification |
| [Cloudflare Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/free/) | Automated scanner and bot blocking |
| [Cloudflare Page Shield](https://developers.cloudflare.com/page-shield/) | Client-side script integrity monitoring |
| PWA (Progressive Web App) | Native-feeling mobile access, no App Store required |

---

## 🔐 Security Architecture

### Defense in depth

```
Internet traffic
      │
      ▼
 Bot Fight Mode        ← blocks automated scanners at the edge
      │
      ▼
 Page Shield           ← monitors client-side scripts
      │
      ▼
 Cloudflare Access     ← identity gate, email OTP required
      │                   unauthenticated requests die here
      ▼
 Cloudflare Tunnel     ← encrypted, outbound-only
      │                   no open ports, no inbound rules
      ▼
 Local machine         ← never directly exposed to the internet
```

Security properties

| Property | Status |
|---|---|
| Attack surface at Layer 3 | Eliminated |
| Static IP exposed | None |
| Open inbound ports | None |
| Inbound firewall rules | Zero |
| Identity verification | Required (email OTP) |
| Unauthenticated access | Blocked at Cloudflare edge |

---

## 🚀 How to replicate this

### Prerequisites
- Windows PC (8GB+ RAM recommended for qwen3:8b)
- Docker Desktop for Windows
- A domain name (free with Cloudflare DNS)
- A free Cloudflare account

### 1. Install Ollama + pull model
```powershell
# Download installer from https://ollama.com
ollama pull qwen3:8b
ollama serve
```

### 2. Install Open WebUI (Docker, as in the diagram)
```powershell
docker run -d -p 8080:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
```
Open WebUI will be available at `http://localhost:8080`. A pip install (`pip install open-webui`, then `open-webui serve`) also works; Docker matches the architecture above and keeps the app isolated.

### 3. Set up Cloudflare Tunnel
```powershell
# Install cloudflared
winget install --id Cloudflare.cloudflared

# Authenticate and create tunnel
cloudflared tunnel login
cloudflared tunnel create ai-study-assistant

# Route to Open WebUI and run as Windows service
cloudflared tunnel route dns ai-study-assistant yourdomain.com
cloudflared service install
```

### 4. Configure Cloudflare Access
1. Cloudflare Zero Trust dashboard → Access → Applications → Add application
2. Set policy: allow only your email address
3. Enable one-time PIN (OTP) authentication

### 5. Enable Bot Fight Mode
1. Cloudflare Dashboard → Security → Bots
2. Toggle **Bot Fight Mode** on

### 6. Enable Page Shield
1. Cloudflare Dashboard → Security → Page Shield
2. Toggle on

### 7. Install as PWA on iPhone
1. Open your domain in Safari
2. Share → Add to Home Screen
3. Done. Works like a native app, no App Store needed

---

## 💡 What I learned

Reading about Zero Trust is one thing. Actually implementing the identity layer, understanding why outbound-only tunnels eliminate inbound attack surface, and debugging authentication flows yourself. That's where the real understanding comes from.

Hands-on concepts covered:
- Zero Trust Network Access (ZTNA)
- Defense in depth
- Identity-based access control
- Encrypted tunneling
- Bot mitigation
- Client-side script monitoring
- Progressive Web Apps

---

## 📎 Resources

- [Cloudflare Zero Trust Docs](https://developers.cloudflare.com/cloudflare-one/)
- [Ollama Model Library](https://ollama.com/library)
- [Open WebUI Docs](https://docs.openwebui.com)

---

*Built on Windows. Secured with Cloudflare. Designed to run around the clock for $0.*
