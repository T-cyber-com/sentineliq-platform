# SentinelIQ — Business Security Intelligence Platform

> Your IT guy handles encryption. We handle everything else.

SentinelIQ is a lightweight, deployable cybersecurity platform built for African businesses. It monitors data *while it's being used* — detecting access anomalies, bots, phishing threats, and insider risks in real time.

## Live Demo
🔗 [sentineliq.co.ke](https://sentineliq.co.ke) — Landing page  
🔗 [sentineliq.co.ke/app.html](https://sentineliq.co.ke/app.html) — Live platform

## Features

| Module | What it does |
|--------|-------------|
| **Access Watch** | Detects excess logins across business tools in real time |
| **Bot Detector** | Scores messages as human or automated bot |
| **Link Scanner** | Checks URLs and domains for phishing signals |
| **Auto-Purge** | Deletes sensitive data automatically after its purpose is served |
| **Screen Shield** | Blocks screen recording on sensitive documents |
| **Security Audit** | Full checklist with live security health score |

## Deploy to GitHub Pages

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your site will be live at `https://yourusername.github.io/sentineliq`

## Connect your domain (sentineliq.co.ke)

1. In your domain registrar (e.g. Safaricom, GoDaddy, Namecheap):
   - Add a `CNAME` record: `www` → `yourusername.github.io`
   - Add `A` records pointing to GitHub Pages IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
2. In GitHub Pages settings, add your custom domain: `sentineliq.co.ke`
3. Enable **Enforce HTTPS** ✓

## File structure

```
sentineliq/
├── index.html    # Landing page (your marketing site)
├── app.html      # Full working platform (all 6 modules)
└── README.md     # This file
```

## Built with
- Vanilla HTML, CSS, JavaScript — no frameworks, no build step
- Tabler Icons
- Google Fonts (Syne + DM Sans)
- Deploys anywhere static files are served

## Contact
📧 hello@sentineliq.co.ke  
📍 Nairobi, Kenya

---
© 2025 SentinelIQ · Kenya Data Protection Act 2019 compliant
