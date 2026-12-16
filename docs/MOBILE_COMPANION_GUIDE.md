# CloudLab Mobile Companion Guide (Android & iOS)

Monitor and control your **CloudLab Desktop** workstation and local Ubuntu Droplets securely from your phone — with zero passwords, zero static tokens, and per-request **ECDSA P-256** cryptography.

## 1. Install on Android

Download and install the signed Android APK directly from this repository or GitHub Releases:

- **Direct APK**: [`mobile/CloudLab-Companion-v1.4.2-android.apk`](../mobile/CloudLab-Companion-v1.4.2-android.apk) (`SHA-256: 86ddc9b0adc0b36163e64481039c9d9ee6dbab50487d19983622916044ec5adb`)
- **GitHub Releases**: https://github.com/OtienoOdu/CloudLab/releases/latest
- **Or install via ADB**:
  ```powershell
  adb install mobile/CloudLab-Companion-v1.4.2-android.apk
  ```

> **iOS Users**: You can either open your Desktop's Mobile Bridge URL in Safari and tap **Share -> Add to Home Screen** (embedded PWA), or build the native Xcode project in [`mobile-app/ios`](../mobile-app/ios) on macOS (`cd mobile-app && npm install && npm run ios:sync && cd ios/App && pod install && npx cap open ios`).

## 2. Pair Your Phone (QR + 6-Digit SAS)

1. Open **CloudLab Desktop v1.4.0+** -> **Settings** -> **Mobile Companion (Remote Access)**.
2. Toggle **Enable Remote Companion Bridge** ON (OFF by default).
3. Choose the permission scope for your phone:
   - **Monitor** — Read-only fleet status, host metrics, domains, and logs.
   - **Operator** *(Recommended)* — Monitor + Droplet start/stop/reboot, VirtualBox snapshots, **1-Tap Tunnel Kill Switch**, live domain verification, service restarts, and safe Ubuntu `vm_inspect` diagnostics.
   - **Admin** — Operator + project deployments, UFW firewall edits, and CloudLab AI tool approvals.
4. Click **Generate Pairing QR** (valid for 120 seconds).
5. Open **CloudLab** on your phone, tap **Scan Desktop QR Code**, point your camera at the Desktop QR, verify the matching **6-digit SAS code (`XXX-XXX`)** on both screens, and click **Approve Device** on Desktop.

## 3. Remote Access Options (Wi-Fi, Tailscale, Cloudflare Tunnel, or 4G/5G Relay)

- **Same Wi-Fi (LAN Direct)**: Works out of the box using your PC's detected `http://192.168.x.x:9443` address.
- **Tailscale Private Mesh**: Automatically detected if Tailscale is running on your Windows PC and phone (`http://100.x.y.z:9443`) — works encrypted over 4G/5G anywhere.
- **Custom Cloudflare Tunnel HTTPS**: Point a private hostname to `http://127.0.0.1:9443` and paste it into **Custom Public HTTPS URL** in Desktop Settings.
- **Zero-Knowledge Cloudflare Workers Relay**: Deploy [`relay/`](../relay/README.md) to your own Cloudflare account in 1 command (`cd relay && npm install && npx wrangler deploy`) and paste the `wss://...` URL into Desktop Settings for 4G/5G remote access with zero open router ports.

## 4. Security Architecture

- **Zero Passwords**: Every HTTP request and WebSocket connection is signed with your phone's ECDSA P-256 private key over `METHOD\nPATH\nTIMESTAMP_MS\nNONCE\nSHA256(BODY)` with a `±45s` clock skew guard and 90-second anti-replay nonce cache.
- **Secret-Blind**: Desktop DPAPI vault secrets, AI API keys, Cloudflare/DNS tokens, and SSH private keys are never transmitted to mobile clients.
- **1-Click Revocation**: Revoke any paired phone or downgrade its permissions instantaneously from **CloudLab Desktop -> Settings -> Mobile Companion**.
