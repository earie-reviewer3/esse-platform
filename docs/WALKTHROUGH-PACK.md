# ESSE EQUINETICS PLATFORM — OWNER WALKTHROUGH PACK (`WALKTHROUGH-PACK.md`)

- **Commission:** `GO-UNIFICATION-WALKTHROUGH` (27 Dec 2026; updated to filed build `r112` on 30 Dec 2026) — prepared for Earie's final end-to-end walkthrough of the unified platform.
- **Filed Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r113.html` (`14,991,879 B`, `sha256 f9a8eef8ac02c1fc83c53f034ce7841062ae666fe9c74c66fdaf4019035b5175`; Version Register row `r112 — OF RECORD`; baseline superseded: `r111` (`14,981,906 B`, `sha256 60cc9920…`); `r108`/`r112` closed platform-wide no-ledger household withholding, Emergency Pause stopping fills & refusing Modify while allowing Cancel, single-dataset tallies, BD Watchlist expanded above Account/Equity, and IA-1/IA-5 verbatim rule quotes;`r112` adds D7 AUM five-figure visibility (all five figures on adviser/BD/CO views; segment-only on family/partners/HNW/institutional views with zero-leak exports) and the D2 pop-up paint/hit-test sweep across masthead and shell controls (Suites 01–05 all PASS). `r112` adds C3 active rule-citation pop-ups (52/52 Register rules covered, 0 named gaps) and C2 Marketing Claims & Disclosures Library (DC-07 · IA-3 / BD-4) wired to Communications Surveillance (Suites 01–05 all PASS).).
- **Source:** Finalised guide set (`~/deepseek-unification/guide/Guide-Ch01`…`Guide-Ch09` + `Walkthrough-Checklist-Supplement-PropertyProBooks-r65.html`), `GUIDE-FINAL-RESULTS.md`, `CHANGELOG-UNIF.md`, `UI-RESULTS.md`, `REAUDIT.md`, `RESTORE-ADDENDUM.md`, and `ABSENT-137-Decision-Sheet.md`.
- **Records Retention Standard:** **Five years everywhere** (Earie's standing ruling, 7 Dec 2026).
- **Simulated Data Notice:** Every household, figure, trade, property, token, and compliance item checked in this pack is **sample demo purposes only**.
- **Tag Legend:** Steps marked **`BUILD-DEPENDENT`** depend on screens or fixes landing in the final Unification build and must be checked live against the finished build SHA. Steps marked **`GROUP H`** are owner decisions or measurements addressed during this walkthrough (not built ahead of time).

---

## 0. Pre-Walkthrough Gate & Platform Shell

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **0.1** | Platform Launch & Shell (`#r100-nav`) | Open the approved unified build in Chrome at `1440×960` and `~960px` wide (and 200% zoom `720px`). | Zero console errors, zero page errors; left `#r100-nav` rail shows 7 workspaces (no CLI tab); no horizontal overflow at 200% zoom (`AUD-28`); room-switch latency `≤1,000 ms` with zero heading movement over a 4,500 ms watch (named limitation per Earie's ruling 30 Dec 2026: Digital Assets → BD Trader Pro at ~1060 px measures ~1.14 s approver median and is carried for a future performance pass) and smooth frame rate `≥30 fps` (`AUD-19`/`AUD-20`). | **`BUILD-DEPENDENT`** |
| **0.2** | Shell Flags & Honesty Labels | Inspect top-bar flags on fresh boot and monetary KPI cards across all 7 rooms. | `Feed paused`, `Scenario: Off`, `Motion: Off`, `Guidance: Off` all boot **OFF** (`AUD-04`/`AUD-23`); every simulated monetary card carries an adjacent simulated/sample honesty label (`AUD-27`). | **`BUILD-DEPENDENT`** |
| **0.3** | Global Search (`#r7-search-input`) & Guided Journeys | Search `"W-1"` and `"PC-03"` and press `Enter`; check guided journey entry points in all 7 rooms. | Both `"W-1"` and `"PC-03"` match and open their target drawer/workspace on `Enter` (`AUD-05`/`AUD-21`); guided journey entry points exist in all 7 rooms (`AUD-30`). | **`BUILD-DEPENDENT`** |
| **0.4** | Records Retention Banner / Notices | Check retention wording on exit notices, compliance screens, and guide chapters. | **Five years everywhere** as the firm standard (statutory SEC Rule 17a-4 quotes clearly labelled as rule text only, never firm default). | Standard |

---

