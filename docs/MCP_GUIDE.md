# CloudLab MCP Server & Headless CLI Guide

CloudLab ships with two native automation binaries installed alongside the desktop application (selectable in the Windows installer's **Choose Components** step):

1. **`cloudlab-mcp.exe`** — Standard **Model Context Protocol (MCP)** stdio server exposing **28 typed tools** to any MCP-compatible AI agent (**Antigravity**, **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, **Cline**, **VS Code Copilot MCP**, etc.).
2. **`cloudlab-cli.exe`** — Deterministic JSON **Headless CLI** for PowerShell scripts, CI/CD jobs, and terminal-capable agents.

Both binaries share the exact same live SQLite database and Windows DPAPI secret vault as **CloudLab Desktop** (`%LOCALAPPDATA%\CloudLab\cloudlab.db`), so every Droplet, project, secret, deployment, and Cloudflare Tunnel created by an AI agent appears immediately in the CloudLab UI.

---

## Default Binary Paths (Windows)

```text
%LOCALAPPDATA%\CloudLab\cloudlab-mcp.exe
%LOCALAPPDATA%\CloudLab\cloudlab-cli.exe
```

If you left **Add CloudLab install folder to your Windows User PATH** checked during installation, you can simply invoke `cloudlab-mcp` and `cloudlab-cli` directly without full paths.

---

## Connecting AI Agents (MCP Configuration)

### Antigravity / Claude Desktop / Cursor / Windsurf / Cline

Add the following entry to your agent's MCP configuration file (`mcp_config.json`, `claude_desktop_config.json`, `.cursor/mcp.json`, or Windsurf/Cline MCP settings):

```json
{
  "mcpServers": {
    "cloudlab": {
      "command": "cloudlab-mcp.exe",
      "args": []
    }
  }
}
```

> If CloudLab is not on your `PATH`, replace `"cloudlab-mcp.exe"` with the full path shown in **CloudLab -> Help & MCP** (for example: `"C:\\Users\\<YourUsername>\\AppData\\Local\\CloudLab\\cloudlab-mcp.exe"`).

### Claude Code (CLI)

```powershell
claude mcp add cloudlab -- cloudlab-mcp.exe
```

---

## Complete MCP Tool Reference (28 Tools)

### Host, Droplet Lifecycle & Security
| Tool | Description |
|---|---|
| `cloudlab_host_diagnostics` | Inspect host CPU, RAM, free disk space, VirtualBox status, and cached Ubuntu images. |
| `cloudlab_droplet_list` | List all CloudLab Ubuntu Droplets with status, specs, SSH/HTTP ports, and VirtualBox names. |
| `cloudlab_droplet_create` | Create and provision a hardened Ubuntu 24.04 / 22.04 LTS Droplet and optionally wait until SSH is ready. |
| `cloudlab_droplet_power` | Start, stop, or reboot an existing CloudLab Ubuntu Droplet. |
| `cloudlab_droplet_snapshot` | Take a real VirtualBox snapshot of a Droplet before risky deployments or upgrades. |
| `cloudlab_vm_exec` | Execute a Linux shell command strictly inside a running Ubuntu VM over verified SSH (secrets auto-redacted). |
| `cloudlab_harden_vm` | Apply UFW inbound firewall, persistent Host/Private-LAN `iptables` egress isolation (`10.0.2.2` & RFC1918), public DNS, and Docker log limits. |
| `cloudlab_provision_swapfile` | Provision a persistent Linux swapfile (`/swapfile`) inside Ubuntu to prevent OOM kills during heavy builds. |
| `cloudlab_test_reboot_recovery` | Reboot the VirtualBox VM and verify SSH, Docker/systemd services, and HTTP origin recover automatically. |
| `cloudlab_do_preflight` | Run the DigitalOcean Droplet Readiness audit (swapfile, RAM, disk, Docker boot persistence, UFW, egress isolation, DB isolation, tunnel). |

### Projects, Secrets & Full-Stack Deployment
| Tool | Description |
|---|---|
| `cloudlab_project_list` | List all imported full-stack projects and their detected services. |
| `cloudlab_project_import` | Import a Windows folder, ZIP archive, or Git repository with Compose-first detection. |
| `cloudlab_project_configure` | Update `composeFile`, `envFileName`, `proxyMode`, `targetDropletId`, `exclusions`, or `buildTimeoutSecs`. |
| `cloudlab_project_load_env_file` | Load a `.env*` file from the project folder directly into CloudLab's DPAPI-encrypted vault (never exposes secret values to the LLM). |
| `cloudlab_project_set_env_var` | Set or override a single environment variable without wiping other keys. |
| `cloudlab_prebuild_doctor` | Instant pre-build diagnostics (checks missing Compose env placeholders, host bind-mounts, React 19 `npm ci` peer conflicts). |
| `cloudlab_project_deploy` | Incrementally sync changed files over SSH, write protected `.env`, run a detached `systemd-run` Docker/native build, and verify live HTTP health. |
| `cloudlab_stage_app` | One-shot full-stack staging pipeline: creates/reuses a Droplet, provisions swap, hardens VM, imports project, loads `.env`, runs Pre-Build Doctor, deploys, and audits Pre-Flight. |
| `cloudlab_export_digitalocean_script` | Generate a secret-free `deploy-digitalocean.sh` production bootstrap script for a verified project. |

### Domains, Cloudflare Tunnel & Edge Diagnostics
| Tool | Description |
|---|---|
| `cloudlab_cloudflare_zones` | List Cloudflare DNS zones accessible with the configured scoped API token. |
| `cloudlab_cloudflare_setup_tunnel` | Create a Cloudflare Tunnel, configure DNS CNAME records, and install pinned `cloudflared` (`2026.12.0`, SHA-256 verified) with `chmod 600 --token-file`. |
| `cloudlab_tunnel_toggle` | Pause or resume public Cloudflare Tunnel exposure on a Droplet (1-click Public Access Kill Switch). |
| `cloudlab_cloudflare_optimize_csp` | Disable Cloudflare Rocket Loader and Email Obfuscation on a zone to prevent edge injections colliding with strict CSP headers. |
| `cloudlab_domain_verify` | Run live DNS (`1.1.1.1` DoH + NS check), proxy-aware origin, `cloudflared`, public HTTPS, and Cloudflare Edge/CSP compatibility checks. |
| `cloudlab_dns_provider_records` | List, upsert, or delete live DNS records on non-Cloudflare registrars (`porkbun`, `digitalocean`, `godaddy`). |
| `cloudlab_manual_dns_guide` | Generate registrar-specific copyable DNS records and NS-switch guides for Namecheap, GoDaddy, Porkbun, Hostinger, Route 53, Squarespace, or Generic registrars. |
| `cloudlab_provision_nginx_ssl` | Provision validated Nginx virtual hosts inside Ubuntu for any domain with optional auto-renewing Let's Encrypt HTTPS (`certbot --nginx`). |
| `cloudlab_setup_external_tunnel` | Expose a local Droplet without Cloudflare using `local_domain` (`.nip.io`/Nginx), `tailscale_funnel`, `ngrok`, `pinggy`, or `custom_relay` (SSH reverse tunnel). |

---

## Example Agent Prompt

Paste this prompt into any MCP-connected AI agent to stage your own application end-to-end:

```text
Using the cloudlab MCP server:
1. Check cloudlab_host_diagnostics to verify RAM, disk space, and VirtualBox.
2. Call cloudlab_stage_app with dropletName="my-app-staging", projectName="my-app",
   projectPath="C:\Projects\my-app", envFilePath="C:\Projects\my-app\.env.production",
   vcpus=2, ramMb=4096, diskGb=40, swapGb=2.
3. Call cloudlab_cloudflare_zones and cloudlab_cloudflare_setup_tunnel to map
   "staging.example.com" to port 80 on "my-app-staging".
4. Call cloudlab_domain_verify on "staging.example.com" (and cloudlab_cloudflare_optimize_csp
   if any Cloudflare Edge/CSP warnings are flagged).
5. Run cloudlab_do_preflight on "my-app-staging" and report readiness.
```

---

## Headless CLI Quick Reference (`cloudlab-cli`)

Run `cloudlab-cli --help` for the full list of subcommands and flags. Every command emits structured JSON to `stdout`:

```powershell
cloudlab-cli diagnostics
cloudlab-cli droplet list
cloudlab-cli droplet create app-stage --vcpus 2 --ram 4096 --disk 40 --docker --wait
cloudlab-cli harden app-stage
cloudlab-cli project import my-app "C:\Projects\my-app" --droplet app-stage
cloudlab-cli project load-env my-app "C:\Projects\my-app\.env.production" --env production
cloudlab-cli project doctor my-app
cloudlab-cli project deploy my-app app-stage --wait
cloudlab-cli tunnel pause app-stage
cloudlab-cli tunnel resume app-stage
cloudlab-cli domain verify staging.example.com --droplet app-stage
cloudlab-cli preflight app-stage
```
