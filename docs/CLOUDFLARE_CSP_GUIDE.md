# Cloudflare Tunnel & Strict Content-Security-Policy (CSP) Guide

When exposing a web application through **Cloudflare Tunnel** on a proxied Cloudflare domain, you may occasionally see a browser DevTools console error similar to:

```text
Loading the script 'https://static.cloudflareinsights.com/beacon.min.js/...'
violates the following Content Security Policy directive: "script-src 'self' ...".
The action has been blocked.
```

## Why This Happens

Cloudflare's **Web Analytics / Real User Monitoring (RUM)** feature can automatically inject a lightweight analytics script (`https://static.cloudflareinsights.com/beacon.min.js`) into HTML responses served through Cloudflare's proxy.

If your application (or its Nginx configuration) sets a strict `Content-Security-Policy` header that does **not** include `https://static.cloudflareinsights.com` in `script-src` (and `https://cloudflareinsights.com` in `connect-src`), the browser blocks the injected beacon script and logs a CSP error in DevTools.

CloudLab's built-in **Cloudflare Edge Compatibility Check** (`cloudlab_domain_verify` and `cloudlab_cloudflare_optimize_csp` in MCP / **Domains & Tunnel** in the UI) automatically inspects your live domain headers, flags this condition, and can disable conflicting Cloudflare Rocket Loader / Email Obfuscation injections with one click.

---

## Three Ways to Resolve It

### Option 1 — Disable Cloudflare Automatic RUM Injection (Recommended for Staging)
If you do not need Cloudflare Web Analytics on your staging subdomain:
1. Open the **Cloudflare Dashboard** for your zone.
2. Go to **Analytics & Logs -> Web Analytics** -> **Manage site**.
3. Turn off **Automatic setup** for your staging hostname (or disable Web Analytics on the zone).
4. Hard-refresh your staging site (`Ctrl + Shift + R`).

### Option 2 — Allowlist Cloudflare Insights in Your App's CSP
If you want to keep Cloudflare Web Analytics enabled alongside strict CSP:
Update your application's `Content-Security-Policy` header (in Next.js, Helmet, FastAPI, Django, or Nginx):
- Add `https://static.cloudflareinsights.com` to **`script-src`** (and **`script-src-elem`** if explicitly set).
- Add `https://cloudflareinsights.com` to **`connect-src`**.

Example:
```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://static.cloudflareinsights.com; connect-src 'self' https://cloudflareinsights.com;
```

### Option 3 — Add an Nginx `sub_filter` or Header Rule for Staging Only
If you want to keep your production app code untouched while staging locally inside CloudLab, adjust the CSP header specifically inside your Droplet's Nginx server block in **CloudLab -> Projects -> Networking / Nginx** (and click **Validate & Reload** so `nginx -t` verifies it safely).