## 1. Room 1 — Adviser & Money Management (`Guide-Ch01-AMM`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **1.1** | AMM · Today Board (`Ch01AM-img01`, `DR-01`) | Inspect Today board opening layout, net worth `$6,775,064` (`$8,300,100 − $1,525,036`, **sample demo purposes only**), and delta arrow/colour on `+$54,636`. | Reconciled net worth matches Source Drawer (`AUD-10`/`AUD-26`); positive delta renders green with `▲` arrow (`AUD-08`); no `$88,900` double-count (`MIR-153`). | **`BUILD-DEPENDENT`** |
| **1.2** | AMM · Tier 1 Undo Toast (`Ch01AM-img05`, `DR-02`) | Dismiss an alert at `960px` width and check the Undo toast. | Toast reads `"Alert dismissed — this was reversible."` and the `Undo` link is fully clickable without overlap from the assistant button (`#r76-orb`). | **`BUILD-DEPENDENT`** |
| **1.3** | AMM · Assistant Orb (`#r76-orb`) & State Filter | Open assistant, dismiss a card, click `Open`, press `Escape`; filter state `<select>` (`Open`, `Document outstanding`). | Card dismisses cleanly (`AUD-06`), `Open` stays in-platform, `Escape` closes panel (`AUD-14`), state filter narrows rows (`AUD-07`). | Standard |
| **1.4** | AMM · Billing Maker-Checker & Seat Switch (`DR-05`, `DR-06`) | Attempt self-approval on billing run, then switch to second seat and check stamp/role wording. | Self-approval refused; second-seat check succeeds. Approver/Earie confirms `OPEN` rulings on `"Supervisor"` vs `"Compliance Officer"` (`DR-06`) and real clock vs `27 Nov 2026` sample clock (`DR-05`). | **`BUILD-DEPENDENT`** |
| **1.5** | AMM · Restored OPS-005 Fee Engine (`Ch01AM-img19`) | Follow the restored route to `OPS-005` `"Fee engine"` (`Adviser Firm Operations — Epic #424`). | Both the route and the `OPS-005` Fee engine panel render cleanly (`RESTORE-ADDENDUM` item 2); guide placeholder `Ch01AM-img19.png` ready to capture. | **`BUILD-DEPENDENT`** |
| **1.6** | Platform Page (`#/platform`, `Ch01AM-img31`) | Open `#/platform` in headed Chrome. | Kicker, H1 `"Seven rooms. One record. One session."`, lede, and all 7 room cards paint cleanly (`RESTORE-ADDENDUM` item 6 — headed re-shot closes placeholder `Ch01AM-img31.png`). | **`BUILD-DEPENDENT`** |
| **1.7** | AMM · Source Drawer & Browser Back (`AUD-24`, `AUD-26`) | Open `"HOUSEHOLDS' NET WORTH"` Source Drawer, confirm `Export` button, press Browser Back. | Drawer shows `$8,300,100 − $1,525,036 = $6,775,064` + `Export`; Browser Back closes drawer without leaving the platform. | Standard |

---

## 2. Room 2 — Real Estate Management (`Guide-Ch02-REM`) & Property Pro Books (`SuppPPB`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **2.1** | REM · Investor Overview & 6-Property Ledger (`MIR-267`) | Verify all 6 properties sum to `$7,320,000`, Arrears `$924`, and Backchurch Lane (`RE-001`) valuation `$607,500` (**sample demo purposes only**). | All 6 properties read from the shared record with zero conflicting Backchurch revenue figures (`MIR-158`). | **`BUILD-DEPENDENT`** |
| **2.2** | REM · Hover Pop-Ups (`MIR-156`) | Hover over property/status triggers and click adjacent controls underneath. | Hover pop-ups do not intercept clicks on underlying controls (`pointer-events` fixed). | **`BUILD-DEPENDENT`** |
| **2.3** | REM · **`GROUP H` (`MIR-192`) — 17 Allen Road (`RE-004`) Bookkeeping** | Inspect `RE-004` (17 Allen Road) placeholder record in REM / Property Pro Books. | **Decision / Input needed from Earie:** Confirm the honest placeholder stands as ruled on 13 Dec 2026, or supply the real 17 Allen Road bookkeeping figures if ready. | **`GROUP H`** |
| **2.4** | REM · Distributions End-to-End (`AUD-22`) | Advance distribution through second-seat sign-off and Tier 2 confirmation modal. | Distribution posts end to end, updates paid-to-date total, marks payouts Paid, and writes one audit line; double-post and self-approval are refused. | **`BUILD-DEPENDENT`** |
| **2.5** | REM · Property Pro Books (`SuppPPB`, `DR-26`) | Walk Overview, Transactions, 1099 rollup sync, manual bank sync, and idempotent bank-sync re-run. | All actions execute and log to the audit trail; confirm `OPEN` ruling (`DR-26`) on whether on-screen toasts are added or supplement references audit trail only. | **`BUILD-DEPENDENT`** |

