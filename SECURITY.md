# Security Policy

## Threat Model

CloudLab runs real Ubuntu Server LTS virtual machines on a developer's Windows workstation and can optionally expose staged web applications to the public internet via Cloudflare Tunnel. Our primary security boundaries are:

1. **Host Isolation**: Untrusted project source code, build scripts, Docker containers, and user terminal commands must **never** execute on the Windows host. All execution happens strictly inside the Ubuntu guest VM over SSH.
2. **Network Isolation (Public Staging)**: A compromised web application running inside a publicly exposed local VM must not be able to reach services running on the Windows host (`10.0.2.2`) or private devices on the user's local network.
3. **Credential Protection**: SSH private keys, project `.env` secrets, Git access tokens, and Cloudflare API tokens must be protected at rest, transmitted securely, and never leaked to logs, process lists, or UI state.
4. **Supply-Chain Integrity**: Downloaded VM images, runtimes, and binaries must be verified cryptographically before use.

---

## Implemented Security Controls (v1.0.0)

| Layer | Control |
|---|---|
| **Secret Storage** | All `.env` secrets and Cloudflare API tokens are encrypted at rest in SQLite using Windows **DPAPI** (`CryptProtectData`, `dpapi:v1:`), bound to the active Windows user profile. |
| **SSH Keys & Host Verification** | Managed Ed25519 private keys are stored with restricted Windows ACLs (using language-independent SIDs `*S-1-1-0` and `*S-1-5-18`) and never returned to the frontend. Global **SSH Host Key TOFU Pinning** rejects MITM host-key mismatches across all SSH exec, upload, and PTY terminal sessions. |
| **VM-to-Host Egress Firewall** | CloudLab installs a persistent `cloudlab-egress-isolation.service` (`iptables` + `DOCKER-USER`) blocking outbound traffic from the VM and Docker containers to the VirtualBox host gateway (`10.0.2.2`) and private host LAN subnets. |
| **NAT Port Binding** | All VirtualBox NAT port forwards bind exclusively to `127.0.0.1` with host port conflict checking. SSH is never exposed through Cloudflare Tunnel. |
| **Archive & Path Validation** | ZIP uploads reject path traversal (`..`), absolute paths, and symlink escapes (Zip-Slip protection). VirtualBox commands enforce strict `cloudlab-*` VM naming and never use shell string interpolation. |
| **Supply-Chain Verification** | Official Canonical Ubuntu cloud images are verified against upstream `SHA256SUMS`. `cloudflared` is pinned to exact release `2026.12.0` and verified with `sha256sum -c -` prior to installation. Node.js uses GPG-signed APT repositories instead of `curl | bash`. |
| **Process & Log Redaction** | Git authentication uses temporary `0700` `GIT_ASKPASS` helper scripts with cleanup traps instead of passing tokens in CLI arguments (`/proc/cmdline`). Activity logs and deployment errors automatically redact tokens, secrets, and private keys. |
| **Frontend Hardening** | Strict Tauri Content Security Policy (`default-src 'self'`), typed IPC commands (no arbitrary host shell command exposed), and `0` known npm vulnerabilities (`npm audit`). |

---

## Verifying Official Downloads

Every official release published on [GitHub Releases](https://github.com/OtienoOdu/CloudLab/releases) includes a `SHA256SUMS.txt` manifest:

```powershell
Get-FileHash .\CloudLab_1.0.0_x64-setup.exe -Algorithm SHA256
```

Verify that the computed hash matches `SHA256SUMS.txt` exactly before running the installer. When Authenticode-signed, you can also verify the digital signature with:

```powershell
Get-AuthenticodeSignature .\CloudLab_1.0.0_x64-setup.exe | Format-List Status, SignerCertificate, TimeStamperCertificate
```

---

## Reporting a Vulnerability

If you discover a security vulnerability in CloudLab:

1. **Do not** open a public GitHub issue containing exploit details.
2. Report the finding privately via **GitHub Security Advisories** on [OtienoOdu/CloudLab](https://github.com/OtienoOdu/CloudLab/security/advisories/new) (or contact the repository maintainer directly via GitHub).
3. Include:
   - CloudLab version (`Settings -> About` or `cloudlab-cli --help`)
   - Steps to reproduce or proof of concept
   - Potential security impact (host escape, credential exposure, privilege escalation, etc.)

We aim to acknowledge reports within 48 hours and publish coordinated fixes promptly.
