---
name: workbench-ux
description: Enterprise Workbench UX spec for Feishu/Lark, WhatsApp and WeChat workbenches linked with a Personal Agent across consumer, work and home devices (voice, image, text, structured/semi-structured file input). Use when designing or building any workbench UI, message card, voice flow or agent hand-off, or when deciding which channels, devices and input modalities a workbench should support.
version: 0.2.0
---

# Workbench UX Skill

> Status: draft (v0.2.0, after R02). Compiled from `docs/ux-spec/`. Rules become authoritative at version ≥ 1.0.0; until then treat them as strong defaults.

## How to use
1. Before building any workbench surface, identify: **channel** (Feishu / WeCom / WhatsApp / WeChat), **device class** (see device roles), **input modality** (voice / image / text / file).
2. Check the **scope matrix**: if the cell is not marked Launch or Later, it is **Never** (SCOPE-002). Don't build it.
3. Check the **device role**: is this moment allowed on this device? If not, hand it off to another device (SCOPE-004).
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

## Device roles (SCOPE-004)
| Device | Role | Allowed moments |
| --- | --- | --- |
| Phone | Home base | Ask · Working · Decide · Done |
| PC | Deep work, detail, batch, files | All four (+1 detail panel) |
| Tablet | Follows phone/PC, no dedicated design | All four |
| Watch | Glance and tap (≤ 2 actions, no text entry) | Decide (binary, fits one screen) · Done · status query |
| Earbuds | Listen and speak (≤ 3 spoken options) | Ask (voice) · status query · Done; Decide only if low-risk and reversible |
| Car | Listen while driving; any glance ≤ 2 s | Ask (voice) · status query · Done readout. **No consequential Decide** |
| Meeting-room screen | Shared, team content only | Working · Done (team-level) |
| Smart speaker | One sentence at home | Ask · status query (de-identified) · Done (de-identified) |
| TV / home display | Shared, far away, read-only | Done summary (de-identified) |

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
| PRIN-006 | MUST | Never show model names, prompts, tokens, raw confidence %, or internal error codes. When unsure, say so and point to the exact field. |
| PRIN-007 | SHOULD | Push only Decide moments and subscribed Done results; batch informational updates. Home devices: urgent, personal decisions only. |
| SCOPE-001 | MUST | Each new workbench starts with one hero journey (one sentence + the four moments + launch targets). Don't start a second scenario until it hits its targets. |
| SCOPE-002 | MUST | Keep a device × channel and a modality × device matrix; mark every cell Launch / Later (wave) / Never. An unmarked cell means Never. |
| SCOPE-003 | MUST | Design for the most constrained channel (≤ 3 actions, ≤ 20-char labels, ≤ 3 spoken options); launch on the richest one (currently Feishu). No interaction that only works on the launch channel. |
| SCOPE-004 | MUST | A device hosts only the moments its role allows; otherwise hand off and say where ("已放到你手机上，方便时确认"). |
| SCOPE-005 | MUST | Shared screens/speakers (meeting room, TV, home display, smart speaker) never show or speak personal sensitive data and never host consequential Decide moments; de-identified summaries only. |
| SCOPE-006 | MUST | While driving: voice Ask, status queries and Done readouts only. Defer consequential decisions ("停车后在手机上确认"). Any glance ≤ 2 s. |
| SCOPE-007 | MUST | On screenless devices there is no channel, only the Agent: one voice, the same task ID, state names and verbs as on screens. Never name the source app or message type. |
| SCOPE-008 | MUST | Every input modality for a task leads to the same confirmation card (same fields, order and actions). Modality only changes Ask. |
| SCOPE-009 | MUST | Every channel-specific surface (Flows, form containers, vote cards) has a fallback chain: reply buttons/list → plain text + link, with the same moment, copy and task ID. |
| SCOPE-010 | MUST | Proactive Decide/Done pushes use a fixed sentence plus variables (template-able for WhatsApp templates, WeChat subscription messages, WeCom template cards). No free-form Agent push copy. |
| SCOPE-011 | SHOULD | Moving a Never cell to Launch or Later needs a logged reason and human sign-off. |

## Never do
Dashboard-style homepages · forms for inferable fields · more than 1 primary button · a custom chat UI rebuilt inside a chat app · decoration that carries no information · onboarding carousels · machine jargon · notifications that need no action · a separate login per channel · personal data on shared screens · money decisions while driving · free-form push copy · "this client doesn't support this message" with no fallback.

## Self-check
- [ ] Is this channel/device/modality cell marked Launch or Later in the scope matrix (not unmarked or Never)?
- [ ] Does this device's role allow this moment? If not, is there a hand-off with a one-line "where to handle it"?
- [ ] Is this surface labelled with exactly one of the four moments?
- [ ] Does it have at most 1 primary and 2 secondary actions, with verb labels within the length limit, and would it still work as 3 WhatsApp reply buttons?
- [ ] On a Decide surface, can someone answer "what am I deciding?" and "what happens if I don't?" within 3 seconds?
- [ ] Are inferable fields prefilled for confirmation, and does every input modality lead to the same confirmation card?
- [ ] Do consequential actions require explicit confirmation, described in plain language, and are they kept off shared screens and away from driving?
- [ ] Are only native channel components used, or is any jump away justified and does it keep a way back? Is the fallback chain defined?
- [ ] Do state names, labels and task IDs match the other channels, devices and the voice surface?
- [ ] Is the copy free of machine jargon, and is every push a fixed template sentence plus variables?
- [ ] Is every push notification either a decision or a result the user subscribed to?

## Source
Full rationale, counter-examples and references: `docs/ux-spec/00-vision.md`, `docs/ux-spec/01-scope-matrix.md`.
