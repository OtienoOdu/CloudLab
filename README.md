# CloudLab

**Native Windows Desktop Cloud Infrastructure Simulator & Local Full-Stack Deployment Platform**

[![Release](https://img.shields.io/badge/release-v1.6.4-7C3AED?style=flat-square)](https://github.com/OtienoOdu/CloudLab/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64%20%2B%20Android%20Companion-0078D6?style=flat-square)](https://github.com/OtienoOdu/CloudLab/releases/latest)
[![Virtualization](https://img.shields.io/badge/engine-VirtualBox%20%2B%20Ubuntu%20LTS-E95420?style=flat-square)](https://www.virtualbox.org/)
[![MCP Ready](https://img.shields.io/badge/AI%20Agents-MCP%20Server%20(28%20Tools)-10B981?style=flat-square)](./docs/MCP_GUIDE.md)
[![License](https://img.shields.io/badge/license-MIT-6B7280?style=flat-square)](./LICENSE)

> **Build, deploy, stage on real HTTPS domains, break, monitor, and debug real Ubuntu Server virtual machines locally on your PC — with zero cloud billing.**

**[Download CloudLab v1.6.4 for Windows x64 + Android APK](https://github.com/OtienoOdu/CloudLab/releases/latest)** · **[Mobile Companion Guide](./docs/MOBILE_COMPANION_GUIDE.md)** · **[MCP & AI Agent Guide](./docs/MCP_GUIDE.md)** · **[Security Policy](./SECURITY.md)** · **[Source Code (`CloudLab-Dev`)](https://github.com/OtienoOdu/CloudLab-Dev)**

---

> **Independence & Non-Affiliation Notice:** CloudLab is an independent open-source project. It is **not** affiliated with, endorsed by, or an official product of DigitalOcean, Oracle Corporation, Canonical Ltd., or Cloudflare, Inc. Simulated cloud metadata (regions, simulated public IPv4 addresses, estimated monthly costs) is clearly labeled separately from real local VirtualBox VM operations.

---

## Why CloudLab?

Most cloud learning platforms are either static browser mockups with fake terminals or paid VPS instances that rack up surprise bills while you test deployments. **CloudLab runs real Ubuntu Server LTS virtual machines inside Oracle VirtualBox** and pairs them with a modern desktop control plane, automated full-stack deployment engine, Cloudflare Tunnel staging, and a built-in MCP server for AI coding agents.

| Capability | CloudLab (Local) | Paid Cloud VPS | Browser Simulators |
|---|:---:|:---:|:---:|
| Real Ubuntu Server LTS Linux kernel & systemd | Yes | Yes | No |
| Real Docker, Docker Compose, Nginx, PostgreSQL, UFW | Yes | Yes | Simulated |
| Real interactive SSH terminal (`xterm.js`) | Yes | Yes | Simulated |
| Public HTTPS staging on your own real domain (Cloudflare Tunnel) | Yes (Free) | Yes (Paid) | No |
| Instant VirtualBox snapshots & rollback before risky changes | Yes (Free) | Paid add-on | No |
| AI coding agent control via standard MCP Server (`24 tools`) | Built-in | Custom scripts | No |
| Monthly infrastructure cost | **$0.00** | $6–$48+/mo | Subscription |

---

## Architecture

```mermaid
flowchart TD
    User["Developer / AI Agent (Antigravity, Claude, Cursor, CLI)"]
    App["CloudLab Desktop (Tauri 2 + Rust + React) & cloudlab-mcp / cloudlab-cli"]
    Vault["Local SQLite State + Windows DPAPI Encrypted Secret Vault"]
    VBox["Oracle VirtualBox Engine (VBoxManage CLI)"]
    VM["Ubuntu Server 24.04 / 22.04 LTS VM (NAT 127.0.0.1 + Egress Isolation + UFW)"]
    Stack["Docker Compose / Systemd Services + Nginx Reverse Proxy + PostgreSQL"]
    Tunnel["cloudflared Systemd Daemon (Pinned Binary, Outbound-Only)"]
    Edge["Cloudflare Edge (DNS + Managed HTTPS)"]
    Public["Public HTTPS URL (e.g. https://staging.example.com)"]

    User --> App
    App <--> Vault
    App -- "VBoxManage (Lifecycle / Snapshots)" --> VBox
    App -- "SSH2 + TOFU Pinning (Terminal / Sync / Deploy)" --> VM
    VBox --> VM
    VM --> Stack
    Stack --> Tunnel
    Tunnel --> Edge
    Edge --> Public
```

---

## Key Features

### 1. Real Local Ubuntu Server Droplets
- **Official Ubuntu Server LTS Images**: Automatically downloads Canonical Ubuntu `24.04 LTS (Noble)` and `22.04 LTS (Jammy)` cloud images, verifies official `SHA256SUMS`, caches reusable base `.vdi` disks, and provisions VMs with pure-Rust `cloud-init` (`cidata`) NoCloud ISOs.
- **Full Lifecycle Control**: Create, Start, Stop, Reboot, Power Off, Resize CPU/RAM, Snapshot, Restore, and Destroy real VirtualBox VMs with automatic host RAM/CPU/disk safety guardrails.
- **Optional First-Boot Docker Pre-Install**: Check *Pre-install Docker & Compose on first boot* during creation to shave minutes off your first deployment.
- **True Readiness Detection**: Tracks distinct provisioning phases (`creating` -> `downloading_image` -> `provisioning` -> `booting` -> `waiting_for_ssh` -> `running`) and only marks a Droplet active once SSH genuinely responds.

### 2. Full-Stack Deployment Engine
- **Import Real Projects**: Import from a local **Folder**, **ZIP archive** (with Zip-Slip traversal & symlink protection), or **Git repository** (public or token-authenticated private repos).
- **Smart Stack Auto-Detection**: Detects **Docker Compose**, **Dockerfile**, **React/Vite**, **Next.js**, **Node.js (Express/NestJS)**, **Python (FastAPI/Flask/Django)**, **PostgreSQL**, **Redis**, and static SPAs.
- **Incremental SHA-256 Sync & Detached Builds**: Transfers only changed files via streaming 64 KB SSH uploads (constant RAM usage) and executes builds inside detached `systemd-run` units so long Docker builds survive SSH hiccups.
- **Managed Nginx Reverse Proxy**: Generates, validates (`nginx -t`), reloads, and supports rollback for multi-service routing, SPA fallback, WebSockets, and API subpaths.
- **DPAPI-Encrypted Environment Vault**: Manage `development`, `staging`, and `production` `.env` variables securely encrypted at rest using Windows DPAPI (`CryptProtectData`), pushed straight into restricted `0600` files inside the VM.

### 3. Multi-Registrar Domains, Zero-Cloudflare Tunnels & Automatic HTTPS
- **Works with Any Domain Registrar**: Connect domains purchased from **Cloudflare, Namecheap, GoDaddy, Porkbun, Hostinger, DigitalOcean DNS, AWS Route 53, Squarespace**, or any other registrar.
- **Native DNS APIs + Registrar-Specific Guides**: Manage live DNS records directly inside CloudLab for **Cloudflare**, **Porkbun**, **DigitalOcean DNS**, and **GoDaddy**, or use the guided copy-paste DNS & 2-minute Nameserver Switch wizard for any registrar.
- **Cloudflare Tunnel + Zero-Cloudflare Tunnel Backends**: Expose local Ubuntu VMs over HTTPS with zero router port forwarding via **Cloudflare Tunnel**, **Tailscale Funnel**, **ngrok** (custom CNAME or free URL), **Pinggy** (zero-install SSH HTTPS), or a **Self-Hosted SSH Relay VPS**.
- **Public IP + Automatic Let's Encrypt (`Certbot`) & Offline Local Domains**: Provision validated Nginx virtual hosts + auto-renewing Let's Encrypt certificates for public servers, or test offline with instant `.nip.io` / local-hosts virtual hosts.
- **Strict CSP & Cloudflare Edge Doctor**: Automatically detects Content-Security-Policy conflicts with Cloudflare Web Analytics (`beacon.min.js`) and guides you through clean fixes ([see Cloudflare CSP Guide](./docs/CLOUDFLARE_CSP_GUIDE.md)).
- **Survives Closing CloudLab & Reboots**: Because Docker containers (`restart: unless-stopped`), tunnel daemons, `ufw`, swapfile, and egress isolation run as persistent Ubuntu systemd services, closing or updating CloudLab keeps your staged domain live.

### 4. Native Mobile Companion App (Android APK + iOS) & Zero-Trust Remote Bridge
- **Monitor & Control from Your Phone**: Install `CloudLab-Companion-v1.6.4-android.apk` (with built-in SHA-256-verified in-app OTA auto-updates and real-time Android background notifications with sound!) (or connect via embedded mobile PWA / iOS Xcode project) to monitor live Droplet CPU/RAM/disk metrics, toggle your **1-Tap Public Tunnel Kill Switch**, take snapshots, verify domains, and chat with **CloudLab AI** remotely.
- **Zero-Password QR + 6-Digit SAS Pairing**: Enable the Remote Companion Bridge in **Settings -> Mobile Companion** (OFF by default), scan the 120-second QR code using the built-in in-app Camera QR Scanner, confirm the matching 6-digit SAS code on Desktop, and assign granular `monitor` / `operator` / `admin` scopes with 1-click revocation.
- **Per-Request ECDSA P-256 Cryptography**: Every request is cryptographically signed with a `±45s` window and anti-replay nonce cache, never exposes Desktop DPAPI vault secrets, and works over local Wi-Fi, Tailscale, Cloudflare Tunnel, or the included self-hostable Cloudflare Workers Zero-Knowledge Relay.

### 5. Automatic OTA Updates (Ed25519 Signed) & Changelog
- Automatically checks `OtienoOdu/CloudLab` GitHub Releases on launch and every 6 hours via `latest.json`, streams Ed25519-verified updates in the background, renders the full release changelog in-app, and performs passive upgrades preserving your CLI/MCP component selections while running VMs stay online.

### 4. DigitalOcean Pre-Flight Audit & Production Export
- Validate that your local Ubuntu staging stack is production-ready before paying for cloud infrastructure: checks systemd persistence, container health, swap, firewall, open ports, and environment hygiene, and exports a standalone `deploy-digitalocean.sh` bundle.

### 5. Native AI Agent Support (Bundled MCP Server & Headless CLI)
- **`cloudlab-mcp.exe` (24 Standard MCP Tools)**: Connect **Antigravity**, **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, or **Cline** directly to CloudLab so your AI coding agent can spin up Droplets, sync your code, configure secrets, deploy containers, and wire up live HTTPS domains autonomously.
- **`cloudlab-cli.exe` (Headless JSON CLI)**: Scriptable JSON interface for PowerShell workflows and CI/CD pipelines sharing the exact same SQLite database as the CloudLab desktop UI.
- See the complete **[MCP & Agent Automation Guide](./docs/MCP_GUIDE.md)**.

### 6. Real Linux Console, Live Monitoring & Learning Lab
- **Multi-Tab `xterm.js` SSH Terminal**: Real interactive Ubuntu shell with resize, copy/paste, reconnect, and zero host shell execution.
- **Real-Time Telemetry**: Live CPU, RAM, disk, network, load average, uptime, and process monitoring streamed from the guest VM via background event push.
- **Dual-Layer Firewalls**: Configure Ubuntu's real `ufw` firewall alongside clearly labeled educational cloud firewall simulations.
- **Hands-On Learning Lab & Challenges**: Guided Linux, Nginx, Docker, PostgreSQL, Security, and Broken Server troubleshooting scenarios that validate real state inside your Ubuntu VM.

---

## System Requirements

- **OS**: Windows 10 (1903+) or Windows 11 (64-bit / x64)
- **Virtualization Engine**: [Oracle VirtualBox 7.x](https://www.virtualbox.org/wiki/Downloads) with hardware virtualization (`Intel VT-x` or `AMD-V`) enabled in BIOS/UEFI
- **Hardware**: 8 GB RAM minimum (16 GB+ recommended for multi-container Docker stacks), 25+ GB free disk space
- **Runtime**: Microsoft Edge WebView2 (pre-installed on Windows 11; automatically installed if missing)

---

## Installation

1. **Install Oracle VirtualBox** (if not already installed): [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads).
2. **Download the Official Installer** from the [Releases page](https://github.com/OtienoOdu/CloudLab/releases/latest):
   - `CloudLab_1.6.4_x64-setup.exe` *(Windows Desktop Installer)*
   - `CloudLab-Companion-v1.6.4-android.apk` *(Optional Native Android Mobile Companion)*
   - `SHA256SUMS.txt`
3. **Verify Integrity (Recommended)**:
   ```powershell
   Get-FileHash .\CloudLab_1.6.4_x64-setup.exe -Algorithm SHA256
   ```
   Compare the output against `SHA256SUMS.txt` from the release page.
4. **Run `CloudLab_1.6.4_x64-setup.exe`**:
   During setup, the **Choose CloudLab Components** page lets you choose which bundled tools to install:
   - **CloudLab Desktop Application** *(Required)* — Native Windows UI & virtualization manager
   - **CloudLab MCP Server (`cloudlab-mcp.exe`)** *(Recommended)* — Lets AI agents automate CloudLab
   - **CloudLab Headless CLI (`cloudlab-cli.exe`)** *(Recommended)* — JSON CLI for scripts and terminals
   - **Add to Windows User PATH** *(Recommended)* — Run `cloudlab-cli` and `cloudlab-mcp` from any terminal
5. **Complete the First-Run Wizard**: CloudLab automatically detects VirtualBox, checks host CPU/RAM/disk capacity, downloads & verifies the official Ubuntu Server LTS base image, and walks you through creating your first Droplet.

> **Windows SmartScreen Note:** If you download a build before Authenticode reputation has matured (or an unsigned preview build), Windows Defender SmartScreen may display *"Windows protected your PC"*. Always verify the SHA-256 hash against `SHA256SUMS.txt` from the official GitHub Release before clicking **More info -> Run anyway**.

---

## Quick Start

### Via Desktop UI
1. Click **+ Create Droplet** -> choose Ubuntu 24.04 LTS, size (e.g., 2 vCPU / 4 GB RAM for Docker stacks), and optionally enable **Pre-install Docker & Compose**.
2. Open **Projects** -> import your local folder, ZIP, or Git repository.
3. Add your `.env` secrets in the **Environment** tab and click **Deploy**.
4. Open **Domains & Tunnel** -> connect your Cloudflare API token, pick your domain, and map your staging hostname to port `80` (or your service port).

### Via Headless CLI (`cloudlab-cli`)
```powershell
# Inspect host readiness, VirtualBox, and cached Ubuntu images
cloudlab-cli diagnostics

# Create a hardened Ubuntu 24.04 Droplet (wait until SSH is ready)
cloudlab-cli droplet create my-staging --vcpus 2 --ram 4096 --disk 40 --docker --wait

# Import local folder, load production .env into DPAPI vault, check pre-build doctor, and deploy
cloudlab-cli project import my-app "C:\Projects\my-app" --droplet my-staging
cloudlab-cli project load-env my-app "C:\Projects\my-app\.env.production" --env production
cloudlab-cli project doctor my-app
cloudlab-cli project deploy my-app my-staging --wait

# Run DigitalOcean Pre-Flight readiness audit
cloudlab-cli preflight my-staging
```

### Via AI Agents (MCP Server)
See **[docs/MCP_GUIDE.md](./docs/MCP_GUIDE.md)** for drop-in JSON snippets for **Antigravity**, **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, and **Cline**.

---

## Security Architecture

CloudLab is designed for developers who expose local staging VMs publicly via Cloudflare Tunnel:
- **Zero Windows Host Execution**: Uploaded source code, builds, and terminal commands never execute on your Windows host.
- **VM-to-Host Egress Isolation**: Automated persistent `iptables` rules (including Docker's `DOCKER-USER` chain) prevent compromised VM workloads or containers from probing your Windows host (`10.0.2.2`) or private LAN.
- **Windows DPAPI Vault**: Secrets and API tokens are encrypted at rest per Windows user via `CryptProtectData`.
- **SSH Host-Key TOFU Pinning**: Every SSH session enforces pinned host key verification against MITM attacks.
- **Pinned & Verified Downloads**: Official Ubuntu images verified via `SHA256SUMS`; `cloudflared` pinned to exact release `2026.12.0` with SHA-256 verification; NodeSource installed via GPG-signed APT keyring.

Read the full details in **[SECURITY.md](./SECURITY.md)**.

---

## Documentation & Links

- **[Mobile Companion Guide (Android APK + iOS + Relay)](./docs/MOBILE_COMPANION_GUIDE.md)** — Pairing, [`mobile/CloudLab-Companion-v1.6.4-android.apk`](./mobile/CloudLab-Companion-v1.6.4-android.apk), [`mobile-app/`](./mobile-app/), and [`relay/`](./relay/)
- **[MCP & AI Agent Automation Guide](./docs/MCP_GUIDE.md)** — Setup & MCP tool reference
- **[Cloudflare Tunnel & Strict CSP Guide](./docs/CLOUDFLARE_CSP_GUIDE.md)** — Fixing `beacon.min.js` CSP blocks
- **[Changelog](./CHANGELOG.md)** — Version history & v1.0.0 release notes
- **[Security Policy](./SECURITY.md)** — Hardening architecture & vulnerability reporting
- **[Development Source Repository](https://github.com/OtienoOdu/CloudLab-Dev)** — Rust + React source code, build instructions, and CI/CD

---

## License

Released under the [MIT License](./LICENSE).
