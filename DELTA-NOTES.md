# `r113` SITE & GUIDE DELTA NOTES (`DELTA-NOTES.md`)

- **Commission:** `GO-UI-RETITLE-IAR` (30 Dec 2026) — retitles the former "Series 65" title throughout the platform and its documentation to **Investment Adviser Rules & Regulations** (short form **IAR Regs**, UK "Adviser" spelling per Earie's ruling of 30 Dec 2026), filed as `v6-r113` with guide + site published together in the same commission.
- **Filed Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r113.html`
  - **Exact Size:** `14,991,879 B` (`14991879` bytes)
  - **SHA-256:** `f9a8eef8ac02c1fc83c53f034ce7841062ae666fe9c74c66fdaf4019035b5175`
  - **Baseline Superseded:** `ESSE-Equinetics-Platform-v6-r112.html` (`14,990,954 B`, `sha256 37b508b615388c4bef83cebbc82c12cf14dbca2a012b42e53248c5c9514d80b2`, retired unchanged)
- **Records Retention Standard:** **Five years everywhere**. All households, accounts, trades, AUM figures, claims, and compliance records are **sample demo purposes only**.

---

## 1. What Changed in `r113` (`GO-UI-RETITLE-IAR`)

1. **Platform Retitle (`ESSE-Equinetics-Platform-v6-r113.html`, 118 TITLE/LABEL replacements):**
   - Sidebar launcher (`#unif-s65-entry` tooltip, `aria-label`, visible label) and Help & account menu item retitled to **`IAR Regs Library`**.
   - Library overlay header, reinstated-design banner, slice badges (`IAR REGS SLICE 1`–`7`), intro/notes/footer, tooltip copy, and audit log source strings retitled to **Investment Adviser Rules & Regulations (IAR Regs)** / **IAR Regs**.
   - All `r85`–`r99` scenario headings (`IAR Regs scenarios — slice 1`–`15`), `aria-label` attributes, record list headings (`IAR Regs records`), audit source (`"IAR Regs scenario"`), and library overlay references retitled cleanly.
   - Internal code identifiers, CSS selectors (`.r12-s65`, `.r59-s65`, `data-r12-open="s65"`), and code comments left untouched per commission scope; zero runtime regressions.
2. **Guide, Supplement & Site Documentation Retitle:**
   - `Guide-Ch01-AMM-v3-A4-R65.html`: all 24 TITLE/LABEL occurrences retitled (`IAR Regs Library`, `IAR REGS LIBRARY`, `Investment Adviser Rules & Regulations (IAR Regs) supplement` / `workflows`).
   - `docs/MIR-134`, `docs/MIR-135`, `docs/WALKTHROUGH-PACK` (`.md` + `.html` twins): all 10 TITLE/LABEL occurrences retitled (`IAR Regs Library`, `Investment Adviser Rules & Regulations (IAR Regs) supplement`).
   - All 9 guide chapters, `index.html`, and `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html` updated to build of record `v6-r113` (`14,991,879 B`, `sha256 f9a8eef8ac02c1fc83c53f034ce7841062ae666fe9c74c66fdaf4019035b5175`).
   - All historical capture provenance labels (`r64` / `r105` / `r106` / `r111` / `r112`) preserved truthfully — no historical capture was relabelled to `r113`.
   - **Carried Named Limitation (from `r112`, Earie's ruling 30 Dec 2026):** Digital Assets → BD Trader Pro at ~1060 px measures ~1.14 s approver-measured median against the 1-second standard, carried for a future performance pass (passes under 1 s at 1440 px; all other routes pass under 1 s at both widths with zero heading movement over a 4,500 ms watch).

---

## 2. Published File Inventory (Verified On Disk at Close-Out)

| File (in `site-publish-r113/`) | Exact Size | SHA-256 (12) |
| --- | ---: | --- |
| `ESSE-Equinetics-Platform-v6-r113.html` | 14,991,879 B | `f9a8eef8ac02…` |
| `index.html` | 9,403 B | `3645288b4cba…` |
| `index-designed-r113.html` | 9,403 B | `3645288b4cba…` |
| `Guide-Ch01-AMM-v3-A4-R65.html` | 28,677,518 B | `7c063359df99…` |
| `Guide-Ch02-REM-v3-A4-R65.html` | 16,625,081 B | `a51be837420f…` |
| `Guide-Ch03-BD-v3-A4-R65.html` | 15,789,584 B | `030bc75c48dd…` |
| `Guide-Ch04-DA-v3-A4-R65.html` | 9,074,123 B | `d34c37a44f4d…` |
| `Guide-Ch05-PM-v3-A4-R65.html` | 17,638,928 B | `4dd59b0cfb9c…` |
| `Guide-Ch06-CO-v3-A4-R65.html` | 28,451,689 B | `96eca56ee468…` |
| `Guide-Ch07-CLI-v3-A4-R65.html` | 3,109,069 B | `1517bb9ec923…` |
| `Guide-Ch08-CUS-v3-A4-R65.html` | 10,373,412 B | `99d39f277f26…` |
| `Guide-Ch09-CLIENT-v3-A4-R65.html` | 9,030,157 B | `9aee2ee24955…` |
| `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html` | 72,422,869 B | `48a2b3d8f81a…` |
