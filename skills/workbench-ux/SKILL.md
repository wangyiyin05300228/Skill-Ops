---
name: workbench-ux
description: Authoritative Enterprise Workbench UX specification (v1.0.0) for Feishu/Lark, WhatsApp, and WeChat/WeCom workbenches linked with a Personal Agent across consumer, work, and home devices plus developer CLI/TUI. Use when designing, building, or reviewing any Workbench UI, IM message card, owned Web/Mini-Program page, voice/multimodal flow, CAD/3D spatial rendering, Agent hand-off, CLI/TUI command, UX copy/i18n, privacy/a11y guardrail, or design-token/CI pipeline.
version: 1.0.0
---

# Workbench UX Skill (v1.0.0)

> **Authoritative Release · v1.0.0** — Compiled from 24 spec chapters (`docs/ux-spec/00-vision.md`–`23-review-rubric.md`) and 6 W3C DTCG token files (`tokens/*.json`): **177 active rules** + **70 deprecated-ID aliases**. Cite `// UX-RULE: <ID>` in code, PRs, and reviews.

## How to use
1. **Classify**: identify **channel** (Feishu/WeCom/WhatsApp/WeChat/Web/CLI), **device**, **modality** (voice/image/text/file/CAD), and **persona** (employee/manager/external/homeowner/designer/installer/dev·ops).
2. **Gate scope & device**: unmarked cells in `01-scope-matrix.md` are **Never** (`SCOPE-002`). Disallowed moments hand off via L1→L2→L3 (`SCOPE-004`, `MENTAL-004`).
3. **Pick 1 moment**: every surface carries exactly one of **Ask → Working → Decide → Done** (`VISION-001`).
4. **Bind tokens & terms**: use `tokens/*.json`, 16-state dictionary v1 (`IA-005`), and canonical action lexicon (`IA-006`).
5. **Apply rules**: enforce `## Rules` and `## Never do`; cite `// UX-RULE: <ID>`.
6. **Pass Release Gate**: verify **G1–G7 (一句话评审清单)** and the checklist in `## Self-check` before shipping (`REVIEW-001`).

## Core model
- **Definition**: The Workbench is where a user glances, taps, or speaks while their Personal Agent executes. Agent executes; Workbench captures intent, shows progress, and asks for decisions.
- **4 Moments**: `Ask` (intent) → `Working` (progress+owner+ETA) → `Decide` (3s human decision, actor only) → `Done` (true initiator goal met). *Moments belong to surfaces; states belong to tasks.*
- **5 Principles**: **P1** One Thing (1 moment, ≤ 3 actions, ≤ 3 tiers) · **P2** Native channel first (1-step 「回到对话」) · **P3** Prefill & confirm, don't fill forms · **P4** Agent does, human decides (money/auth/external/irreversible = HITL) · **P5** Same `task_id`, states, and verbs everywhere.

## Reference cards

### 1. Two Hero Journeys
| Journey | Goal | Core flow & targets | Boundaries |
| --- | --- | --- | --- |
| **#1 Expense** 报销 | 拍票即报，一键审批 | Photo / `XML>OFD>PDF>OCR` / text / voice → prefill → **提交** (≤ 2 taps, ≤ 20s, ≥ 90% in chat) → **批准** (≤ 1 tap) → Done = **money received** (`¥45.00 已到账 · 尾号 8821`). | W1 Feishu phone+PC; W2 WeCom/WhatsApp/watch/earbuds/batch; W3 car/speaker/live voice. Never: consumer WeChat for internal expenses, video, dashboards. |
| **#2 Spatial** 空间渲染 | 看见自己的新家 *(See→Compare→Decide)* | PC DWG/DXF → Agent places/wires/renders → **发给业主** → phone `L3` still card (`≤ 2s`) → **确认方案** (≤ 1 tap) / **看 3D** (`≤ 5s` 4G) / **提意见** (tap+voice) → TV co-view → installer wall card → Done = **built as confirmed**. | Cards = 4 moments + static render; CAD/3D interaction = pages only. Never: homeowner CAD/pro chrome/X-Ray skeleton/Kelvin/prices on TV, phone ray tracing, VR. |

### 2. Device & Surface Roles (`SCOPE-004`, `SCOPE-013`, `SCOPE-016`)
| Device / Surface | Role | Allowed moments & guardrails |
| --- | --- | --- |
| **Phone / PC / Tablet** | Home base / Deep work+CAD / On-site | All 4 moments. Phone `≥ 44px`; PC `720/1120px` cap (CAD edge-to-edge + `320–360px` panel); tablet `mode.onsite` `≥ 56px` 1 wall/screen. |
| **Watch** | Glance & tap | Binary Decide (1 screen, ≤ 2 `42px` buttons, no H-scroll) · Done · status. No text entry or infinite spinners. |
| **Earbuds / Car / Speaker** | Voice / Driving / Home audio | Ask · status · Done (`≤ 15s`, `≤ 3` options). Car glance `≤ 2s`, `≥ 76px`; car/speaker de-identified, **no consequential Decide**. |
| **Meeting room / TV** | Shared review / 3m family co-view | Read-only de-identified Working/Done/renders. TV: `#121417`, `60/90px` overscan, `≥ 28px`, zero controls/prices/PII/Decide, 15m idle wipe. |
| **Terminal CLI / TUI** | Dev / Ops / SRE back side | Ask · Working (`watch`/logs) · Done (1-line + exit code) · ops Decide (`--dry-run`+`--confirm`). **Business Decide → IM hand-off (exit `6`).** |

### 3. 16-State Dictionary v1 & Canonical Action Lexicon (`IA-005`, `IA-006`)
**Task ID**: `<PREFIX>-<YYMMDD>-<seq>` (`EXP-261210-0042`, `DSN-261210-0007 · v3`), immutable across versions/resubmits/reassignments.

| State key (`--json`) | Moment | Tone | Display (Actor / Others) |
| --- | --- | --- | --- |
| `received` · `working` | Ask / Working | `progress` | 已收到 / 处理中 · {handler} · {ETA} |
| `awaiting_confirmation` · `awaiting_approval` · `returned` | Decide* | `action` / `progress` | 待你确认·审批·修改 / 待{actor}确认·审批 (去敏: 待审批) |
| `approved` · `paying` · `changes_requested` · `confirmed` | Working | `progress` | 已批准·打款中·修改中·已确认 · {next} · {ETA} |
| `site_issue` | Working | `caution.warning` | 现场有出入 · {handler} · {ETA} |
| `paid` · `built` | Done | `positive` | 已到账 (金额+尾号) / 已竣工 (N 处与 vN 一致) |
| `withdrawn` · `voided` · `failed` | Done | `caution` | 已撤回 / 已作废 / 处理失败 (原因+修复) |
| `superseded` *(version/card only)* | — | `receded` | 已由 {vN/新提醒} 替代 + 唯一 `[查看 vN]` |

*\*Only the current actor sees Decide (`tone.action`); others see Working (`tone.progress`).*

**Action Lexicon** (`≤ 6` CJK / `≤ 20` Latin, Sentence case; `wb <object> <verb>`):
- **Business-decision (CLI-reserved → IM hand-off + exit `6`)**: `submit` 提交 · `approve` 批准 · `return` 退回 · `withdraw` 撤回 · `confirm` 确认方案 · `feedback` 提意见.
- **Shared / Ops**: `edit` 修改 · `view` 查看详情 · `list` 查看全部 · `open` 打开/`--web` · `watch` · `preview` 预览/`--dry-run` · `retry` 重试 · `remind` 催办 · `void` 作废 · `new`.

### 4. Design Tokens Index (`tokens/*.json` — 6 W3C DTCG Files)
- `surface.json` — `S0` canvas / `S1` card / `S2` overlay (light shadows on `S2` only; dark luminance steps), radii `12/8/6/4px`, 5 tones, `opacity.receded (0.60)`.
- `color.json` — Brand Deep Slate-Indigo (`#2B4C7E`/`#7AA7E8`), cool neutrals (dark bans `#000`/`#FFF`), 5 tones + Feishu templates, 90/8/2 ratio, **SSOT `wiring.*`** (GB 50303 / IEC 60445).
- `typography.json` — Native CJK+Latin `sans` (0 CJK webfonts), `mono`, 6-step scale (`28/20/16/14–15/13/12px`, `12px` floor), `400/500/600`, `tabular-nums`, `mode.onsite`/`tv`/`elderly`.
- `spacing.json` — `4px`/`8px` grid, M3 breakpoints (`600/840/1200`), caps `720/1120px` (`280px` card), targets `24/44/56/76px`, `mode.*`, `loading` **SSOT-synced** with `motion.json#timing`.
- `motion.json` — Durations `0/100/150/240/320ms` (`≤ 400ms`), 4 zero-overshoot curves, `timing.*` (`100ms/200ms/400ms/1s/2s/10s`), `mode.reducedMotion`/`onsite`/`tv`/`watch`/`hostIm`/`cli`.
- `wiring-color.json` — Isolated 3D spatial PBR (`@workbench/tokens-spatial`), `xray.off`/`ghost`/`skeleton`, strong `20mm` solid red / weak `16mm` dashed cyan / helical PE `40mm`; hex **SSOT-synced** with `color.json#wiring`.

