<p align="center">
  <img src="./assets/banner.svg" alt="Klemz — BTS SIO SISR" width="100%" />
</p>

<p align="center">
  <a href="https://klemz.live"><img src="https://img.shields.io/badge/Profil_complet-klemz.live-38bdf8?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Profil complet sur klemz.live" /></a>
  <a href="https://play.klemz.live"><img src="https://img.shields.io/badge/Arcade-play.klemz.live-f59e0b?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Klemz Arcade" /></a>
  <img src="https://img.shields.io/badge/Focus-Infra_%C2%B7_R%C3%A9seaux_%C2%B7_IA-818cf8?style=for-the-badge&logo=linux&logoColor=white" alt="Infrastructure, Réseaux et IA" />
  <a href="https://klemz.live/contact"><img src="https://img.shields.io/badge/Contact-klemz.live-0ea5e9?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Contact" /></a>
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## 🚀 Vitrine technique

<table>
  <tr>
    <td width="52%" valign="top">
      <p>Ce compte GitHub rassemble mes <strong>projets techniques</strong> autour de l’infrastructure, des réseaux, de la virtualisation, du cloud edge et de l’automatisation IA.</p>
      <p>Retrouve la présentation complète de mon parcours, mes projets détaillés et mes moyens de contact directement sur <strong><a href="https://klemz.live">klemz.live</a></strong>.</p>
    </td>
    <td width="48%" valign="top">

```yaml
vitrine:
  alias: "Klemz"
  portfolio: "https://klemz.live"
  arcade: "https://play.klemz.live"
  domaines:
    - Infrastructure & Virtualisation
    - Réseaux & Sécurité
    - Web, Edge & Automatisation IA
```

  </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## 🛠️ Stack & Technologies

<p align="center">
  <strong>Pratique directe — Systèmes, Virtualisation, Réseaux & Edge</strong><br/><br/>
  <img src="https://skillicons.dev/icons?i=linux,debian,fedora,windows,docker,nginx,cloudflare,git&theme=dark" alt="Systèmes, Virtualisation, Réseaux et Cloudflare" />
</p>

<p align="center">
  <strong>Utilisés en projets — Web, API, Supervision & IA (workflow assisté par IA)</strong><br/><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,py,react,astro,nextjs,tailwind,fastapi,nodejs,grafana,prometheus,postgres,sqlite,githubactions&theme=dark" alt="Web, API, Supervision et CI/CD" />
</p>

| Niveau de pratique | Domaines & technologies |
|---|---|
| **Pratique directe** *(Homelab & usage régulier)* | `Proxmox VE` · `VMware` · `Docker / Compose` · `Portainer` · `OPNsense` · `WireGuard` · `NetBird` · `AdGuard Home` · `Nginx Proxy Manager` · `Cloudflare` (DNS, Tunnel, Pages, Workers, Access) · `Debian / Ubuntu` · `Fedora` (dual boot) · `Beszel` · `Uptime Kuma` · `VLAN / Routage` |
| **Intégration en projets** *(piloté avec agents IA)* | `Windows Server` (AD DS, DNS, DHCP, GPO, AD CS) · `PowerShell / Bash` · `WAPT` · `GLPI` · `Zabbix` · `Grafana` · `Prometheus` · `BorgBackup` · `Vaultwarden` · `Let's Encrypt` · `TypeScript` · `React` · `Astro` · `Next.js` · `Tailwind CSS` · `Python / FastAPI` · `Node.js` · `SQL / PostgreSQL / SQLite / MariaDB` · `InfluxDB` · `Cloudflare D1 / KV / DO` · `Ollama / RAG / MCP` · `GitHub Actions` |

> **Transparence :** j’assure l’architecture, le choix des briques, le câblage réseau, les tests et la mise en production. Pour le scripting (`Bash`/`PowerShell`) et une partie du code applicatif, j’utilise activement des **agents IA** en paire — je ne prétends pas mémoriser chaque commande CLI.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## 🚀 Projets phares

| Projet | Description | Stack | Accès |
|---|---|---|---|
| **🏎️ f1-telemetry** | Hub temps réel de télémétrie F1 (2026) : carte 2D/3D, replay, audio Web Audio, stratégie pneus & overlays OBS | `FastAPI` `InfluxDB` `Docker` `JS` | [Dépôt public](https://github.com/Klemz-696/f1-telemetry) |
| **🎓 OpenSIO** | Plateforme e-learning BTS SIO SISR auto-hébergée : 18 cours, 42 quiz, mentor IA Ollama (SSE), WCAG 2.1 AA | `Next.js` `NestJS` `Prisma` `Ollama` | [Dépôt public](https://github.com/Klemz-696/opensio) |
| **🌐 klemz.live** | Portfolio & Hub technique FR/EN (*Liquid Glass*) avec couche AI-Readiness (`/llms.txt`, `ai-index.json`, Schema.org) | `Astro 5` `Tailwind v4` `CF Pages` | [Live](https://klemz.live) |
| **🎮 Klemz Arcade** | Hub de **21 jeux navigateur** sans pub : solo, multijoueur temps réel, salons, chat, QR codes & PWA | `React 19` `Workers` `D1` `DO` | [Live](https://play.klemz.live) |
| **🤖 AURA // HOME OS** | Assistant IA résidentiel souverain (Proxmox + GPU local, GraphRAG SQLite, MCP HTTP, vocal full-duplex) | `Python` `FastAPI` `LLM local` `Docker` | *Dépôt privé* |
| **🏗️ Klemz Homelab** | Infrastructure durcie : Proxmox VE, NetBird Zero-Trust, AdGuard Split-DNS, NPM Wildcard TLS & supervision | `Proxmox` `NetBird` `Cloudflare` | *Dépôt privé* |
| **📊 BTS Cockpit & AP1–AP3** | Cockpit privé de révision (Workers + KV + Access) & projets BTS SIO SISR (GSB, CAROLE IT, JoyStick FM) | `Workers` `OPNsense` `WAPT` `Zabbix` | *Dépôts privés* |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## 📊 Activité GitHub

<p align="center">
  <img src="https://img.shields.io/github/followers/Klemz-696?label=Followers&style=for-the-badge&color=38bdf8&logo=github" alt="Followers" />
  <img src="https://img.shields.io/github/stars/Klemz-696?label=Stars&style=for-the-badge&color=fbbf24&logo=github" alt="Stars" />
  <img src="https://img.shields.io/github/last-commit/Klemz-696/f1-telemetry?label=Dernier_commit_F1&style=for-the-badge&color=ef4444&logo=git" alt="Dernier commit f1-telemetry" />
  <img src="https://img.shields.io/github/last-commit/Klemz-696/opensio?label=Dernier_commit_OpenSIO&style=for-the-badge&color=34d399&logo=git" alt="Dernier commit opensio" />
</p>

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klemz-696/Klemz-696/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Klemz-696/Klemz-696/output/github-contribution-grid-snake.svg" />
  <img alt="Animation snake des contributions GitHub de Klemz-696" src="https://raw.githubusercontent.com/Klemz-696/Klemz-696/output/github-contribution-grid-snake-dark.svg" width="100%" />
</picture>

<p align="center">
  <sub>⚡ Klemz — Vitrine technique · Présentation complète sur <a href="https://klemz.live">klemz.live</a></sub>
</p>
