# Changelog

All notable changes to **CloudLab** are documented in this file.

## [1.0.0] — Official Public Release

First official public release of **CloudLab** for Windows 10/11 x64 (`CloudLab_1.0.0_x64-setup.exe`), featuring hardened security, fast full-stack deployments, public Cloudflare Tunnel staging, and native AI agent integration via MCP and CLI.

### Highlights
- **Real Local Ubuntu Server Droplets**: Provision Ubuntu `24.04 LTS` and `22.04 LTS` VMs inside Oracle VirtualBox with SHA-256 verified official cloud images, pure-Rust `cloud-init` seed ISOs, real snapshots, and optional **Pre-install Docker & Compose on first boot**.
- **Full-Stack Deployment Engine**: Import projects via local Folder, ZIP archive (with Zip-Slip and symlink protection), or Git repository; Compose-first stack auto-detection; incremental SHA-256 streaming file sync (constant 64 KB RAM); detached `systemd-run` builds; Nginx reverse proxy with `nginx -t` validation and rollback.
- **Public HTTPS Staging via Cloudflare Tunnel**: Automated Cloudflare zone/DNS management and persistent in-VM `cloudflared` systemd daemon with Cloudflare Edge/CSP compatibility detection and Pre-Build Doctor.
- **DigitalOcean Pre-Flight Audit & Export**: Verify boot persistence, swap, firewall, health checks, and export a portable `deploy-digitalocean.sh` bundle before moving to paid cloud servers.
- **Bundled AI Agent & Automation Suite**: Custom NSIS **Choose Components** installer bundling `cloudlab-mcp.exe` (24 standard MCP tools) and `cloudlab-cli.exe` (headless JSON CLI), plus optional Windows User PATH registration.
- **Interactive Real SSH Terminal & Live Telemetry**: Multi-tab `xterm.js` console, event-driven live CPU/RAM/disk/network metrics, dual-layer UFW + simulated cloud firewall, Learning Lab courses, and Broken Server challenges.

### Security Hardening (v1.0.0 Audit)
- **Windows DPAPI Secret Vault (`dpapi:v1:`)**: Encrypts all `.env` variables and Cloudflare API tokens at rest via Windows `CryptProtectData` with automatic migration of legacy plaintext rows.
- **Global SSH Host-Key TOFU Pinning**: Enforces pinned SSH host-key verification across all remote exec, streaming sync, and interactive terminal connections.
- **VM-to-Host Egress Isolation**: Installs persistent `cloudlab-egress-isolation.service` (`iptables` + `DOCKER-USER`) blocking VirtualBox NAT gateway (`10.0.2.2`) and LAN traversal when staging apps publicly.
- **Supply-Chain Integrity**: Pinned `cloudflared` `2026.12.0` with SHA-256 verification before installation; replaced `curl | bash` NodeSource installs with GPG-signed APT keyring setup guarded by `flock`; upgraded `react-router-dom` to `7.18.7` (`0` npm audit vulnerabilities).
- **Process & Log Hygiene**: Eliminated Git token `/proc/cmdline` exposure via temporary `GIT_ASKPASS` helper with cleanup trap; language-independent Windows SIDs (`*S-1-1-0`, `*S-1-5-18`) for ACL hardening; centralized secret redaction across activity and deployment logs.
- **Portable Installer & Code-Signing Pipeline**: Zero hardcoded developer paths in the NSIS installer template; added `scripts/sign-release.ps1` (Azure Trusted Signing, PFX, Certificate Store) and GitHub Actions release pipeline with `SHA256SUMS.txt`.

### Performance & UX Improvements
- **94% Smaller Initial UI Bundle**: Route-level `React.lazy()` code splitting and Vite vendor chunking (`index.js` reduced from `1,188 kB` to `67 kB`), wrapped in a resilient `AppErrorBoundary`.
- **Concurrent Telemetry & Zero Duplicate Polling**: Parallel async metric collection across running Droplets pushing live `"metrics-updated"` events to the UI; targeted `sysinfo` CPU/RAM refresh avoiding full Windows process scans; SQLite `busy_timeout=5000`, `synchronous=NORMAL`, and automatic activity log retention cap.
- **In-App Update Checker & Tunnel Close Guard**: Check GitHub Releases directly from **Settings -> About**, plus a confirmation prompt before closing CloudLab while a public Cloudflare Tunnel is active.