---

## Rules

| ID | Lvl | Rule |
| --- | --- | --- |
| VISION-001 | MUST | Every card, page, or voice turn maps to exactly one moment: Ask, Working, Decide, or Done. |
| VISION-002 | MUST | Max 1 primary + 2 secondary actions (≤ 3 total) per surface; screenless ≤ 3 spoken options/turn. |
| VISION-003 | MUST | Action labels start with a verb; ≤ 6 CJK chars / ≤ 20 Latin chars. |
| VISION-004 | MUST | Decide surfaces understood in ≤ 3s: title states decision, focal KPI/render on top; voice leads with decision. |
| PRIN-001 | MUST | Prefill all inferable data from context/image/file/history for confirmation; never show empty forms for inferable fields. |
| PRIN-002 | MUST | Money, permissions, external sends, deletes, irreversible ops require explicit human confirmation (who/what/amount/when); silence ≠ consent. |
| PRIN-003 | SHOULD | Execute low-risk reversible ops immediately with ≥ 10s Undo instead of a confirm modal. |
| PRIN-004 | MUST | Native channel components first; jump to Web/Mini-Program only when native cannot do it, keeping 1-step 「回到对话」. |
| PRIN-005 | MUST | Identical `task_id`, state names, and action lexicon across all channels/devices; only layout and density adapt. |
| PRIN-006 | MUST | Hide model names, prompts, tokens, raw confidence %, internal error codes on business UI (dev exception: `MENTAL-015`). |
| PRIN-007 | SHOULD | Push only Decide, subscribed Done, and actionable failures; batch info updates; home devices = urgent personal only. |
| SCOPE-001 | MUST | Start with 1 hero journey + targets; don't build/launch a 2nd until the 1st hits targets (parallel spec needs human sign-off). |
| SCOPE-002 | MUST | Maintain device×channel & modality×device matrices (Launch/Later/Never); unmarked = Never; moving Never needs logged sign-off. |
| SCOPE-003 | MUST | Design for the most constrained channel (WhatsApp: ≤ 3 actions, ≤ 20 chars, ≤ 3 spoken); launch on richest (Feishu). |
| SCOPE-004 | MUST | Host only moments allowed by device role; otherwise hand off via L1→L2→L3 push stating object+location+action (`MENTAL-004`). |
| SCOPE-005 | MUST | Shared screens/speakers (meeting room/TV/home display/speaker) never expose PII/prices or host consequential Decide. |
| SCOPE-006 | MUST | Driving: voice Ask, status, de-identified Done only (glance ≤ 2s); defer consequential Decide via phone push or L3 pin. |
| SCOPE-007 | MUST | Screenless devices have 1 Agent voice with same `task_id`/states/verbs; never name bots/templates (work app ok as place). |
| SCOPE-008 | MUST | All input modalities converge to the same prefilled confirmation card (same fields/order/actions); modality only changes Ask. |
| SCOPE-009 | MUST | Every channel-specific UI (Flows/forms/votes) has a fallback chain (Buttons/List → text+link) keeping moment, copy, `task_id`. |
| SCOPE-010 | MUST | Proactive Decide/Done pushes use fixed template-able sentences + variables; zero free-form Agent push copy. |
| SCOPE-012 | MUST | Spatial graphic interaction lives only in pages; cards carry 4 moments + static render; card→page opens exact pose & updates card. |
| SCOPE-013 | MUST | Spatial split: PC edits · tablet on-site · phone views/decides · TV read-only (no prices/PII/Decide) · meeting room de-identified · wearables = Done/status. |
| SCOPE-014 | MUST | Picture before model: cards show static render (`≤ 2s`); 3D on demand; fallback 3D → stills → 2D plan + text list keeping Decide. |
| SCOPE-016 | MUST | CLI/TUI serves dev/ops/SRE/IT admins only; never route business users; zero CLI-only business features. |
| MENTAL-001 | MUST | Align UI structure, states, copy with business mental models; never expose workflow engines, DB tables, queues, routing jargon. |
| MENTAL-002 | MUST | 3 prefill tiers: Fact (source), Inferred (rationale, 1-tap ok), Uncertain (highlighted/voice-first, blocks silent submit). Money/currency/payee/external NEVER Inferred. Show reassignments (old→new+reason) on Done + audit. |
| MENTAL-003 | MUST | Real signifiers on controls; never style badges as buttons; immediately disable/replace buttons after acting/superseding/forwarding. |
| MENTAL-004 | MUST | Hand-off triggers deep-linked push (object+location+action): L1 full → L2 de-identified → L3 reminder + single 1:1 IM pin (removed on close). Sync slots/drafts via `task_id`. |
| MENTAL-008 | MUST | Errors state What+Why+One-step fix in plain language, preserve 100% input/files, never blame users. |
| MENTAL-012 | MUST | Non-experts see rooms/furniture/everyday language (zero legend codes/circuits/coords); tap-on-render + voice resolves to elements. |
| MENTAL-015 | MUST | Dev/ops UI (CLI/TUI/`--debug`) may show `error_code`/`trace_id`/raw fields after What+Why+Fix; model/prompt/confidence only in `--debug`; never leak to business UI. |
| JOURNEY-001 | MUST | Done = initiator's real outcome (money received / built as confirmed), not a system step; intermediates say "next·who·when"; Done carries concrete result. |
| JOURNEY-004 | MUST | Delegation receipt & Working surfaces show `task_id`, handler, current/next step, ETA — updated in place; never bare "处理中". |
| JOURNEY-005 | MUST | Every Decide has a silence path (reminders/inform/delegate); timeout NEVER auto-approves. Manual `[催办]` ≥ 4h cooldown, max 1×/24h. |
| JOURNEY-006 | MUST | Blueprints cover all mandatory branches (recognition/duplicate/return/withdraw/supersede/silence/window/failure/outage/reassignment) with preserved data & same `task_id`. |
| JOURNEY-007 | MUST | Return/feedback/site change bumps version under same `task_id` (`· v2`); bind renders/confirmations to version; old cards → 「已由 vN 替代」 + sole `[查看 vN]`; new card leads with diff. |
| JOURNEY-011 | MUST | Surface backstage outages honestly on the same card (happened/saved/doing/ETA) and alert ops with `task_id`; ops fixes restore card in place. |
| IA-001 | MUST | Task is the single root (versions/files/decisions/events hang off `task_id`); cards/pages are views, chats are places; clearing chat never harms records. |
| IA-002 | MUST | `task_id` = `<PREFIX>-<YYMMDD>-<seq>`, version ` · vN`; immutable across resubmits/reassignments/relays, never reused, zero DB keys; tail-4 + short name resolves to full ID. |
| IA-003 | MUST | Fixed task identifier on every surface: card top location line (`场景 · 编号 · vN`), page breadcrumb, CLI line 1, or voice sentence 1. |
| IA-004 | MUST | Breadcrumbs show hierarchy (`场景 › 任务 › 版本 › 视图`), 1 line, current unlinked, ≤ 3 levels; same-level switches replace in place; hierarchy back + 1-step 「回到对话」. |
| IA-005 | MUST | States & `--json` `state` come strictly from dictionary v1 (16 keys, actor vs others); add key only if actor/actions change; never rename released keys. |
| IA-006 | MUST | Single action lexicon across buttons, voice, CLI, `action` fields. The 6 business-decision verbs are CLI-reserved: no exec, print IM hand-off + link, exit `6`. |
| IA-007 | MUST | CLI grammar `wb <object> <verb>` (object nouns + lexicon verbs); uniform flags (`--state` uses dict keys); no arbitrary abbreviations (`wb alias`). |
| IA-008 | MUST | Same task + post-Done audit findable via 查看详情, Agent, CLI. Fuzzy search stays in permitted tasks (1→card; multi→≤ 3+查看全部; 0→scope+next); return cards. |
| IA-009 | SHOULD | Group task lists only by 待我处理 / 我在等 / 已办完 sorted by urgency; never by system module/node; zero dashboards. |
| IA-011 | MUST | Audience-appropriate names (staff = scenario+ID; designer = 方案+ID+vN; external = shared business ID, task ID in details); files named by business role. |
| IA-013 | MUST | Stable, non-sensitive deep links (`task_id`+`version`) shared by cards, pushes, `--web`; unauthorized views explain why + whom to ask. |
| IA-014 | MUST | Max 1 live actionable card per viewer per task (update in place); new card only on channel limit/new version (immediately supersede old); multi-pending = 1 summary. |
| VIS-001 | MUST | Zero non-informational decoration: every border/fill/shadow/icon/divider carries meaning or interactivity; no ornate ASCII boxes in CLI/TUI. |
| VIS-002 | MUST | 3-layer surfaces S0/S1/S2 (`surface.json`): reuse host IM cards as S1 (no inner fake cards/shadows); shadows on S2 light only; dark = luminance steps + 1px borders. |
| VIS-003 | SHOULD | Order via whitespace & alignment before lines: ≤ 2 dividers per card (typically 1 above action bar) and ≤ 2 nesting levels inside S1. |
| VIS-004 | MUST | Max 3 weight tiers and 1–2 focal anchors per view in one scan path (location → KPI/render → facts → primary button) with consistent action order. |
| VIS-007 | MUST | Superseded cards: `tone.receded` grey header, opaque AA `textReceded` (never text opacity), `opacity.receded (0.60)` on old renders only, 「已由 vN 替代」, actions disabled, sole `[查看 vN]`. |
| COLOR-001 | MUST | Owned pages use Deep Slate-Indigo (`#2B4C7E`/`#7AA7E8`) as sole brand primary; native IM cards defer to host controls & Feishu `header.template`. |
| COLOR-003 | MUST | Semantic tokens (`surface.*`/`brand.*`/`tone.*`) for light/dark; never hardcode hex or auto-invert. Dark bans `#000000` bg / `#FFFFFF` body; step `S0 < S1 < S2` + 1px borders. |
| COLOR-004 | MUST | Map all 16 states strictly to 5 tones (`action`/`progress`/`positive`/`caution`/`receded`) & Feishu templates (`indigo`/`wathet`·`default`/`green`/`orange`·`red`·`grey`/`grey`). |
| COLOR-006 | MUST | WCAG 2.2 AA (`≥ 4.5:1` all text incl. location/receded; `≥ 3:1` large text/icons/borders/focus); never color-only cues; preserve borders/focus in `forced-colors: active`. |
| COLOR-007 | MUST | Isolate `wiring.*` to CAD/spatial/installer only. Default GB 50303 (`L1` yellow, `L2` green, `L3` red, `N` light-blue, `PE` green-yellow stripe); IEC 60445 overseas; never mix; strong solid / weak dashed + `L1`–`PE` labels. |
| COLOR-009 | SHOULD | Hold 90 / 8 / 2 area ratio per view (~90% neutrals, ≤ 8% light tints, ≤ 2% saturated accent). |
| COLOR-010 | SHOULD | Physical color modes: `mode.onsite` (21:1 + 2px borders), `mode.tv` (`#121417` darkroom), CLI ANSI 16-color respecting `NO_COLOR`/non-TTY. |
| TYPO-001 | MUST | Owned pages use zero-download native CJK+Latin `sans`; IM cards defer to host fonts; CLI/JSON/trace IDs use `mono`. |
| TYPO-002 | MUST | `tabular-nums lining-nums` + `nowrap` on amounts, task IDs, versions, dates/ETAs, CAD dimensions; slashed zero (`zero`) on IDs/CLI where supported. |
| TYPO-003 | MUST | 6-step scale (`28/20/16/14–15/13/12px`), 3 weights (`400/500/600`; ban 100–300 & 800–900 on CJK), hard `12px` floor (ban Feishu `x-small 10px`). |
| TYPO-004 | MUST | W3C CLREQ: consistent CJK–Latin/number spacing, zero synthetic Chinese italics, full-width Chinese punctuation, `1.50`–`1.65` body line-height. |
| TYPO-005 | MUST | Support 200% dynamic text resize (WCAG 1.4.4); `mode.onsite` (`≥ 16px`, body `18px`), `mode.tv` 3m (`≥ 28px`, title `48px`); align CLI CJK via `wcwidth` + narrow stack. |
| ICON-001 | MUST | Unified `24×24px` outline icons (`20px` live, `1.75px` stroke, round cap/join); filled only for active/high-salience; calm = `6px` dot+text, `positive`/`warning`/`danger` = silhouette+text. |
| ICON-002 | MUST | Zero decorative icons; pair non-universal action icons with lexicon text; ban colorful system Emoji in structured UI (use `●`/`○`/`✓`/`!`/`×`/`·` in plain text/CLI). |
| ICON-004 | MUST | Isolate GB/T 4728 / IEC 60617 CAD symbols from UI icons; hide from homeowners in default views (`CAD-002`); plain-Chinese name + height on tap/hover (`≥ 3:1`). |
| LAYOUT-001 | MUST | `4px` base / `8px` rhythm (`spacing.json`), `16px`/`24px` whitespace before dividers, concentric radii (`12→8→6→4px`) within ≤ 2 nesting levels. |
| LAYOUT-002 | MUST | M3 breakpoints (`600/840/1200`); reading cap `720px` (single) / `1120px` (split), edge-to-edge CAD + `320–360px` panel; clean `280px` IM cards (0 H-scroll). |
| LAYOUT-003 | MUST | Hit targets & safe areas: desktop `≥ 24px` (`36px` btn), mobile `≥ 44px` (`≥ 8px` gap), `mode.onsite` `≥ 56px` (`≥ 16px` gap, 1 wall/screen, bottom thumb); `safe-area-inset` & WeChat capsule. |
| LAYOUT-004 | MUST | Device frames: Watch (`42px` stacked, ≤ 2 actions, no H-scroll) · TV (`60/90px` overscan, full-bleed, corner label, no controls/prices) · Meeting room (`48px`, `≥ 80%` visual, de-identified) · Car (≤ 3 lines, `≥ 76px`, no lists/Decide). |
| LAYOUT-006 | MUST | Above-the-fold owned task page: fixed `48px` top bar (light 「回到对话」) → breadcrumb → state/handler/ETA → focal KPI → key facts/uncertains → actor action bar (sticky bottom on mobile); versions/audit/logs below. |
| CHANNEL-001 | MUST | Business logic emits one `AbstractCardIR`; adapters compile native payloads with zero channel-private semantics; never fake cards with PNGs or "reply 1/2" menus. |
| CHANNEL-002 | MUST | Feishu `"schema": "2.0"` + `update_multi: true`, `≤ 30 KB`, `≤ 200` elements, `≤ 2` nesting, 5 tones → `header.template`, location in top `notation` (`12px`), native `form`/`confirm`. |
| CHANNEL-003 | MUST | Feishu `card.action.trigger` HTTP 200 in `≤ 3s`: check `(task_id, version, action)` idempotency first; `toast`+locked card (`≤ 2s`) or ack+lock then delay-`token` (30m, max 2) / `PATCH`. |
| CHANNEL-004 | MUST | WhatsApp 24h window: Reply Buttons (≤ 3, ≤ 20 chars, body ≤ 1,024), List (≤ 10), or CTA URL (never mixed with Buttons) + read/`typing_indicator` `≤ 1s`; Flows fallback → Buttons/List → link. Outside 24h: transactional paired `zh_CN`/`en_US` Utility Templates. |
| CHANNEL-005 | MUST | WhatsApp cannot edit sent messages: encode `task_id:version:action` in button IDs + backend idempotency, send concise receipt/new-version msg, gently reply with latest status/link on stale taps. |
| CHANNEL-007 | MUST | WeCom `template_card` (`text_notice`/`news_notice`/`button_interaction` ≤ 3 + `replace_text`); single-use 72h `response_code` (use `callback_code` to lock, reserve `init_code` for supersede; new card if expired). |
| CHANNEL-008 | MUST | WeChat Mini Program = external homeowners/clients only (never internal expenses); `requestSubscribeMessage` only in tap handlers (designer-forward fallback); native nav + 40px 回话 bar (custom 3D clears capsule); `redirectTo` for same-level (10-page stack). |
| CHANNEL-009 | MUST | Native 1-step 「回到对话」 per channel (Feishu AppLink, WhatsApp Flow/`wa.me`, WeCom app chat, Mini Program `openCustomerServiceChat`/`contact`) & honest L3 (Feishu single pin; WeCom unread+badge; no WhatsApp L3). |
| COMP-001 | MUST | Strict one-way Atomic hierarchy (`Tokens → A → M → O → T`), 100% token binding across modes, named slots (no boolean-prop explosion, no nested `MomentCard`), ≥ 2× reuse for shared promotion. |
| COMP-004 | MUST | Molecule invariants: `M01 LocationLine` (12px plain, no pill), `M02 StatusBadge` (5 tones, non-button, out of `ActionBar`), `M03 PrefillField` (money/payee never `inferred`; `uncertain` blocks submit), `M05 SupersededBanner` (grey, opaque AA, sole `[查看 vN]`). |
| COMP-005 | MUST | Lock `M04 ActionBar` at ≤ 3 lexicon verbs (`IA-006`) with `A01 ActionButton` `default → loading → locked/disabled` preventing double submits & ghost buttons. |
| COMP-007 | MUST | Explicit `aspect-ratio` / dimensions on `A07 MediaFrame`, `M06 RenderMediaCard`, `A08 SkeletonBlock` (`CLS ≤ 0.1`), zero central overlays on renders (`RENDER-006`). |
| EVENT-001 | MUST | Legal directed edges of 16-key state machine with actor/version guards; illegal/stale transitions return gentle latest-status notice, never crash. |
| EVENT-002 | MUST | Local tactile/loading feedback `≤ 100ms` (`A01` locks `M04`), system receipt `≤ 1s` (Feishu `≤ 3s`, WhatsApp read+typing, Earcon); guard writes with `(task_id, version, action, idempotency_key)`. |
| EVENT-003 | MUST | `0.1s / 1s / 10s` budget: `≤ 0.1s` instant · `0.1–1s` in-flow (`200ms` skeleton delay) · `1–10s` in-place modeless progress+ETA (no modals, no watchOS spinners) · `> 10s` async release. |
| EVENT-004 | MUST | `> 10s` jobs run async in background; update in place without progress-push spam; notify only on Decide, true Done (`paid`/`built`), or actionable `failed` via L1–L3 ladder. |
| EVENT-006 | MUST | Low-risk reversible ops run immediately with `≥ 10s` modeless Undo bar (pause on hover/focus, `Ctrl/Cmd+Z`, `aria-live="polite"`); concrete `M10 ConfirmDialog` (never default-yes) for high-risk ops; require reason on Return. |
| EVENT-007 | MUST | Layered rollback: local Undo/Redo (drafts/CAD); `[撤回]` pre-decision; compensating `vN+1` (old `superseded`, audit intact) post-version; per-task atomic batch commits (`success N / failed M`). |
| EVENT-008 | MUST | Interruptible `> 10s` tasks: `[取消]` (rollback) vs `[停止]` (keep partial); CLI 1st `Ctrl+C` stops I/O, cleans locks/TTY, prints 1 resume line (`wb task watch <ID>`) to `stderr`, exits `130` (2nd aborts). |
| EVENT-010 | MUST | Auto-retry transient errors ≤ 2× within 10s before `M09`+`[重试]`; fail fast (0 retries) on validation/permission; preserve 100% input/files; auto-save drafts (`≤ 2s`) with recovery notice. |
| VOICE-001 | MUST | Cooperative turns: `≤ 15s` (45–60 CJK), `≤ 3` options, conclusion → facts → floor hand-off, tapering. Timing: `≤ 100ms` Earcon, `1–10s` bridge, `> 10s` 1st-sentence release. Implicit low-risk slots; silence/"嗯" ≠ consent. |
| VOICE-004 | MUST | Ask ≤ 1 missing slot/turn (guess-and-confirm non-money/payee); disambiguate permitted tasks (1→card, multi→≤ 3, 0→scope+next); map spoken synonyms to `IA-006`. |
| VOICE-005 | MUST | Live barge-in (`≤ 200ms` TTS cut on speech/"停/取消/不对") and single-slot voice repair preserving 100% of other collected slots. |
| VOICE-006 | MUST | `> 2s` silence/no-match → 3-step repair (never repeat/blame): 1st `≤ 15`-char cue+example → 2nd `≤ 3` closed options → 3rd escape to phone card/human with slots preserved. |
| VOICE-008 | MUST | Convert IM voice notes & NL text (`≤ 1s` ack) directly into unified prefilled confirmation card with editable transcript, flagging voice-vs-attachment conflicts `uncertain`. |
| VOICE-009 | MUST | Homeowner spatial feedback: tap-on-render + voice binds anchor + spoken ref ("这里"/"往左") into room/wall/element refs + editable transcript + versioned `feedback`; zero CAD coords. |
| VOICE-010 | SHOULD | On-site installer (`mode.onsite`) defaults to bottom-thumb Push-to-Talk (`≥ 56px`), answers point queries `≤ 8s` with wall highlight, offline-queued photo + 1-sentence reports. |
| INPUT-001 | MUST | Reuse native IM camera/album with silent deskew/enhance; partial glare flags fields `uncertain` (never reject whole claim); auto-split multi-receipts & coalesce rapid-fire (`≤ 5s`) into 1 card; offline site capture. |
| INPUT-002 | MUST | Client-side file type/size check (`≤ 100ms`); parse e-invoices `XML > OFD > PDF text > OCR` + tax check + duplicate block; archive 100% originals read-only by business role. |
| INPUT-003 | MUST | Batch `Excel`/`CSV` (W2): auto-detect encoding/headers, skip empty/total rows, preview `total · ready · needs-fix` (`row+col+fix`), allow inline repair or submitting ready rows. |
| INPUT-004 | MUST | Merge complementary multimodal inputs with source cues; money/currency/payee/date conflicts NEVER silently overwrite — force `M03` `uncertain` with side-by-side choices + original preview. |
| INPUT-005 | MUST | Single-column forms, permanent top labels (no placeholder-only), mark only `(选填)` when most required, `uncertain`/core first, progressive disclosure; normalize on blur; `inputmode="decimal"/"numeric"`; inline `≤ 5` options. |
| INPUT-008 | MUST | "Reward early, punish late": zero 1st-keystroke errors; validate `onBlur` (async `≥ 400ms`), clear errors immediately when valid, concise check on verified invoices. |
| INPUT-009 | MUST | Field errors `4–8px` below input (`tone.caution.danger` border + silhouette + cause/fix, `aria-invalid`/`aria-describedby`), never toast-only; multi-error submit scrolls to 1st error; never shake inputs. |
| AGENT-001 | MUST | Route clear intent straight to task card/next step via context-aware goal recognition (never static menus); on ambiguity show `≤ 3` concrete options, never silently execute writes. |
| AGENT-002 | MUST | Before multi-step (`> 10s`), cross-system reads, or L2 writes, state in `≤ 3` plain lines what Agent will do, resources accessed, external impact + proceed/deny/scope controls. |
| AGENT-003 | MUST | L0–L3 autonomy: L0 read & L1 reversible prep autonomous; L2 cross-resource/batch needs plan + scoped auth (`--dry-run` in CLI); L3 money/payee/approvals/external sends/sign-off/irreversible = mandatory HITL. |
| AGENT-005 | MUST | Tiered explainability: Layer 0 = `≤ 12`-char inline cue (0 CoT dumps); Layer 1 = `≤ 3` plain causes + fix on click; Layer 2 = engineering specs (designer) / `--debug` (dev/ops). Surface key assumptions. |
| AGENT-010 | SHOULD | Learn only non-sensitive preferences (`≥ 2` repeats or explicit ask; never money/payee/approvals/external), label habits (`按你上次习惯`), instant inspect/forget. |
| MOTION-001 | MUST | Productive motion only (ack, spatial causality, wait): zero confetti/staggers/bounce (`y ∈ [0,1]`), 100% interruptible, legible with motion off. |
| MOTION-002 | MUST | Bind durations, easings, wait budgets to `motion.json` (`0/100/150/240/320ms`, max `≤ 400ms`, exits faster than enters; `standard`/`enter`/`exit`/`linear`; `timing.*`). |
| MOTION-003 | MUST | Loaders by wait: `< 200ms` none · `200ms–10s` proportional `A08` skeleton (`1600ms` shimmer → `150ms` fade, `CLS ≤ 0.1`), determinate progress, or `A01` spinner (`900ms`) · `> 10s` stop & transition (`240ms`) to async. |
| MOTION-008 | MUST | Honor `prefers-reduced-motion: reduce` (`≤ 150ms` opacity/`0ms` cut, static skeletons, `scroll-behavior: auto`), WCAG SC 2.2.2/2.3.1 (`≤ 3Hz`)/2.3.3, and `mode.onsite`/`watch`/`hostIm`/`cli` (`0ms` non-TTY/`NO_COLOR`). |
| MOTION-009 | MUST | Animate GPU compositor-only (`transform`, `opacity`) for 60fps (`16.7ms`) and `CLS ≤ 0.1`; never animate layout-reflow props or shift buttons under fingers. |
| CAD-001 | MUST | Pre-validate CAD (`DWG`/`DXF`, S3 `IFC`/`RVT`) `≤ 100ms`; check `INSUNITS` vs door/room scale (flag unitless/mismatch `uncertain`); archive originals read-only; bind `element_guid` (ISO 16739). |
| CAD-002 | MUST | Semantic layers (`architecture`/`appearance`/`strong`/`weak`/`dimensions`/`annotations`), role defaults (designer all, installer wall wiring+dims, **homeowner appearance only — zero layer panel/toolbar/wiring/GB/T 4728**); `240ms` opacity; `≥ 44/56px` touch pick. |
| CAD-003 | MUST | `0ms` lag pan/zoom/orbit; separate PC mouse from touch; **lock `2D/立面/3D` to designer (PC) & installer (tablet)** — homeowners see only room pills + contextual `[复原视角]`. |
| CAD-004 | MUST | Point placement/drag on PC only (`0ms` ghost, `mm` guides, 4-tier snap: surface → JGJ 242 heights → centerline → `50/10mm`; `Alt` overrides); inline wet/door/gas/beam warnings block send until resolved/waived. |
| CAD-005 | MUST | Agent placements = `inferred` + 1-line rationale; unclear geometry = `uncertain` (blocks send); designer edits/locks = `fact` (Agent re-runs NEVER overwrite locked elements, report `added/moved/deleted`). |
| CAD-006 | SHOULD | Measurement tools (`tabular-nums` `mm`, PC snap, tablet loupe) for PC & on-site tablet only; **zero rulers/dimension chains for homeowners** (appliance tap = 1 plain `m`/`cm` line); temp measures excluded from published versions. |
| CAD-007 | MUST | `≥ 50`-step PC edit Undo/Redo (`Ctrl/Cmd+Z`, Agent batch = 1 step) separated from camera/layer history (`[上一视角]`); auto-save drafts `≤ 2s` (post-send rollback via `vN+1`). |
| CAD-008 | MUST | Bind spatial annotations to `task_id`, `version`, 3D/2D anchor, `element_guid`, camera snapshot (BCF semantics, never detached screenshots); homeowner tap+voice, installer photo+PTT, designer 1-click focus (`320ms`). |
| RENDER-001 | MUST | `L1` WebGL, `L2` fast server (`2–10s`), `L3` cloud path tracing (ACEScg→ACES Filmic→sRGB/Rec.1886) for homeowner cards & TV; `1.50–1.60m` eye-level (`45°–60°` FOV), true `mm`; **homeowners see only `白天`/`晚上` (zero `工程均光`/Kelvin)**. |
| RENDER-002 | MUST | Render cadence: `≤ 100ms` lock, `≤ 1s` receipt (`task_id·vN`, rooms, ETA + `L1`), `2–10s` `240ms` fade to `L2`, `> 10s` async release prioritizing active → living room with 1 completion callback, `[取消]`/`[停止]` & per-room `[重试]`. |
| RENDER-003 | MUST | Pixel-aligned Before/After & `vN-1`/`vN` compare (0px shift); **hide `[对比变化]` if no prior frame**; `0ms` slider (`≥ 44px`) + WCAG SC 2.5.7 click/keyboard `←/→`/`[切换前/后]` (`320ms` cross-fade; TV remote cross-fade only). |
| RENDER-004 | MUST | Role-isolated X-Ray (`240ms` opacity): `xray.off` (homeowner default), `xray.ghost` (`0.22`, secondary/on-demand only — never homeowner 1st screen), `xray.skeleton` (`0.08`, **pros/installers only — NEVER homeowner**); single-appliance circuit trace. |
| RENDER-005 | MUST | Sync 3D wiring hex 100% to `color.json#wiring` SSOT (never mix `gb_50303`/`iec_60445` or reuse in general UI); PBR + emissive (`≥ 3:1` in X-Ray) + 3D dual-encoding (solid red `20mm` strong, dashed cyan `16mm` weak, helical PE `40mm` + `L1`–`PE` labels). |
| RENDER-006 | MUST | Homeowner 3s **See → Compare → Decide**: IM `M06` `L3` still (`≤ 350/200 KB`, `≤ 2s`, center 70% safe, zero central overlays) deep-links via `(task_id, version, room_id, camera_preset, layer_mode)` to exact pose, zero pro chrome, contextual `[对比变化]`, fixed `[确认方案]`+`[提意见]`+「回到对话」. |
| RENDER-008 | MUST | TV (`mode.tv`): `#121417`, `60/90px` overscan, `≥ 28px`, zero persistent controls (3s auto-hide label), remote `320ms` cross-fades (no parallax), zero prices/PII/circuits/`[确认方案]`; clean homeowner tablet (no `[沉浸共看]`) with batched draft send. |
| RENDER-010 | MUST | 3D perf & fallback: server CAD pruning/LOD, GPU auto-tier (`KTX2`/`DRACO`), LQIP+`aspect-ratio` (`≤ 5s` 4G), `< 30fps` drag shadow drop; on `> 5s`/low-mem/`webglcontextlost`, auto-fade (`240ms`) to `L3` stills + 2D plan → wall list keeping compare/Decide. |
| CLI-001 | MUST | Split `stdout` (primary data, `task_id`, `--json`/`--jsonl`) strictly from `stderr` (errors, warnings, progress, prompts, human `--dry-run`, `--debug`); zero default `INFO`/`DEBUG` noise. |
| CLI-002 | MUST | Exit codes: `0` ok (incl. empty), `1` runtime/net, `2` usage/args, `3` auth, `4` permission, `5` not found, `6` conflict/reserved business verb, `7` batch partial fail, `130` `SIGINT`, `143` `SIGTERM`; never `126`/`127`/`128+N` or `0` on fail. |
| CLI-003 | MUST | Check `isatty` per stream (`stdin`/`stdout`/`stderr`); non-TTY `stdout` disables color/animation/pager; support `-` stdin; fail fast (`2`) if expecting stdin on TTY with no args. |
| CLI-004 | MUST | Example-first `-h`/`--help` (never overloaded, exit `0` to `stdout`), `wb help`, `man`: purpose → usage → 2–4 real-ID examples → common flags → global flags & exit codes; concise help+example (`2`) on missing args & `Did you mean`. |
| CLI-005 | MUST | `--json [fields]` (+ `--jq`) & `--jsonl`; additive-only schema & state dict v1 within major version; decimal-string money + ISO 4217 `currency`, RFC 3339 timestamps, `schema_version`, `task_id`, `version`, `web_url`, batch `summary`/`results[]`. |
| CLI-006 | MUST | Color precedence: `--no-color`/`--color=never` > `--color=always` > `NO_COLOR` > `TERM=dumb` > `CLICOLOR_FORCE` > `isatty` (`--json` never has ANSI); `-q`/`--quiet` emits IDs/core data; TTY paging (`WB_PAGER > PAGER > less -FRSX`). |
| CLI-007 | MUST | Global flags (`-h`/`--help`, `--version`, `-d`/`--debug`, `-q`/`--quiet`, `-n`/`--dry-run`, `--confirm`, `--json`, `--web`, `--color`, `--no-input`, `--env`; ban `-v`); config `flags > WB_* > .wb.yml > XDG > defaults`; zero secret flags; `wb alias`/`wb completion`. |
| CLI-008 | MUST | `SIGINT` (`130`)/`SIGTERM` (`143`) cancel I/O, release locks, restore TTY, print 1 resume line (`wb task watch <ID>`) to `stderr`; `SIGPIPE` silent; explicit timeouts + idempotency; errors = What+Why+Fix + `error_code`/`trace_id`. |
| CLI-009 | MUST | Consequential ops (`void`/`remind`/`replay`/batch) require `--dry-run`, default-`N` TTY confirm, explicit `--confirm` (+ `--reason` on `void`) in CI (missing → `2`); reserved business verbs → IM hand-off + exit `6`; Agent CLI = L0 auto, L1/L2 `--dry-run` suggestions only. |
| CLI-010 | MUST | TUI limited to inline `≤ 3`-option prompts (1-line summary) & single-task `watch` (`\r` or alt-screen leaving 1-line summary, zero dashboards); `❯ ` focus, `↑↓`/`jk`/`Enter`/`q`/`Ctrl+C` + 1-line footer, `< 80`-col stack, `WB_ACCESSIBLE_PROMPTER=1`, auto-off non-TTY/`--json`/`--quiet`. |
| REVIEW-001 | MUST | Gate every new/major surface with G1–G7 Release Gate + `23-review-rubric.md`; block shipping on any `Sev 4`, unwaived `Sev 3`, failed gate, or applicable score `< 85%`. |
| REVIEW-002 | MUST | Rate findings `0–4` (Frequency×Impact×Persistence) with heuristic/rubric ID, violated rule ID, repro scenario/data, concrete fix; no rule-free critiques or inflated `Sev 1`. |
| REVIEW-004 | MUST | Automate mechanical checks in CI (token SSOT, WCAG contrast, banned jargon/Emoji, `CLS ≤ 0.1`, CLI exit/`stdout`/`NO_COLOR`/`--json`); human walkthroughs for 3s clarity, voice, hand-offs, `DEV-005` fixtures, keyboard/200%/CVD/reduced-motion/SR. |
| REVIEW-007 | MUST | Archive scorecards in PR/release/log; time-boxed written waivers only for non-safety/non-compliance `Sev 3` — NEVER waive money/approval HITL, privacy de-identification, wiring safety, or CLI destructive guardrails. |
| A11Y-001 | MUST | `:focus-visible` dual-layer rings (`#2B4C7E`/`#7AA7E8`, `≥ 2px` + `2px` offset; never bare `outline: none`); DOM = visual order (no positive `tabindex`, Skip Link); `scroll-margin` clears fixed bars (SC 2.4.11). |
| A11Y-002 | MUST | WAI-ARIA modal focus traps on `S2` overlays (`M10`/lightboxes/drawers): focus inside on open (destructive `M10` defaults to Cancel/title), background `inert`, loop `Tab`, `Esc` closes, 100% focus return. |
| A11Y-003 | MUST | 100% keyboard Web (SC 2.1.1/2.1.2) + click/keyboard equivalents for drags (SC 2.5.7); unified shortcuts (`J`/`K`+`Enter`, `G`→`L`/`C`, `/`, `?`, `Esc`, `Ctrl/Cmd+Z`, `T04` arrows/`+`/`-`/`R`/`Space`) disabled in inputs/IME & toggleable off (SC 2.1.4). |
| A11Y-004 | MUST | Native landmarks (`<header>`/`<nav>`/`<main>`, ordered headings, no clickable `<div>`), `aria-live="polite"` status/Undo (`role="alert"` blocking errors only), `aria-busy`/`aria-disabled`; Mini Program `aria-role`/`aria-label` + `wx.checkIsOpenAccessibility`. |
| A11Y-005 | MUST | Silence decorative icons (`aria-hidden="true"`), business-language `alt` for receipts & `M06` renders from metadata (never filenames), parallel keyboard/SR-accessible **plan text checklist** on 3D `T04` keeping compare & Decide. |
| A11Y-007 | SHOULD | `mode.elderly` (system/WeChat `fontSizeSetting` + 「大字模式」): `≥ 18px` body / `≥ 24px` title / `≥ 16px` floor / `≥ 1.6` leading, `≥ 48px` targets (`≥ 12px` gap), 0 icon-only buttons, no auto-dismiss timers (SC 2.2.1); SC 3.3.7/3.3.8 (no redundant entry; SSO/Passkey, 0 distorted CAPTCHAs). |
| A11Y-008 | MUST | `WB_ACCESSIBLE_PROMPTER=1` / `WB_SCREEN_READER=1`: disable `\r` spinners, alt-screen, arrow menus; emit discrete milestones, numbered linear prompts, `摘要:`/`状态:`/`下一步:` labels, `key: value` stack; 0 ASCII boxes; `NO_COLOR`/`TERM=dumb` safe. |
| CONTENT-001 | MUST | Steady voice (Calm·Plain·Concise·Respectful) tuned by moment/audience; English UI Sentence case; ban cutesy slang, bureaucratic scolding, ALL-CAPS shouting. |
| CONTENT-002 | MUST | Unified glossary (`17-` §3.1) & CI-scannable banned-jargon list (0 AI/model/workflow/error-code/CAD jargon on business/homeowner UI); buttons/quick replies/CLI verbs strictly `IA-006` (`≤ 6` CJK / `≤ 20` Latin). |
| CONTENT-004 | MUST | Empty states = what's empty + capability/reason + 1 runnable example/action (ban bare "暂无数据"); tiered loading (`< 200ms` none · `200ms–1s` gerund · `1–10s` verb+object · `> 10s` async release + `task_id` + ETA, ban "加载中…"). |
| CONTENT-005 | MUST | Ban onboarding carousels; 4-tier on-demand help: 1st-touch identity + `1–3` examples + SLA (once), IM `?`/`怎么用` 3-line reply, consistent Web/Mini-Program help (SC 3.2.6) + non-`hover`-only tips, example-first `--help`. |
| CONTENT-006 | MUST | Render per viewer's BCP 47 locale (`zh-CN`/`en-US`·`en-GB`) from semantic keys via ICU MessageFormat (never concatenate fragments); pass `en-US` `1.5×–2.2×` expansion on `280px` cards. |
| CONTENT-008 | MUST | Decimal-string money + ISO 4217 + disambiguated prefixes (`CN¥`/`US$`/`S$`) `tabular-nums nowrap`; RFC 3339 timestamps, ban `04/05/2026`, timezone across zones, absolute audit times; lock CAD units & GB 50303/IEC 60445 per project. |
| PRIVACY-001 | MUST | Request device, push (`CHANNEL-008`), Agent cross-system permissions Just-in-Time in `≤ 3` plain lines (what/why/scope/fallback); never bundle upfront; graceful degrade if declined; 1-tap revoke; inherit user perms (`once`/`this task`/`ongoing read-only`; L2 writes `once`). |
| PRIVACY-002 | MUST | Classify `P0`–`P3`; mask `P2` PII/financials by default (card last-4, `138****5678`, compound+layout; reveal auto-remasks & logs audit); auto-de-identify lock screens/watches (L2/L3), meeting rooms, `mode.tv`, car/speaker audio. |
| PRIVACY-003 | MUST | Hard-isolate external clients/homeowners & tenants (linked tasks only, 0 internal directory/approvals/costs); zero-enumeration no-permission responses; auto-wipe `mode.tv` on exit or `≥ 15m` idle. |
| PRIVACY-004 | MUST | Instant 1-tap delete for non-statutory data (drafts/temp/preference memory); state legal-retention periods honestly for tax/audit/as-built records (never fake "permanent delete"), cold-archive until expiry, support export. |
| PRIVACY-005 | MUST | Ban secrets in CLI flags; OS Keychain / `WB_TOKEN` / `--token-stdin` (`0600` fallback; 0 secrets in `.wb.yml`); auto-redact `P3` tokens & `P2` PII in `--debug`/logs/errors; `wb auth status` & `wb auth logout`. |
| TRUST-001 | MUST | Isolate 5 high-risk classes (money/over-limit, external sends, final sign-off, permission/tenant changes, irreversible/`≥ 10`-item batch); never default-focus dangerous confirms; enforce `M10`, recipient preview, typed ID/count (TTY) or `--env prod --confirm` (+ `--reason` on `void`). |
| TRUST-002 | MUST | Immutable append-only audit trail (RFC 3339, actor, action, object+version, old→new, channel/reason) for all state/field/`P2`-reveal/export/auth/CLI mutations, strictly role-filtered (Need-to-Know). |
| TRUST-003 | MUST | On `401`/session expiry or Step-up Auth, persist drafts/files/spatial pose first, re-authenticate in-place (`S2` SSO/Passkey per SC 3.3.8), restore context with **0% data loss** (never redirect to blank login). |
| TRUST-004 | SHOULD | Verified org identity & plan version on external cards/exports/links; short-lived, identity-checked, revocable share links; tenant-configurable low-interference dynamic watermarks (`≥ 4.5:1`) on sensitive financial/quote views. |
| DEV-001 | MUST | All 6 `tokens/*.json` valid W3C DTCG (`$extensions.com.workbench.*`, unified `mode.*`) with 100% SSOT parity (`color.json#wiring` === `wiring-color.json`, `motion.json#timing` === `spacing.json#loading`); 0 hardcoded hex/px/ms. |
| DEV-002 | MUST | Auto-compile tokens (Style Dictionary v4) to Web CSS vars, WeChat WXSS, Feishu enums, CLI ANSI 16-color, isolated `@workbench/tokens-spatial` Three.js PBR; never hand-edit generated files or import `wiring.*` in general UI. |
| DEV-005 | MUST | Pass all 6 Storybook/Playwright extreme fixtures (`FIXTURE-01`~`06`: 280px huge/EN, 3-tier conflict+error, superseded v3, 4G/WebGL fallback, onsite/TV/elderly/reduced-motion, 68-col `NO_COLOR`/pipe/a11y CLI) before shipping shared components. |
| DEV-006 | MUST | Propagate W3C `traceparent` (`trace_id`/`span_id`) + `task_id` + `version` + `idempotency_key` into JSON logs & OTel; hide `trace_id`/error codes on business UI, expose + 1-step cmd on dev/ops UI. |
| DEV-007 | MUST | Provide `--debug` (`stderr`), `wb doctor` (`--json`, fix cmds, 0 plaintext tokens), `wb task trace <ID>`, `wb diagnose bundle <ID>`, all routed through mandatory `P3`/`P2` Redactor (`PRIVACY-005`). |
| DEV-008 | MUST | 6 merge-blocking CI gates (`CI-01`~`06`): DTCG/SSOT/wiring isolation, WCAG AA/`axe-core`, banned jargon/Emoji/lexicon/WhatsApp length, 6-fixture visual regression + `CLS ≤ 0.1`, CLI POSIX/Schema/redaction, `SKILL.md` integrity. |

