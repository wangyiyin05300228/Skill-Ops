---
name: workbench-ux
description: Enterprise Workbench UX spec for Feishu/Lark, WhatsApp and WeChat workbenches linked with a Personal Agent across consumer, work and home devices plus a developer terminal (CLI/TUI) surface (voice, image, text, structured/semi-structured file and CAD input). Use when designing or building any workbench UI, message card, voice flow or agent hand-off, when deciding which channels, devices and input modalities a workbench should support, when mapping end-to-end user journeys or service blueprints (waiting, decisions, exceptions, traceability), when building spatial design flows (CAD-linked graphic interaction, wiring/appliance installation rendering), or when building workbench CLI/TUI commands for developers and ops.
version: 0.4.0
---

# Workbench UX Skill

> Status: draft (v0.4.0, after R04 user journeys & service blueprints; includes H01–H03 human-feedback rounds). Compiled from `docs/ux-spec/`. Rules become authoritative at version ≥ 1.0.0; until then treat them as strong defaults.

## How to use
1. Before building any workbench surface, identify: **channel** (Feishu / WeCom / WhatsApp / WeChat), **device class** (see device roles), **input modality** (voice / image / text / file), and **target persona** (employee / manager / external client / in-transit or at-home / homeowner / designer / installer / developer / ops).
2. Check the **scope matrix**: if the cell is not marked Launch or Later, it is **Never** (SCOPE-002). Don't build it.
3. Check the **device role**: is this moment allowed on this device? If not, hand it off with a deep-linked push notification and clear object + location + action copy (SCOPE-004, MENTAL-004).
4. Label the surface with exactly one of the **four moments**: Ask → Working → Decide → Done.
5. Apply the rules below by ID; cite rule IDs in code comments and reviews.
6. Run the self-check list before shipping.

