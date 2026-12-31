# `r120` SITE & GUIDE DELTA NOTES (`DELTA-NOTES.md`)

- **Commission:** `GO-UI-HEADER` + `GO-UI-HEADER-FILE` — Unified Gold New Header (`D13`), Household-in-Force Dropdown (`D14`), and BD Single-Line Control Bar (`D15`), adopted by Earie 07:54 ET 31 Dec 2026 (&ldquo;Adopt — file r120 and publish&rdquo;).
- **Programme Status:** **C5 COMPLETE (Board 24 of 24) + Walkthrough Items `D8`–`D15` Adopted & Filed.**
- **Filed Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r120.html`
  - **Exact Size:** `15,227,447 B` (`15227447` bytes)
  - **SHA-256:** `fa99716fcfab62a57c04a3d5e2ebdacfe2eb411cb355f88224f1a6b68356d215`
  - **Baseline Superseded:** `ESSE-Equinetics-Platform-v6-r119.html` (`15,189,103 B`, `sha256 d8de5423504961d25f4dddf7897ada9ca265f81432e275c09a3c86647cacf8e0`, retired unchanged to `Archive/retired/`)
- **Carried Named Limitation (Earie&rsquo;s disposition ruling, 30 Dec 2026):** **Digital Assets → BD Trader Pro at ~1060 px** measures approximately **1.14 s** (approver-measured median) against the 1-second standard. It does not meet the 1-second standard and is carried honestly as a named limitation for a future performance pass (passes under 1 s at 1440 px; all other routes pass under 1 s at both widths with zero heading movement over a 4,500 ms watch).
- **Records Retention Standard:** **Five years everywhere**. All households, accounts, trades, AUM figures, sample clients, daily valuations, staking events, margin/lending records, and biometric attestations are **sample / simulated demo purposes only**.

---

## 1. What Changed in `r120` (`GO-UI-HEADER` · Board Items `D13`–`D15`)

1. **Unified Gold 50% New Header Across All 7 Rooms (`D13`):** The gold 50% transparent pill header (`rgba(184, 134, 11, 0.5)`) replaces each room&rsquo;s title and removes room-level second sidebars and section bars, folding every former item into grouped header dropdowns with zero orphans. The global platform sidebar (`#r100-root`) is 100% untouched.
   - **Adviser &amp; Money Management:** Exact 8 pills (`Today`, `Households`, `Planning`, `Shelf`, `Portfolio`, `Tax`, `Reporting`, `Approvals`; former `Library` grouped under `Shelf` and `Reporting`), Dual-Core directly beneath (`8 px` gap).
   - **Real Estate Management:** Replaces `Dashboard` title bar (`.adv-top`), `#rem-view-title`, `.rem-subnav`, and removes the 16-item second sidebar (`.adv-sidebar`); all 21 former items live under 6 header dropdown groups.
   - **Portfolio Management:** Replaces `Esse ◆ Stage 5 — Unified Portfolio &amp; Tax` and incorporates `1 · Adviser workstation`, `2 · Client guided`, and `3 · States` directly as top-level header pills plus `Views ▾`, `Overview &amp; Path ▾`, `Analytics &amp; Tools ▾`.
   - **Digital Assets, BD Trader Pro, Compliance &amp; Operation, Client:** Identical gold 50% header with grouped dropdowns (`Health &amp; Gates` &amp; `Cybersecurity &amp; Privacy` direct pills in Compliance; BD 3-column cockpit grid and A2 order ticket intact).
2. **Household-in-Force Dropdown in Every Room (`D14`):** Right-aligned `Household: <current> ▾` dropdown pill mounted inside every room&rsquo;s New Header, always displaying the active household when closed and updating `#amm-hh` across all rooms on real click.
3. **BD Trader Pro Single-Line Control Bar (`D15`):** Collapsed the former 2-line (`64 px`) BD topbar onto one single `36 px` line at both `1440` and `1060` (`SBUX | LOAD | View: Account ▾ | Demo · Replay · Tour ▾ | SIMULATED DATA · DEMO | Replay · no file loaded | Tools ▾`), keeping simulated-data labelling visible and freeing cockpit space.
4. **Guide Pass &amp; Real `r120` Captures:** Captured all 7 header rooms directly from filed `ESSE-Equinetics-Platform-v6-r120.html` into `captures-r120/`, embedded them in Chapters 1, 2, 3, 4, 5, 6, and 9 (`source platform r120`), and updated all 9 chapters, `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html`, `docs/*`, and `index.html` to build-of-record `v6-r120` while preserving all historical capture provenance truthfully.

---

## 2. Published File Inventory (Verified On Disk)

| File (in `site-publish-r120/`) | Exact Size | SHA-256 (12) |
| --- | ---: | --- |
| `ESSE-Equinetics-Platform-v6-r120.html` | 15,227,447 B | `fa99716fcfab…` |
| `index.html` | 9,403 B | `718606df56d8…` |
| `index-designed-r120.html` | 9,403 B | `718606df56d8…` |
| `Guide-Ch01-AMM-v3-A4-R65.html` | 32,165,564 B | `18d02cf07879…` |
| `Guide-Ch02-REM-v3-A4-R65.html` | 17,363,173 B | `70db5c155152…` |
| `Guide-Ch03-BD-v3-A4-R65.html` | 17,373,468 B | `2d2885e5ecf0…` |
| `Guide-Ch04-DA-v3-A4-R65.html` | 11,193,193 B | `06eaffea7e07…` |
| `Guide-Ch05-PM-v3-A4-R65.html` | 19,701,363 B | `44e4d8c070a2…` |
| `Guide-Ch06-CO-v3-A4-R65.html` | 29,169,889 B | `366cee69b33d…` |
| `Guide-Ch07-CLI-v3-A4-R65.html` | 3,902,791 B | `b15f16b7891e…` |
| `Guide-Ch08-CUS-v3-A4-R65.html` | 10,373,412 B | `8293a18d3ce5…` |
| `Guide-Ch09-CLIENT-v3-A4-R65.html` | 9,739,768 B | `a80bdcf8f64e…` |
| `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html` | 72,422,466 B | `b429fb72d496…` |