### Deprecated-ID Alias Map (70 Deprecated → Canonical)
- **R09 (10)**: `SCOPE-017`→`IA-005` · `MENTAL-011`→`JOURNEY-007` · `JOURNEY-002`→`VISION-001`/`IA-005` · `JOURNEY-003`→`JOURNEY-004` · `JOURNEY-009`→`JOURNEY-001` · `JOURNEY-010`→`IA-008` · `VIS-010`→`VIS-001` · `COLOR-002`→`COLOR-001` · `COLOR-005`→`VIS-007` · `COLOR-008`→`COLOR-007`.
- **R17c (4)**: `CAD-009`→`SCOPE-013`/`CAD-002` · `CAD-010`→`RENDER-010` · `RENDER-007`→`RENDER-006` · `RENDER-009`→`RENDER-008`.
- **R23 (56)**: `SCOPE-011`→`SCOPE-002` · `SCOPE-015`→`CAD-002`/`RENDER-004` · `SCOPE-018`→`CLI-009`/`IA-006`/`TRUST-001` · `SCOPE-019`→`CLI-001`~`003`/`010` · `MENTAL-005`→`EVENT-002`~`004` · `MENTAL-006`→`VIS-004`/`COMP-005` · `MENTAL-007`→`EVENT-002`/`006`/`TRUST-001` · `MENTAL-009`→`VOICE-004`/`006` · `MENTAL-010`→`CONTENT-005` · `MENTAL-013`→`LAYOUT-003`/`COLOR-010`/`VOICE-010` · `MENTAL-014`→`CLI-001`/`002`/`005` · `JOURNEY-008`→`PRIVACY-001`/`CHANNEL-004`/`008` · `IA-010`→`JOURNEY-007`/`VIS-007` · `IA-012`→`LAYOUT-006` · `VIS-005`→`IA-003`/`COMP-004` · `VIS-006`→`COLOR-004`/`COMP-004`/`MENTAL-003` · `VIS-008`→`IA-004`/`LAYOUT-006` · `VIS-009`→`RENDER-006`/`008`/`COMP-007` · `ICON-003`→`ICON-001`/`COLOR-006` · `LAYOUT-005`→`VOICE-001`/`SCOPE-005` · `LAYOUT-007`→`MOTION-003`/`COMP-007` · `LAYOUT-008`/`009`→`CLI-010`/`VIS-001` · `CHANNEL-006`→`CHANNEL-004`/`SCOPE-009` · `CHANNEL-010`→`PRIN-004`/`CHANNEL-001` · `COMP-002`→`CHANNEL-001`/`SCOPE-003` · `COMP-003`/`006`/`009`→`COMP-001` · `COMP-008`→`DEV-005` · `EVENT-005`→`JOURNEY-005`/`IA-014` · `EVENT-009`→`CLI-009`/`TRUST-001` · `VOICE-002`→`EVENT-003`/`004`/`VOICE-001` · `VOICE-003`→`PRIN-002`/`MENTAL-002`/`SCOPE-008` · `VOICE-007`→`SCOPE-005`~`007`/`IA-002` · `INPUT-006`→`MENTAL-002`/`PRIN-001` · `INPUT-007`→`INPUT-005` · `INPUT-010`→`EVENT-010`/`TRUST-003` · `AGENT-004`→`PRIN-006`/`MENTAL-002`/`AGENT-005` · `AGENT-006`→`JOURNEY-004`/`EVENT-004` · `AGENT-007`→`MENTAL-004`/`IA-013`/`SCOPE-012` · `AGENT-008`→`PRIVACY-001`/`003` · `AGENT-009`→`TRUST-002`/`EVENT-008`/`DEV-006` · `MOTION-004`~`006`→`MOTION-002`/`EVENT-002`/`006`/`INPUT-009` · `MOTION-007`→`CAD-003`/`RENDER-003`/`008`/`MOTION-002` · `A11Y-006`→`COLOR-006`/`007`/`RENDER-005` · `A11Y-009`→`DEV-008`/`CLI-005`/`REVIEW-004` · `CONTENT-003`→`MENTAL-008`/`015`/`CLI-008` · `CONTENT-007`→`CHANNEL-004`/`SCOPE-010`/`CONTENT-002` · `DEV-003`→`CHANNEL-001`/`COMP-001` · `DEV-004`→`REVIEW-001` · `REVIEW-003`/`006`→`REVIEW-001`/`002` · `REVIEW-005`→`DEV-008`.

