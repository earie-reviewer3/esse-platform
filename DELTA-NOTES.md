# `r123` SITE & GUIDE DELTA NOTES (`DELTA-NOTES.md`)

- **Commission:** `GO-UI-GLASS-ALIGN` + `GO-UI-FILE-R123` (adopted by Earie 23:41 ET 31 Dec 2026; approver verification PASS).
- **Filed Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r123.html`
  - **Exact Size:** `15,292,602 B` (`15292602` bytes)
  - **SHA-256:** `c920d17dbf0fb3cf2084f851425cf14711bd624cfe0fd79943a02b54edcfdca9`
  - **Baseline Superseded:** `ESSE-Equinetics-Platform-v6-r122.html` (`15,281,700 B`, `sha256 e07fff95…`, retired unchanged to `Archive/retired/`)
- **Records Retention Standard:** **Five years everywhere**.

## 1. What Changed in `r123` (`GO-UI-GLASS-ALIGN`)

1. **BD Trader Pro Glossy Glassmorphism:** Glossy glass look & feel across the whole BD workspace (`blur(16px) saturate(1.35)`, translucent warm-dark gradient, warm gold hairline border, ambient warm radial depth); 3-column cockpit grid and controls untouched.
2. **REM Left-Gap Closure & Tape Spacing:** Retired `56 px` `.adv-sidebar-slot` and `20 px` padding removed (`100 px` exact `0 px` spread); redundant `.adv-top` removed (`84 px → 54 px`).
3. **Portfolio Scroll-Shading Fix:** `.s5-ws .switcher` switched from `position: sticky` to `position: static` and sticky table headers disabled, eliminating scroll-shading overlays on *Actual vs Target*, *Breakdown*, and *Completeness*.
4. **Platform-Wide + Digital Assets + Client Left-Edge Alignment:** `0 px` spread in Adviser/REM/Client; `3 px` spread in PM/DA/Compliance; `0 px` horizontal overflow at `960` and `1440`; `16/16 PASS` Demo Walkthrough E2E re-run on filed `r123`.

## 2. Published File Inventory (Verified On Disk)

| File (in `site-publish-r123/`) | Exact Size | SHA-256 (12) |
| --- | ---: | --- |
| `ESSE-Equinetics-Platform-v6-r123.html` | 15,292,602 B | `c920d17dbf0f…` |
| `index.html` | 9,403 B | `214ac76ec64f…` |
| `index-designed-r123.html` | 9,403 B | `214ac76ec64f…` |
| `End-to-End-Demo-Walkthrough-r123.md` | 18,118 B | `dc17fa5ff743…` |
| `Guide-Ch01-AMM-v3-A4-R65.html` | 34,356,259 B | `8358190aa8df…` |
| `Guide-Ch02-REM-v3-A4-R65.html` | 18,183,915 B | `44f67d689ce1…` |
| `Guide-Ch03-BD-v3-A4-R65.html` | 19,652,597 B | `d2991cc9dd20…` |
| `Guide-Ch04-DA-v3-A4-R65.html` | 11,829,974 B | `57b36c0b47a1…` |
| `Guide-Ch05-PM-v3-A4-R65.html` | 21,016,709 B | `8dcf98b72738…` |
| `Guide-Ch06-CO-v3-A4-R65.html` | 29,850,866 B | `2727d3a41ed5…` |
| `Guide-Ch07-CLI-v3-A4-R65.html` | 3,905,483 B | `e9a6d6f3c5bb…` |
| `Guide-Ch08-CUS-v3-A4-R65.html` | 10,376,097 B | `e26cb9a952bb…` |
| `Guide-Ch09-CLIENT-v3-A4-R65.html` | 12,126,003 B | `f1448f877645…` |
| `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html` | 72,423,253 B | `39172463ee9f…` |