---

## 3. Room 3 — BD Trader Pro (`Guide-Ch03-BD`) & Command Line (`Guide-Ch07-CLI`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **3.1** | BD · Cockpit Hit-Test & Top Bar (`AUD-01`, `AUD-33`) | Click across visible controls at `1440×960` and `960×1000` (Overview maximize, Equity Curve expand, Workflow Chart Trading, CLI trigger). | `0` blocked controls at both widths; all 18 top-bar controls reachable. | **`BUILD-DEPENDENT`** |
| **3.2** | BD · Trade Settings Gear & Watchlist (`MIR-160`, `MIR-161`) | Click `#settings-btn` (Trade Settings gear); inspect `"WATCHLIST · 16"` panel. | Trade Settings box opens cleanly (`MIR-160`); Watchlist renders all 16 symbols including the active opening symbol (`SBUX`, `MIR-161`). | **`BUILD-DEPENDENT`** |
| **3.3** | BD · Number-Rule & Order Refusals (`AUD-08`, `AUD-31`, `DR-14`) | Check neutral `$0.00` / `0.00R` formatting; enter hostile quantities (`-5`, `0`, `999999999999`); submit valid order. | Zero deltas carry no stray `+` sign (`AUD-08`); hostile quantities refused without opening execution modal (`AUD-31`); valid order opens Tier 2 named confirmation dialog (`DR-14`). | **`BUILD-DEPENDENT`** |
| **3.4** | BD · `CLI — OPERATOR TOOL` & Restored Profile B (`Ch07CLI-img07`, `MIR-188`) | Open `CLI — OPERATOR TOOL` from BD subnav; test `positions` and `← Back to BD Trader Pro`; test under Profile B and non-trading profile. | CLI opens and reads shared paper book (`esse.paper.v1`); Profile B CLI access restored (`RESTORE-ADDENDUM` item 5 — closes placeholder `Ch07CLI-img07.png`); CLI tab hidden from non-trading profiles (`MIR-188`). | **`BUILD-DEPENDENT`** |

---

## 4. Room 4 — Digital Assets (`Guide-Ch04-DA`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **4.1** | DA · Reconciled Token Figures & Monthly Series (`DR-16`, `MIR-157`, `MIR-163`, `MIR-166`) | Verify `149,600` tokens, `$1,250,000` NAV, `$10.42` last trade (matching REM), and `MAY–OCT` `$60,800` series (**sample demo purposes only**). | `$10.42` matches across REM and DA (no `$12.15`); `MAY–OCT` covers May–Oct only; `0` chart bars overflow their panel. | Standard |
| **4.2** | DA · Restored DAS-001 Workflow (`Ch04DA-img02`, `Ch04DA-img03`) | Open `DAS-001` BKLN classification workflow steps 1–2 and advance to step 4. | Both steps 1–2 panel (`Ch04DA-img02`) and step 4 button `"Enable the permitted functions"` (`Ch04DA-img03`) are present and operable (`RESTORE-ADDENDUM` items 3–4). | **`BUILD-DEPENDENT`** |
| **4.3** | DA · Suitability Gate & Tier 3 Removal (`AUD-03`, `AUD-13`, `AUD-29`) | Click all 6 `"✓ Pass"` checks on suitability gate and click `"Evaluate the gate & record the verdict"`; test `"Remove custody record"`. | Evaluate button enables and records visible verdict at gate head (`AUD-03`); gated controls carry plain-English enabling hints (`AUD-13`); custody removal opens Tier 3 type-to-confirm modal (`AUD-29`). | **`BUILD-DEPENDENT`** |

---

