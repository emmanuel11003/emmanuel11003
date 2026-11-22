<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Emmanuel J Joseph — Computer Science (Hons), Android TV Systems, Full-Stack Web & Visual Design" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <a href="https://github.com/emmanuel11003/VYNTRA-TV-launcher"><img src="https://img.shields.io/badge/Flagship-VYNTRA_TV_Launcher_v7.2-0284C7?style=flat-square&logo=android&logoColor=white" alt="VYNTRA TV Launcher" /></a>
  <a href="mailto:iamemmanueljjoseph@gmail.com"><img src="https://img.shields.io/badge/Email-iamemmanueljjoseph%40gmail.com-1E293B?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Kerala%2C_India-059669?style=flat-square" alt="Kerala, India" />
</p>

<br />

I'm a **BSc Computer Science (Honours)** student at the College of Applied Science, Puthuppally (Kerala, India). I engineer lightweight, offline-first **Android TV system software** and structured **full-stack web applications**, combining systems-level optimization with visual craft from my graphic design and photo/video editing work at **Rhino Edits**.

---

## Featured Work

### 01 · [`VYNTRA-TV-launcher`](https://github.com/emmanuel11003/VYNTRA-TV-launcher) — *Offline Android TV / Google TV Launcher*

A standalone, **100% offline** Android TV launcher (`com.emmanuel.tvhome` v7.2, `minSdk 26`, `targetSdk 34`, **zero `INTERNET` permission**) unifying a tvOS-inspired liquid glass Home screen, built-in Quick Settings with Sleep Timer, Notification Center, Remote Button Mapper, self-healing key services, and a `37 KB` local Wi-Fi Phone Wallpaper Sync companion app — tuned for **Haier MatrixTV DE 55"** (`HR9676EUF`, Cortex-A55 / Mali).

<div align="center">
  <a href="https://github.com/emmanuel11003/VYNTRA-TV-launcher">
    <img src="https://raw.githubusercontent.com/emmanuel11003/VYNTRA-TV-launcher/main/docs/screenshots/home.png" alt="VYNTRA TV Launcher Home Screen" width="100%" />
  </a>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/vyntra-stats-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/vyntra-stats-light.svg" />
    <img alt="VYNTRA TV Launcher Performance Benchmarks: 689 KB Release APK, 1.11% Jank, 18 ms P99 Frame Time, 343/343 Unit Tests" src="./assets/vyntra-stats-dark.svg" width="100%" />
  </picture>
</div>

<br />

<details>
<summary><strong>Explore additional screens &amp; build pipeline</strong></summary>

<br />

| Quick Settings & Sleep Timer | Notification Center |
| :---: | :---: |
| ![Quick Settings](https://raw.githubusercontent.com/emmanuel11003/VYNTRA-TV-launcher/main/docs/screenshots/quick-settings.png) | ![Notification Center](https://raw.githubusercontent.com/emmanuel11003/VYNTRA-TV-launcher/main/docs/screenshots/notifications.png) |

| Launcher Settings & Button Mapper | Local Wi-Fi Phone Wallpaper Sync (`37 KB` APK) |
| :---: | :---: |
| ![Launcher Settings](https://raw.githubusercontent.com/emmanuel11003/VYNTRA-TV-launcher/main/docs/screenshots/launcher-settings.png) | ![Wallpaper Sync](https://raw.githubusercontent.com/emmanuel11003/VYNTRA-TV-launcher/main/docs/screenshots/wallpaper-sync.png) |

- **Build & Optimization Pipeline:** Java 17, R8/ProGuard minification, `aapt2` resource name collapsing & value deduplication, Zopfli recompression, APK Signature Scheme v2-only packaging, and automated `720 KB` size gating.
- **Verification:** `48` JVM unit test suites (`343` passing tests), `0` Android Lint errors, `gfxinfo` / `meminfo` profiling (`45.4 MB → 39.4 MB` PSS, `0` slow UI thread / missed vsync frames).

</details>

<br />

### 02 · `StackLink` — *Multi-Branch Campus Library Network* `Private · Academic`

A production-structured college library network system connecting multiple campus branches into a unified catalog without heavy framework overhead.

| Layer | Implementation Highlights |
| :--- | :--- |
| **Stack** | PHP 8+, MySQL 8 / MariaDB, HTML5, CSS3, JavaScript (ES6+) |
| **Access & Workflow** | 3-tier **RBAC** (Student, Librarian, Admin), atomic 14-day circulation ledger, FIFO reservation queues, overdue fine tracking, CSV exports, and global audit logs |
| **UX & Discovery** | Camera-assisted **QR self-checkout**, browser **Web Speech** voice search, collaborative-filtering book recommendations, exam paper moderation hub, and Material 3 / Cupertino UI |

---

## Technical Stack & Craft

| Domain | Technologies & Focus |
| :--- | :--- |
| **Android & TV Systems** | Java 17 · Android SDK (`API 26–34`) · R8 / ProGuard · `aapt2` · Zopfli · ADB · Accessibility & Key Services · JUnit 4 |
| **Full-Stack Web** | PHP 8+ · MySQL / MariaDB · JavaScript (ES6+) · HTML5 / CSS3 · RBAC · Web Speech API · QR Workflows |
| **Tooling & QA** | Git · Gradle · PowerShell · Bash / Shell · Android Lint · Software Testing (STLC / QA) · `gfxinfo` / `meminfo` Profiling |
| **Design & Visual Media** | UI/UX Design Systems (Liquid Glass, Material 3, Apple HIG) · Motion & Typography · Photo/Video Editing (**Rhino Edits**) |

---

## Engineering Principles

- **Offline-first & zero-bloat:** Ship only what runs on device—no hidden telemetry, no unnecessary permissions, strict binary size budgets.
- **Measure before shipping:** Profile frame timings, memory PSS, lint cleanliness, and automated tests rather than guessing at performance.
- **Design is part of the system:** Typography, spring motion, focus states, and visual hierarchy are engineered alongside the backend and build pipeline.

---

<p align="center">
  <sub>Open to collaborating on Android TV tooling, lightweight systems, and clean web interfaces — <a href="mailto:iamemmanueljjoseph@gmail.com">get in touch</a>.</sub>
</p>
