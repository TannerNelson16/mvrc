# Morgan Valley Radio Station Portal

The primary streaming and broadcast schedules portal for Morgan Valley Radio Station (MVRC). Tracks automated schedules, weather briefings, and stream files.

---

## 🚀 Key Features
* Tailored custom software architecture optimized for NelsonServer.
* Robust configuration models with clean environment variable fallback systems.
* Seamless integration with self-hosted bare repository networks and off-site cloud backups.

---

## 🛠️ Technology Stack
* **Core**: HTML5, Cyberpunk Neon styling, Web Audio API, WebSocket streaming integration
* **Environment**: Linux Server deployment compatibility.

---

## 📦 Local Installation & Setup

1. Run locally using static web host: `python3 -m http.server 8000`
2. Open `http://localhost:8000` in modern browser to test stream logs and grids.

---

## 📡 NelsonServer Dual-Push Deployment Configuration

This repository is configured with **automatic local & cloud synchronization**! 

* **Local bare repository**: `/srv/git/mvrc.git`
* **GitHub remote**: `git@github.com:TannerNelson16/mvrc.git`

### Secure Dual-Push
Whenever you run `git push origin`, it instantly and securely uploads your commits to **both** your local private bare repository on NelsonServer and your off-site GitHub account in a single step!

```bash
git push origin main
```
*Your secrets, `.env` config credentials, and local databases are protected locally in your `.gitignore` shield, ensuring only clean source code reaches GitHub.*
