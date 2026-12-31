# `r121` SITE & GUIDE DELTA NOTES (`DELTA-NOTES.md`)

- **Commission:** `GO-UI-A1-PERF` + `GO-UI-FILE-R121` + `GO-UI-DOCCURRENCY` — A1 Narrow-Width Speed Cured + Board Items `D16`–`D19` + Full Document Currency Pass, adopted by Earie 15:30 ET 31 Dec 2026 (&ldquo;Adopt — file r121 and publish&rdquo;).
- **Programme Status:** **C5 COMPLETE (Board 24 of 24) + Walkthrough Items `D8`–`D19` Adopted & Filed + A1 Carried Named Limitation CURED.**
- **Filed Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r121.html`
  - **Exact Size:** `15,248,382 B` (`15248382` bytes)
  - **SHA-256:** `690f7b018604fb03eaead9403bc76c93e3bcdb81006b9a0029479507e61cf6b1`
  - **Baseline Superseded:** `ESSE-Equinetics-Platform-v6-r120.html` (`15,227,447 B`, `sha256 fa99716fcfab62a57c04a3d5e2ebdacfe2eb411cb355f88224f1a6b68356d215`, retired unchanged to `Archive/retired/`)
- **Records Retention Standard:** **Five years everywhere**.

---

## 1. What Changed in `r121` (`GO-UI-A1-PERF` · A1 + Board `D16`–`D19`)

1. **A1 Named Limitation CURED (`DA → BD` `1060×960` `≤ 1,000 ms`):** Digital Assets → BD Trader Pro at `1060×960` now settles in **535 ms** median in-page rAF (`547 / 502 / 535 ms`, `0` late moves) and **889 ms** median external polling (`889 / 1,038 / 884 ms`, `0` late moves) — well under the 1-second standard. Cold entry measures `2,560 ms` (`384 ms` faster than `r120`). BD 3-column cockpit grid and A2 entry-view order ticket remain intact at both widths.
2. **D16 Emergency Pause Visibility &amp; Operability:** Always-visible `Emergency Pause` pill in BD Trader Pro (`#d16-bd-pause-btn`) and Compliance (`#d16-co-pause-btn`) with Tier 2 confirmation dialog, canonical `HALTED` state, Modify refused, New Position (`Confirm and Send`) refused, Cancel allowed, resting orders locked `HALTED — WILL NOT FILL`, and clean Resume.
3. **D17 All Simulated-Data Notices Removed:** Every rendered `simulated` / `SIMULATED` banner, badge, pill, and inline label removed across all 7 rooms (`0 / 0 / 0 / 0 / 0 / 0 / 0` live rendered-text census at `1440×960`).
4. **D18 Household-in-Force + OS Integration Consolidation:** `.osbus-strip` removed from room bodies and consolidated under the right-hand Household dropdown in every room&rsquo;s New Header (working Account profile selector, Household net worth `$6,775,064`, Annual income `$202,200`, Ledger state `CORAL · November Ledger open`, Shared audit events, Property account).
5. **D19 New Header Moved Up:** New Header sits directly beneath the next closest component above in every room (`17 px` directly beneath `"Feed paused — Resume feed"` in Adviser, zero dead gap).
6. **Full Document Currency Pass (`GO-UI-DOCCURRENCY`):** Fresh `r121` captures taken directly from filed `ESSE-Equinetics-Platform-v6-r121.html` (`captures-r121/`, `shaMatch: true`, `0` errors), embedded in Guide Chapters Ch01, Ch03, Ch05, Ch06, Ch09; all 9 Guide Chapters + Property Pro Books Supplement synced **byte-identical** between live site and Mac `Guides & Documents/` (single source); `Walkthrough-Checklist-Full-261-r121.html`, `Sample-Documents-Index.html`, `Esse-Platform-Operation-Outline-2026-12-31.md`, `docs/*`, `WALKTHROUGH-LIST.md`, `CHANGELOG-UNIF.md`, and both copies of `Esse-Platform-Version-Register.md` refreshed to `r121`.

---

## 2. Published File Inventory (Verified On Disk)

| File (in `site-publish-r121/`) | Exact Size | SHA-256 (12) |
| --- | ---: | --- |
| `ESSE-Equinetics-Platform-v6-r121.html` | 15,248,382 B | `690f7b018604…` |
| `index.html` | 9,403 B | `227d398a7976…` |
| `index-designed-r121.html` | 9,403 B | `227d398a7976…` |
| `Guide-Ch01-AMM-v3-A4-R65.html` | 33,664,726 B | `408a44bf3445…` |
| `Guide-Ch02-REM-v3-A4-R65.html` | 17,364,152 B | `da3dd2c032a1…` |
| `Guide-Ch03-BD-v3-A4-R65.html` | 18,875,549 B | `a27dc77651b4…` |
| `Guide-Ch04-DA-v3-A4-R65.html` | 11,194,195 B | `3bd2877e54d8…` |
| `Guide-Ch05-PM-v3-A4-R65.html` | 20,364,325 B | `71532eec49a8…` |
| `Guide-Ch06-CO-v3-A4-R65.html` | 29,849,042 B | `e601fba9c986…` |
| `Guide-Ch07-CLI-v3-A4-R65.html` | 3,903,822 B | `c28513bd5c8d…` |
| `Guide-Ch08-CUS-v3-A4-R65.html` | 10,374,443 B | `64f670299f5a…` |
| `Guide-Ch09-CLIENT-v3-A4-R65.html` | 10,376,184 B | `dc49e74bea79…` |
| `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html` | 72,423,253 B | `efc4f5a50b88…` |
