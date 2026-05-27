# 📻 Morgan Valley Radio Station Broadcast Portal

The primary streaming dashboard and weekly programming grid portal for **Morgan Valley Radio Station (MVRC)**. Serves live audio streaming hooks and features custom neon glowing styling.

---

## 🔬 Core Features & Architecture
### 🎛️ Broadcast HUD Features
* **Low-Latency Streaming Player**: Integrates with target radio stream sources, leveraging native HTML5 Web Audio components for smooth, uninterrupted playback.
* **Neon HUD Design**: Cyberpunk-inspired aesthetic featuring active status indicators and animated equalizer bars that display live broadcast states.
* **Programming Grids**: Modular schedule sections showcasing active time slots, featured hosts, and scheduled weather forecasts.

---

## 🛠️ Technology Stack & Environment
* **Core Technologies**: Flask (Python), HTML5, CSS3, Web Audio API
* **Deployment Workspace**: NelsonServer private self-hosted infrastructure.

---

## 📦 Setup & Local Installation
1. Install Flask package: `pip install flask`
2. Start streaming portal: `python3 app.py` (runs on default local port `4592`)
3. Access through the reverse-proxied station domain or directly at `http://localhost:4592`

---

## 📡 NelsonServer Dual-Push Configuration

This repository is permanently configured with a dual-remote pipeline:
* **Local Bare Server Repository**: `/srv/git/mvrc.git`
* **GitHub Repository**: `git@github.com:TannerNelson16/mvrc.git`

### Unified Push
Whenever you make commits, a single:
```bash
git push origin main
```
instantly synchronizes your codebase with **both** your local private server and your GitHub account at the same time!

*All private configuration credentials (`.env`), databases, and large media files are completely isolated locally via `.gitignore` shields, ensuring only pristine source code reaches GitHub.*
