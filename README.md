# پروفایل مسیریابی INCY برای ایران

**English:** [README_EN.md](README_EN.md)

<p align="center" dir="rtl">
  <a href="https://mrchatam.github.io/incy-iran-routing/install.html" style="display:inline-block;background-color:#0066FF;color:#ffffff;padding:12px 24px;border-radius:6px;text-decoration:none;font-weight:bold;font-family:system-ui,sans-serif;margin:6px;">باز کردن در INCY</a>
  <a href="https://mrchatam.github.io/incy-iran-routing/install-onetime.html" style="display:inline-block;background-color:#555555;color:#ffffff;padding:12px 24px;border-radius:6px;text-decoration:none;font-weight:bold;font-family:system-ui,sans-serif;margin:6px;">نصب یک‌بار</a>
</p>

<p align="center"><sub>روی دستگاهی با <a href="https://incy.cc">INCY</a> نصب‌شده دکمه آبی را بزنید.</sub></p>

---

پروفایل مسیریابی برای کلاینت [INCY VPN](https://incy.cc)، بهینه‌شده برای کاربران ایران. ترافیک داخلی مستقیم عبور می‌کند، بقیه از VPN پروکسی می‌شود، و تبلیغات، بدافزار، فیشینگ و ماینر مسدود می‌شوند.

## این پروفایل چه کاری انجام می‌دهد

| تنظیم | مقدار |
|-------|-------|
| **حالت** | پروکسی سراسری — همه ترافیک غیرایرانی از VPN عبور می‌کند |
| **DNS (خارج)** | DoH از Cloudflare (`1.1.1.1`) |
| **DNS (داخلی)** | DoU از Google (`8.8.8.8`) |
| **قوانین Geo** | [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules) |
| **مستقیم (بدون VPN)** | سایت‌ها و IPهای ایران، شبکه خصوصی، CDNهای ایرانی (آروان، دِرَک، ایران‌سرور، پارس‌پک) |
| **مسدود** | تبلیغات، بدافزار، فیشینگ، ماینر |
| **ترتیب مسیریابی** | block → proxy → direct |

## نحوه استفاده در INCY

1. [INCY](https://incy.cc) را روی دستگاه نصب کنید (iOS، Android یا Desktop).
2. اول یک اشتراک VPN در INCY اضافه کنید — این پروفایل فقط **قوانین مسیریابی** را تنظیم می‌کند، نه سرورها.
3. دکمه **باز کردن در INCY** بالا را بزنید — صفحهٔ میانی باز می‌شود و INCY را اجرا می‌کند.
4. INCY import را می‌پرسد — تأیید کنید.
5. پروفایل **IR** اضافه و فعال می‌شود.
6. در INCY بروید به **Routing** — پروفایل **IR** باید فعال باشد.

**اگر دکمه کار نکرد:**

| پلتفرم | راه‌حل |
|--------|--------|
| **iPhone / iPad** | README را در **Safari** باز کنید (نه اپ GitHub)، دکمه را بزنید. |
| **Android** | در **Chrome** باز کنید و دکمه را بزنید. |
| **Windows / macOS / Linux** | دکمه را بزنید — سیستم‌عامل باید INCY را باز کند. |
| **هر دستگاه** | لینک پایین را کپی و در مرورگر paste کنید، یا QR بسازید. |

> GitHub لینک مستقیم `incy://` را در README پشتیبانی نمی‌کند. دکمه‌ها از [`docs/`](docs/) یک redirect HTTPS استفاده می‌کنند.

## نصب با یک کلیک

**پیشنهادی — به‌روزرسانی خودکار از این مخزن:**

```
incy://autorouting/onadd/https://raw.githubusercontent.com/mrchatam/incy-iran-routing/main/profile.json
```

**وارد کردن یک‌بار (بدون به‌روزرسانی خودکار):**

```
incy://routing/onadd/eyJpZCI6IjFiOTRjYjlhLTlkMjMtNDc2YS04NTRhLWFhYWNmOTYxYjVjNSIsIk5hbWUiOiJJUiIsImRlc2NyaXB0aW9uIjoiQ3VzdG9tIHJvdXRpbmcgcHJvZmlsZSBmb3IgSXJhbiIsInR5cGUiOiJDVVNUT00iLCJHbG9iYWxQcm94eSI6dHJ1ZSwiUmVtb3RlRE5TVHlwZSI6IkRvSCIsIlJlbW90ZUROU0RvbWFpbiI6Imh0dHBzOi8vY2xvdWRmbGFyZS1kbnMuY29tL2Rucy1xdWVyeSIsIlJlbW90ZUROU0lQIjoiMS4xLjEuMSIsIkRvbWVzdGljRE5TVHlwZSI6IkRvVSIsIkRvbWVzdGljRE5TRG9tYWluIjoiIiwiRG9tZXN0aWNETlNJUCI6IjguOC44LjgiLCJGYWtlRE5TIjpmYWxzZSwiRG5zSG9zdHMiOnsiY2xvdWRmbGFyZS1kbnMuY29tIjoiMS4xLjEuMSIsImRucy5nb29nbGUiOiI4LjguOC44In0sIlJlbW90ZURucyI6Imh0dHBzOi8vMS4xLjEuMS9kbnMtcXVlcnkiLCJEb21lc3RpY0RucyI6IjguOC44LjgiLCJHZW9pcHVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2VvaXAuZGF0IiwiR2Vvc2l0ZXVybCI6Imh0dHBzOi8vcmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbS9DaG9jb2xhdGU0VS9JcmFuLXYycmF5LXJ1bGVzL3JlbGVhc2UvZ2Vvc2l0ZS5kYXQiLCJMYXN0VXBkYXRlZCI6bnVsbCwiR2VvaXBIYXNoIjpudWxsLCJHZW9zaXRlSGFzaCI6bnVsbCwiRGlyZWN0U2l0ZXMiOlsiZ2Vvc2l0ZTpjYXRlZ29yeS1pciJdLCJQcm94eVNpdGVzIjpbXSwiQmxvY2tTaXRlcyI6WyJnZW9zaXRlOmNhdGVnb3J5LWFkcy1hbGwiLCJnZW9zaXRlOm1hbHdhcmUiLCJnZW9zaXRlOnBoaXNoaW5nIiwiZ2Vvc2l0ZTpjcnlwdG9taW5lcnMiXSwiRGlyZWN0SXAiOlsiZ2VvaXA6aXIiLCJnZW9pcDpwcml2YXRlIiwiZ2VvaXA6YXJ2YW5jbG91ZCIsImdlb2lwOmRlcmFrY2xvdWQiLCJnZW9pcDppcmFuc2VydmVyIiwiZ2VvaXA6cGFyc3BhY2siXSwiUHJveHlJcCI6W10sIkJsb2NrSXAiOlsiZ2VvaXA6cGhpc2hpbmciLCJnZW9pcDptYWx3YXJlIl0sIkRvbWFpblN0cmF0ZWd5IjoiSVBJZk5vbk1hdGNoIiwiUm91dGVPcmRlciI6ImJsb2NrLXByb3h5LWRpcmVjdCIsIlVzZUNodW5rRmlsZXMiOmZhbHNlLCJieXBhc3NQcml2YXRlSVBzIjp0cnVlLCJieXBhc3NMb2NhbEROUyI6ZmFsc2UsImlzRGVmYXVsdCI6ZmFsc2UsImlzRWRpdGFibGUiOnRydWUsInNvcnRPcmRlciI6MTAwLCJjcmVhdGVkQXQiOjE3ODQwODQ5NTU5MTYsInVwZGF0ZWRBdCI6MTc4NDA4NTMxNzQzOCwic291cmNlVVJMIjpudWxsLCJ1cGRhdGVJbnRlcnZhbCI6ODY0MDAsInNvdXJjZUxhc3RVcGRhdGVkIjpudWxsfQ==
```

> `onadd` پروفایل را اضافه و فوراً فعال می‌کند. برای import بدون فعال‌سازی از `routing/add` استفاده کنید.

## فایل‌ها

| فایل | توضیح |
|------|-------|
| [`profile.json`](profile.json) | پروفایل کامل مسیریابی |
| [`docs/install.html`](docs/install.html) | صفحهٔ redirect — نصب با به‌روزرسانی خودکار |
| [`docs/install-onetime.html`](docs/install-onetime.html) | صفحهٔ redirect — نصب یک‌بار |

## ساخت deeplink خودتان

بر اساس [مستندات deep linkهای INCY](https://incy.gitbook.io/docs/docs-en/deep-links.en):

1. **از URL (پیشنهادی برای GitHub):**
   ```
   incy://autorouting/onadd/https://YOUR-RAW-JSON-URL
   incy://routing/onadd/https://YOUR-RAW-JSON-URL
   ```

2. **از JSON داخل لینک (base64):**
   ```bash
   cat profile.json | jq -c . | base64 -w0
   ```

3. **پارامتر query (Android / iOS):**
   ```
   incy://routing/onadd?data=BASE64_HERE
   ```

## پیش‌نیاز

- کلاینت INCY (iOS / Android / Desktop)
- اشتراک VPN در INCY (این پروفایل فقط مسیریابی را تنظیم می‌کند)

---

## License

Use and modify freely. Geo rule lists by [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules).
