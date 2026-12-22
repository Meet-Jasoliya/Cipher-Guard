<div align="center">

<!-- Minimal Dark Galaxy Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:0f172a,100:0d1117&height=170§ion=header&text=CipherGuard&fontSize=56&fontColor=f8fafc&fontAlignY=42&desc=Zero-Trust%20Client-Side%20Cybersecurity%20Auditor&descAlignY=70&descSize=16&descColor=94a3b8" alt="CipherGuard Header"/>

<!-- Clean Subtitle + Compact Stat Line -->
<p>
  <code>@Meet-Jasoliya/Cipher-Guard</code>  • 
  <code>100% Client-Side</code>  • 
  <code>Zero Servers</code>  • 
  <code>AI: Standby (OFF)</code>
</p>

<!-- Minimal Dark Badges (No Stray Underlines) -->
<p>
  <a href="https://meet-jasoliya.github.io/Cipher-Guard/"><img src="https://img.shields.io/badge/LIVE_DEMO-0EA5E9?style=flat-square&logo=githubpages&logoColor=white" alt="Live Demo"/></a>
  <a href="https://github.com/Meet-Jasoliya/Cipher-Guard/blob/main/LICENSE"><img src="https://img.shields.io/badge/MIT_LICENSE-1E293B?style=flat-square&logo=opensourceinitiative&logoColor=22C55E" alt="MIT License"/></a>
  <img src="https://img.shields.io/badge/DEPENDENCIES-ZERO-1E293B?style=flat-square&logo=lightning&logoColor=F59E0B" alt="Zero Dependencies"/>
  <img src="https://img.shields.io/github/stars/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=0EA5E9&labelColor=0F172A" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=6366F1&labelColor=0F172A" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=F59E0B&labelColor=0F172A" alt="Issues"/>
  <img src="https://img.shields.io/github/last-commit/Meet-Jasoliya/Cipher-Guard?style=flat-square&color=22C55E&labelColor=0F172A" alt="Last Commit"/>
</p>

<!-- Table of Contents -->
<p>
  <a href="#01-overview--mission">Overview</a>  • 
  <a href="#02-security-labs">Labs</a>  • 
  <a href="#03-architecture--privacy">Architecture</a>  • 
  <a href="#04-quick-start--usage">Quick Start</a>  • 
  <a href="#05-project-structure">Structure</a>  • 
  <a href="#06-security-policy--limitations">Security</a>  • 
  <a href="#07-roadmap">Roadmap</a>  • 
  <a href="#08-contributing--code-of-conduct">Contributing</a>  • 
  <a href="#09-acknowledgements--license">License</a>
</p>

</div>

---

### `01`  Overview & Mission

Most free online security checkers have a hidden trade-off: **they require sending suspicious URLs, passwords, or server headers to a third-party backend.**

**CipherGuard** is a zero-dependency, single-file cybersecurity auditor built to run **100% locally in the browser**. No backend, no database, no tracking cookies, and no mandatory API keys. Its optional **AI Co-Pilot** stays **Standby (OFF)** by default so zero external requests happen during routine audits.

* **Primary users:** Students, developers, junior SOC analysts, and everyday users checking basic security hygiene.
* **Deployment model:** Static hosting via GitHub Pages or direct offline execution from disk.

---

### `02`  Security Labs

<table>
  <tr>
    <td width="50%" valign="top">
      <br/>
      <strong><code>>_</code> URL Phishing Inspector</strong>
      <br/><br/>
      Flags suspicious TLDs, raw IP hosts, punycode/homograph patterns, excessive subdomains, and credential-harvesting keywords before opening links.
      <br/><br/>
      <code>LOCAL HEURISTICS</code>   <code>ZERO NETWORK</code>
      <br/><br/>
    </td>
    <td width="50%" valign="top">
      <br/>
      <strong><code>>_</code> Password & Entropy Lab</strong>
      <br/><br/>
      Computes Shannon entropy, character-set coverage, estimated crack-time ranges, and common pattern weaknesses on-device.
      <br/><br/>
      <code>SHANNON ENTROPY</code>   <code>100% PRIVATE</code>
      <br/><br/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <br/>
      <strong><code>>_</code> HTTP Headers Auditor</strong>
      <br/><br/>
      Evaluates pasted response headers (<code>CSP</code>, <code>HSTS</code>, <code>X-Frame-Options</code>, <code>Referrer-Policy</code>, <code>Permissions-Policy</code>) with severity scoring.
      <br/><br/>
      <code>DEFENSE SCORING</code>   <code>DEV & SOC</code>
      <br/><br/>
    </td>
    <td width="50%" valign="top">
      <br/>
      <strong><code>>_</code> Hash & Integrity Lab</strong>
      <br/><br/>
      Generates and verifies <code>SHA-256</code>, <code>SHA-384</code>, and <code>SHA-512</code> digests via the browser's native Web Crypto API.
      <br/><br/>
      <code>WEB CRYPTO API</code>   <code>OFFLINE-READY</code>
      <br/><br/>
    </td>
  </tr>
</table>

* **Audit history:** Saved locally in `localStorage` with one-click **JSON** and **Markdown** exports.
* **AI Co-Pilot drawer:** Decoupled and **OFF** by default; structured for future opt-in Bring-Your-Own-Key (BYOK) workflows.

---

### `03`  Architecture & Privacy

```text
  [ Browser Input ] ──► [ Pure HTML / CSS / JS Engine ] ──► [ Local Results ]
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
       [ localStorage History ]            [ JSON / MD Export ]

       [ AI Co-Pilot Drawer ] ──► Standby (OFF) • Zero External Calls
