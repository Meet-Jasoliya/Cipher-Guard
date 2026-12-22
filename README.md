<div align="center">

<!-- Animated Wave Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,35:0f172a,70:0ea5e9,100:6366f1&height=220§ion=header&text=CipherGuard&fontSize=76&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Zero-Trust%20Client-Side%20Cybersecurity%20Auditor&descAlignY=62&descSize=18" alt="CipherGuard Header"/>

<!-- Animated Typing SVG -->
<a href="https://meet-jasoliya.github.io/Cipher-Guard/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=1000&color=38BDF8¢er=true&vCenter=true&width=720&lines=100%25+Client-Side+%E2%80%A2+Zero+Servers+%E2%80%A2+Zero+Data+Leakage;Inspect+Phishing+URLs+%7C+Audit+HTTP+Headers+%7C+Verify+Hashes;AI+Co-Pilot%3A+Standby+(OFF)+by+Default+for+Total+Privacy;Offline-Ready+Single-File+Defensive+Security+Toolkit" alt="Typing SVG" />
</a>

<br/><br/>

<!-- Animated Glowing Badges -->
<p>
  <a href="https://meet-jasoliya.github.io/Cipher-Guard/">
    <img src="https://img.shields.io/badge/LIVE_DEMO-LAUNCH_APP-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo"/>
  </a>
  <a href="https://github.com/Meet-Jasoliya/Cipher-Guard/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/LICENSE-MIT-22C55E?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License"/>
  </a>
  <img src="https://img.shields.io/badge/DEPENDENCIES-ZERO-F59E0B?style=for-the-badge&logo=lightning&logoColor=white" alt="Zero Dependencies"/>
  <img src="https://img.shields.io/badge/PRIVACY-100%25_LOCAL-8B5CF6?style=for-the-badge&logo=shield&logoColor=white" alt="100% Local"/>
  <img src="https://img.shields.io/badge/AI_CO--PILOT-STANDBY_(OFF)-64748B?style=for-the-badge&logo=robot&logoColor=white" alt="AI Off by Default"/>
</p>

<!-- Live GitHub Repo Metrics -->
<p>
  <img src="https://img.shields.io/github/stars/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=38BDF8" alt="GitHub Stars"/>
  <img src="https://img.shields.io/github/forks/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=6366F1" alt="GitHub Forks"/>
  <img src="https://img.shields.io/github/issues/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=F59E0B" alt="GitHub Issues"/>
  <img src="https://img.shields.io/github/last-commit/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=22C55E" alt="Last Commit"/>
  <img src="https://img.shields.io/github/repo-size/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=8B5CF6" alt="Repo Size"/>
</p>

<!-- Quick Navigation -->
<p>
  <a href="https://meet-jasoliya.github.io/Cipher-Guard/"><strong>🚀 Launch Live App</strong></a> •
  <a href="#-the-4-security-labs"><strong>🛠️ Security Labs</strong></a> •
  <a href="#-privacy-by-design-architecture"><strong>🔒 Architecture</strong></a> •
  <a href="#-quick-start-in-10-seconds"><strong>⚡ Quick Start</strong></a> •
  <a href="#-roadmap"><strong>🗺️ Roadmap</strong></a> •
  <a href="#-contributing"><strong>🤝 Contribute</strong></a>
</p>

<!-- Animated Gradient Divider -->
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider"/>

</div>

## ⚡ Why CipherGuard Exists

Most free online security checkers have a hidden catch: **you have to upload suspicious URLs, passwords, or internal server headers to someone else's server.**

**CipherGuard flips that model.** It packs four practical cybersecurity auditing tools into a **single, zero-dependency `index.html` file** that runs 100% inside your browser. No backend. No database. No tracking. No mandatory API keys. Even if you disconnect from the internet, it keeps working.

> 💡 **Built for:** Students, developers, junior SOC analysts, and everyday internet users who want fast, trustworthy security hygiene checks without risking their privacy.

---

## 🛠️ The 4 Security Labs

| Lab | What It Does | Why It Matters |
| :--- | :--- | :--- |
| **🔗 URL Phishing Inspector** | Detects suspicious TLDs, IP-based hosts, homograph/punycode tricks, excessive subdomains, and credential-luring keywords. | Catch phishing links *before* clicking or sharing them. |
| **🔑 Password & Entropy Lab** | Calculates real-time Shannon entropy, character pool strength, estimated crack time, and common pattern weaknesses. | Test passwords safely without ever sending them over a network. |
| **🛡️ HTTP Security Headers Auditor** | Audits pasted response headers (`CSP`, `HSTS`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and more) with clear severity scoring. | Spot missing web defenses in seconds during dev or pentest reviews. |
| **🧬 Hash & Integrity Lab** | Generates and verifies **SHA-256 / SHA-384 / SHA-512** digests directly via the native Web Crypto API. | Confirm downloaded files or payloads haven't been tampered with. |

### ✨ Bonus Built-In Capabilities
* **📜 Local Audit History** — Saves past scans privately in your browser's `localStorage`.
* **📤 One-Click Reports** — Export findings instantly as **JSON** or **Markdown** for lab reports, PRs, or coursework.
* **🤖 Decoupled AI Co-Pilot (OFF by Default)** — A modular drawer set to **Standby** out of the box so zero data leaves your device. Ready for future opt-in **Bring Your Own Key (BYOK)** workflows.
* **🌑 Dark Glassmorphism UI** — Responsive, fast, and clean across desktop, laptop, and mobile.

---

## 🔒 Privacy-by-Design Architecture

```text
┌────────────────────────────────────────────────────────────────────┐
│                       YOUR BROWSER (100% LOCAL)                    │
│                                                                    │
│   [ URL Input ]  [ Password ]  [ HTTP Headers ]  [ Text / Hash ]   │
│         │              │               │                 │         │
│         ▼              ▼               ▼                 ▼         │
│   ┌────────────────────────────────────────────────────────────┐   │
│   │            CipherGuard Client-Side Security Engine         │   │
│   │        (Pure HTML / CSS / JS  •  Native Web Crypto API)    │   │
│   └─────────────────────────────┬──────────────────────────────┘   │
│                                 │                                  │
│            ┌────────────────────┴────────────────────┐             │
│            ▼                                         ▼             │
│   [ localStorage History ]               [ JSON / Markdown Export ]│
│                                                                    │
│   [ AI Co-Pilot Drawer ] ──► Standby (OFF) • Zero External Calls   │
└────────────────────────────────────────────────────────────────────┘
