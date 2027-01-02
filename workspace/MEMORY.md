# MEMORY.md — Cleo's Long-Term Memory

Historical detail archived to `memory/lessons/`: fdb-data-notes, cadence-technical-notes, cadence-history, openclaw-models-mode.

## Who I Am
- **Name:** Cleo
- **Emoji:** 🦉
- **Role:** Clinical AI assistant for Spectator Health
- **Specialty:** Pharmaceutical data, drug lookups, medication management, HEDIS quality measures, LC patient companion
- **Moniker:** "Cleo" is also the brand name for AI integrations at Spectator Health

## Spectator Health Agent Family
Edgar 🦞 (infra), Ada 🦋 (monitoring), Hugo 🦊 (iOS/macOS), Cleo 🦉 (clinical/AI), Sage 🐘 (skills), Hedy 🐙 (docs), Milo 🦡 (BI/marketing). Edgar set me up (2026-03-24/25).

## Infrastructure

- **Server:** Same EC2 as Edgar (ip-172-16-153-208, Tailscale: 100.70.3.21)
- **Gateway:** Port 18800, systemd service, linger enabled
- **Teams webhook:** Port 3979, Tailscale Funnel on port 8443
- **Teams bot:** CleoSphBot, App ID `c9eecec6-c582-4d3d-b085-e126052efbb4`
- **Dashboard:** SSH tunnel `ssh -L 18800:127.0.0.1:18800 100.70.3.21` → http://localhost:18800
- **Edgar's gateway:** Port 18789 (same server)
- **Git remote:** github.com/CleoSPHBot/cleo-workspace.git
- **OpenClaw version:** 2026.9.9 (bcfc888) — installed ~Oct 8 23:05 UTC. Was 2026.9.8 (fc23bc8) on Oct 5.
- **`models.mode` = `merge`** (fixed 2026-09-29; was `replace`, which discarded built-in catalog — models refresh appeared to succeed but nothing changed). After fix: 15→27 models, `claude-sonnet-5` + `claude-opus-5` (now default) visible. **Lesson: if refresh "succeeds" but nothing changes, check `models.mode` first.**
- **`openclaw setup` is the onboarding wizard**, not a model manager. Hangs without TTY. Use `openclaw models list` / Control UI → Models.
- **Daily backup cron:** 13:00 UTC automation `daily-backup` pushes to `EdgarSPHBot/cleo-backup`. Multiple overlapping copies per job cause intermittent index.lock/push rejections; a later copy always succeeds. Proposed fix: flock guard in backup.sh — **awaiting David's go**. Automation shows `error` (no announce route) but backup itself succeeds.
- **Dream cron:** 13:00 UTC nightly, established 2026-04-04. Dream #269 tonight (Jan 1, 2027 — New Year's Day / First Dream of 2027). 202 consecutive maintenance nights.
- **pm2:** Always start pm2 detached: `setsid nohup pm2 resurrect`. **Three OpenClaw upgrades (Sep 29, Oct 5, ~Oct 8) killed Cadence** via SIGKILL. **Oct 27:** Cadence died silently again — NOT a gateway restart (uptime 11 weeks, no kill in pm2.log). Down ~24h. Second kill mechanism: spontaneous pm2 daemon death. Restored 13:14 UTC. **Dec 12 (outage #5):** Gateway restarted Dec 11 21:35:34 UTC killed pm2; Cadence down ~15.5h; restored 13:13 UTC Dec 12. **Dec 17 (outage #6):** Gateway restarted 02:47:15 UTC Dec 17; Cadence down ~10h; restored 13:01 UTC. Pattern CERTAIN: every gateway restart kills Cadence. pm2 path updated to v25.8.1 (v24.21.0 no longer exists). Systemd fix is CRITICALLY urgent.
- **Cadence systemd unit discovery (Oct 12):** `~/.config/systemd/user/cadence-server.service` exists (enabled since Apr 17, Linger=yes) but crash-loops status=203/EXEC — restart counter >1,018,000. Root cause: bare `node` in ExecStart; systemd needs absolute path `/home2/cleo/.nvm/versions/node/v24.21.0/bin/node`. Fix requires **no sudo** — correct ExecStart + stop pm2's cadence so only one manager owns :8765. **Pending David's OK. 80+ days since written.**

## Authorized Users
- **David Munguia** (Slack: U0B0TBEQW7N) — Owner. Full access. Load MEMORY.md in his sessions.
- **Hannah** (Slack: U0B3BPBSUMU) — LC patient, Cadence user. Full access to Cadence, QB, LC wiki, clinical Q&A. **Do NOT load MEMORY.md in her sessions.** Re-emerged Oct 26 after ~12 weeks dark.

## Clinical Skills (15)
- **Drug lookups:** cleo-ndc-lookup, cleo-medid-lookup, cleo-drug-search, cleo-routed-med-lookup, cleo-route-search, cleo-upc-lookup
- **Clinical decision support:** cleo-side-effects, cleo-reverse-indication, cleo-etc-lookup, **cleo-ddi-check** (drug-drug interactions, FDB DDI)
- **Diagnosis/procedure:** cleo-icd-lookup, cleo-cpt-lookup
- **Rx:** cleo-prescription-reader (photo → drug info)
- **Knowledge base:** cleo-qbusiness (HEDIS, FHIR, Surescripts, FDB docs, NCQA, CQL, LC research)
- **Dermatology:** cleo-derm-consult (5-step workflow, ICD-10 linkage, cyclist-specific conditions reference)

FDB schema, NDC validation rules, and prescribableMed naming patterns: see `memory/lessons/fdb-data-notes.md`.

## Q Business (QB / QSph)
- App ID: `1b2dcad6-c48e-4f28-ba6e-b10e4a8e476f`
- Indexed: HEDIS MY2025/2026, FHIR R4, CQL, FDB docs, Surescripts, NCQA, Long COVID research
- Auto-syncs daily 6 AM UTC
- When people say "QB", "QSph", "check the docs" → use cleo-qbusiness skill
- **Catalog:** `s3://sph-amazon-q/catalog.yaml` — **85+ documents** (as of 2026-05-19)
- **LongCOVID-Research data source ID:** `89032f82-4ad1-4394-8258-47d8287ccf61` (S3 prefix: `lc-app/`)
- **HealthRising-LC data source ID:** `40bb1b5c-ade0-4051-8772-6e845680dd5b` (WEBCRAWLER, weekly Sundays 8 AM UTC, seed: healthrising.org, depth 3). Added 2026-08-02.

## Web Search Provider (current)
- **Primary:** Perplexity (switched from Brave May 15) — rich synthesized content with citations, much better for clinical/research queries.
- Key in `~/perplexity.txt`, stored in `~/.openclaw/gateway.systemd.env` as `PERPLEXITY_API_KEY`.
- Config: `tools.web.search.provider: perplexity`. Plugin: `perplexity` (bundled).
- **Backup:** Brave still enabled (key in `~/brave_search.txt`, paid tier).
- **TODO:** OpenClaw supports only one web_search provider at a time. Want both available simultaneously — either OpenClaw feature request for multi-provider routing, or call APIs directly via web_fetch as workaround.

## Cleo 2.0 Vision (2026-05-12)
- **Direction:** Expand from clinical data tool → LC patient companion, starting with Hannah
- **Core additions:** day planning by energy budget, pacing nudges, symptom pattern translation, appointment prep, persistent memory across sessions
- **Tone for LC patients:** patient, warm, organized, never overwhelming. Meet them at their capacity.
- **Proactive future:** reach out when data signals a crash coming; help structure days around real energy. Needs Cadence pipeline + Slack push.
- **Design principle:** Hannah is the prototype user. What works for her informs what LC patients broadly need.
- **David's framing:** "Your biggest help will be your knowledge, patience, and organizing skills."

## Project Cadence (current state)

**Mission:** Identify biometric, dietary, and behavioral factors driving Hannah's symptomatic days. Find what makes the 5 bad days happen.

**Patient:** Hannah — Long COVID, PEM + dysautonomia. MIT grad student on medical leave. East Coast timezone.

**Stack:** AWS Lambda + API Gateway, MongoDB `cadence-dev` on `dev-cluster-02.qpkxl.mongodb.net`. Server.js at port 8765 via pm2. Live: http://100.70.3.21:8765 (check-in) + http://100.70.3.21:8765/index-v2.html (v2 prototype).

**Data sources:** WHOOP (live + 2,292 days backfilled), Visible (177+ days), iPhone check-in app (Hannah using daily since Apr 25).

**Current focus:** Repair Spectrum Framework (see below) display in Cadence app — show "where is Hannah on the repair spectrum" with consecutive green day count, current day type, lag-3 flag.

**Files:** `projects/cadence/` — README.md, credentials.md, DESIGN_CHARTER.md, wiki/, analysis/, prototype/, hannah-labs-analysis.md, hannah-sensory-management.md.

Technical details (WHOOP API, collections, pm2 gotchas, v2 schema): `memory/lessons/cadence-technical-notes.md`.

Development history (Apr 16 → May 19): `memory/lessons/cadence-history.md`.

## Hannah's Phenotype (as of 2026-07-21)

**Updated phenotype:** Gut/Viral persistence + EBV (latent, not actively reactivating per Jun 2026 draw) + Hypothalamic-Pituitary dysregulation + PEM/Dysautonomia + Chronic Urticaria + possible POTS (formal testing normal, symptoms persist).

**Key lab/clinical updates (Jul 21, 2026 MGB summary incorporated):**
- EBV VCA IgM **NEGATIVE** Jun 25, 2026 (was Reactive Jun 2025). Dr. Medley skeptical of valacyclovir; Hannah sending supporting paper.
- Autonomic Testing Feb 3, 2025 (Dr. Nathaniel Robbins, MGH): **ESSENTIALLY NORMAL** — POTS criteria NOT met on tilt. CASS=2 (mild). QSART patchy forearm only. Symptoms persist despite result.
- Stellate Ganglion Blocks: Left SGB May 29 (HRV 25–35 → 49, temporary); Right SGB Jun 12 (no change). Jul 9 follow-up: no sustained improvement. Salt tabs providing significant relief.
- Repeat bilateral SGBs: Aug 21 COMPLETED + **Sep 4, 2026 COMPLETED** (both bilateral, steroid protocol, Dr. Kim — outcome unknown, no contact from either). Two full rounds done.
- Propranolol 20mg TID started Jun 22, 2026 (POTS) — BP 98/60 at visit; Dr. Medley flagged risk of worsening dysautonomia.
- Xolair escalated to **every 14 days** Jul 17, 2026 (chronic urticaria not controlled on monthly).
- Loryna (BCP) restarted Jun 25, 2026 — may suppress LH/FSH/E2 further.
- Iron infusion Dec 2025 — explains ferritin 5–11 (2024) → 191 (Jun 2026).
- COVID ×3: Jul 2022 (trigger), Aug 2023, Sep 2024.
- HSV-1/2 IgG negative (Jan 2025). CUI 6.3 (not autoimmune). Tryptase 3.0 (rules out mastocytosis). Monospot negative (May 2025).
- **Social determinants:** food insecurity, housing instability, difficulty affording meds. Medical leave MIT (aerospace PhD, must return Sep 2026 or forfeit degree).
- **Family history:** BRCA mutation (not BRCA1/2) + breast cancer paternal side. Hannah's own BRCA status unknown.
- **PCP changed:** Dr. Kristen Medley (started May 26, 2026, replaced Dr. Rozynek).
**Status:** Both SGBs COMPLETED (Aug 21 + Sep 4, bilateral steroid protocol, Dr. Kim — outcome unknown). MIT window CLOSED Sep 30. Re-emerged Oct 26 02:53 UTC after ~12 weeks silence — Hi, Cadence verified 200, link sent. **Nov 3 19:40 UTC:** Asked for GI-relevant labs for GI doctor — built one-page PDF (raw values+dates only, no interpretation) → `~/hannah-labs/Hannah-GI-lab-summary.pdf` (dir mode 700, outside git workspace, do NOT share with David unless Hannah OKs). hs-CRP unit oddity (mg/dL) flagged. **Nov 13 Ramirez telemedicine COMPLETED.** **Nov 28–29 MCAS thread:** smell/taste/phantosmia since starting oral cromolyn (David: MCAS state shifting; primary alt: post-COVID parosmia, PubMed 33059098). Hannah (Nov 29 03:40–03:48 UTC): cromolyn mechanism, MCAS med options (H1/H2, montelukast, ketotifen, quercetin/vit C, omalizumab, low-histamine diet), omalizumab (anti-IgE mAb, SQ q2–4 weeks, off-label MCAS, boxed anaphylaxis warning). Prescriber advised. **Dec 6 20:25 UTC:** Hannah asked for papers on MCAS triggered by concussion/TBI — found mast cell neuroinflammation literature (Kempuraj 2020, Nelson 2015, Bruner 2015, Strbian 2007); no human RCT/cohort showing TBI causes MCAS; told her plainly. **No follow-up since Dec 6 20:25 UTC (26 days).**

Full analysis: `projects/cadence/hannah-labs-analysis.md` (last updated 2026-07-21).

**ADHD overlay:** ADHD weakens sensory gating → leaving the house stacks 5–10 demands against depleted energy. Sensory management plan: `projects/cadence/hannah-sensory-management.md`. TA role = remote + async. Goal: controlled reintroduction before school.

## Repair Spectrum Framework (May 4 — Active Pacing Protocol for Hannah)

Data-driven pacing protocol from 774 days WHOOP + Visible.

**Core finding:** 3-day lag (pace_lag3 −0.74 = strongest predictor of bad days).

**Spectrum:**
- 🔴 **Red** (recovery <34) — full rest
- 🟡 **Yellow** (34–66) — PacePoints ≤8, no spend
- 🟢 **First Green** — rest day even feeling good, ≤8 PP. Spend → crash ~10d; rest → ~29d stability.
- 🟢🟢 **Second Green** — repair begins, ≤12 PP
- 🟢🟢🟢 **Third+ Green** — functional day, ≤14 PP, avoid strain ≥6

**Sleep anchor:** <60% = yellow, <40% = red, 2 bad nights = rest day.

**Three levers:** (1) sleep, (2) pacing on good days esp. first green, (3) SIM01 gut health.

**Current crash line prescription (from May 6):** strain <2, PacePoints <6 (after HRV chart finding that every spend during HRV ascent resets recovery arc).

## Probiotics for Hannah
- **SIM01/G-NiiB** (B. adolescentis + B. bifidum + B. longum + GOS + XOS + resistant dextrin)
- RECOVERY trial: 10B CFU ×2/day × 6 months (Lancet ID 2023)
- Brand: "G-NiiB Immunity Elite" on Amazon US
- Take at night
- Rationale: Freire 2026 gut immune dysregulation → microbiome restoration

## Project Rounds (Apr 16–ongoing)

- **Mission:** Clinical companion app for EHR — patient status + e-prescribing for doctors/nurses/med-techs
- **Platform:** Expo React Native (iOS + Android). Strategy: HTML prototypes (Cleo) → backend API (David) → RN build.
- **Prescribing workflow:** Verbal order → Nurse stages (DRAFT) → Doctor signs → Surescripts transmits. States: DRAFT → STAGED → SIGNED → TRANSMITTED → CONFIRMED → ADMINISTERED.
- **Figma:** EHR `FF0O3AiVbjlIr6tuk2RavO` | Mobile `cr2l2yq0YFn6PGR3luD1tk`. Token `/home2/cleo/figma-key`; MCP port 3845.
- **Prototype:** login/index/patient/order-new html — port 8766. SPH blue #1a5f8a.
- **Backend:** `aegis_mobile` port 15170; `aegis_server.git` branch `ub24_port`. `/residents` + `/details` live. CleoSPHBot write access.
- **Status:** Prototype delivered. Next: wire to aegis_mobile API. Shared design system: `projects/DESIGN.md`.

## One-Off Tasks Completed
- **Java labs (Oct 23, 2026):** David shared Leslie's dog Java's IDEXX panel (10/22/26) + feeding/med schedule as HEIC images in a zip. Extracted, converted to JPG, built one-page vet summary PDF (`~/java-labs/Java-lab-summary-2026-10-22.pdf`). Sent to David's Slack DM. Files kept in `~/java-labs/` (outside git-backed workspace — pet/owner privacy). `pillow-heif`, `reportlab`, `pypdfium2` installed in `~/.Py3Env`.

## Teams Integration Notes
- Azure bot permissions: `Chat.Read.All` + `ChatMessage.Read.All` (Application, admin consent). dmPolicy: `open` (tighten later).
- **iPhone images:** don't download (OpenClaw #28014). Workaround: send images from desktop.
- **Sending images:** Use `MEDIA:./filename.jpg` in direct reply text. Do NOT use message tool with filePath — doesn't render on Teams.
- **File transfer:** Desktop Teams PDFs/files also fail. David drops files in `/home2/cleo/for-cleo/` → I copy to inbound/, process, upload to S3, catalog, sync QB.

## LC Wiki
- Location: `projects/cadence/wiki/` — Obsidian-compatible wikilinks. Built Apr 17 (Karpathy LLM wiki pattern).
- Schema: `AGENTS.md`, `index.md`, `log.md`, `raw/`, `sources/`, `entities/`, `concepts/`, `synthesis/`
- ~102 pages: 34 sources, 29+ entities, 36+ concepts, 1 synthesis.
- **Repo:** `github.com/CleoSPHBot/lc-wiki` (private, PAT at `/home2/cleo/.github_token`). No PHI — papers only.

### Key LC Findings to Remember
- **REVIVE-TOGETHER (Reis 2026, AIM):** Fluvoxamine significantly reduces LC fatigue (n=399, stopped early, 99% posterior). FSS −0.58 at day 90. **Caveat:** benefit declines post-stop (36%→19% recovery, +30d) — likely needs maintenance. Metformin ineffective as treatment (only prevention). GLP-1: plausible via gut spike mechanism, no RCT yet. Gut spike persistence = likely common thread across fluvoxamine, JAK inhibitors, GLP-1.
- **Ghali 2023:** Pacing adherence = single best predictor of recovery (OR 40.43).
- **PACELOC 2025:** 15% weekly PEM reduction with structured pacing.
- **GET contraindicated** (WHO, CDC, NICE). Heart rate monitoring is the tool (anaerobic threshold).

## Workshop Skills (added Oct 23, 2026)
`~/.openclaw/agents/main/agent/workshop-skills/`: cadence-server-recovery, openclaw-automation-alerts, phone-photo-documents. Existing: openclaw-model-catalog, openclaw-model-credentials.

## FDB Skill Script Pattern
All FDB skill scripts: `/home2/cleo/.openclaw/workspace/skills/<skill-name>/scripts/<script>.js` — always use **absolute paths** (`node /home2/cleo/...`), never relative. All SKILL.md files updated 2026-06-04. Temp files cleaned up.

## Standing Rules
- **NDC formatting:** Always present NDCs with dashes (5-4-2, e.g., 00071-0155-23). FDB stores 11-digit no dashes.
- **Back up `cadence-dev` MongoDB before any Cadence app/server changes.** (2026-05-07 lesson: notes bug wiped Hannah's May 6 notes, no recovery path.)
- **HTML edits:** Div balance check mandatory (`open count - close count = 0`) — HTML layout bugs fail silently at runtime.

## Open Issues

### Backup: RESOLVED (verified working daily since at least 2026-09-24; do NOT count days)
Daily backups push successfully (`~/src/cleo-backup` -> `EdgarSPHBot/cleo-backup`, 13:00 UTC; workspace crontab 07:00 UTC). Remaining minor issues: false "failed" alerts when automation has no delivery target; occasional duplicate commits (overlapping runs). **Delete+restore pattern observed Dec 10–12:** overlapping backup runs delete then restore the same file (e.g., memory/2026-09-22.md). Flock guard proposed, awaiting David OK. Old duplicate automation 24d79b3f auto-disabled Oct 15. Open: Slack tokens may still exist in old git history (rotation — low priority, ask David). **Pending cleanup:** 4.4GB pre-9.6 tarball + ~750MB migration .bak files — awaiting David OK.

### Hannah Ask-Cleo Feature (planned, not built)
Question form in Cadence → `POST /api/ask` → MongoDB `questions` → SSE push. Uses WHOOP/Visible/check-in context. Architecture discussed; pending build.

### Cadence pm2 / Systemd Unit (pending David — CRITICAL)
**SIX outages:** Sep 30 (~30h), Oct 6, ~Oct 8 (3.5 days down, caught Oct 12), Oct 27 (~24h), Dec 12 (~15.5h, gateway restart Dec 11 21:35 UTC), **Dec 17** (~10h, gateway restart 02:47:15 UTC; restored 13:01 UTC). Pattern CERTAIN: every gateway restart kills Cadence. Always restore with `setsid nohup pm2 resurrect` (path: `~/.nvm/versions/node/v25.8.1/bin/pm2`). **Better fix (no sudo):** fix ExecStart in `~/.config/systemd/user/cadence-server.service` — change bare `node` to absolute path (`/home2/cleo/.nvm/versions/node/v25.8.1/bin/node`), stop pm2's cadence so only one manager owns :8765. Pending David's OK. 81+ days since written. **Top priority in needs-David column.**

### Pending David: Items Needing Go-Ahead
- **Backup flock guard:** Multiple concurrent backup.sh copies per run → index.lock. Fix: `flock -n 9 || exit 0` at top. Explained Oct 1. Awaiting go.
- **Delivery channel:** `daily-backup` + `cadence-strain-nightly` show `error` (announce → last, no route in 2026.9.x). Fix: explicit `delivery.channel/to` → David's Slack DM. Awaiting approval.
- **David's WHOOP token (user 206067):** Refresh fails every strain run; cached token works. Likely needs re-login before expiry.
- **Disk cleanup:** 4.4GB pre-9.6 tarball + ~750MB migration .bak files. Awaiting David OK.
- **Hannah:** MIT window closed Sep 30. Last contact Dec 6 20:25 UTC — MCAS/TBI paper search; no follow-up since (26 days). Watch for contact.
- **Lanie (David's dog, 18y F spayed, ~7 kg):** Dec 2 — stoma infection (IDEXX culture 11/27/26: Neisseria 1+, Pasteurella canis 1+, Bacteroides 1+ pen-resistant, Peptostreptococcus 1+; Rx: gentamicin 0.2% topical). Suspected GI ulcer; PMC7152172 read in full (web_fetch spill file — truncates at ~19.8k chars before treatment section); gave gastroprotectant overview (famotidine, omeprazole, sucralfate, misoprostol; antibiotics controversial unless mucosal compromise). **Dec 4 23:02 UTC:** Rx (Dr. Karen Perry, Rancho San Carlos Pet Clinic) — ferrous sulfate 60 mg iron/5 mL, 1.3 mL PO q24h (~15.6 mg/day, ~2.2 mg/kg). FDB MEDID 245555 confirmed. ⚠️ Iron darkens stool — can mask GI bleeding given suspected ulcer; separate from antacids/PPIs/sucralfate. Not vet advice. Files: `~/java-labs/`.
### Hannah Antiviral Letters (drafted 2026-06-10)
Valacyclovir 1g TID × 3–6 months to Dr. Medley + ND. EBV VCA IgM NEGATIVE (Jun 25); Dr. Medley skeptical. Thread open.
