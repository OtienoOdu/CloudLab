# Changelog

All notable changes to **CloudLab** are documented in this file.

## [1.7.0] — Multi-Disk VM Storage Picker & Detailed Domains, DNS & HTTPS Learning Course

- **Save Droplets on Any Local Disk (`system.rs`, `provisioner.rs`, `CreateDropletPage.tsx`, `DropletDetailPage.tsx`)**:
  - Added host drive discovery (`list_host_disks`) showing every mounted local drive (`C:\`, `D:\`, `E:\`, etc.) with volume label, filesystem, free/total space bars, `Primary OS` vs `Secondary Disk` badges, and a **Browse Folder** picker right inside **Create Droplet → Step 3 (Resources)**.
  - Persists per-Droplet `storage_dir` in SQLite, creates VirtualBox `--basefolder`, `disk.vdi`, and `cidata.iso` on the selected drive, validates free disk space on that specific target drive in real time, supports optional *"Also set as my default VM storage location"*, displays the VM disk path on **Droplet Detail**, supports `storageDir` in CloudLab AI / MCP / CLI, and cleans up files on the Droplet's exact disk when deleted.
- **Comprehensive Domains, DNS & HTTPS Learning Course (`catalog.ts`, `LearningLabPage.tsx`, `learning.rs`)**:
  - Added 6 detailed lessons under **Domains, DNS & HTTPS** with interactive concept cards, traffic flow architecture diagrams, DNS record reference tables (`A`, `AAAA`, `CNAME`, `TXT`, `NS`, `CAA`), error-fixing playbooks (`NXDOMAIN`, `502`, `522`/`530`, `ERR_TOO_MANY_REDIRECTS`, CSP beacon, WebSocket upgrade), and live Ubuntu VM validations:
    1. *Domain Anatomy, Registrars & DNS Records*
    2. *Nginx Virtual Hosts, Host Headers & Multi-Domain Routing*
    3. *Local VM Staging: Cloudflare Tunnel vs Public IP vs Zero-Cloudflare Tunnels*
    4. *HTTPS, TLS Certificates, Let's Encrypt & Cloudflare SSL Modes*
    5. *Connecting Domains From Any Registrar (Cloudflare, Namecheap, GoDaddy, Porkbun, Route 53)*
    6. *Domain Diagnostics, Fixing 502/522/SSL Errors & Security Hardening*
  - Added the hands-on **Domain Virtual Host & API Path Routing** challenge validated against live Nginx Host-header routing inside Ubuntu.

## [1.6.4] — AI Anti-Hallucination Fix, Live Desktop ↔ Mobile AI Sync & Android v1.6.4

- **Fixed AI Simulated `[action ... -> executed: ...]` Hallucination (`ai.rs`)**:
  - Root cause: `load_thread_turn_history` previously appended synthetic `[action \`tool\` (...) -> executed: ...]` lines directly inside past `TurnMsg::Assistant` text turns. Over multi-turn chats, reasoning models imitated that plain-text pattern instead of issuing real JSON tool calls — claiming a Droplet was provisioning when 0 tools actually ran.
  - Fixed by never injecting synthetic `[action ...]` text into assistant turns (recording resolved approval outcomes in a separate `<system_audit_note>` user audit block with safe consecutive-turn coalescing), automatically stripping legacy `[action ...]` lines from existing SQLite threads so ongoing chats heal immediately, and adding a runtime anti-hallucination guardrail (`looks_like_hallucinated_tool_execution`) that rejects simulated action text and automatically retries with a strict corrective instruction.
- **Real-Time Desktop ↔ Mobile AI & Fleet Sync (`AiChatPanel.tsx`, `mobile_bridge.rs`, `notifier.rs`, `MobileApp.tsx`)**:
  - Desktop `AiChatPanel` now reloads the active thread whenever opened AND listens for external/mobile `done` and `tool_done` events to immediately display prompts sent from Mobile and refresh Droplets/Projects/Domains in real time.
  - Desktop AI turns now broadcast live WebSocket `"refresh"` events back to Mobile Companion so both screens stay in lockstep.
- **Verified Tool Execution Traces in Mobile Companion (`CloudLab-Companion-v1.6.4-android.apk`, `versionCode 6`)**:
  - Mobile AI chat bubbles now render collapsible verified tool execution traces (`Executed N real CloudLab tool(s)`) matching Desktop, and refresh Fleet/Overview automatically after every AI turn.

## [1.6.3] — AI Project Attach (Folder / ZIP / .env), One-Shot Droplet Deploy & SubQ AI Support

- **Native Project Folder, ZIP & `.env` Attach Inside CloudLab AI Chat**: Added **Attach Folder**, **Attach ZIP**, and **`.env`** picker buttons right inside the Ask AI composer (`AiChatPanel.tsx`). Attached folders and ZIP archives are scanned read-only (zero code runs on Windows) with live framework/file preview chips, and attached `.env` files are loaded directly from disk into CloudLab's DPAPI vault without secret values ever entering chat or leaving your PC to the LLM.
- **Hardened One-Shot AI Droplet Creation & Full-Stack Deployment (`stage_app`)**: Upgraded `deploy_or_stage_project(action="stage_app")` so CloudLab AI can accept either a Windows project folder OR a `.zip` archive, fail-fast validate paths before touching VirtualBox, create a new Ubuntu Droplet with custom CPU/RAM/disk (or automatically boot a stopped Droplet and wait for SSH), provision 2 GB swap + UFW/RFC1918 egress isolation, import/sync the project, encrypt any `.env`, run Pre-Build Doctor, and deploy the stack end-to-end.
- **First-Class SubQ AI Provider & Reasoning-Model `temperature` Compatibility Fix**: Added **SubQ AI (Savant)** as a host-pinned official provider (`https://api.subq.ai/v1`, models `subq-savant-latest` & `subq-savant-1.4`). Fixed `Unsupported value: 'temperature' must be 1` HTTP 400 errors on SubQ Savant, OpenAI reasoning models (`o1`, `o3`, `o4`, `gpt-5`), and strict OpenAI-compatible gateways by automatically omitting `temperature` for fixed-temperature models and adding a transparent single-retry fallback if any custom gateway rejects `temperature`.

## [1.6.2] — Critical SQLite Deadlock Fix, Fast Parallel Sync & SSH Key Auto-Dedup

- **Fixed App Hang / Frozen Buttons / Infinite Sync & Monitoring `Sampling...` Deadlock**: Resolved a re-entrant `std::sync::Mutex<Connection>` deadlock in `db.rs::log_activity` (which held the SQLite lock while calling `notifier::dispatch_activity_event` -> `hub.db.get_settings()`). The DB lock is now explicitly released before notification dispatch, and notifications dispatch asynchronously on a detached worker thread so every command returns immediately and notifications fire reliably.
- **Fixed `UNIQUE constraint failed: ssh_keys.name` When Creating Droplets**: Added `ensure_unique_ssh_key_name` auto-deduplication (`-2`, `-3`, ...) so recreating a Droplet with a previously used hostname never collides with leftover SSH keys, plus automatic cleanup of orphaned `.pem` files on error.
- **4x Faster Parallel `Sync VMs` & Timeout Safety**: Parallelized all 4 `VBoxManage` probes inside `detect_status` (`tokio::join!`) and concurrent Droplet reconciliation inside `sync_droplets_state` (`join_all`), tightened `showvminfo` timeout to `8s`, and wrapped the UI Sync button in a `try/finally` + `15s` timeout guard.

## [1.6.1] — Stuck Booting/Provisioning Recovery & VirtualBox Auto-Reconciliation

- **Automatic Startup & Sync Reconciliation for Orphaned Transient VMs**: Fixed an issue where closing CloudLab, restarting Windows, or hitting a VirtualBox start error could leave a Droplet permanently wedged in `Booting`, `WaitingForSsh`, `Provisioning`, or `Creating`. CloudLab now tracks live tasks via `ProvisionCoordinator::is_active` and automatically reconciles any orphaned transient Droplet against VirtualBox's actual runtime state (`running` -> `Running`, `poweroff`/`aborted`/`saved` -> `Stopped`, missing -> `Error`) on startup and whenever **Sync VMs** is clicked.
- **Working Cancel Provisioning & Boot Rollback**: `cancel_droplet_provisioning` now cancels live boot/provisioning tasks AND recovers orphaned stuck VMs cleanly (powering off stuck booting VMs if needed and updating SQLite + UI immediately). `start_droplet` and AI `control_droplet("start")` now roll back status on `VBoxManage startvm` failure, detect mid-boot VirtualBox crashes early instead of hanging 90s, and support cancellation.
- **UI Recovery Controls**: Added a **Sync State** button next to **Cancel Provisioning** during transient states and enabled the **Start** button for Droplets in `error` state.

## [1.6.0] — Cross-Device OS Notifications with Sound (Windows + Android Background Alerts)

- **Native Windows 10/11 OS Notifications with Sound (`notifier.rs`)**: Real Droplet events (created, SSH ready, started, stopped, rebooted, destroyed, errors), deployments, tunnels, snapshots, AI approvals, and incoming mobile pairing requests now pop up in Windows Action Center with real Windows notification sounds — even while using another app. Configure **Windows OS Notifications**, **Play Notification Sound**, **Only when unfocused**, and test both Desktop & paired phones in 1 click from **Settings**.
- **Native Android Notification Channels & Background Alerts (`AndroidNotifierPlugin.java` + `CloudLabAlertService.java`)**: CloudLab Mobile now receives real-time signed WebSocket alerts from Desktop and triggers heads-up Android notifications with sound & vibration across dedicated channels (**Droplets & Deployments**, **Errors & Critical Alerts**, **CloudLab AI & Security**) — even while you're in other apps or the screen is off. Includes toggles for **System Notifications**, **Sound & Vibration**, **Background Alerts**, and a **Test Alert** button inside **Activity -> Notifications & Sound**.

## [1.5.0] — Native Android In-App OTA Updates & Unified Offline Poppins Typography

- **Native Android In-App OTA Auto-Updater (`AndroidUpdaterPlugin.java` + `android-latest.json`)**: CloudLab Mobile for Android now checks `OtienoOdu/CloudLab` GitHub Releases automatically on launch and via **Activity -> App Updates (OTA)**, displays an in-app update banner and rendered Markdown changelog, streams the APK directly from GitHub with live progress, verifies its **SHA-256** digest natively in Java before launching Android's in-place package installer, and guides you through the one-time "Install unknown apps" permission when needed.
- **Unified Self-Hosted Offline Poppins Typography**: Bundled `@fontsource/poppins` (400/500/600/700 Latin `.woff2`) offline into both CloudLab Desktop and CloudLab Mobile (Android/iOS/PWA) so every device renders the exact same crisp **Poppins** typeface across the entire UI (with `tabular-nums` alignment for telemetry/IPs), while keeping the real Ubuntu **SSH / Shell Terminal (`xterm.js`)** strictly monospace (`JetBrains Mono` / `Cascadia Code` / `Consolas`).

## [1.4.2] — Persistent Mobile Sessions & Android 15 Safe-Area Layout Fix

- **Persistent Mobile Pairing Across Lock Screen, App Switching & Offline Travel**: Fixed an issue where waking from Android Doze or switching apps could queue a stale timestamp and clear the pairing session. Mobile now pauses polling while backgrounded, auto-retries expired timestamps once transparently, mirrors pairing to both `localStorage` and IndexedDB, caches last fleet state offline, auto-reconnects live WebSockets on foreground resume, and only unpairs when explicitly revoked on Desktop. Desktop timestamp tolerance widened to `±120s` (with `250s` anti-replay nonce cache).
- **Android 15 System Bar & Camera Cutout Inset Fix**: Added native `ViewCompat.setOnApplyWindowInsetsListener` (`systemBars | displayCutout | ime`) in `MainActivity.java` plus safe-area `100dvh` flex layout in `MobileApp.tsx` so the top header never overlaps the phone clock/battery bar and the bottom nav & AI composer never collide with gesture bars or the soft keyboard.

## [1.4.1] — Instant-Scan Compact QR Pairing & Smarter Wi-Fi LAN Detection

- **7x Simpler, Instant-Scan QR Codes**: Replaced dense ~385-character Version 15 pairing QR codes with ultra-compact ~50-character Version 3 QR codes (`/?p=<22-char 128-bit token>`) rendered at pure `#000000` on `#ffffff` with crisp pixelated scaling and Error Correction Level L. Phones scan them instantaneously from normal viewing distance while preserving full ECDSA P-256 + 6-digit SAS MITM verification via `/api/pair/info/{token}`.
- **Smarter Real Wi-Fi LAN IP Priority**: Filtered out unreachable VirtualBox Host-Only (`192.168.56.*`), Cloudflare WARP (`172.16.0.2`), WSL, Hyper-V, and Docker virtual bridge interfaces so your real Wi-Fi/Ethernet LAN IP (`192.168.x.x`) is automatically selected first.
- **Improved Android Camera Autofocus & Decoder**: Enabled continuous autofocus and dual-polarity `jsQR` scanning inside the native Android Companion app (`versionCode 2` — upgrades cleanly over v1.4.0).

## [1.4.0] — Native Mobile Companion App (Android APK + iOS) & Zero-Trust Remote Bridge

### Native Mobile Companion App & Embedded PWA
- **Installable Native Android App (`CloudLab-Companion-v1.4.0-android.apk`) + iOS Xcode Project**: Monitor your local Ubuntu Droplets, host CPU/RAM/disk headroom, live domains, and deployments right from your phone, complete with a built-in live **Camera QR Scanner** (hardware `BarcodeDetector` + offline `jsQR` fallback + torch toggle), official CloudLab cloud launcher icon, and dark edge-to-edge UI.
- **Zero-Password Cryptographic Pairing (QR + 6-Digit SAS)**: Pair phones in seconds via a 120-second one-time 256-bit CSPRNG QR token and visual 6-digit Short Authentication String (`XXX-XXX`) confirmation on Desktop.
- **Per-Request ECDSA P-256 Security & 3-Tier Scopes**: Desktop stores a persistent DPAPI-encrypted P-256 identity key and verifies every mobile REST and WebSocket call over `METHOD\nPATH\nTIMESTAMP_MS\nNONCE\nSHA256(BODY)` with `±45s` replay window, 90-second nonce cache, per-IP rate limiting, strict native Capacitor WebView CORS, and editable `monitor` / `operator` / `admin` scopes plus instant 1-click device revocation.
- **Remote Operations & Pocket CloudLab AI**: Includes a **1-Tap Public Tunnel Kill Switch**, Droplet power controls, VirtualBox snapshots, safe in-VM Ubuntu diagnostics (`vm_inspect`), live domain verification, and full **Pocket CloudLab AI** chat with rich Markdown and Approve/Decline tool action cards.
- **Secret-Blind by Construction & Optional Zero-Knowledge Relay**: Mobile clients never receive DPAPI vault secrets, AI API keys, Cloudflare/DNS tokens, or SSH private keys. Includes a self-hostable Cloudflare Workers + Durable Objects Hibernatable WebSockets relay (`relay/`) for 4G/5G remote access with zero router port forwarding.

## [1.3.0] — Hardened Native Tool-Calling AI Assistant & Windows Icon Fix

### Next-Generation Native Tool-Calling AI Assistant (34 Full-App Tools)
- **Full Platform Control from Chat**: Ask AI natively operates every CloudLab capability — Droplets, Domains, Cloudflare Zones/DNS/Tunnels, Porkbun/DigitalOcean/GoDaddy DNS APIs, Manual DNS guides, Nginx + Let's Encrypt Certbot SSL, Zero-Cloudflare tunnels (Tailscale Funnel, ngrok, Pinggy, SSH Relay, local custom domains), Full-Stack Deployments, UFW & Cloud Firewalls, Snapshots, VDI Volumes, SSH Keys, Learning Lab, and safe Ubuntu diagnostics.
- **Multi-Step Streaming Harness & Rich Markdown UI**: Live SSE/NDJSON streaming across Gemini, OpenAI, Anthropic, OpenRouter, Groq, Ollama, and OpenAI-Compatible endpoints with a Stop button, collapsible live tool traces, persistent SQLite threads, expandable wide reading mode, and formatted GFM Markdown tables, headings, callouts, and copyable code blocks.
- **Defense-in-Depth BYOK Security**: Windows DPAPI + `Zeroizing` RAM wiping, official provider host pinning, zero HTTP redirects, mandatory outbound secret & pattern redaction firewall, anti-spoofing verified parameter approval cards, secret-blind inline DPAPI Vault Cards, Local-Only privacy lock, Test Connection, and Revoke Key controls.

### Windows Taskbar & Installer Logo Fix
- Wired `{{installer_icon}}` for the NSIS installer & uninstaller, applied explicit high-DPI `WM_SETICON` runtime taskbar icon binding on startup, and added `SHChangeNotify` Windows Explorer icon-cache flushing on install and OTA upgrade.

## [1.2.0] — Railway UI Overhaul, TanStack Tables & Ctrl+K Command Palette

### Complete UI & Legibility Overhaul (shadcn/ui + TanStack Table + cmdk)
- **Railway Obsidian & Daylight Color System**: Redesigned dark (`#0f0f14` obsidian canvas, subtle dot-grid backdrop, `#15151c` surfaces, crisp `#7c3aed` / `#a78bfa` violet accents) and light themes engineered for WCAG AA/AAA readability across all 18 screens.
- **Full shadcn/ui Component Kit (Radix UI)**: Upgraded dialogs, row action dropdown menus, switches, progress meters, tabs, and tooltips with complete keyboard navigation.
- **TanStack Table v8 Data Tables**: Sortable, searchable, paginated resource tables across **Overview**, **Droplets**, **Domains**, and **Activity & Audit Log**.
- **Global `Ctrl+K` Command Palette (`cmdk`)**: Jump straight to any Droplet, launch an SSH Terminal, run quick actions, sync VMs, check OTA updates, toggle Ask AI, or switch themes from anywhere.
- **Official CloudLab Cloud Icon**: High-resolution multi-size Windows `.ico`, desktop window, taskbar, installer, and favicon icons matching the in-app CloudLab logo.
- **Support CloudLab (Settings)**: Added an optional donation card in Settings (`$5`–`$100` presets + custom amount adjuster).

## [1.1.0] — OTA Auto-Updates & Multi-Registrar Domains

### Over-the-Air (OTA) Automatic Updates & Changelog
- **Automatic GitHub Release Updates**: CloudLab checks `OtienoOdu/CloudLab` automatically on startup and every 6 hours via GitHub's direct CDN (`latest.json`) with zero API rate-limit issues.
- **Ed25519 Cryptographic Verification**: Every OTA installer is cryptographically verified against CloudLab's embedded Ed25519 public key before execution.
- **Background Auto-Download & Live Changelog**: Streams signed updates in the background with a header notification pill, live progress bar, full rendered Markdown changelog, active-task safety guard, and passive NSIS upgrade (`/P /UPDATE /R`) that preserves your CLI/MCP component choices while keeping running Ubuntu VMs & tunnels online.

### Multi-Registrar Domains & Zero-Cloudflare Tunnels
- **Use Domains from Any Registrar**: Attach domains bought from **Namecheap, GoDaddy, Porkbun, Hostinger, DigitalOcean DNS, AWS Route 53, Squarespace**, or any other registrar to CloudLab Droplets.
- **Native Multi-Registrar DNS APIs**: Full DNS record CRUD (`A`, `AAAA`, `CNAME`, `TXT`) for **Porkbun**, **DigitalOcean DNS**, and **GoDaddy** (DPAPI-encrypted credentials) alongside Cloudflare.
- **Registrar-Specific Manual DNS & NS-Switch Wizard**: Generates exact copyable DNS rows for every mapped hostname plus a 2-minute Cloudflare Nameserver delegation guide (keep domain billing at your original registrar).
- **Zero-Cloudflare Public Tunnels**: Run **Tailscale Funnel**, **ngrok** (custom CNAME or free HTTPS URL), **Pinggy** (zero-install SSH HTTPS), or a **Self-Hosted SSH Relay VPS** as persistent systemd services inside Ubuntu.
- **Local Custom Domains & Automated Let's Encrypt SSL**: Instant offline `.nip.io` / local-hosts Nginx virtual hosts, plus one-click validated **Nginx + Certbot (`certbot --nginx`)** HTTPS certificates for public IP / remote servers.
- **28 MCP Tools & Upgraded CLI**: Added `cloudlab_dns_provider_records`, `cloudlab_manual_dns_guide`, `cloudlab_provision_nginx_ssl`, and `cloudlab_setup_external_tunnel` plus matching `cloudlab-cli` commands.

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
