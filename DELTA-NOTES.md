# `r112` SITE & GUIDE DELTA NOTES (`DELTA-NOTES.md`)

- **Commission:** `GO-SITEPUBLISH-R112-GUIDE` (30 Dec 2026) — publishes the filed `r112` platform build together with its complete guide pass.
- **Filed Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r112.html`
  - **Exact Size:** `14,990,954 B` (`14990954` bytes)
  - **SHA-256:** `37b508b615388c4bef83cebbc82c12cf14dbca2a012b42e53248c5c9514d80b2`
  - **Baseline Superseded:** `ESSE-Equinetics-Platform-v6-r111.html` (`14,981,906 B`, `sha256 60cc9920e8646ec4aac71b6b4c544b1b9dd384bba34ecc8cd5717b3c8b96ace1`)
- **Records Retention Standard:** **Five years everywhere**. All households, accounts, trades, AUM figures, claims, and compliance records are **sample demo purposes only**.

---

## 1. Guide Pass Completed Against Filed `r112`

1. **A1 Room-Switch Speed & 4,500 ms Heading Stability (`Guide-Ch01`–`Guide-Ch07`, `WALKTHROUGH-PACK`):**
   - Documented that workspace switches settle cleanly under the 1-second standard with zero heading movement across a 4,500 ms observation window at both 1440 px and ~1060 px widths.
   - **Named limitation stated honestly (Earie's disposition ruling, 30 Dec 2026):** **Digital Assets → BD Trader Pro at ~1060 px** measures approximately **1.14 s** (approver-measured median) against the 1-second standard. It does not meet the 1-second standard and is carried as a named limitation for a future performance pass (at 1440 px, Digital Assets → BD Trader Pro passes comfortably under 1 second).
2. **A2 BD Order Entry at Working Width (~1060 px) (`Guide-Ch03-BD-v3-A4-R65.html`):**
   - Documented that BD Trader Pro's Order Entry ticket (Market/Limit, Quantity, Confirm and Send) is fully in view at entry at ~1060 px with 0 scrolling, while the 1440 px three-column cockpit remains unchanged.
   - Embedded 2 filed-`r112` captures (`r112-BD-entry-1060.png`, `r112-BD-entry-1440.png`), each explicitly labelled `source platform r112`.
3. **Property Pro Books Supplement (`Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html`, Amendment 30 Dec 2026):**
   - Updated `<title>`, visible `<header>` / intro build-of-record lines, and embedded `supp-payload` `meta` (`build`, `platform_file`, `platform_bytes`, `platform_sha256`, `capture_provenance`, `r112_delta_note`) to filed `v6-r112` (`14,990,954 B`, `sha256 37b508b615388c4bef83cebbc82c12cf14dbca2a012b42e53248c5c9514d80b2`), summarizing `r109–r112` changes including the `DA → BD @ ~1060 px` named limitation.
   - Kept all embedded historical capture provenance labels (`r64` / `r105` / `r106`) truthful — no historical capture was relabelled to `r112`.
   - **Divergence reconciled:** The `72 MB` unified-set copy is the current supplement (it carries the full re-shot captures, `sourceBuild`, and audit-trail updates; the `12,307,842 B` Desktop copy was the untouched 24 Dec `r64` `deepseek-docpass2` original). The exact same updated `r112` bytes (`72,422,644 B`, `sha256 4f90fb271b12…`) are now written to both `site-publish-r112/` and `~/Desktop/Esse Genesis Project/Guides & Documents/` and published to the live site.
4. **Paperwork Corrections:**
   - Updated every chapter header's build-of-record line (Ch01–Ch09) to `ESSE-Equinetics-Platform-v6-r112.html` (`14,990,954 bytes`, `sha256 37b508b615388c4bef83cebbc82c12cf14dbca2a012b42e53248c5c9514d80b2`).
   - Preserved all historical capture provenance labels (`source platform r105`, `r106`, `r111`) untouched — only newly taken `r112` captures carry `source platform r112`.
   - Rewrote this file against the filed `r112` with exact on-disk sizes and hashes below.

---

## 2. Filed `r112` Captures (`captures-r112/`, `shaMatch: True`)

| Capture File | Viewport | Bytes | SHA-256 (16) | State Captured (Filed `r112`) |
| --- | --- | ---: | --- | --- |
| `r112-BD-entry-1060.png` | 1060×820 | 437,743 B | `c325525f70ebc8de` | Filed r112: BD Trader Pro entry at 1060x820 (0 scroll) showing full Order Entry ticket (Market/Limit, Quantity, Confirm and Send) in view at entry |
| `r112-BD-entry-1440.png` | 1440×960 | 610,537 B | `6d44b69e5cfc25c1` | Filed r112: BD Trader Pro entry at 1440x960 (0 scroll) showing unchanged three-column cockpit and bottom Order Entry ticket |

---

## 3. Published File Inventory (Verified On Disk at Close-Out)

| File (in `site-publish-r112/`) | Exact Size | SHA-256 (12) |
| --- | ---: | --- |
| `ESSE-Equinetics-Platform-v6-r112.html` | 14,990,954 B | `37b508b61538…` |
| `index.html` | 9,403 B | `951b8e297183…` |
| `index-designed-r112.html` | 9,403 B | `951b8e297183…` |
| `Guide-Ch01-AMM-v3-A4-R65.html` | 28,677,371 B | `74ca95f66abd…` |
| `Guide-Ch02-REM-v3-A4-R65.html` | 16,625,081 B | `b9ae365c5d4d…` |
| `Guide-Ch03-BD-v3-A4-R65.html` | 15,789,584 B | `c8f86292204d…` |
| `Guide-Ch04-DA-v3-A4-R65.html` | 9,074,123 B | `f85062949647…` |
| `Guide-Ch05-PM-v3-A4-R65.html` | 17,638,928 B | `18d3f6189422…` |
| `Guide-Ch06-CO-v3-A4-R65.html` | 28,451,689 B | `7f31e7cb045a…` |
| `Guide-Ch07-CLI-v3-A4-R65.html` | 3,109,069 B | `025e5f9696d4…` |
| `Guide-Ch08-CUS-v3-A4-R65.html` | 10,373,412 B | `5e950348adc2…` |
| `Guide-Ch09-CLIENT-v3-A4-R65.html` | 9,030,157 B | `60d781752457…` |
| `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html` | 72,422,644 B | `4f90fb271b12…` |
