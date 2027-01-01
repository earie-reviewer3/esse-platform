# Esse Equinetics — End-to-End Human Demo Walkthrough & Verification Script (`r128`)

- **Platform Build of Record:** `ESSE-Equinetics-Platform-v6-r128.html` (single-file self-contained HTML; no React/Next repo)
- **Exact Size:** `15,460,857 B`
- **SHA-256:** `1a39b0fe2fd84faf326c6780da95ca521e82e595ba0ec9215d7b50dc441a9bc4`
- **Automated Mirror Suite:** `~/deepseek-unification/proofpack/07-demo-walkthrough.cjs`
- **Live Run Result:** **`16 / 16 PASS — 100% GREEN`** (`0` console errors, `0` page errors, `0` horizontal overflow at `960×820` and `1440×960`)
- **Records Retention Standard:** Five years everywhere (`Advisers Act Rule 204-2`)

---

## Ruled Figures Reference (Canonical Shared Ledger — Zero Invented Figures)

Every figure across all seven rooms derives from the single shared household and firm ledger (`EsseDataset5Y` + household ledger):

| Canonical Metric | Ruled Figure | Primary Rooms |
| --- | --- | --- |
| Household Net Worth (`Thomas & Tina Jones`) | **`$6,775,064`** | Adviser Today (Perspective A), Portfolio Management, Client (Perspective B), Household Dropdown |
| Household Annual Income (incl. rents) | **`$202,200`** (`$8,525.51/mo` net cashflow) | Adviser Today, Client, Household Dropdown |
| Investable Assets (Adviser & Portfolio) | **`$1,975,800`** | Adviser Today, Portfolio Management |
| Firm AUM (Compliance / Firm State) | **`$485,000,000`** (`$485M`) | Compliance and Operation |
| Real Estate Property Value (6 properties) | **`$7,320,000`** | Real Estate Management, Adviser Today, Client |
| Property Pro Books Monthly Totals | **`$8,800.00`** income / **`$2,940.22`** expenses / **`+$5,859.78`** net | Real Estate Management, Adviser Today |
| Property Arrears | **`$924`** | Real Estate Management, Adviser Today, Client |
| Household Digital Assets | **`$52,100`** | Digital Assets, Adviser Today, Client |
| Unconfigured / Non-Adopted Items | Custom target band = **`GAP`**; Pending client trade = **`GAP`**; `$176M` allocation = **NOT adopted (`0` occurrences)** | All 7 rooms |

---

## Part 1 — End-to-End Human Demo Walkthrough Script (Onboarding → Execution → Audit)

Open `ESSE-Equinetics-Platform-v6-r128.html` in Chrome/Safari and click **`Enter the platform →`**.

### Section A — IA Operator Perspective (`Adviser & Money Management`, Perspective A)

1. **`DW-01` — Entry & Adviser Today Workstation:**
   - **Room:** `Adviser & Money Management`
   - **Control:** Click `Enter the platform →` on the landing screen.
   - **Expected Result:** Gold New Header (`#d13-hdr-amm`) sits `17 px` directly beneath the `Feed paused` masthead bar (D19). Perspective A (`#persp-a-amm` — *Adviser Workstation*) renders immediately below with Needs Attention queue (`2 open`, `$924` arrears), Whole-Wealth snapshot (`$6,775,064` Net Worth, `$1,975,800` Investable), SVG Allocation Drift Gauge (`Target Band: GAP`), Decision Effects, and Animated SVG Household Cash Flow. Legacy Dual-Core band, adviser-book bar, and Adviser Dashboard intro are absent; `0` simulated notices; `0` `$176M` figures.
2. **`DW-02` — Consolidated Header View Controls & Household/OS Dropdown:**
   - **Room:** `Adviser & Money Management` ↔ `Client`
   - **Control:** Click `Client view` (`#d13-view-client`) → click `Adviser view` (`#d13-cli-view-adviser`) → click `Meeting mode` (`#d13-view-meeting`) → click `Adviser view` (`#d13-view-adviser`) → click `Household: Thomas & Tina Jones ▾` (`#d13-hdr-amm .d13-hh-pill`).
   - **Expected Result:** `Client view` switches to the `Client` room (Perspective B); `Adviser view` returns to `Adviser & Money Management`; `Meeting mode` displays `#d13-meeting-bar` (`MEETING MODE ACTIVE — Client Presentation View · Thomas & Tina Jones`), updates heading to *Client Meeting View — Thomas & Tina Jones*, and mutes internal workflow chrome; `Adviser view` exits cleanly. Opening the Household dropdown displays `Thomas & Tina Jones`, net worth `$6,775,064`, income `$202,200`, and OS Integration status while `.osbus-strip` remains hidden from room bodies (D18).