---

## Never do
- **Scope & Structure**: Dashboards, module-based nav (`报销中心`), onboarding carousels, custom chat UIs inside IM, CLI-only business features, or unmarked `Never` cells.
- **Money, Trust & Safety**: Inferring money/currency/payee/external recipients; silence/timeout as consent; bypassing L3 HITL; PII/prices/Decide on car/TV/meeting-room/speaker; waiving money/privacy/wiring/CLI safety redlines.
- **Identity, States & Copy**: Changing `task_id` on resubmit/reassign; leaking DB keys/workflow nodes/model names/raw %/`trace_id` to business UI; 17th state or 6th tone; button synonyms (同意/通过/批准); bare "暂无数据"/"处理中"/"加载中…"; concatenated translations or `04/05/2026` dates.
- **Visual, Color & Motion**: Fake nested cards in IM, button-styled badges, ghost buttons, CSS-opacity dimmed superseded text, `#000000` dark canvas, `< 12px` CJK, colorful system Emoji in UI, `wiring.*` in general UI, mixing GB 50303/IEC 60445, `< 200ms` skeleton flash, layout-reflow animations (`CLS > 0.1`), shaking inputs, ignoring `prefers-reduced-motion`.
- **Channels & Forms**: Channel JSON in business logic, Feishu `> 30 KB`/`> 3s` callback, WhatsApp CTA+Buttons mix, burning WeCom `response_code` on Working ticks, WeChat subscribe in `onLoad`, placeholder-only labels, 1st-keystroke errors, toast-only errors, wiping drafts on error/`401`.
- **Voice & Agent**: `> 15s` turns, reading 15-char IDs aloud, blocking `≤ 200ms` barge-in, looping voice fallbacks `> 3×`, greeting clear intent with static menus, silent personal data reads, CoT dumps on cards.
- **Spatial CAD & Render**: Exposing CAD toolbars/layers/`2D/立面`/rulers/X-Ray toggles/`xray.skeleton`/`工程均光`/Kelvin/prices to homeowners; phone live ray tracing; placing points on unitless CAD; overwriting designer-locked `fact`; drag-only compare sliders.
- **CLI / TUI & Dev**: Mixing logs/progress into `stdout`, exit `0` on failure/partial batch, executing business verbs in CLI, Agent auto-`--confirm`, hanging on TTY stdin/`Ctrl+C`, secret flags, unredacted `P3`/`P2` in `--debug`, TUI dashboards, hand-edited tokens, bypassing `CI-01`~`06`.
- **Accessibility**: Stripping `:focus-visible`, leaking/losing modal focus, firing shortcuts inside inputs/IME, color-only cues, hiding `L1`–`PE` labels, 3D pages without text checklist, `\r` spinners/ASCII boxes in CLI screen readers.