## Core model
- **Definition**: The Workbench is the surface where a user glances, taps or speaks while their Personal Agent does the work. The Agent executes; the Workbench captures intent, shows progress, and asks for decisions.
- **Five principles**: P1 One Thing per surface · P2 Be where users already are (native channel first) · P3 Intent over interface (confirm, don't fill) · P4 Agent does, human decides · P5 Same soul on every screen.

## Launch scope (R02)
- **Hero journey**: Expense, "snap to claim, one tap to approve". The employee sends a photo, e-invoice (PDF/OFD/XML), text or voice note → the Agent prefills → the employee taps **提交** → the manager taps **批准** → Done ("预计 X 月 X 日到账"). Targets: employee ≤ 2 taps, manager ≤ 1, employee time ≤ 20 s, ≥ 90% completed without leaving the chat.
- **Wave 1**: Feishu on phone + PC (tablet just inherits that layout). Modalities: image, single e-invoice file, text, IM voice message.
- **Wave 2**: WeCom and WhatsApp (phone/PC); watch (manager approve/return + Done alerts); earbuds (voice "log an expense" + Done readout); batch Excel/CSV; group chat.
- **Wave 3**: car (voice Ask + Done only), smart speaker (de-identified "where's my claim"), live voice on phone.
- **Never**: meeting-room screen, TV, home displays, and WeChat consumer Mini Program/Official Account for internal expenses; video input; dashboards and policy config inside the Workbench.

## Hero journey 2: spatial design & rendering, "see your finished home" (H01)
- **Flow**: the designer drops a floor-plan DWG/DXF on PC and states needs ("客厅要投影，厨房多留插座") → the Agent places switches/sockets, routes wiring, places appliances, and renders the finished look → the designer taps **发给业主** → the homeowner sees a static render card on their phone (WeChat; WhatsApp overseas) and taps **确认方案** (optionally **看 3D** / **我有意见**) → the family can view the renders together on the TV (read-only) → the installer gets an on-site briefing card ("客厅 · 东墙 · 5 个点位").
- **Targets**: homeowner ≤ 1 tap; static render visible in the card ≤ 2 s; 3D page interactive ≤ 5 s on 4G, otherwise auto-fallback.
- **Card vs page**: cards carry only the four moments (ack, progress, a Decide card with a static render, a Done summary). All graphic interaction (view nav, select, drag, measure, annotate, layers) happens only in a page (Web / Mini Program / Feishu web app).
- **Device split**: PC = edit · tablet = on-site check + annotate · phone = view & decide (homeowner) / briefing (installer) · TV = family co-viewing, read-only, no prices or personal info · meeting room = de-identified design review · watch/earbuds/car/speaker = Done alerts and status only.
- **Sequencing**: spec design runs in parallel now (human-approved 2026-12-10); when development starts is up to the human (SCOPE-001).
- **Never**: homeowner editing CAD on a phone, real-time ray tracing on device, VR, professional calculations (load, wire gauge, circuit IDs) shown to homeowners, prices on TV or meeting-room screens.
- **Wiring colors** (reserved for R07/R17b, per GB 50303): N = light blue, PE = yellow-green, L1/L2/L3 = yellow/green/red. These must not collide with brand or semantic colors.

## Developer terminal surface: CLI / TUI (H02)
- **Role**: the Workbench's "back side" for developers, ops/SRE and IT admins: query, preview/dry-run, logs/trace, retry, batch, scripting, CI. Not a fifth channel for business users (SCOPE-016). Runs in a PC terminal, over SSH, or in CI; no phone-terminal design.
- **Same thing everywhere (SCOPE-017)**: the first output line of Ask returns the task ID (e.g. `EXP-1210-0042`, format finalized in R05); card IDs can be copied and pasted into the CLI; human output uses the card's state names; `--json` uses stable English keys from one state dictionary (`received` 已收到 · `working` 进行中 · `awaiting_confirmation` 待你确认 · `awaiting_approval` 待审批 · `approved` 已批准 · `superseded` 已由新版替代 · `failed` 未办成; R04 draft additions, finalized in R05/R13: `returned` 已退回 · `withdrawn` 已撤回 · `paying` 打款中 · `paid` 已到账 · `changes_requested` 已提意见 · `confirmed` 已确认方案 · `site_issue` 现场问题处理中); output links back to the same card/page (`--web`). Never expose DB primary keys.
- **Batches**: W1/S1 = read-only + card preview/dry-run (+ CAD conversion pre-check) + low-risk idempotent retry · W2/S2 = consequential ops (void, resend Decide push, replay callbacks, batch, bulk re-render), TUI, read-only natural-language diagnosis, batch CSV/Excel import · W3 = employee self-service Ask (Decide still handed off to IM) · later = Agent executing suggested commands (R16/R17d).
- **Never in the terminal**: business decisions (submit/approve/return/homeowner confirm), batch approval, graphic interaction or rendering images/3D (print a path/link instead), managers/homeowners/clients as users, multi-panel TUI dashboards, voice/video input.
- **TUI does only two things**: interactive prompts/selection in a TTY (≤ 3 options per prompt) and following one task (progress + logs).
- Output/exit-code/help/quiet-mode details come in R17d (`22-cli-tui.md`).

## User journeys & service blueprints (R04)
- **Seven stages**: Discover → Ask → Delegate to Agent → Wait → Decide → Deliver → Trace. Wait ⇄ Decide loops once per decider (expense: employee submit, manager approve; spatial: designer review, homeowner confirm) plus return / "我有意见" loops.
- **Moments belong to surfaces, states belong to tasks**: the same task (`awaiting_approval`) is a Decide card for the manager and a Working card ("待审批 · 王经理 · 通常 4 小时内") for the employee.
- **Journey ends where the initiator's goal is met**: expense = money received ("¥45.00 已到账 · 尾号 8821"), not "approved"; spatial = built as confirmed (completion check vs the confirmed version), not "confirm tapped".
- **Every blueprint** has lanes: user action · frontstage touchpoint (channel · device · moment) · line of visibility · backstage (Agent) · support (approval flow, finance/bank, tax verification, CAD conversion, render farm, ops CLI) · state key.
- **Mandatory branches**: unclear/failed recognition, duplicate (same invoice no. = block; similar = warn + confirm), policy breach, return/feedback (new version, same ID, diff line), withdraw, decider silent (reminders, tell initiator, optional delegate; never auto-approve), channel window expired (new template card, old superseded), downstream failure (payment bounce, render failure, site mismatch), backstage outage (honest card + ops alert → CLI fix → card restored in place).
- **Relay paths & reassignment in blueprints (H03)**: L1/L2/L3 change only location and detail, never the moment, state or task ID; if notification permission is unknown, send L1/L2 first and add the single L3 summary pin if the Decide card stays unopened. Back-office reassignment with the amount unchanged = one line on the existing card + audit record, never back to Decide; an amount change = return path (`returned`, v2).
- **Spatial change rule (default, pending human sign-off)**: site changes that alter what the homeowner sees → homeowner re-confirms; wiring-only changes → designer confirms, homeowner informed in a digest.

## Device roles (SCOPE-004)
| Device | Role | Allowed moments |
| --- | --- | --- |
| Phone | Home base | Ask · Working · Decide · Done |
| PC | Deep work, detail, batch, files | All four (+1 detail panel) |
| Tablet | Follows phone/PC, no dedicated design | All four |
| Watch | Glance and tap (≤ 2 actions, no text entry) | Decide (binary, fits one screen) · Done · status query |
| Earbuds | Listen and speak (≤ 3 spoken options) | Ask (voice) · status query · Done; Decide only if low-risk and reversible |
| Car | Listen while driving; any glance ≤ 2 s | Ask (voice) · status query · Done readout. **No consequential Decide** |
| Meeting-room screen | Shared, team content only | Working · Done (team-level); spatial: de-identified design review |
| Smart speaker | One sentence at home | Ask · status query (de-identified) · Done (de-identified) |
| TV / home display | Shared, far away, read-only | Done summary (de-identified); spatial: family co-viewing of renders (read-only, no prices or personal info, no Decide) |
| Terminal CLI / TUI | Deep work + automation for dev/ops (PC terminal, SSH, CI) | Ask (command/file/stdin) · Working (query/follow/logs) · Done (one-line result + exit code); Decide only for ops actions, protected by default; business Decide is handed off to IM |

## Personas, mental models & signifiers (R03)
- **Employee (Ask)**: Mental model = *"I fronted the money; take this receipt, fill it, pay me back."* Fragile early trust: acknowledge input in ≤ 1 s, flag uncertain fields, and finish with payout timing.
- **Manager (Decide)**: Mental model = *"A stack of sheets to sign off in 2 minutes."* Lead with who + amount + reason + compliance; lock/replace buttons immediately after acting; require a brief reason on Return.
- **External Client / Partner (W2, WhatsApp/WeChat)**: Mental model = *"Official company service desk; zero tolerance for internal IDs or silence."* On first touch, state company identity + ≤ 3 actionable options; mark read + typing indicator immediately.
- **Employee in Transit / at Home (W2–W3)**: Mental model = *"Hands-free helper, private details kept off shared audio/screens."* Give progressive single-question voice signifiers; de-identify shared outputs.
- **Homeowner (spatial Decide, non-expert, external)**: *"Show me what my finished home looks like; I can't read drawings."* Default to the finished-look view; describe points in everyday language; allow tap-on-render + voice feedback; state what confirming triggers.
- **Designer / electrical engineer (spatial editor)**: *"The drawing is the single source of truth; the Agent assists, I decide; every change is traceable."* Show the rationale for each auto-placement; carry the version across CAD, render, card and confirmation.
- **Developer / platform engineer (builder, CLI)**: *"The terminal is my workbench: queryable, scriptable, CI-ready, predictable; success means success."* Help with examples; CLI verbs = IM action words; honest exit codes; human vs machine output separated.
- **Ops / SRE / IT admin (guardian, CLI)**: *"Before I change production, show me exactly what, how many and where; afterwards, show who did what."* Dry-run first, confirm with object + count + environment; batch results report success N / failed M with failed IDs; never makes business decisions.
- **Installer (on-site viewer)**: *"Tell me what to do on this wall; no searching, no typing."* Organize by room → wall; big targets, high contrast, voice queries; one-tap photo report when the site doesn't match the drawing.
- **3-tier prefill signifiers (MENTAL-002)**:
  - *Fact* (direct OCR/e-invoice): normal text + brief source cue (`来自电子发票`).
  - *Inferred* (history/context): normal text + rationale cue (`按上次习惯填为：市内交通`). **One-tap submit allowed** (human-confirmed, H03).
  - *Uncertain / Missing*: **explicit visual highlight or voice-first prompt**; block silent one-tap submit until checked.
  - **Money and payee are never Inferred** (H03): amount, currency, payee/bank account and external recipients are only Fact or Uncertain. Inferred covers only fields that can be fixed afterwards without changing the amount or who gets paid (category, cost center, purpose wording, default approver).
  - **Back-office reassignment** (H03): when finance/approver changes an inferred field, tell the employee in the Done card (`类别已由「市内交通」调整为「差旅交通」· 原因：跨城行程`) and keep an audit trail (who, when, old → new, why). Don't delay payout or ask for a new Decide. If the change alters the amount, it's a Return/alert (MENTAL-007), not a reassignment.
- **Hand-off fallback ladder (MENTAL-004, H03)**: pick the highest level that can actually reach the user.
  - *L1 full push*: notifications on and policy allows → deep-linked push with object + action (`这笔 ¥45.00 打车报销待你确认`).
  - *L2 de-identified push*: IT forbids amounts/names on the lock screen, or previews are off → `你有 1 笔报销待你确认`, still deep-linked; the amount shows only inside the card.
  - *L3 de-identified reminder + IM pin*: system notifications off → pin **one** summary card `待你确认（N）` in the user's 1:1 chat with the assistant (Feishu Pin API `POST /open-apis/im/v1/pins`). Never one pin per task; unpin or decrement in place as soon as a task is done, expired or superseded; never pin personal tasks in group chats (pins are visible to all members); the pin title is de-identified too. Spoken copy names the place: `已置顶在飞书里和助理的对话，打开就能看到`.
  - Channels: WeCom has no known pin API → use an unread summary card + app badge for now; WhatsApp has no business pin → no L3 for external clients. Car/speaker always use de-identified wording (SCOPE-005).
- **Feedback timeline (MENTAL-005)**: ≤ 1 s receipt ack (Feishu ≤ 3 s callback toast / WhatsApp read + `typing_indicator` / Earcon) → 2–10 s update card in place → > 10 s release user ("完成后会通知你"); **no infinite spinners on watchOS**.

## Rules
| ID | Level | Rule |
| --- | --- | --- |
| VISION-001 | MUST | Every card/page/voice turn maps to exactly one moment: Ask, Working, Decide or Done. |
| VISION-002 | MUST | Max 1 primary + 2 secondary actions (≤ 3 total) per surface; overflow goes into "More" or a list. Screenless: ≤ 3 spoken options per turn. |
| VISION-003 | MUST | Button labels start with a verb; ≤ 6 Chinese chars / ≤ 20 Latin chars. |
| VISION-004 | MUST | Decide surfaces are understood in 3 s: the title states the decision; key numbers (amount, deadline) sit at the top visual level; on voice, the first sentence states the decision. |
| PRIN-001 | MUST | Prefill everything inferable (context, image, file, history) and ask the user to confirm; never show an empty form for inferable data. |
| PRIN-002 | MUST | Money, permissions, external sends, deletes and irreversible actions require explicit human confirmation, with a plain-language statement of who, what, how much and when. Silence or timeout ≠ consent. |
| PRIN-003 | SHOULD | Low-risk reversible actions: execute immediately and offer undo for ≥ 10 s instead of a confirm dialog. |
| PRIN-004 | MUST | Use native components first (Feishu cards, WhatsApp interactive messages/Flows, WeChat/WeCom native). Jump to H5/mini-program only if native cannot do it, and keep a path back to the chat. |
| PRIN-005 | MUST | Same state names, action labels and task ID across all channels and devices; only layout and density may change. |
| PRIN-006 | MUST | Never show model names, prompts, tokens, raw confidence %, or internal error codes. When unsure, say so and point to the exact field. (Business surfaces; limited developer-surface exception: MENTAL-015.) |
| PRIN-007 | SHOULD | Push only Decide moments and subscribed Done results; batch informational updates. Home devices: urgent, personal decisions only. |
| SCOPE-001 | MUST | Each new workbench starts with one hero journey (one sentence + the four moments + launch targets). Don't start **development/launch** of a second scenario until the first hits its targets; spec design of a second scenario may run in parallel with logged human approval. |
| SCOPE-002 | MUST | Keep a device × channel and a modality × device matrix; mark every cell Launch / Later (wave) / Never. An unmarked cell means Never. |
| SCOPE-003 | MUST | Design for the most constrained channel (≤ 3 actions, ≤ 20-char labels, ≤ 3 spoken options); launch on the richest one (currently Feishu). No interaction that only works on the launch channel. |
| SCOPE-004 | MUST | A device hosts only the moments its role allows; otherwise hand off with a deep-linked push notification on the target device and state object + location + action (see MENTAL-004). If the push can't be delivered or written in full, follow the L1 → L2 → L3 fallback ladder; the spoken "location" changes with the level. |
| SCOPE-005 | MUST | Shared screens/speakers (meeting room, TV, home display, smart speaker) never show or speak personal sensitive data and never host consequential Decide moments; de-identified summaries only. |
| SCOPE-006 | MUST | While driving: voice Ask, status queries and Done readouts only. Defer consequential decisions with a deep-linked phone notification ("停车后点手机通知即可确认，已发提醒到你手机"); car readouts are de-identified (no amounts); if notifications are off, point to the pinned chat entry. Any glance ≤ 2 s. |
| SCOPE-007 | MUST | On screenless devices there is no channel, only the Agent: one voice, the same task ID, state names and verbs as on screens. Never name the source app or message type. Exception (H03): the user's everyday work app may be named purely as a *place* to find something ("已置顶在飞书里和助理的对话"); internal bot/app names, message types and template names stay forbidden. |
| SCOPE-008 | MUST | Every input modality for a task leads to the same confirmation card (same fields, order and actions). Modality only changes Ask. |
| SCOPE-009 | MUST | Every channel-specific surface (Flows, form containers, vote cards) has a fallback chain: reply buttons/list → plain text + link, with the same moment, copy and task ID. |
| SCOPE-010 | MUST | Proactive Decide/Done pushes use a fixed sentence plus variables (template-able for WhatsApp templates, WeChat subscription messages, WeCom template cards). No free-form Agent push copy. |
| SCOPE-011 | SHOULD | Moving a Never cell to Launch or Later needs a logged reason and human sign-off. |
| SCOPE-012 | MUST | Graphic interaction (view nav, select, drag, measure, annotate, layers) lives only in pages; cards carry the four moments with a static render. A card → page jump opens the exact view/layer shown in the thumbnail; the same decision can be completed in the page; the original card then updates in place, with a one-step way back to the chat. |
| SCOPE-013 | MUST | Spatial device split: PC edits · tablet checks on site · phone views & decides · TV co-views read-only (no prices, personal info or Decide) · meeting room = de-identified review · wearables/voice = Done alerts and status only. |
| SCOPE-014 | MUST | Picture before model: cards and pushes show a server-pre-rendered static image (≤ 2 s); 3D loads only on demand. Fallback chain: 3D → multi-angle stills → 2D plan + text list of points, with the same decision, copy and task ID. |
| SCOPE-015 | SHOULD | Non-experts (homeowner, family) default to the finished-look view described in everyday language; wiring, circuits and legend symbols are hidden until toggled. Professionals default to full layers. Same plan, same version, different default per role. |
| SCOPE-016 | MUST | The terminal (CLI/TUI) serves developers, ops/SRE, IT admins and power users only, for query, preview/dry-run, logs/trace, retry, batch and scripting. Never route managers, homeowners or external clients to it; every business outcome must be achievable in IM/Web (no terminal-only business features). |
| SCOPE-017 | MUST | Terminal and cards share one task ID (returned on the first output line; copy-paste works both ways; no DB keys), one set of four moments, and one state dictionary (human output = the same state names; `--json` = stable English keys mapped 1:1, never renamed after release); output links back to the same card/page/view. |
| SCOPE-018 | MUST | Business Decide (submit, approve/return, homeowner confirm, external sends) never happens in the terminal; hand off to the decider's IM card with object + location + action. Consequential ops actions (void, delete, resend push, replay, batch, bulk render) need dry-run preview, a plain-language TTY confirmation (what, how many, which environment), and an explicit confirmation flag when non-interactive; never default-yes or proceed on timeout. |
| SCOPE-019 | MUST | Every terminal capability works both with a human at a TTY and unattended in scripts/CI: when not a TTY, no prompts, no animation, no color; missing args fail fast with how to fix; results via exit code + stdout. Interactive wizards are only a TTY add-on, never the sole path. |
| MENTAL-001 | MUST | Align all UI structure, states and replies with the user's business mental model; never expose internal workflow engines, DB tables, queues or routing jargon. |
| MENTAL-002 | MUST | Distinguish 3 prefill tiers with clear signifiers: Fact (source cue), Inferred (rationale cue; one-tap submit allowed), Uncertain/Missing (explicit highlight/voice prompt; block silent submit). Keep raw % hidden. Amount, currency, payee/account and external recipients are never Inferred. Back-office reassignment of an inferred field is shown in the employee's Done card (old → new + reason) with an audit trail, without delaying payout or adding a Decide. |
| MENTAL-003 | MUST | Every interactive control needs a real signifier; never style passive status badges like buttons (fake affordances), and immediately disable/replace action buttons after acting, superseding or forwarding (no ghost buttons). |
| MENTAL-004 | MUST | Cross-device hand-off MUST trigger a deep-linked notification on the target device and state object + location + action (e.g., "这笔 ¥45.00 打车报销需在手机确认，已发提醒到你手机通知，点开即可批准"). Fallback ladder: L1 full push → L2 de-identified push (no amounts on lock screen) → L3 de-identified reminder + one summary pin in the 1:1 assistant chat, removed as soon as tasks close. The entry may degrade, but it must never disappear. |
| MENTAL-005 | MUST | Acknowledge input/taps within 1 s (Feishu ≤ 3 s callback toast, WhatsApp read + typing indicator, Earcon); update Working state in place; > 10 s releases user with async notification. No infinite spinners on watchOS. |
| MENTAL-006 | SHOULD | Lay out cards in causal reading order (Facts → Impact → Action at the visual end), with consistent relative action order across all devices and channels. |
| MENTAL-007 | MUST | Prevent costly slips/mistakes with forcing functions: frontend + backend idempotency locks, required brief reason on Return/Reject, and explicit secondary confirmation (`confirm`) when policy warnings trigger. |
| MENTAL-008 | MUST | Errors state What happened + Why + One-step recovery in plain language; preserve all uploaded files and entered data; never blame the user. |
| MENTAL-009 | SHOULD | On screenless/voice surfaces, give a brief spoken signifier (≤ 15 Chinese chars) on first use or > 2 s silence; ask one missing field at a time or guess-and-confirm. |
| MENTAL-010 | SHOULD | On external channels (WhatsApp/WeChat) and first-time employee contact, open with identity + 1–3 concrete capabilities (and expected SLA when async). |
| MENTAL-011 | MUST | Every render, plan card and homeowner confirmation shows its plan version (`方案 v3 · 12月10日`); when CAD or the plan changes, older cards/renders update in place to "已由 v4 替代" and their actions are disabled. |
| MENTAL-012 | MUST | For non-experts, use rooms, furniture and daily actions instead of legend codes, circuit IDs or coordinates; support "tap on the render + say it" feedback, which the system resolves into a precise element reference. |
| MENTAL-013 | SHOULD | On-site mode for installers: one hand, large targets, high contrast, one wall at a time, voice query and voice annotation, no text entry (sizes set in R10/R19). |
| MENTAL-014 | MUST | Terminal results never lie: exit code 0 only if this command itself succeeded (failure/partial failure ≠ 0); business state is reported via the state dictionary, never as "done" (e.g. handed off to IM ≠ completed); human messages and machine output are separated, machine fields stable within a major version; batch ops report success N / failed M plus failed task IDs. |
| MENTAL-015 | MUST | PRIN-006/MENTAL-001 stay unchanged for business surfaces. Developer surfaces (CLI, TUI, diagnostic mode) may show error codes, trace IDs and raw fields, but each error still starts with What + Why + One-step fix (MENTAL-008); model names, prompts and raw confidence only appear in an explicit diagnostic mode (`--debug`, R21 permissions); none of this flows back into business surfaces. |
| JOURNEY-001 | MUST | Done = the initiator's goal (expense: money received; spatial: built as confirmed), not a system step. Intermediate results say "next · who · when" ("已批准，预计 12 月 15 日到账"); only the true end gets a proactive Done push. |
| JOURNEY-002 | MUST | Every touchpoint in a journey/blueprint maps to one moment (per viewer) and one state key from the single dictionary; add missing states to the dictionary (R05/R13) before any UI uses them. |
| JOURNEY-003 | MUST | Delegation receipt = task ID + what the Agent will do + ETA / who's next, updated in place on the same card. |
| JOURNEY-004 | MUST | Every Working surface shows who is handling it (Agent / named person / finance / render) and an ETA or deadline; never a bare "处理中". Multi-level approvals show only "next: who". |
| JOURNEY-005 | MUST | Every Decide moment has a designed silence path: template reminders, initiator informed, optional delegate. Timeout never approves, confirms or starts work. |
| JOURNEY-006 | MUST | Blueprints cover all mandatory branches (recognition, duplicate, return, withdraw, supersede, silence, window expiry, downstream failure, outage); each states frontstage copy, the re-entry step, preserved data and unchanged task ID. |
| JOURNEY-007 | MUST | Return / feedback / site change creates a new version under the same task ID (`EXP-1210-0042 · v2`); old Decide cards update to "已由 v2 替代" and disable; the new card's first line says what changed. |
| JOURNEY-008 | MUST | For every future push, the blueprint names its permission source (WeChat one-time subscription, WhatsApp 24 h window/template, IM app scope); ask for it at an earlier touchpoint where the user expects the result ("方案出来后通知你？"); without it, fall back (e.g. ask the designer to forward) so no decision is silently lost. |
| JOURNEY-009 | SHOULD | Design each journey's peak and end; the end touchpoint carries a concrete result (amount + card tail + date; match vs confirmed version), never a system message ("已流转", "已归档"). |
| JOURNEY-010 | MUST | After Done, the same task ID retrieves who decided what, on which version, when, with evidence — from the card's 详情, by asking the Agent, and via CLI; external users see only shared business identifiers. |
| JOURNEY-011 | MUST | Backstage failures surface on the same card in plain language (what happened, what's saved, what the system is doing, any user action, ETA) and alert ops with the same task ID; ops fixes restore the original card in place. No endless silent retries; ops never makes business decisions. |

## Never do
Dashboard-style homepages · forms for inferable fields · more than 1 primary button · a custom chat UI rebuilt inside a chat app · decoration that carries no information · onboarding carousels · machine/workflow jargon · notifications that need no action · a separate login per channel · personal data on shared screens · money decisions while driving · free-form push copy · "this client doesn't support this message" with no fallback · unmarked AI guesses indistinguishable from facts · unclickable badges styled like buttons · ghost buttons left active after acting · vague "sent to your phone" hand-offs without a push notification · infinite spinners on watches · multi-question voice prompts · clearing user input or blaming users on error · graphic editing inside IM cards · homeowners editing CAD on phones · a 3D spinner as the only way to see a plan · electrical drawings with legend codes sent to homeowners for "confirmation" · renders without a version label · prices or contract terms on the TV · business approvals or batch approvals in the terminal · `--yes`-by-default or timeout-as-consent for consequential ops · CLI-only business features · a separate set of state names or DB-key IDs on the terminal · commands that hang waiting for input in CI · exit code 0 with a "✓" on failure · TUI dashboards · trace IDs or error codes leaking into business cards · amounts on the lock screen when policy forbids it · silently skipping the push when it can't be written in full · one pin per task, stale pins left after a task closes, or personal pins in group chats · payee, account or amount shown as an "inferred" guess · silent back-office reassignment the employee only finds at month-end · ending a journey at "approved"/"archived" instead of the user's outcome · a bare "处理中" with no owner or ETA · timeout-as-approval or auto-start on silence · a new task ID for a resubmission · old-version Decide cards left clickable · pushes sent without a secured permission (no subscription/window) and no fallback · backstage outages hidden behind an endless spinner.

## Self-check
- [ ] Is this channel/device/modality cell marked Launch or Later in the scope matrix (not unmarked or Never)?
- [ ] Does this device's role allow this moment? If not, does hand-off trigger a deep-linked push notification and state object + location + action?
- [ ] Is this surface labelled with exactly one of the four moments?
- [ ] Does it have at most 1 primary and 2 secondary actions, with verb labels within the length limit, and would it still work as 3 WhatsApp reply buttons?
- [ ] On a Decide surface, can someone answer "what am I deciding?" and "what happens if I don't?" within 3 seconds, following Facts → Impact → Action order?
- [ ] Are inferable fields prefilled for confirmation, visually/verbally distinguishing Fact vs. Inferred vs. Uncertain (blocking silent submit on Uncertain), and does every input modality lead to the same confirmation card?
- [ ] Is no money/payee field (amount, currency, payee/account, external recipient) ever in the Inferred tier, and does a back-office reassignment show up in the Done card (old → new + reason) with an audit trail?
- [ ] Hand-off: is the right fallback level chosen (L1 full / L2 de-identified / L3 IM pin), does the spoken location match it, and is there at most one Workbench pin per user, removed or decremented the moment a task closes?
- [ ] Are passive badges clearly distinct from buttons, and are action buttons immediately disabled/replaced after acting, superseding or forwarding (zero ghost buttons, idempotent lock)?
- [ ] Does the user receive a receipt cue within 1 s, in-place progress updates, and async release > 10 s (with zero infinite spinners on watchOS)?
- [ ] Do consequential actions require explicit confirmation (`confirm` on policy alerts, brief reason required on Return/Reject), and stay off shared screens and driving?
- [ ] Are errors framed as What + Why + One-step recovery without clearing user input or blaming the user?
- [ ] On voice/external channels, are progressive signifiers (1 question per turn) and first-touch identity + capability cues present?
- [ ] Are only native channel components used, with fallback chain, cross-channel semantic consistency, template-ready pushes, and zero machine/internal workflow jargon?
- [ ] Spatial: does the card show a static render within 2 s, and does the page open on the same view/layer and let the user finish the same decision?
- [ ] Spatial: does each render/card/confirmation carry a version label, with older ones auto-superseded?
- [ ] Spatial: does the homeowner see the finished look in everyday language (wiring hidden by default), the installer see one wall at a time in on-site mode, and the TV show nothing price-related or decidable?
- [ ] Spatial: if 3D fails, does the fallback (stills → 2D plan + list) still let the user decide?
- [ ] Terminal: is this capability for dev/ops (not business users), marked with a batch in 01 §6B.6, and achievable unattended (no prompts/color/animation without a TTY)?
- [ ] Terminal: does it return the same task ID, state names (human) and dictionary keys (`--json`) as the card, plus a link back to the same card/page?
- [ ] Terminal: are business decisions handed off to IM, and do consequential ops offer dry-run, a plain-language confirmation and no default-yes?
- [ ] Terminal: does the exit code tell the truth (batch: success N / failed M), and do error codes/trace IDs stay on developer surfaces only?
- [ ] Journey: does Done mean the initiator's goal (money received / built as confirmed), and does every intermediate result say next · who · when?
- [ ] Journey: does every Working surface name the owner and an ETA, and does every Decide moment have a silence path with no auto-approval?
- [ ] Journey: are all mandatory branches in the blueprint, each re-entering the main path with data preserved, the same task ID, and versioned cards (old ones superseded, diff on the new one)?
- [ ] Journey: does every future push have a named permission source secured at an earlier touchpoint, plus a fallback?
- [ ] Journey: can the record be traced by task ID from the card, the Agent and the CLI, and do backstage failures show honestly on the same card and restore in place?

## Source
Full rationale, counter-examples and references: `docs/ux-spec/00-vision.md`, `docs/ux-spec/01-scope-matrix.md` (§6A spatial design, §6B terminal CLI/TUI), `docs/ux-spec/02-personas-mental-models.md` (Appendix A spatial personas, Appendix B developer/ops personas), `docs/ux-spec/03-user-journeys.md` (journey maps, service blueprints, exception branches, state-dictionary draft).