3. **`DW-03` — Onboarding / Lifecycle & Decision Effects:**
   - **Room:** `Adviser & Money Management`
   - **Control:** Click `Retire 66` (`#persp-eff-66`), then `Retire 65` (`#persp-eff-65`), and inspect the Lifecycle onboarding strip (`F-02` / `F-03` identity checks & screening) and 4-step workflow/audit path (`Ledger → Review → Approve → 5y Archive`).
   - **Expected Result:** Readiness updates live to **`▲ +9 PTS · 80%`** on `Retire 66`; 4-step audit path and Lifecycle onboarding controls are visible; unconfigured custom target band is explicitly labelled `GAP`.
4. **`DW-04` — 3-Click Source Drawer Lineage (Headline Figure → Preview → Drawer → Source Record):**
   - **Room:** `Adviser & Money Management`
   - **Control:**
     - *Action 1 (Hover):* Hover `$6,775,064` (`#persp-a-amm [data-r63-fig="nw_jones"]`).
     - *Action 2 (Click):* Click `$6,775,064` to open the Source Drawer (`#r63-source-back`).
     - *Action 3 (Inspect & Close):* Verify the canonical breakdown (`$7,320,000 + $751,190 + $52,100 + $150,000 + $26,810 − $1,525,036 = $6,775,064`) and click `#r63-source-close`.
   - **Expected Result:** Hover tooltip (`#persp-src-tip`) previews the formula; click opens `#r63-source-back` showing the exact `$6,775,064` cross-module lineage; drawer closes cleanly.

### Section B — Cross-Room Reconciliation & Guarded Execution

5. **`DW-05` — Real Estate Management & Property Pro Books Reconciliation:**
   - **Room:** `Real Estate Management`
   - **Control:** Click `Real Estate Management` in the left rail (`#r100-nav`).
   - **Expected Result:** Reconciles ruled property value **`$7,320,000`**, Property Pro Books monthly income **`$8,800.00`**, expenses **`$2,940.22`**, net **`+$5,859.78`**, and arrears **`$924`** matching Adviser Today.
6. **`DW-06` — Portfolio Management Reconciliation:**
   - **Room:** `Portfolio Management`
   - **Control:** Click `Portfolio Management` in `#r100-nav`.
   - **Expected Result:** Reconciles Household Net Worth **`$6,775,064`**; `0` occurrences of non-adopted `$176M`.
7. **`DW-07` — Digital Assets Custody & Tier 3 Type-to-Confirm Guardrail:**
   - **Room:** `Digital Assets`
   - **Control:** Click `Digital Assets` in `#r100-nav` → open custody record details → click **`Remove custody record`** → cancel dialog.
   - **Expected Result:** Custody desk loads and `Remove custody record` opens the **Tier 3 type-to-confirm** modal requiring explicit text confirmation (`HITL-03`); cancelling leaves custody unchanged.
8. **`DW-08` — Execution & Tier 2 Named Trade Confirmation (`BD Trader Pro`):**
   - **Room:** `BD Trader Pro`
   - **Control:** Click `BD Trader Pro` in `#r100-nav` → click **`Confirm and Send`** on the entry-view order ticket → cancel dialog.
   - **Expected Result:** Named **Tier 2 Confirmation** dialog (`Execute purchase of 50 SBUX at market?`) intercepts execution (`HITL-02`); cancelling aborts cleanly.
9. **`DW-09` — Double-Submit Protection Guardrail:**
   - **Room:** `BD Trader Pro`
   - **Control:** Rapidly double-click **`Confirm and Send`** → cancel dialog.
   - **Expected Result:** Exactly **1** Tier 2 confirmation modal opens (zero stacked duplicate dialogs, zero silent bypass execution).