---

## Self-check

### Mandatory Release Gate · 发布前门禁（一句话评审清单 G1–G7）
> Per `REVIEW-001` & `23-review-rubric.md`, **every surface must pass G1–G7** (`Sev 4 = 0`, unwaived `Sev 3 = 0`, applicable score `≥ 85%`). Any single Fail blocks shipping.

- [ ] **G1 · 用户是否快速看懂用途？** — `≤ 3s` comprehension; zero internal jargon, model names, error codes, or homeowner CAD/pro noise (`VISION-001`/`004`, `PRIN-006`, `IA-003`, `RENDER-006`).
- [ ] **G2 · 高频任务是否步骤少、有捷径？** — Inferable fields prefilled; clear intent skips menus; expense Ask `≤ 2` taps, Decide `≤ 1` tap; CLI pipes & scripting (`PRIN-001`, `MENTAL-002`, `AGENT-001`, `CLI-003`/`007`).
- [ ] **G3 · 反馈是否即时，错误是否可修复？** — `≤ 100ms` lock, `≤ 1s` receipt (Feishu `≤ 3s`), `> 10s` async release; What+Why+Fix field errors; **0% data/draft loss** (`EVENT-002`/`003`/`010`, `INPUT-009`, `TRUST-003`).
- [ ] **G4 · 整套交互是否一致、符合平台习惯？** — Same `task_id`, 16-state dict, `IA-006` lexicon everywhere; native `AbstractCardIR` adapters; POSIX `stdout`/`stderr` & exit codes (`PRIN-004`/`005`, `CHANNEL-001`~`009`, `CLI-001`/`002`).
- [ ] **G5 · 新手能上手，专家能提速？** — Zero carousels; 1st-touch examples & example-first `--help`; Web shortcuts, CAD snapping, batch partial-fix, CLI aliases (`CONTENT-005`, `A11Y-003`, `CAD-004`, `CLI-004`/`007`).
- [ ] **G6 · 残障、弱网、脚本自动化场景都有降级方案？** — WCAG 2.2 AA (contrast, dual encoding, keyboard/SR/3D text list, `mode.elderly`, `prefers-reduced-motion`); 4G `> 5s`/WebGL → stills; `NO_COLOR`/non-TTY/`WB_ACCESSIBLE_PROMPTER=1` (`COLOR-006`, `MOTION-008`, `RENDER-010`, `A11Y-001`~`008`, `CLI-003`/`006`).
- [ ] **G7 · 危险操作有防护，状态可回滚？** — L3 HITL mandatory (money/payee never inferred, silence ≠ consent); `≥ 10s` Undo & `vN+1` rollback; CLI `--dry-run`+`--confirm` (business verbs → exit `6`) (`PRIN-002`/`003`, `EVENT-006`/`007`, `AGENT-003`, `TRUST-001`, `CLI-009`).

