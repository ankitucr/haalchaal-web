<div align="center">

# 🌿 Velqur — Official Web Ecosystem & Haal Chaal Portal

**Flagship landing page for [Haal Chaal](https://github.com/ankitucr/haalchaal-apk) + 6 zero-server, privacy-first web utilities — live at [velqur.in](https://velqur.in/).**

[![Live Website](https://img.shields.io/badge/Live-velqur.in-00A859?style=for-the-badge&logo=googlechrome&logoColor=white)](https://velqur.in/)
[![Haal Chaal Latest](https://img.shields.io/github/v/release/ankitucr/haalchaal-apk?label=Haal%20Chaal%20APK&color=00E676&style=for-the-badge)](https://github.com/ankitucr/haalchaal-apk/releases/latest)
[![Tools Suite](https://img.shields.io/badge/Web%20Tools-6%20Free%20Utilities-06B6D4?style=for-the-badge)](https://velqur.in/tools)
[![HTTPS](https://img.shields.io/badge/SSL-Enforced%20HTTPS-10B981?style=for-the-badge)](https://velqur.in/)

**[🌐 Visit velqur.in](https://velqur.in/)** · **[🧰 Tools Hub](https://velqur.in/tools)** · **[📖 Manifesto & About](https://velqur.in/about.html)** · **[🛡️ Privacy Center](https://velqur.in/privacy.html)**

</div>

---

## ✨ What Powers `velqur.in`

### 📱 Flagship Portal (`index.html`)
- **Zero-Maintenance GitHub Release Auto-Sync:** Automatically fetches the latest release tag, direct `.apk` binary URL, file size, download count, and parsed *"What's New"* highlights straight from [`ankitucr/haalchaal-apk`](https://github.com/ankitucr/haalchaal-apk/releases/latest) with smart `localStorage` caching.
- **Interactive 3D Phone Preview:** Live chat simulator with interactive poll voting, status story viewer, and HD Video Call Portrait Face Glow filter preview.
- **Synced Dual Theme Engine (`hc_theme`):** Shared Light (*HaalChaal Mode*) and Deep Obsidian Dark theme persisted across every page of the site.
- **Interactive Tool Showcase:** Live mini-widgets embedded directly on the homepage so visitors can interact with every Velqur utility before launching.

---

### 🧰 Browser-Native Web Tools Suite (`100% Client-Side`)

| Tool | Live URL | Highlights |
| :--- | :--- | :--- |
| **🧊 3D Rubik's Cube Solver** | [`/speedcube`](https://velqur.in/speedcube) | Live **Camera 3×3 Color Scanner**, spin-locked drift-free painting, 6 Face-Snap views, interactive 2D Net map, Web Worker Kociemba solver (~20 moves), and CFOP library. |
| **📈 Crypto Futures & Indian SIP ROI** | [`/crypto-calculator`](https://velqur.in/crypto-calculator) | Real-time **Binance 24h feed**, isolated 1–125x leverage PnL, liquidation & Risk:Reward planner, plus Indian Step-Up SIP & Lumpsum donut charts. |
| **🤖 AI Prompt Dispenser** | [`/ai-prompts`](https://velqur.in/ai-prompts) | 5 specialized engines (**DaVinci/MJ**, **Fliki**, **Canva Pro**, **ChatGPT/Claude**, **Code Architect**), negative prompts, token counter, and `localStorage` saved favorites. |
| **💻 230+ Terminal & SSH Guide** | [`/ssh-tools`](https://velqur.in/ssh-tools) | 24 categories across Linux, SSH, Docker, Kubernetes, Git, MySQL, PostgreSQL, MongoDB & Redis with `/` search, difficulty chips, and bookmark stars. |
| **📲 UPI & Branded QR Studio** | [`/qr-studio`](https://velqur.in/qr-studio) | Official NPCI `upi://pay` QR codes (GPay/PhonePe/Paytm/BHIM), Wi-Fi auto-join, WhatsApp links, custom colors/shapes, HD PNG, Vector SVG & Printable Shop Standee Cards. |
| **🔐 Dev & Security Studio** | [`/dev-utils`](https://velqur.in/dev-utils) | Web Crypto CSPRNG Password & Passphrase Vault, JSON Beautifier/Validator, Offline JWT Decoder, UTF-8 Base64/URL/SHA-256/SHA-512 Codec, and Word Counter. |

---

## 🛠️ Tech Stack & SEO Architecture
- **Frontend:** Semantic HTML5, Tailwind CSS, Custom Glassmorphic CSS Variables, Vanilla ES6+ JavaScript.
- **3D & Crypto APIs:** Three.js (WebGL), Web Workers, `getUserMedia` Camera API, Web Crypto API (`CSPRNG` + `SubtleCrypto`), Canvas 2D & Vector SVG export.
- **Technical SEO:** Canonical URLs, Velqur V-Prism SVG Favicon, Open Graph & Twitter Cards, Structured Data JSON-LD (`WebSite`, `Organization`, `SoftwareApplication`, `WebApplication`, `FAQPage`, `BreadcrumbList`), `robots.txt`, and 10-URL `sitemap.xml`.

---

## 🚀 Local Preview

```bash
git clone https://github.com/ankitucr/haalchaal-web.git
cd haalchaal-web
python3 -m http.server 8000
# Open http://localhost:8000
