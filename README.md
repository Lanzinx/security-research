# Security Research — Islan Ferreira

Public write-ups and proof-of-concept code for vulnerabilities I found,
reported through coordinated disclosure, and had published as CVEs.

Every finding here was reported privately to the vendor/CNA first and is
only published after the CVE is public, with no embargo in force. All
proof-of-concept code runs against local labs only (`127.0.0.1`) with
placeholder credentials — nothing here targets real systems.

## Findings

| CVE | Title | Severity | Credit |
| --- | --- | --- | --- |
| [CVE-2026-145523](CVE-2026-145523/) | Kunena: Stored XSS via [soundcloud] BBCode Tag | 8.6 High (CVSS 4.0) | Finder (sole credit) |
| [CVE-2026-146588](CVE-2026-146588/) | node-fetch: Credential Exposure via Cross-Port Redirect | 8.2 High (CVSS 4.0) | Finder (with a co-finder) |
| [CVE-2026-152632](CVE-2026-152632/) | PB Integrações: Missing Authorization via editSubscriptionAction | 7.1 High (CVSS 4.0) | Finder (sole credit) |
| [CVE-2026-136378](CVE-2026-136378/) | HikaShop: Open Redirect via Bypass of Redirect URL Validation | 5.1 Medium (CVSS 4.0) | Finder (sole credit) |

Each folder is self-contained: a technical write-up (`README.md`),
official references, and a reproducible proof of concept.

## Repository layout

```
.
├── CVE-2026-145523/
│   ├── README.md          # write-up
│   ├── paper/             # full technical paper (.md and .pdf)
│   └── poc/
│       └── kunena-xss-demo.html  # stored XSS demo (local lab only)
├── CVE-2026-146588/
│   ├── README.md          # write-up: root cause, impact, mitigation
│   └── poc/
│       ├── poc.mjs        # self-contained PoC (Node.js, local only)
│       └── package.json   # pins node-fetch@3.3.2 (vulnerable)
├── CVE-2026-152632/
│   └── README.md          # write-up
├── CVE-2026-136378/
│   ├── README.md          # write-up
│   ├── paper/             # full technical paper (EN + PT-BR, .md and .pdf)
│   └── poc/
│       ├── reproduce.sh   # curl reproduction against a local lab
│       └── check-url.mjs  # browser-side URL parsing check
├── LICENSE                # MIT (code)
└── README.md              # this file
```

## About

**Islan Ferreira** — Offensive Security Analyst / Pentester (Brazil).
Research focus: open-source libraries and Joomla extensions, with an eye
for incomplete fixes.

- GitHub: [@Lanzinx](https://github.com/Lanzinx)
- CVE records: [cve.org](https://www.cve.org/) — search "Islan Ferreira"

## Disclaimer

This repository is published for **educational and defensive purposes**:
to help developers understand the bugs, verify whether they are affected,
and test fixes. The proof-of-concept code is deliberately limited to local
lab environments with fictional domains and placeholder credentials. Do not
use it against systems you do not own or do not have explicit authorization
to test. The author is not responsible for misuse.

## License

- Code (PoCs, scripts): [MIT License](LICENSE).
- Write-ups and papers: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
  — you may share and adapt them with attribution to Islan Ferreira.