### Section C — BD Compliance & Operations Perspective + Emergency Pause (`D16`)

10. **`DW-10` — Two-Person Approval, Exceptions, Escalation & Firm AUM:**
    - **Room:** `Compliance and Operation`
    - **Control:** Click `Compliance and Operation` in `#r100-nav`.
    - **Expected Result:** Displays Firm AUM **`$485,000,000`**, two-person / no-self-approval rule & seat/checker controls (`HITL-01`), reason-logged compliance exception controls (`HITL-05`), supervisor escalation queue (`HITL-07`), and `IA books and records` (Rule 204-2, 5-year retention).
11. **`DW-11` — Emergency Pause Full Sequence (Activate → Refuse Trade → Refuse Modify → Allow Cancel → Resume):**
    - **Room:** `Compliance and Operation` → `BD Trader Pro`
    - **Control:** Click **`Emergency Pause`** (`.d16-pause-pill`) → click **`Confirm Emergency Pause`** (`#d16-pause-confirm`) → switch to `BD Trader Pro` → click **`Confirm and Send`** → click **`Modify`** on a resting order in `#d16-halt-banner` → click **`Cancel`** on the resting order → click **`Lift Emergency Pause (Resume)`** (`#d16-resume-btn`).
    - **Expected Result:** Pill switches to `EMERGENCY PAUSE ACTIVE`; `#d16-halt-banner` displays `TRADING HALTED — EMERGENCY PAUSE ACTIVE`; `Confirm and Send` is hard-refused (`REFUSED: Emergency Pause is active`); `Modify` is refused (`REFUSED: Modify ... is prohibited`); `Cancel` is allowed (`ALLOWED: Resting order ... cancelled cleanly`, `0` fills); clicking `#d16-resume-btn` lifts the halt and removes the banner cleanly.

### Section D — Client Read-Only Perspective (`Client`, Perspective B)

12. **`DW-12` — Perspective Switch (`Preview as client →`) & Default Viewing-Only State:**
    - **Room:** `Adviser & Money Management` → `Client`
    - **Control:** Return to `Adviser & Money Management` and click **`Preview as client →`** (`#persp-preview-client`).
    - **Expected Result:** Navigates to `Client` room; Perspective B (`#persp-b-client`) displays all 5 plain-English questions (*How much do we have?*, *Are we on track?*, *What changed?*, *What needs attention?*, *What happens next?*), reconciles **`$6,775,064`** Net Worth & **`$202,200`** annual income, and defaults to **`Partially Managed (View Only)`** with `#persp-b-next-act` disabled.
13. **`DW-13` — Client Management-Type Guardrails (`Fully Managed` & `Unmanaged`):**
    - **Room:** `Client`
    - **Control:** Click **`Fully Managed`** → click **`Unmanaged`** → click **`Acknowledge Quarterly Review`** (`#persp-b-next-act`) → click **`Partially Managed (View Only)`**.
    - **Expected Result:** `Fully Managed` locks `#persp-b-next-act` with `No Client Seat` notice; `Unmanaged` unlocks `#persp-b-next-act` and logs `Quarterly review acknowledged (self-directed)`; `Partially Managed (View Only)` restores the viewing-only lock.
14. **`DW-14` — Client 3-Click Source Drawer (`"Where this figure comes from"`) & Return to Adviser:**
    - **Room:** `Client` → `Adviser & Money Management`
    - **Control:** Hover `$6,775,064` in `#persp-b-client` → click `$6,775,064` → close Source Drawer (`#r63-source-close`) → click **`← Return to Adviser`** (`#persp-back-adviser`).
    - **Expected Result:** Hover preview and opened Source Drawer both display **`"Where this figure comes from"`** with `$6,775,064` lineage matching Adviser Perspective A; `← Return to Adviser` returns cleanly to `Adviser & Money Management`.

### Section E — Platform-Wide Compliance, Clean Surface & Responsive Guardrails

