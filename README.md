========================================================================

PART 1: CLAUDE OSS APPLICATION ANSWERS (COPY & PASTE)

========================================================================



Project Name: CipherGuard

Live Demo: https://meet-jasoliya.github.io/cipherguard/

Repository: https://github.com/Meet-Jasoliya/cipherguard

License: MIT



--- Project Reach & Impact (Short & Human) ---

Reach: CipherGuard is a free, zero-dependency security toolkit hosted on GitHub Pages. Anyone can run it instantly in a browser on desktop or mobile—even offline—with no installs, sign-ups, or backend servers.



Impact: Most online scanners upload your data to third-party servers. CipherGuard runs 100% locally in the browser (with its optional AI Co-Pilot turned off by default), letting users safely inspect suspicious URLs, check password entropy, audit HTTP security headers, and verify file hashes without risking their privacy.



How Claude Helps: I'll use Claude to expand and test detection rules, refine documentation and accessibility, review community contributions, and safely develop the optional BYOK AI Co-Pilot feature.





========================================================================

PART 2: GITHUB README.md (SAVE AS README.md IN YOUR REPO)

========================================================================



<div align="center">



<!-- Animated Wave Header -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0ea5e9,100:6366f1&height=210&section=header&text=CipherGuard&fontSize=72&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Privacy-First%20Client-Side%20Security%20Auditor&descAlignY=60&descSize=18" alt="CipherGuard Header"/>



<!-- Animated Typing SVG -->

<a href="https://meet-jasoliya.github.io/cipherguard/">

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=680&lines=100%25+Client-Side+%E2%80%A2+Zero+Servers+%E2%80%A2+Zero+Data+Leakage;Inspect+Phishing+URLs+%7C+Audit+HTTP+Headers+%7C+Verify+Hashes;AI+Co-Pilot%3A+Standby+(OFF)+by+Default+for+Total+Privacy;Offline-Ready+Single-File+Cybersecurity+Toolkit" alt="Typing SVG" />

</a>



<br/><br/>



<!-- Status & Repo Badges -->

<p>

  <a href="https://meet-jasoliya.github.io/Cipher-Guard/">

    <img src="https://img.shields.io/badge/Live_Demo-GitHub_Pages-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo"/>

  </a>

  <a href="https://github.com/Meet-Jasoliya/cipherguard/blob/main/LICENSE">

    <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License"/>

  </a>

  <img src="https://img.shields.io/badge/Dependencies-ZERO-F59E0B?style=for-the-badge&logo=lightning&logoColor=white" alt="Zero Dependencies"/>

  <img src="https://img.shields.io/badge/Privacy-100%25_Local-8B5CF6?style=for-the-badge&logo=shield&logoColor=white" alt="100% Local"/>

  <img src="https://img.shields.io/badge/AI_Co--Pilot-Standby_(OFF)-64748B?style=for-the-badge&logo=robot&logoColor=white" alt="AI Off by Default"/>

</p>



<!-- Quick Action Links -->

<p>

  <a href="https://meet-jasoliya.github.io/cipherguard/"><strong>🚀 Launch App</strong></a> •

  <a href="#-the-4-security-labs"><strong>🛠️ Explore Labs</strong></a> •

  <a href="#-privacy-by-design-architecture"><strong>🔒 Architecture</strong></a> •

  <a href="#-quick-start-in-10-seconds"><strong>⚡ Quick Start</strong></a> •

  <a href="#-contributing"><strong>🤝 Contribute</strong></a>

</p>



</div>



---



## ⚡ Why CipherGuard Exists



Most free online security checkers have a hidden catch: **you have to upload your suspicious URLs, passwords, or server headers to someone else's server.**



**CipherGuard flips that model.** It packs four practical cybersecurity auditing tools into a **single, zero-dependency `index.html` file** that executes 100% inside your browser. No backend. No database. No tracking. No mandatory API keys. Even if you disconnect your internet, it still works.



> 💡 **Built for:** Students, developers, junior SOC analysts, and everyday internet users who want fast, trustworthy security checks without risking their privacy.



---



## 🛠️ The 4 Security Labs



| Lab | What It Does | Why It Matters |

| :--- | :--- | :--- |

| **🔗 URL Phishing Inspector** | Detects suspicious TLDs, IP-based hosts, homograph/punycode tricks, excessive subdomains, and credential-luring keywords. | Catch phishing links *before* clicking or sharing them. |

| **🔑 Password & Entropy Lab** | Calculates real-time Shannon entropy, character pool strength, estimated crack time, and common pattern weaknesses. | Test passwords safely without ever sending them over a network. |

| **🛡️ HTTP Security Headers Auditor** | Audits pasted response headers (`CSP`, `HSTS`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and more) with clear severity scoring. | Spot missing web defenses in seconds during dev or pentest reviews. |

| **🧬 Hash & Integrity Lab** | Generates and verifies **SHA-256 / SHA-384 / SHA-512** digests directly via the native Web Crypto API. | Confirm downloaded files or payloads haven't been tampered with. |



### ✨ Bonus Built-in Capabilities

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

```



---



## ⚡ Quick Start in 10 Seconds



### Option 1: Use Live (Zero Setup)

Open the live deployment directly in your browser:

👉 **[https://meet-jasoliya.github.io/cipherguard/](https://meet-jasoliya.github.io/cipherguard/)**



### Option 2: Run Locally / Offline

```bash

# Clone the repository

git clone https://github.com/Meet-Jasoliya/cipherguard.git



# Open the single file in any browser (no npm install, no build step!)

cd cipherguard

start index.html   # Windows (use `open index.html` on macOS, `xdg-open index.html` on Linux)

```



---



## 🗺️ Roadmap



- [x] Core 4 client-side security labs (URL, Password, Headers, Hash)

- [x] Local audit history (`localStorage`) + JSON/Markdown report exports

- [x] Decoupled AI Co-Pilot drawer in **Standby (OFF)** mode

- [ ] Expanded phishing heuristics & IDN homograph detection rules

- [ ] Automated edge-case test suite (zero-dependency runner)

- [ ] Optional BYOK **AI Co-Pilot** integration for plain-English remediation advice

- [ ] PWA support for one-click offline desktop/mobile install



---



## 🤝 Contributing



Contributions are welcome! Whether it's sharpening a phishing detection rule, adding a new security header check, improving accessibility, or reporting a bug:



1. Fork the repository

2. Create a feature branch (`git checkout -b feat/new-header-check`)

3. Commit your changes (`git commit -m "Add Permissions-Policy grading rule"`)

4. Push and open a Pull Request



---



## 👨‍💻 Author & License



<div align="center">



Built with curiosity and privacy in mind by **[Meet Jasoliya](https://github.com/Meet-Jasoliya)**  

[![GitHub](https://img.shields.io/badge/GitHub-Meet--Jasoliya-181717?style=flat-square&logo=github)](https://github.com/Meet-Jasoliya)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Meet_Jasoliya-0A66C2?style=flat-square&logo=linkedin)](https://in.linkedin.com/in/meet-jasoliya-vii07)



Distributed under the **MIT License** — free to use, learn from, modify, and self-host.



<!-- Animated Wave Footer -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50:0ea5e9,100:0f172a&height=110&section=footer" alt="Footer Wave"/>



</div>
