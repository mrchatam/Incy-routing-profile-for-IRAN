# INCY Routing Profile for Iran / پروفایل مسیریابی INCY برای ایران

[English](#english) | [فارسی](#فارسی)

[![Open in INCY](https://img.shields.io/badge/Open_in-INCY-0066FF?style=for-the-badge)](https://mrchatam.github.io/Incy-routing-profile-for-IRAN/install.html)
[![Install (one-time)](https://img.shields.io/badge/Install-One--time-555?style=for-the-badge)](https://mrchatam.github.io/Incy-routing-profile-for-IRAN/install-onetime.html)

> **Tap the blue button** on a phone/tablet/PC with [INCY](https://incy.cc) installed. GitHub blocks direct `incy://` links on badges, so buttons open a small redirect page first.

---

## English

A routing profile for [INCY VPN](https://incy.cc) clients, optimized for users in Iran. It routes Iranian traffic directly, sends everything else through the VPN proxy, and blocks ads, malware, phishing, and cryptominers.

### What this profile does

| Setting | Value |
|---------|-------|
| **Mode** | Global proxy — all non-Iran traffic goes through VPN |
| **DNS (remote)** | DoH via Cloudflare (`1.1.1.1`) |
| **DNS (domestic)** | DoU via Google (`8.8.8.8`) |
| **Geo rules** | [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules) |
| **Direct (bypass VPN)** | Iranian sites & IPs, private networks, Iranian CDNs (Arvan, Derak, IranServer, ParsPack) |
| **Blocked** | Ads, malware, phishing, cryptominers |
| **Route order** | block → proxy → direct |

### How to use in INCY

1. Install [INCY](https://incy.cc) on your device (iOS, Android, or Desktop).
2. Add a VPN subscription in INCY first — this profile only sets **routing rules**, not servers.
3. Click **Open in INCY** at the top of this page — it opens a redirect page, then launches INCY.
4. INCY opens and asks to import the routing profile — confirm.
5. The profile **IR** is added and activated (`onadd` = add + turn on).
6. In INCY go to **Routing** — you should see **IR** as the active profile.

**If the button does nothing:**

| Platform | What to try |
|----------|-------------|
| **iPhone / iPad** | Open this README in **Safari** (not the GitHub app), then tap the button. Or copy the link below and paste into Safari's address bar. |
| **Android** | Open in **Chrome**, tap the button. Or long-press → copy link → paste in Chrome. |
| **Windows / macOS / Linux** | Click the button in your browser — OS should ask to open INCY. If not, copy the `incy://…` link and paste into your browser address bar. |
| **Any device** | Generate a QR code from the link below and scan it with INCY. |

> **Why a redirect page?** GitHub strips custom `incy://` links from README buttons (so they only opened the badge image). The redirect pages in [`docs/`](docs/) forward to INCY over HTTPS. Enable **GitHub Pages** once: repo **Settings → Pages → Build from branch `main` / folder `/docs`**.

> **Why `incy://`?** INCY registers this URL scheme on iOS, Android, and Desktop. The redirect page sends you there automatically.

### Install with one tap

Copy one of the links below and open it on a device with INCY installed (tap the link, paste in browser, or scan as QR).

**Recommended — auto-update from this repo:**

```
incy://autorouting/onadd/https://raw.githubusercontent.com/mrchatam/Incy-routing-profile-for-IRAN/main/profile.json
```

**One-time import (embedded profile, no auto-updates):**

```
incy://routing/onadd/eyJpZCI6IjFiOTRjYjlhLTlkMjMtNDc2YS04NTRhLWFhYWNmOTYxYjVjNSIsIk5hbWUiOiJJUiIsImRlc2NyaXB0aW9uIjoiQ3VzdG9tIHJvdXRpbmcgcHJvZmlsZSBmb3IgSXJhbiIsInR5cGUiOiJDVVNUT00iLCJHbG9iYWxQcm94eSI6dHJ1ZSwiUmVtb3RlRE5TVHlwZSI6IkRvSCIsIlJlbW90ZUROU0RvbWFpbiI6Imh0dHBzOi8vY2xvdWRmbGFyZS1kbnMuY29tL2Rucy1xdWVyeSIsIlJlbW90ZUROU0lQIjoiMS4xLjEuMSIsIkRvbWVzdGljRE5TVHlwZSI6IkRvVSIsIkRvbWVzdGljRE5TRG9tYWluIjoiIiwiRG9tZXN0aWNETlNJUCI6IjguOC44LjgiLCJGYWtlRE5TIjpmYWxzZSwiRG5zSG9zdHMiOnsiY2xvdWRmbGFyZS1kbnMuY29tIjoiMS4xLjEuMSIsImRucy5nb29nbGUiOiI4LjguOC44In0sIlJlbW90ZURucyI6Imh0dHBzOi8vMS4xLjEuMS9kbnMtcXVlcnkiLCJEb21lc3RpY0RucyI6IjguOC44LjgiLCJHZW9pcHVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2VvaXAuZGF0IiwiR2Vvc2l0ZXVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2Vvc2l0ZS5kYXQiLCJMYXN0VXBkYXRlZCI6bnVsbCwiR2VvaXBIYXNoIjpudWxsLCJHZW9zaXRlSGFzaCI6bnVsbCwiRGlyZWN0U2l0ZXMiOlsiZ2Vvc2l0ZTpjYXRlZ29yeS1pciJdLCJQcm94eVNpdGVzIjpbXSwiQmxvY2tTaXRlcyI6WyJnZW9zaXRlOmNhdGVnb3J5LWFkcy1hbGwiLCJnZW9zaXRlOm1hbHdhcmUiLCJnZW9zaXRlOnBoaXNoaW5nIiwiZ2Vvc2l0ZTpjcnlwdG9taW5lcnMiXSwiRGlyZWN0SXAiOlsiZ2VvaXA6aXIiLCJnZW9pcDpwcml2YXRlIiwiZ2VvaXA6YXJ2YW5jbG91ZCIsImdlb2lwOmRlcmFrY2xvdWQiLCJnZW9pcDppcmFuc2VydmVyIiwiZ2VvaXA6cGFyc3BhY2siXSwiUHJveHlJcCI6W10sIkJsb2NrSXAiOlsiZ2VvaXA6cGhpc2hpbmciLCJnZW9pcDptYWx3YXJlIl0sIkRvbWFpblN0cmF0ZWd5IjoiSVBJZk5vbk1hdGNoIiwiUm91dGVPcmRlciI6ImJsb2NrLXByb3h5LWRpcmVjdCIsIlVzZUNodW5rRmlsZXMiOmZhbHNlLCJieXBhc3NQcml2YXRlSVBzIjp0cnVlLCJieXBhc3NMb2NhbEROUyI6ZmFsc2UsImlzRGVmYXVsdCI6ZmFsc2UsImlzRWRpdGFibGUiOnRydWUsInNvcnRPcmRlciI6MTAwLCJjcmVhdGVkQXQiOjE3ODQwODQ5NTU5MTYsInVwZGF0ZWRBdCI6MTc4NDA4NTMxNzQzOCwic291cmNlVVJMIjpudWxsLCJ1cGRhdGVJbnRlcnZhbCI6ODY0MDAsInNvdXJjZUxhc3RVcGRhdGVkIjpudWxsfQ==
```

> `onadd` adds the profile and activates it immediately. Use `routing/add` instead of `routing/onadd` if you only want to import without activating.

### Files

| File | Description |
|------|-------------|
| [`profile.json`](profile.json) | Full routing profile (edit this and push to update the auto-routing link) |

### How to create your own deeplink

Based on the [INCY deep links documentation](https://incy.gitbook.io/docs/docs-en/deep-links.en):

1. **From a URL (recommended for GitHub repos):**
   ```
   incy://autorouting/onadd/https://YOUR-RAW-JSON-URL
   incy://routing/onadd/https://YOUR-RAW-JSON-URL
   ```
   - `autorouting/` — downloads the profile and sets up automatic updates
   - `routing/` — one-time import, no auto-updates

2. **From embedded JSON (base64):**
   ```bash
   # Compact JSON → base64
   cat profile.json | jq -c . | base64 -w0
   ```
   Then append the result:
   ```
   incy://routing/onadd/BASE64_HERE
   incy://routing/add/BASE64_HERE
   ```

3. **Query parameter (Android / iOS compatibility):**
   ```
   incy://routing/onadd?data=BASE64_HERE
   ```

### Requirements

- INCY client (iOS / Android / Desktop)
- A VPN subscription configured in INCY (this profile only handles routing, not server configs)

---

## فارسی

پروفایل مسیریابی برای کلاینت [INCY VPN](https://incy.cc)، بهینه‌شده برای کاربران ایران. ترافیک داخلی مستقیم عبور می‌کند، بقیه از VPN پروکسی می‌شود، و تبلیغات، بدافزار، فیشینگ و ماینر مسدود می‌شوند.

### این پروفایل چه کاری انجام می‌دهد

| تنظیم | مقدار |
|-------|-------|
| **حالت** | پروکسی سراسری — همه ترافیک غیرایرانی از VPN عبور می‌کند |
| **DNS (خارج)** | DoH از Cloudflare (`1.1.1.1`) |
| **DNS (داخلی)** | DoU از Google (`8.8.8.8`) |
| **قوانین Geo** | [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules) |
| **مستقیم (بدون VPN)** | سایت‌ها و IPهای ایران، شبکه خصوصی، CDNهای ایرانی (آروان، دِرَک، ایران‌سرور، پارس‌پک) |
| **مسدود** | تبلیغات، بدافزار، فیشینگ، ماینر |
| **ترتیب مسیریابی** | block → proxy → direct |

[![باز کردن در INCY](https://img.shields.io/badge/باز_کردن_در-INCY-0066FF?style=for-the-badge)](https://mrchatam.github.io/Incy-routing-profile-for-IRAN/install.html)

### نحوه استفاده در INCY

1. [INCY](https://incy.cc) را روی دستگاه نصب کنید (iOS، Android یا Desktop).
2. اول یک اشتراک VPN در INCY اضافه کنید — این پروفایل فقط **قوانین مسیریابی** را تنظیم می‌کند، نه سرورها.
3. دکمه **باز کردن در INCY** بالا را بزنید (یا لینک‌های پایین).
4. INCY باز می‌شود و import را می‌پرسد — تأیید کنید.
5. پروفایل **IR** اضافه و فعال می‌شود.
6. در INCY بروید به **Routing** — پروفایل **IR** باید فعال باشد.

**اگر دکمه کار نکرد:** در iOS از Safari استفاده کنید (نه اپ GitHub). در Android از Chrome. لینک را کپی و در نوار آدرس مرورگر paste کنید، یا QR از لینک بسازید و با INCY اسکن کنید.

### نصب با یک کلیک

یکی از لینک‌های زیر را کپی کنید و روی دستگاهی که INCY نصب است باز کنید (روی لینک بزنید، در مرورگر paste کنید، یا QR بسازید).

**پیشنهادی — به‌روزرسانی خودکار از این مخزن:**

```
incy://autorouting/onadd/https://raw.githubusercontent.com/mrchatam/Incy-routing-profile-for-IRAN/main/profile.json
```

**وارد کردن یک‌بار (پروفایل داخل لینک، بدون به‌روزرسانی خودکار):**

```
incy://routing/onadd/eyJpZCI6IjFiOTRjYjlhLTlkMjMtNDc2YS04NTRhLWFhYWNmOTYxYjVjNSIsIk5hbWUiOiJJUiIsImRlc2NyaXB0aW9uIjoiQ3VzdG9tIHJvdXRpbmcgcHJvZmlsZSBmb3IgSXJhbiIsInR5cGUiOiJDVVNUT00iLCJHbG9iYWxQcm94eSI6dHJ1ZSwiUmVtb3RlRE5TVHlwZSI6IkRvSCIsIlJlbW90ZUROU0RvbWFpbiI6Imh0dHBzOi8vY2xvdWRmbGFyZS1kbnMuY29tL2Rucy1xdWVyeSIsIlJlbW90ZUROU0lQIjoiMS4xLjEuMSIsIkRvbWVzdGljRE5TVHlwZSI6IkRvVSIsIkRvbWVzdGljRE5TRG9tYWluIjoiIiwiRG9tZXN0aWNETlNJUCI6IjguOC44LjgiLCJGYWtlRE5TIjpmYWxzZSwiRG5zSG9zdHMiOnsiY2xvdWRmbGFyZS1kbnMuY29tIjoiMS4xLjEuMSIsImRucy5nb29nbGUiOiI4LjguOC44In0sIlJlbW90ZURucyI6Imh0dHBzOi8vMS4xLjEuMS9kbnMtcXVlcnkiLCJEb21lc3RpY0RucyI6IjguOC44LjgiLCJHZW9pcHVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2VvaXAuZGF0IiwiR2Vvc2l0ZXVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2Vvc2l0ZS5kYXQiLCJMYXN0VXBkYXRlZCI6bnVsbCwiR2VvaXBIYXNoIjpudWxsLCJHZW9zaXRlSGFzaCI6bnVsbCwiRGlyZWN0U2l0ZXMiOlsiZ2Vvc2l0ZTpjYXRlZ29yeS1pciJdLCJQcm94eVNpdGVzIjpbXSwiQmxvY2tTaXRlcyI6WyJnZW9zaXRlOmNhdGVnb3J5LWFkcy1hbGwiLCJnZW9zaXRlOm1hbHdhcmUiLCJnZW9zaXRlOnBoaXNoaW5nIiwiZ2Vvc2l0ZTpjcnlwdG9taW5lcnMiXSwiRGlyZWN0SXAiOlsiZ2VvaXA6aXIiLCJnZW9pcDpwcml2YXRlIiwiZ2VvaXA6YXJ2YW5jbG91ZCIsImdlb2lwOmRlcmFrY2xvdWQiLCJnZW9pcDppcmFuc2VydmVyIiwiZ2VvaXA6cGFyc3BhY2siXSwiUHJveHlJcCI6W10sIkJsb2NrSXAiOlsiZ2VvaXA6cGhpc2hpbmciLCJnZW9pcDptYWx3YXJlIl0sIkRvbWFpblN0cmF0ZWd5IjoiSVBJZk5vbk1hdGNoIiwiUm91dGVPcmRlciI6ImJsb2NrLXByb3h5LWRpcmVjdCIsIlVzZUNodW5rRmlsZXMiOmZhbHNlLCJieXBhc3NQcml2YXRlSVBzIjp0cnVlLCJieXBhc3NMb2NhbEROUyI6ZmFsc2UsImlzRGVmYXVsdCI6ZmFsc2UsImlzRWRpdGFibGUiOnRydWUsInNvcnRPcmRlciI6MTAwLCJjcmVhdGVkQXQiOjE3ODQwODQ5NTU5MTYsInVwZGF0ZWRBdCI6MTc4NDA4NTMxNzQzOCwic291cmNlVVJMIjpudWxsLCJ1cGRhdGVJbnRlcnZhbCI6ODY0MDAsInNvdXJjZUxhc3RVcGRhdGVkIjpudWxsfQ==
```

> `onadd` پروفایل را اضافه و فوراً فعال می‌کند. اگر فقط می‌خواهید import کنید بدون فعال‌سازی، از `routing/add` استفاده کنید.

### فایل‌ها

| فایل | توضیح |
|------|-------|
| [`profile.json`](profile.json) | پروفایل کامل مسیریابی (این فایل را ویرایش و push کنید تا لینک auto-routing به‌روز شود) |

### ساخت deeplink خودتان

بر اساس [مستندات deep linkهای INCY](https://incy.gitbook.io/docs/docs-en/deep-links.en):

1. **از URL (پیشنهادی برای GitHub):**
   ```
   incy://autorouting/onadd/https://YOUR-RAW-JSON-URL
   incy://routing/onadd/https://YOUR-RAW-JSON-URL
   ```
   - `autorouting/` — دانلود پروفایل + به‌روزرسانی خودکار
   - `routing/` — import یک‌بار، بدون به‌روزرسانی

2. **از JSON داخل لینک (base64):**
   ```bash
   cat profile.json | jq -c . | base64 -w0
   ```
   سپس نتیجه را اضافه کنید:
   ```
   incy://routing/onadd/BASE64_HERE
   incy://routing/add/BASE64_HERE
   ```

3. **پارامتر query (سازگاری Android / iOS):**
   ```
   incy://routing/onadd?data=BASE64_HERE
   ```

### پیش‌نیاز

- کلاینت INCY (iOS / Android / Desktop)
- اشتراک VPN در INCY (این پروفایل فقط مسیریابی را تنظیم می‌کند، نه سرورها)

---

## License

Use and modify freely. Geo rule lists are maintained by [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules).