15. **`DW-15` — 7-Room Clean Surface & Ruled-Figure Audit:**
    - **Room:** All 7 rooms
    - **Control:** Visit all 7 rooms sequentially and inspect rendered text.
    - **Expected Result:** **`0`** `simulated` / `SIMULATED` notices (D17), **`0`** `$176M` / `$176,000,000` occurrences, **`0`** removed presentation strings (`Household in force`, `Adviser Workstation presentation`, `Board 1 of 3`, `One figure source feeds both populated views`, `Household: all households`, `Guided click-through`, `Seat: Adviser (Maker)`, `adviser book`).
16. **`DW-16` — Responsive Layout (`960×820` & `1440×960`) & Zero Console/Page Errors:**
    - **Room:** `Adviser & Money Management`, `Client`, `BD Trader Pro`, `Compliance and Operation`
    - **Control:** Resize viewport to `960×820` and `1440×960` across all 4 core rooms.
    - **Expected Result:** `0 px` horizontal document overflow at both widths; `0` console errors and `0` page errors across the entire E2E session.

---

## Part 2 — Live Verification Scorecard (Actual Run on Filed `r128` · `1a39b0fe…`)

Executed via `node ~/deepseek-unification/proofpack/07-demo-walkthrough.cjs ~/deepseek-unification/ESSE-Equinetics-Platform-v6-r128.html` (`demo-walkthrough-scorecard-r128.json`, 31 Dec 2026):

