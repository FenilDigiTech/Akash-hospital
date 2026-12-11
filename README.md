<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,100:14b8a6&height=200&section=header&text=Akash%20Hospital&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=Multispeciality%20Hospital%20Website%2C%20Surat&descAlignY=58&descSize=16&animation=fadeIn" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Radix%20UI-161618?style=for-the-badge&logo=radixui&logoColor=white" />
  <img src="https://img.shields.io/badge/Wouter-0EA5E9?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://dazzling-rosybrown-meerkat-45.hostingersite.com/"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20Live%20Demo-Open%20Website-38bdf8?style=for-the-badge" /></a>
  <a href="https://www.linkedin.com/in/fenilbp2301/"><img src="https://img.shields.io/badge/Built%20by-Fenil%20Patel-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

> A fast, trustworthy website for **Akash Multispeciality Hospital**, Bhimrad–Althan Road, Surat. Patients can explore 12+ departments, treatments and doctors, check health packages, and reach the hospital in one tap — 24×7.

## ✨ Highlights

<table>
<tr><td width="50%" valign="top"><h3>🚑 24×7 Emergency</h3>Tap-to-call emergency number and a floating WhatsApp button on every page.</td><td width="50%" valign="top"><h3>🏥 12+ Departments</h3>Departments and treatments grouped by specialty with clear descriptions.</td></tr>
<tr><td width="50%" valign="top"><h3>👨‍⚕️ Doctor Profiles</h3>Doctor cards with specialty and direct call links.</td><td width="50%" valign="top"><h3>🛏️ Facilities</h3>ICU, modular OT, digital diagnostics, cashless insurance and rooms.</td></tr>
<tr><td width="50%" valign="top"><h3>💊 Health Packages</h3>Preventive checkup packages with transparent pricing.</td><td width="50%" valign="top"><h3>📍 Find Us</h3>Embedded Google Map, contact details, hours and per-page SEO.</td></tr>
</table>

## 🗺️ Pages

| Route | Page |
|---|---|
| `/` | Home — hero, stats, featured departments, ICU/OT, chairman's message |
| `/about` | About, vision & values |
| `/departments` · `/treatments` | All specialties |
| `/doctors` | Doctor profiles |
| `/facilities` | Infrastructure |
| `/health-packages` | Checkup packages |
| `/gallery` · `/testimonials` · `/blog` · `/faq` | Trust & content |
| `/contact` | Address, phones, map |

## 🚀 Deploy

This repo holds the **production build** (static SPA — no server, no database).

1. Upload all files to `public_html/` on Hostinger (or any static host).
2. Add an SPA rewrite in `.htaccess` so deep links don't 404:

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

---

<p align="center">
  <b>Made with ❤️ by <a href="https://github.com/FenilDigiTech">Fenil Patel</a></b><br/>
  <sub>Full-Stack Developer · AI Agents & Automation · Surat, India</sub><br/><br/>
  <a href="https://www.linkedin.com/in/fenilbp2301/"><img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:digitalfenilpatel@gmail.com"><img src="https://img.shields.io/badge/-Email-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/FenilDigiTech"><img src="https://img.shields.io/badge/-More%20Projects-181717?style=flat-square&logo=github&logoColor=white" /></a>
</p>
