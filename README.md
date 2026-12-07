# Hi, I'm Hariom Singh 👋

**Security Researcher** — I build tooling for supply-chain security and web
application vulnerability research: finding the bugs before attackers do,
and automating the boring parts of that search.

## What I work on

- 🔍 **Supply-chain security** — package/dependency intelligence, CVE and
  license-risk surfacing, and detecting tampered releases via version-diff
  analysis across software registries.
- 🛡️ **Web application security** — static-analysis pipelines that triage
  real-world open-source code (WordPress plugins, etc.) for exploitable bug
  classes: missing auth checks, CSRF gaps, unauthenticated REST endpoints,
  and SQL injection.
- 🤖 **Security automation** — scanners, CI-driven discovery jobs, and
  alerting pipelines that turn one-off audits into continuous monitoring.

## Featured projects

### 🔬 [Registry Intelligence Platform](https://github.com/hunter78602/Library-Scanner-Pro)
Real-time package intelligence across 10 software registries (NPM, PyPI,
RubyGems, NuGet, Crates.io, Maven Central, GitHub, Packagist, Homebrew,
WordPress Plugins). Ships a Streamlit dashboard, a CLI, and background jobs
that continuously monitor enrolled packages, diff every new release against
the last known-good version, and alert on supply-chain-style tampering.

### 🧪 [web-cve-hunt](https://github.com/hunter78602/web-cve-hunt)
A static-analysis pipeline for finding candidate vulnerabilities in public
WordPress plugins — combines a fast regex triage pass with Semgrep AST/taint
analysis, and documents its own methodology and false-positive rate rather
than claiming unverified findings.

## Tech

`Python` `Streamlit` `PostgreSQL` `Semgrep` `GitHub Actions` `YAML rule
engines` `Slack/SMTP alerting`

## Find me

[![GitHub](https://img.shields.io/badge/GitHub-hunter78602-181717?style=flat&logo=github)](https://github.com/hunter78602)

Open to security research and software engineering opportunities.
