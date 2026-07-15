# INCY Routing Profile for Iran

**فارسی:** [README.md](README.md)

<p align="center">
  <a href="https://mrchatam.github.io/incy-iran-routing/install.html" style="display:inline-block;background-color:#0066FF;color:#ffffff;padding:12px 24px;border-radius:6px;text-decoration:none;font-weight:bold;font-family:system-ui,sans-serif;margin:6px;">Open in INCY</a>
  <a href="https://mrchatam.github.io/incy-iran-routing/install-onetime.html" style="display:inline-block;background-color:#555555;color:#ffffff;padding:12px 24px;border-radius:6px;text-decoration:none;font-weight:bold;font-family:system-ui,sans-serif;margin:6px;">Install one-time</a>
</p>

<p align="center"><sub>Tap the blue button on a device with <a href="https://incy.cc">INCY</a> installed.</sub></p>

---

A routing profile for [INCY VPN](https://incy.cc) clients, optimized for users in Iran. It routes Iranian traffic directly, sends everything else through the VPN proxy, and blocks ads, malware, phishing, and cryptominers.

## What this profile does

| Setting | Value |
|---------|-------|
| **Mode** | Global proxy — all non-Iran traffic goes through VPN |
| **DNS (remote)** | DoH via Cloudflare (`1.1.1.1`) |
| **DNS (domestic)** | DoU via Google (`8.8.8.8`) |
| **Geo rules** | [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules) |
| **Direct (bypass VPN)** | Iranian sites & IPs, private networks, Iranian CDNs (Arvan, Derak, IranServer, ParsPack) |
| **Blocked** | Ads, malware, phishing, cryptominers |
| **Route order** | block → proxy → direct |

## How to use in INCY

1. Install [INCY](https://incy.cc) on your device (iOS, Android, or Desktop).
2. Add a VPN subscription in INCY first — this profile only sets **routing rules**, not servers.
3. Click **Open in INCY** above — a redirect page opens, then launches INCY.
4. Confirm the import when INCY asks.
5. Profile **IR** is added and activated.
6. In INCY go to **Routing** — **IR** should be the active profile.

**If the button does nothing:**

| Platform | What to try |
|----------|-------------|
| **iPhone / iPad** | Open this README in **Safari** (not the GitHub app), then tap the button. |
| **Android** | Open in **Chrome** and tap the button. |
| **Windows / macOS / Linux** | Click the button — the OS should open INCY. |
| **Any device** | Copy the link below and paste into your browser, or scan a QR code. |

> GitHub blocks direct `incy://` links in README buttons. The buttons use HTTPS redirect pages in [`docs/`](docs/).

## Install with one tap

**Recommended — auto-update from this repo:**

```
incy://autorouting/onadd/https://raw.githubusercontent.com/mrchatam/incy-iran-routing/main/profile.json
```

**One-time import (no auto-updates):**

```
incy://routing/onadd/eyJpZCI6IjFiOTRjYjlhLTlkMjMtNDc2YS04NTRhLWFhYWNmOTYxYjVjNSIsIk5hbWUiOiJJUiIsImRlc2NyaXB0aW9uIjoiQ3VzdG9tIHJvdXRpbmcgcHJvZmlsZSBmb3IgSXJhbiIsInR5cGUiOiJDVVNUT00iLCJHbG9iYWxQcm94eSI6dHJ1ZSwiUmVtb3RlRE5TVHlwZSI6IkRvSCIsIlJlbW90ZUROU0RvbWFpbiI6Imh0dHBzOi8vY2xvdWRmbGFyZS1kbnMuY29tL2Rucy1xdWVyeSIsIlJlbW90ZUROU0lQIjoiMS4xLjEuMSIsIkRvbWVzdGljRE5TVHlwZSI6IkRvVSIsIkRvbWVzdGljRE5TRG9tYWluIjoiIiwiRG9tZXN0aWNETlNJUCI6IjguOC44LjgiLCJGYWtlRE5TIjpmYWxzZSwiRG5zSG9zdHMiOnsiY2xvdWRmbGFyZS1kbnMuY29tIjoiMS4xLjEuMSIsImRucy5nb29nbGUiOiI4LjguOC44In0sIlJlbW90ZURucyI6Imh0dHBzOi8vMS4xLjEuMS9kbnMtcXVlcnkiLCJEb21lc3RpY0RucyI6IjguOC44LjgiLCJHZW9pcHVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2VvaXAuZGF0IiwiR2Vvc2l0ZXVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2Vvc2l0ZS5kYXQiLCJMYXN0VXBkYXRlZCI6bnVsbCwiR2VvaXBIYXNoIjpudWxsLCJHZW9zaXRlSGFzaCI6bnVsbCwiRGlyZWN0U2l0ZXMiOlsiZ2Vvc2l0ZTpjYXRlZ29yeS1pciJdLCJQcm94eVNpdGVzIjpbXSwiQmxvY2tTaXRlcyI6WyJnZW9zaXRlOmNhdGVnb3J5LWFkcy1hbGwiLCJnZW9zaXRlOm1hbHdhcmUiLCJnZW9zaXRlOnBoaXNoaW5nIiwiZ2Vvc2l0ZTpjcnlwdG9taW5lcnMiXSwiRGlyZWN0SXAiOlsiZ2VvaXA6aXIiLCJnZW9pcDpwcml2YXRlIiwiZ2VvaXA6YXJ2YW5jbG91ZCIsImdlb2lwOmRlcmFrY2xvdWQiLCJnZW9pcDppcmFuc2VydmVyIiwiZ2VvaXA6cGFyc3BhY2siXSwiUHJveHlJcCI6W10sIkJsb2NrSXAiOlsiZ2VvaXA6cGhpc2hpbmciLCJnZW9pcDptYWx3YXJlIl0sIkRvbWFpblN0cmF0ZWd5IjoiSVBJZk5vbk1hdGNoIiwiUm91dGVPcmRlciI6ImJvbG9jay1wcm94eS1kaXJlY3QiLCJVc2VDaHVua0ZpbGVzIjpmYWxzZSwiYnlwYXNzUHJpdmF0ZUlQcyI6dHJ1ZSwiYnlwYXNzTG9jYWxETlMiOmZhbHNlLCJpc0RlZmF1bHQiOmZhbHNlLCJpc0VkaXRhYmxlIjp0cnVlLCJzb3J0T3JkZXIiOjEwMCwiY3JlYXRlZEF0IjoxNzg0MDg0OTU1OTE2LCJ1cGRhdGVkQXQiOjE3ODQwODUzMTc0MzgsInNvdXJjZVVSTCI6bnVsbCwidXBkYXRlSW50ZXJ2YWwiOjg2NDAwLCJzb3VyY2VMYXN0VXBkYXRlZCI6bnVsbH0=
```

> `onadd` adds and activates immediately. Use `routing/add` to import without activating.

## Files

| File | Description |
|------|-------------|
| [`profile.json`](profile.json) | Full routing profile |
| [`docs/install.html`](docs/install.html) | Redirect page — auto-update install |
| [`docs/install-onetime.html`](docs/install-onetime.html) | Redirect page — one-time install |

## How to create your own deeplink

Based on the [INCY deep links documentation](https://incy.gitbook.io/docs/docs-en/deep-links.en):

1. **From a URL (recommended for GitHub repos):**
   ```
   incy://autorouting/onadd/https://YOUR-RAW-JSON-URL
   incy://routing/onadd/https://YOUR-RAW-JSON-URL
   ```

2. **From embedded JSON (base64):**
   ```bash
   cat profile.json | jq -c . | base64 -w0
   ```

3. **Query parameter (Android / iOS):**
   ```
   incy://routing/onadd?data=BASE64_HERE
   ```

## Requirements

- INCY client (iOS / Android / Desktop)
- A VPN subscription configured in INCY (this profile only handles routing)

---

## License

Use and modify freely. Geo rule lists by [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules).