### Domain Developer Checklist
- [ ] **Scope & Hand-off**: Launch/Later cell (`SCOPE-002`); allowed moment or L1→L2→L3 push/pin (`SCOPE-004`, `MENTAL-004`); shared/driving de-identified (`SCOPE-005`/`006`).
- [ ] **IA & Versioning**: Immutable `task_id`, fixed location/breadcrumb (`≤ 3` levels) + 1-step 「回到对话」, ≤ 1 live card/viewer, superseded `[查看 vN]` (`IA-002`~`004`/`014`, `VIS-007`).
- [ ] **Visual, Tokens & Motion**: 100% `tokens/*.json`, 5 tones, 90/8/2 ratio, native CJK (`≥ 12px`, `tabular-nums`), `CLS ≤ 0.1`, `≤ 400ms` compositor-only (`DEV-001`/`002`, `COLOR-004`, `TYPO-001`~`003`, `MOTION-002`/`009`).
- [ ] **Channels & Components**: `AbstractCardIR`, Feishu `≤ 30 KB`/3s, WhatsApp 24h/`≤ 20` chars, WeCom 72h `response_code`, Mini Program capsule/`redirectTo`, passed `FIXTURE-01`~`06` (`CHANNEL-001`~`008`, `DEV-005`).
- [ ] **Voice, Input & Agent**: `≤ 15s`/`≤ 200ms` barge-in/3-step escape; `XML>OFD>PDF>OCR`, conflict→`uncertain`, `onBlur` field errors; `≤ 3`-line plan & JiT auth (`VOICE-001`/`005`/`006`, `INPUT-002`/`004`/`008`/`009`, `AGENT-002`, `PRIVACY-001`).
- [ ] **Spatial CAD & Render**: `INSUNITS` checked, originals read-only, designer `fact` locked; homeowner `L3` still → exact-pose 3s flow (0 pro chrome); `wiring-color.json` SSOT-synced & isolated (`CAD-001`/`005`, `RENDER-001`/`005`/`006`/`008`).
- [ ] **CLI, Content, Privacy & Ops**: Clean `stdout`/`stderr`, exit `0`–`7`/`130`/`143`, additive `--json`, `SIGINT`/`SIGPIPE`, ICU `zh-CN`/`en-US`, `P0`–`P3` masking, append-only audit, 0-loss `401` re-auth, `P3`/`P2` Redactor, `trace_id`, `CI-01`~`06` (`CLI-001`~`010`, `CONTENT-006`/`008`, `PRIVACY-002`~`005`, `TRUST-002`/`003`, `DEV-006`~`008`).