## 5. Room 5 — Portfolio Management (`Guide-Ch05-PM`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **5.1** | PM · Reconciled Headline & Controls (`MIR-170`, `MIR-171`, `MIR-172`, `MIR-190`) | Verify headline net worth `$6,775,064` matches ledger (no 10× inflation), Woodcott address consistent, click `"Mark reviewed"`, test household/account chooser. | Figures reconcile (`MIR-171`), Woodcott consistent (`MIR-172`), `"Mark reviewed"` updates live (`MIR-170`), household/account chooser works (`MIR-190`), zero tax calculation on PM tab. | **`BUILD-DEPENDENT`** |
| **5.2** | PM · Allocation Pivot & Stress Exhibit (`DR-17`, `DR-18`) | Switch Allocation pivot (`Class` / `Region` / `Manager`); inspect Stress Exhibit after >90s idle. | Confirm `OPEN` rulings on identical pivot percentages (`DR-17`), `"three named shocks"` vs two shocks + `"Both together"` (`DR-18`), and stress exhibit auto-mount without manual trigger. | **`BUILD-DEPENDENT`** |
| **5.3** | PM · Panel Widths & Source Drawer (`DR-10`, `DR-19`) | Inspect PM 3-column grid widths and Source Drawer (`$8,300,100 − $1,525,036 = $6,775,064`). | Confirm `OPEN` rulings on natural `r105` crop widths (`DR-10`) and `RI-PM-DEBT` vs `RI-PM-EQUITY` task reference (`DR-19`). | **`BUILD-DEPENDENT`** |

---

## 6. Room 6 — Compliance and Operation (`Guide-Ch06-CO`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **6.1** | CO · Restored Emergency Halt Gate (`Ch06CO-img10`) & Health Gates (`MIR-162`) | Inspect CO Full Suite for the Emergency halt gate (`"not armed in simulation"`); exercise `Health & Gates` Tier 2 trading-halt dialog. | Emergency halt gate is visible in CO Full Suite in its simulation state (`RESTORE-ADDENDUM` item 1 — closes placeholder `Ch06CO-img10.png`), and `Simulate halt` / `Clear halt` works cleanly. | **`BUILD-DEPENDENT`** |
| **6.2** | CO · Testimonials Card Rule Number (`MIR-176`) | Inspect `W-4 Testimonials` workflow card/row. | Card displays its governing rule number (e.g., `Advisers Act Rule 206(4)-1`) directly on its face (`MIR-176`). | **`BUILD-DEPENDENT`** |
| **6.3** | CO · **`GROUP H` (`MIR-086`) — Approved-Claims / Disclosure Library Home** | Inspect Compliance library for a worked approved-claims / disclosure library (beyond the one-line `DC-07` catalogue entry). | **Decision needed from Earie:** Confirm whether the worked approved-claims library landed in Unification inside Compliance as recommended, or record any walkthrough follow-up. | **`GROUP H`** |
| **6.4** | CO · **`GROUP H` (`MIR-094`) — Register Citation Pop-Overs** | Hover a rule on the Compliance Register. | **Decision needed from Earie:** Confirm citation pop-overs show citation + procedure/WSP section + rule status (reusing the platform pop-up controller), or record walkthrough ruling. | **`GROUP H`** |
| **6.5** | CO · Records Retention & Proof Pack | Check retention labels across CO Register (`IA-5`) and Proof space. | Firm retention standard reads **five years** everywhere; statutory SEC Rule 17a-4 periods clearly distinguished as quoted rule text only. | Standard |

---

## 7. Room 7 — Client Seat (`Guide-Ch09-CLIENT`)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **7.1** | Client · Tier Isolation (`AUD-18`) | Switch seat selector to `c1042: Client C-1042` and attempt to open `Compliance and Operation` and `BD Trader Pro`. | Platform routes immediately to `Client` and blocks all adviser/trading/compliance rooms. | Standard |
| **7.2** | Client · Three Service Models (`DR-05`, `DR-24`, `DR-25`) | Switch `#r60-service-model` through `Fully managed` (`full`), `Partially managed` (`partial`), and `Unmanaged` (`none`); complete `"Submit proof of address"` and `"Sign the attestation"` in `For you`. | Fully managed shows no-access state; Partially managed is viewing-only; Unmanaged records both completions cleanly. Confirm `OPEN` rulings on `"Decision Board"` heading (`DR-24`), `"No client access"` vs `"No client seat"` (`DR-25`), and dated receipt (`DR-05`). | **`BUILD-DEPENDENT`** |

---

## 8. End-to-End Story — Client User Story (`Guide-Ch08-CUS`, 13 Tasks)

