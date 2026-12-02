# HSIIH Studio

**V0.0.1 BETA** — a desktop OSINT tool for public sources.

[Русский](README.md) · [Telegram](https://t.me/HSIIHprime) · [Website](https://uf0rs.studio/)

---

## Post

I've released **HSIIH Studio** — a desktop application for reconnaissance across public sources. Not browser tabs: its own window, dark theme, its own taskbar icon, and a dark title bar. The right-click button behaves like an application, not like a browser.

**What's inside**

- **65 public modules** — username, email, domains, IPs, phone numbers, geo, organisations, archives, public databases and web search. Including DuckDuckGo, WhatsMyName (profile sweep across 600+ sites), Shodan, BGP.he.net, crt.sh, urlscan.io, DNS-over-HTTPS, RIPEstat, GreyNoise, Internet Archive, SEC EDGAR, arXiv, OpenAlex and more.
- **Investigation graph** — relationships between the target, the checks and the findings are drawn in real time. The plan of checks is visible before you start; results arrive as they complete.
- **Four depth modes** — QUICK (8 checks), STANDARD (48), DEEP (96), MEGA (up to 1000).
- **Honest results** — a source answered 429 → retry, then an error. An error is never reported as "not found". Every finding carries a link to its source, the context and the time it was observed.
- **History and export** — every investigation is stored in SQLite together with its relationship graph; export to several formats, backups with validation.
- **Interface** — Russian, English and French; a muted dark theme with an accent colour picker that is remembered between launches.
- **Local** — settings, language, colour, concurrency, timeouts, retries and cache all stay on your machine.

**Installation**

Download `HSIIH_Studio_V0.0.1_BETA_x64.msi` (1.2 MB) and run it. The install is per-user — no administrator rights needed; the app goes into `%LOCALAPPDATA%\Programs\HSIIH Studio` and shortcuts are added to the Start menu and the desktop. The finish page offers to launch the app right away.

Python 3.10 or newer is required. Missing libraries are installed automatically on first run.

Checksum:

```
SHA-256: FBBB6E40BCF24151CB4A59C13BB4BF619E61DC9FC3AB124B738BBA34B1EA3AF8
```

**What it is for**

A tool for lawful research over public data: tracing links between accounts, collecting footprint on a domain, reconnaissance by IP, sweeping a username across hundreds of platforms. The sources are open and unauthenticated; their availability, rate limits and coverage vary. A result is not proof of truth — inspect its source, context, verification and observation time. Use it only for lawful research and only against data you are authorised to investigate.

**Limitations**

The engine does not bypass authentication, does not open private accounts or messages, does not exploit systems and does not run intrusive scans. Private and reserved IP addresses are never sent to public lookup modules.

---

## Credits

| | |
|---|---|
| **Developer** | [@uf0rs](https://github.com/uf0rs) |
| **WOPPS** | [github.com/uf0rs/wopps-agent](https://github.com/uf0rs/wopps-agent) |
| **Telegram** | [@HSIIHprime](https://t.me/HSIIHprime) |
| **Website** | [uf0rs.studio](https://uf0rs.studio/) |

---

## What this repository contains

This repository holds **the post and the ready-made installer** — no source code here.

- `HSIIH_Studio_V0.0.1_BETA_x64.msi` — the V0.0.1 BETA installer, 1.2 MB
- `README.md` / `README.en.md` — the post in Russian and English

A note on honesty: the MSI itself is a Python application installer, so it contains around 105 `.py` files — the engine needs its source code to run. There is no source code *in this repository*; the application's own system files do live inside the installer, which is normal for a Python distribution.