---

## Source
- **Chapters (`docs/ux-spec/`)**: `00-vision.md` (vision/moments/principles) · `01-scope-matrix.md` (matrices/spatial §6A/CLI §6B) · `02-personas-mental-models.md` (personas/prefill/hand-off) · `03-user-journeys.md` (blueprints/branches) · `04-information-architecture.md` (object model/`task_id`/16 states/lexicon/nav) · `05-visual-language.md` (S0–S2/hierarchy/superseded) · `06-color.md` (brand/light-dark/tones/wiring) · `07-typography-iconography.md` (CJK stacks/scale/icons/CAD symbols) · `08-layout-frames.md` (grid/breakpoints/targets/device frames) · `09-channel-adapters.md` (`AbstractCardIR`/Feishu/WhatsApp/WeCom/WeChat) · `10-components.md` (Atomic `A01`–`T06`/slots) · `11-events-states.md` (state machine/0.1s-1s-10s/async/Undo/rollback/`Ctrl+C`) · `12-conversational-voice.md` (voice turns/barge-in/3-step repair/PTT) · `13-multimodal-input.md` (capture/e-invoice/batch/conflicts/forms) · `14-agent-collaboration.md` (routing/plans/L0–L3 HITL/explainability/memory) · `15-motion.md` (durations/curves/loaders/reduced-motion/60fps) · `16-accessibility.md` (WCAG 2.2 AA/focus/shortcuts/SR/`mode.elderly`/CLI a11y) · `17-content-i18n.md` (voice/glossary/copy/help/ICU/CLDR) · `18-privacy-trust.md` (JiT auth/`P0`–`P3`/isolation/audit/re-auth/CLI secrets) · `19-dev-handoff.md` (DTCG/pipeline/`FIXTURE-01`~`06`/`trace_id`/`CI-01`~`06`) · `20-spatial-cad-interaction.md` (CAD import/layers/nav/snap/Undo/BCF) · `21-rendering-visualization.md` (3s flow/L1–L3 ACES/compare/X-Ray/TV/4G fallback) · `22-cli-tui.md` (streams/exit codes/pipes/`--help`/`--json`/`NO_COLOR`/signals/safety/TUI) · `23-review-rubric.md` (Nielsen H1–H10/0–4 scale/35-item rubric/G1–G7/scorecard).
- **Tokens (`tokens/`)**: `surface.json` · `color.json` · `typography.json` · `spacing.json` · `motion.json` · `wiring-color.json`.