| Step | Screen | What to Check | What "Right" Looks Like | Tag |
| --- | --- | --- | --- | --- |
| **8.1** | Ch08-CUS · Tasks 1–7 (Scenario On, Hero, 5-Year Scrubber, Treemap, Source Lineage, Properties) | Enable `#r45-scenario-toggle` → `#r45-sw-uhnw`; scrub Year 0 → Year 3 → Year 5; open module cards and property schedule (**sample demo purposes only**). | Hero reads `$110,000,000.00` → `$176,257,654.00` (`+60.2342%`); scrubber updates all cards in lockstep; source-badge lineage opens Source Drawer (no Evidence Drawer taught per `MIR-144`). | **`BUILD-DEPENDENT`** |
| **8.2** | Ch08-CUS · Tasks 8–13 (IPS Bands, Breach/Cure, `$15M` Refusal, Paper Card, `PC-03` Proposal, Return) | Check IPS bands, walk `$4,440,305.36` cure trim, click `$15M` refusal, open `$10,000,000` amber paper card, test `PC-03` export-as-proposal, toggle scenario OFF (**sample demo purposes only**). | Cure trim reads `$4,440,305.36`; `$15M` trade refused and logged (5-yr retention); paper card isolated behind amber frame; export-as-proposal only (no live bridge); toggle OFF restores base `$6,775,064` with zero leakage. | **`BUILD-DEPENDENT`** |

---

## 9. Closing Walkthrough Decisions (Remaining Group H Items)

| Step | Group H Item | What to Review | Decision / Measurement Needed from Earie | Tag |
| --- | --- | --- | --- | --- |
| **9.1** | **`MIR-066` — Formal Usability Measurement Stage** | Review post-walkthrough usability test protocol (5 users per persona, SUS `≥80`, SEQ `≥5.5`, NASA-TLX, trial-1 success, failure-task testing). | **Decision / Measurement:** Confirm deferral until after walkthrough approval and record whether/when to commission real-user testing on the finished platform. | **`GROUP H`** |
| **9.2** | **`MIR-256` — Summary Row (11 Unbuilt Capabilities Umbrella)** | Cross-check that every capability under `MIR-256` is already accounted for individually in approved Groups F and G. | **Decision:** Confirm `MIR-256` closes automatically with Groups F and G — no separate build item owed. | **`GROUP H`** |
| **9.3** | **`MIR-194` — Earie's Full End-to-End Walkthrough Verdict** | Review the whole finished unified platform live across all 7 rooms, the 13-task Client User Story, and the 5 Group D delivery documents below. | **Final Verdict:** Earie's live pass/hold verdict over the complete platform, closing the Unification programme. | **`GROUP H`** |

---

## 10. The Signing Set — Five Group D Delivery Documents

All five Group D delivery documents are updated to filed build `ESSE-Equinetics-Platform-v6-r113.html` (`14,991,879 B`, `sha256 f9a8eef8…`) and ready in `~/deepseek-unification/walkthrough/` (and staged for public review in `~/deepseek-unification/site-publish/`) for Earie's walkthrough sign-off:

1. **`MIR-134`** — [MIR-134-Prototype-Walkthrough-Dossier.md](file:///Users/earie.stallnationsrecords.com/deepseek-unification/walkthrough/MIR-134-Prototype-Walkthrough-Dossier.md) — **Final Deliverable 1:** Walkthrough dossier and sign-off sheet for the approved unified prototype demonstrating the Client User Story step by step.
2. **`MIR-135`** — [MIR-135-Complete-Combined-User-Guide-Spec.md](file:///Users/earie.stallnationsrecords.com/deepseek-unification/walkthrough/MIR-135-Complete-Combined-User-Guide-Spec.md) — **Final Deliverable 2:** Assembly manifest and sign-off sheet for the Complete Combined User Guide (all 9 chapters + Investment Adviser Rules & Regulations (IAR Regs) supplement + integrated A4 side-panel navigation).
3. **`MIR-136`** — [MIR-136-Client-User-Story-Standalone.md](file:///Users/earie.stallnationsrecords.com/deepseek-unification/walkthrough/MIR-136-Client-User-Story-Standalone.md) — **Final Deliverable 3:** Draft of the Client User Story as its own standalone single document (Chapter 8, matching A4 format, with not-taught register and all 13 tasks).
4. **`MIR-144`** — [MIR-144-Client-User-Story-13-Tasks-Capture-Pack.md](file:///Users/earie.stallnationsrecords.com/deepseek-unification/walkthrough/MIR-144-Client-User-Story-13-Tasks-Capture-Pack.md) — **13-Task Approved-Build Capture Pack:** Provenance gate and per-task verification register ensuring all 13 Client User Story tasks are captured strictly from the approved build.
5. **`MIR-145`** — [MIR-145-Client-User-Story-Presentation-Rulings.md](file:///Users/earie.stallnationsrecords.com/deepseek-unification/walkthrough/MIR-145-Client-User-Story-Presentation-Rulings.md) — **Seven Presentation Rulings Sheet:** Verification checklist confirming all seven of Earie's 13 Dec 2026 presentation rulings (including Chapter 8 placement and `"Client User Story"` title).