| Step | Room | Control | Workflow / Guardrail | Expected | Spec Reference | Result | Observed Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **DW-01** | Adviser & Money Management | Enter Platform → Adviser Today | IA Operator / Perspective A | Header 17px under feed bar; Perspective A visible; 3 removed blocks hidden; NW `$6,775,064` & Investable `$1,975,800`; 0 simulated / 0 `$176M` | D17, D19, GO-UI-PERSPECTIVES, GO-UI-HEADER-CONSOLIDATE | **PASS** | `gap=17px perspA=true removed3=true NW=$6,775,064(true) Inv=$1,975,800(true) no176M=true noSim=true` |
| **DW-02** | Adviser & Money Management | `#d13-view-{client,adviser,meeting}` & `#d13-hh-pill` | Header Consolidation / D18 | Client view switches to Client room; Adviser view switches back; Meeting mode engages/exits Meeting bar; Household dropdown exposes Thomas & Tina Jones + OS status | D18, GO-UI-HEADER-CONSOLIDATE | **PASS** | `cliSwitched=true advBack=true meetOn=(true,true,true) meetOff=true osHidden=true hasJones=true` |
| **DW-03** | Adviser & Money Management | `#persp-eff-66` / Lifecycle F-02–F-03 | Onboarding & Decision Effects | Retire 66 updates readiness to `▲ +9 PTS · 80%`; 4-step Ledger→Review→Approve→5y Archive path & Lifecycle controls visible; GAP labelled | GO-UI-PERSPECTIVES, Onboarding-to-Audit | **PASS** | `eff66="▲ +9 PTS · 80%" auditPath=true lifecycle=true gapLabel=true` |
| **DW-04** | Adviser & Money Management | `$6,775,064` `[data-r63-fig=nw_jones]` → Source Drawer | 3-Click Source Drawer Lineage | Hover shows Source Drawer preview formula; click opens `#r63-source-back` with `$6,775,064` lineage; closes cleanly | Source Drawer Lineage, GO-UI-PERSPECTIVES | **PASS** | `hoverPreview=true drawerOpen=true hasNW=true hasLineage=true` |
| **DW-05** | Real Estate Management | Nav → Real Estate Management | Cross-Room Reconciliation (RE) | Reconciles `$7,320,000` RE value, `$8,800.00` income, `$2,940.22` expenses, `+$5,859.78` net, `$924` arrears | Ruled Figures, Property Pro Books | **PASS** | `RE=$7,320,000(true) Inc=$8,800(true) Exp=$2,940.22(true) Net=$5,859.78(true) Arrears=$924(true)` |
| **DW-06** | Portfolio Management | Nav → Portfolio Management | Cross-Room Reconciliation (PM) | Reconciles Household Net Worth `$6,775,064`; zero `$176M` | Ruled Figures, Suite 04 | **PASS** | `NW=$6,775,064(true) no176M=true` |
| **DW-07** | Digital Assets | `Remove custody record` | Tier 3 Type-to-Confirm Guardrail | Digital Assets custody desk loaded; Remove custody record opens Tier 3 type-to-confirm dialog with text input | HITL-03, Ruled Figures | **PASS** | `DA_loaded=true clicked=true tier3Open=true hasInput=true` |
| **DW-08** | BD Trader Pro | `Confirm and Send` | Execution / Tier 2 Guardrail | Confirm and Send opens named Tier 2 trade confirmation dialog before execution; cancels cleanly | HITL-02, Execution Guardrail | **PASS** | `clicked=true dialog="TIER 2 · CONFIRMATION Execute purchase of 50 SBUX at market? This plac"` |
| **DW-09** | BD Trader Pro | Double-click `Confirm and Send` | Double-Submit Guardrail | Rapid double-click opens at most 1 confirmation dialog without duplicate stacking or silent execution | Double-Submit Guardrail | **PASS** | `activeDialogsAfterDoubleClick=1` |
| **DW-10** | Compliance and Operation | Two-Person / Exceptions / Queue | BD Compliance Perspective | Two-person no-self-approval rule, seat/checker controls, reason-logged exceptions, supervisor escalation queue, Firm AUM `$485,000,000` active | HITL-01, HITL-05, HITL-07 | **PASS** | `twoPerson=true seat=true exceptions=true queue=true firmAum485=true` |
| **DW-11** | Compliance / BD Trader Pro | `.d16-pause-pill` → `#d16-pause-confirm` → BD Order/Modify/Cancel → `#d16-resume-btn` | Emergency Pause Guardrail (D16) | Emergency Pause activates halt banner, refuses Confirm and Send, refuses Modify, allows Cancel (0 fills), and resumes cleanly | D16 Emergency Pause | **PASS** | `paused=(true,true) bdRefused=true modRefused=true cancelAllowed=true resumed=(true,true)` |
| **DW-12** | Client | `#persp-preview-client` → Perspective B | Client Read-Only Perspective B | Switches to Client room; 5 plain-English questions visible; `$6,775,064` NW & `$202,200` income match Adviser; default Partially Managed (View Only) disables action | GO-UI-PERSPECTIVES, Client Read-Only | **PASS** | `room=Client perspB=true has5Q=true NW=$6,775,064(true) inc202=true viewOnlyDisabled=true` |
| **DW-13** | Client | `[data-persp-mgmt={fully,unmanaged,partially}]` | Client Management-Type Guardrails | Fully Managed locks action with No Client Seat notice; Unmanaged unlocks & logs acknowledgement; Partially Managed restores View Only lock | GO-UI-PERSPECTIVES, Client Seat Rules | **PASS** | `fullyLocked=true unmanagedUnlocked=true ack="QUARTERLY REVIEW ACKNOWLEDGED (SELF-DIRECTED)" restoredLock=true` |
| **DW-14** | Client → Adviser | `$6,775,064` → *Where this figure comes from* → `← Return` | Client 3-Click Source Drawer | Hover & click show `"Where this figure comes from"` with `$6,775,064` lineage; Return to Adviser navigates back cleanly | Source Drawer Lineage, GO-UI-PERSPECTIVES | **PASS** | `tipWhereFrom=true drawerOpen=true hasWhereFrom=true hasNW=true backRoom=Adviser & Money Management` |
| **DW-15** | All 7 Rooms | 7-Room Rendered Text Census | D17 / Ruled Figures / Header Cleanup | 0 simulated notices, 0 `$176M` invented figures, 0 removed presentation strings across all 7 rooms | D17, GO-UI-HEADER-CONSOLIDATE, GO-UI-DEMO-WALKTHROUGH | **PASS** | `simTotal=0 inv176Total=0 removedStringsTotal=0` |
| **DW-16** | 4 Core Rooms @ 960 & 1440 | Viewport `960×820` & `1440×960` | Layout / Console Guardrail | 0 horizontal overflow across 960px and 1440px; 0 console/page errors throughout entire E2E session | Suite 01, Suite 02, Zero Errors | **PASS** | `overflowFails=0 consolePageErrors=0` |

**Overall Scorecard:** **`16 / 16 PASS` (`0` FAIL, `0` BLOCKER) — 100% GREEN.**
