# GhostKey — Supply-Chain Trust-Exposure & Minimum-Cut Scanner

**Built by Team `brain.exe` | Cybersecurity Track**

Vulnerability (CVE) scanning alone can miss abandoned identity and domain-lifecycle risk. Modern applications rely on hundreds of third-party `npm` packages and automated GitHub Actions whose maintainers may let email domains expire or delete GitHub accounts over time—creating silent upstream trust exposure even when zero known CVEs exist.

**GhostKey** maps your project's dependency and CI/CD trust graph, verifies domain and owner lifecycle status using public registry signals, calculates downstream blast radius, and computes a **weighted minimum-cut remediation** to show the fewest changes needed to sever risky trust paths.

---

## Core Capabilities

- **Unified Trust Graph (`package-lock.json` + `.github/workflows/*.yml`):** Parses direct/transitive dependencies alongside CI workflow `uses:` references (flagging unpinned tags like `@main` or `@v1` vs. pinned 40-character commit SHAs).
- **Multi-Signal Lifecycle Verification:** Corroborates maintainer email domains and repository owners against **RDAP** (RFC 8056 status codes), **DNS-over-HTTPS MX records**, and **GitHub user APIs**.
- **Honest Risk Taxonomy:**
  - `AT RISK` — Confirmed expired/deleted domain (`redemptionPeriod`, `pendingDelete`, `NXDOMAIN` / missing MX) or missing GitHub owner.
  - `EXPIRING SOON` — Domains expiring within 60 days or mutable CI references on stale repositories.
  - `HEALTHY` — Active domains with valid MX/DNS records or SHA-pinned workflows.
  - `UNKNOWN` — Any lookup encountering timeouts, rate limits, or missing metadata (never misclassified as `AT RISK`).
- **Blast Radius & Weighted Minimum-Cut Solver:** Identifies all downstream packages and workflows connected to an exposed trust anchor and ranks the cheapest targeted fixes (`package.json` `overrides` or Action commit-SHA pins) to disconnect risky paths.
- **Hybrid Offline Snapshot + Live Lookup Mode:** Supports instant offline inspection via pre-scanned snapshots as well as real-time browser-based file uploads and read-only lookups.

---

## Responsible Verification & Scope Caveats

- **Trust Exposure ≠ Confirmed Takeover:** Public maintainer emails in npm metadata may differ from account login emails, and registry protections (2FA, WebAuthn/passkeys, and npm's expired-domain reset blocks) can prevent account compromise. GhostKey surfaces **trust exposure** for manual verification rather than claiming guaranteed exploitability.
- **Prior Art Acknowledgment:** Tools such as JFrog's `npm_domain_check`, `npq`, `subjack`, `zizmor`, and `Gato-X` address individual domain or CI checks. GhostKey unifies transitive npm dependencies, GitHub Actions, RDAP decay scoring, blast radius, and minimum-cut remediation in one interactive graph.
- **Passive Read-Only Checks:** GhostKey performs strictly passive public metadata queries and never attempts domain registration or account recovery.

---

## Quick Start (Windows / macOS / Linux)

### Prerequisites
- Node.js `v18+` and `npm`

### Run Locally
```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
