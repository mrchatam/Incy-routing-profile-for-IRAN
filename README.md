# INCY Routing Profile for Iran / پروفایل مسیریابی INCY برای ایران

[English](#english) | [فارسی](#فارسی)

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

### Install with one tap

Copy one of the links below and open it on a device with INCY installed (tap the link, paste in browser, or scan as QR).

**Recommended — auto-update from this repo:**

```
incy://autorouting/onadd/https://raw.githubusercontent.com/mrchatam/Incy-routing-profile-for-IRAN/main/profile.json
```

**One-time import (embedded profile, no auto-updates):**

```
incy://routing/onadd/eyJpZCI6IjFiOTRjYjlhLTlkMjMtNDc2YS04NTRhLWFhYWNmOTYxYjVjNSIsIk5hbWUiOiJJUiIsImRlc2NyaXB0aW9uIjoi0J/QvtC70YzQt9C+0LLQsNGC0LXQu9GM0YHQutC40Lkg0L/RgNC+0YTQuNC70YwiLCJ0eXBlIjoiQ1VTVE9NIiwiR2xvYmFsUHJveHkiOnRydWUsIlJlbW90ZUROU1R5cGUiOiJEb0giLCJSZW1vdGVETlNEb21haW4iOiJodHRwczovL2Nsb3VkZmxhcmUtZG5zLmNvbS9kbnMtcXVlcnkiLCJSZW1vdGVETlNJUCI6IjEuMS4xLjEiLCJEb21lc3RpY0ROU1R5cGUiOiJEb1UiLCJEb21lc3RpY0ROU0RvbWFpbiI6IiIsIkRvbWVzdGljRE5TSVAiOiI4LjguOC44IiwiRmFrZUROUyI6ZmFsc2UsIkRuc0hvc3RzIjp7ImNsb3VkZmxhcmUtZG5zLmNvbSI6IjEuMS4xLjEiLCJkbnMuZ29vZ2xlIjoiOC44LjguOCJ9LCJSZW1vdGVEbnMiOiJodHRwczovLzEuMS4xLjEvZG5zLXF1ZXJ5IiwiRG9tZXN0aWNEbnMiOiI4LjguOC44IiwiR2VvaXB1cmwiOiJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vQ2hvY29sYXRlNFUvSXJhbi12MnJheS1ydWxlcy9yZWxlYXNlL2dlb2lwLmRhdCIsIkdlb3NpdGV1cmwiOiJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vQ2hvY29sYXRlNFUvSXJhbi12MnJheS1ydWxlcy9yZWxlYXNlL2dlb3NpdGUuZGF0IiwiTGFzdFVwZGF0ZWQiOm51bGwsIkdlb2lwSGFzaCI6bnVsbCwiR2Vvc2l0ZUhhc2giOm51bGwsIkRpcmVjdFNpdGVzIjpbImdlb3NpdGU6Y2F0ZWdvcnktaXIiXSwiUHJveHlTaXRlcyI6W10sIkJsb2NrU2l0ZXMiOlsiZ2Vvc2l0ZTpjYXRlZ29yeS1hZHMtYWxsIiwiZ2Vvc2l0ZTptYWx3YXJlIiwiZ2Vvc2l0ZTpwaGlzaGluZyIsImdlb3NpdGU6Y3J5cHRvbWluZXJzIl0sIkRpcmVjdElwIjpbImdlb2lwOmlyIiwiZ2VvaXA6cHJpdmF0ZSIsImdlb2lwOmFydmFuY2xvdWQiLCJnZW9pcDpkZXJha2Nsb3VkIiwiZ2VvaXA6aXJhbnNlcnZlciIsImdlb2lwOnBhcnNwYWNrIl0sIlByb3h5SXAiOltdLCJCbG9ja0lwIjpbImdlb2lwOnBoaXNoaW5nIiwiZ2VvaXA6bWFsd2FyZSJdLCJEb21haW5TdHJhdGVneSI6IklQSWZOb25NYXRjaCIsIlJvdXRlT3JkZXIiOiJibG9jay1wcm94eS1kaXJlY3QiLCJVc2VDaHVua0ZpbGVzIjpmYWxzZSwiYnlwYXNzUHJpdmF0ZUlQcyI6dHJ1ZSwiYnlwYXNzTG9jYWxETlMiOmZhbHNlLCJpc0RlZmF1bHQiOmZhbHNlLCJpc0VkaXRhYmxlIjp0cnVlLCJzb3J0T3JkZXIiOjEwMCwiY3JlYXRlZEF0IjoxNzg0MDg0OTU1OTE2LCJ1cGRhdGVkQXQiOjE3ODQwODUzMTc0MzgsInNvdXJjZVVSTCI6bnVsbCwidXBkYXRlSW50ZXJ2YWwiOjg2NDAwLCJzb3VyY2VMYXN0VXBkYXRlZCI6bnVsbH0=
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

### نصب با یک کلیک

یکی از لینک‌های زیر را کپی کنید و روی دستگاهی که INCY نصب است باز کنید (روی لینک بزنید، در مرورگر paste کنید، یا QR بسازید).

**پیشنهادی — به‌روزرسانی خودکار از این مخزن:**

```
incy://autorouting/onadd/https://raw.githubusercontent.com/mrchatam/Incy-routing-profile-for-IRAN/main/profile.json
```

**وارد کردن یک‌بار (پروفایل داخل لینک، بدون به‌روزرسانی خودکار):**

```
incy://routing/onadd/eyJpZCI6IjFiOTRjYjlhLTlkMjMtNDc2YS04NTRhLWFhYWNmOTYxYjVjNSIsIk5hbWUiOiJJUiIsImRlc2NyaXB0aW9uIjoi0J/QvtC70YzQt9C+0LLQsNGC0LXQu9GM0YHQutC40Lkg0L/RgNC+0YTQuNC70YwiLCJ0eXBlIjoiQ1VTVE9NIiwiR2xvYmFsUHJveHkiOnRydWUsIlJlbW90ZUROU1R5cGUiOiJEb0giLCJSZW1vdGVETlNEb21haW4iOiJodHRwczovL2Nsb3VkZmxhcmUtZG5zLmNvbS9kbnMtcXVlcnkiLCJSZW1vdGVETlNJUCI6IjEuMS4xLjEiLCJEb21lc3RpY0ROU1R5cGUiOiJEb1UiLCJEb21lc3RpY0ROU0RvbWFpbiI6IiIsIkRvbWVzdGljRE5TSVAiOiI4LjguOC44IiwiRmFrZUROUyI6ZmFsc2UsIkRuc0hvc3RzIjp7ImNsb3VkZmxhcmUtZG5zLmNvbSI6IjEuMS4xLjEiLCJkbnMuZ29vZ2xlIjoiOC44LjguOCJ9LCJSZW1vdGVEbnMiOiJodHRwczovLzEuMS4xLjEvZG5zLXF1ZXJ5IiwiRG9tZXN0aWNEbnMiOiI4LjguOC44IiwiR2VvaXB1cmwiOiJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vQ2hvY29sYXRlNFUvSXJhbi12MnJheS1ydWxlcy9yZWxlYXNlL2dlb2lwLmRhdCIsIkdlb3NpdGV1cmwiOiJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vQ2hvY29sYXRlNFUvSXJhbi12MnJheS1ydWxlcy9yZWxlYXNlL2dlb3NpdGUuZGF0IiwiTGFzdFVwZGF0ZWQiOm51bGwsIkdlb2lwSGFzaCI6bnVsbCwiR2Vvc2l0ZUhhc2giOm51bGwsIkRpcmVjdFNpdGVzIjpbImdlb3NpdGU6Y2F0ZWdvcnktaXIiXSwiUHJveHlTaXRlcyI6W10sIkJsb2NrU2l0ZXMiOlsiZ2Vvc2l0ZTpjYXRlZ29yeS1hZHMtYWxsIiwiZ2Vvc2l0ZTptYWx3YXJlIiwiZ2Vvc2l0ZTpwaGlzaGluZyIsImdlb3NpdGU6Y3J5cHRvbWluZXJzIl0sIkRpcmVjdElwIjpbImdlb2lwOmlyIiwiZ2VvaXA6cHJpdmF0ZSIsImdlb2lwOmFydmFuY2xvdWQiLCJnZW9pcDpkZXJha2Nsb3VkIiwiZ2VvaXA6aXJhbnNlcnZlciIsImdlb2lwOnBhcnNwYWNrIl0sIlByb3h5SXAiOltdLCJCbG9ja0lwIjpbImdlb2lwOnBoaXNoaW5nIiwiZ2VvaXA6bWFsd2FyZSJdLCJEb21haW5TdHJhdGVneSI6IklQSWZOb25NYXRjaCIsIlJvdXRlT3JkZXIiOiJibG9jay1wcm94eS1kaXJlY3QiLCJVc2VDaHVua0ZpbGVzIjpmYWxzZSwiYnlwYXNzUHJpdmF0ZUlQcyI6dHJ1ZSwiYnlwYXNzTG9jYWxETlMiOmZhbHNlLCJpc0RlZmF1bHQiOmZhbHNlLCJpc0VkaXRhYmxlIjp0cnVlLCJzb3J0T3JkZXIiOjEwMCwiY3JlYXRlZEF0IjoxNzg0MDg0OTU1OTE2LCJ1cGRhdGVkQXQiOjE3ODQwODUzMTc0MzgsInNvdXJjZVVSTCI6bnVsbCwidXBkYXRlSW50ZXJ2YWwiOjg2NDAwLCJzb3VyY2VMYXN0VXBkYXRlZCI6bnVsbH0=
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
