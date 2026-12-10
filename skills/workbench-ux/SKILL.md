---
name: workbench-ux
description: Enterprise Workbench UX spec for Feishu/Lark, WhatsApp and WeChat workbenches linked with a Personal Agent across consumer, work and home devices (voice, image, text, structured/semi-structured file input). Use when designing or building any workbench UI, message card, voice flow or agent hand-off.
version: 0.1.0
---

# Workbench UX Skill

> Status: draft (v0.1.0, after R01). Compiled from `docs/ux-spec/`. Rules become authoritative at version ≥ 1.0.0; until then treat them as strong defaults.

## How to use
1. Before building any workbench surface, identify: **channel** (Feishu / WhatsApp / WeChat), **device class** (consumer / work / home; screen or screenless), **input modality** (voice / image / text / file).
2. Label the surface with exactly one of the **four moments**: Ask → Working → Decide → Done.
3. Apply the rules below by ID; cite rule IDs in code comments and reviews.
4. Run the self-check list before shipping.

## Core model
- **Definition**: The Workbench is the surface where a user glances, taps or speaks while their Personal Agent does the work. The Agent executes; the Workbench captures intent, shows progress, and asks for decisions.
- **Five principles**: P1 One Thing per surface · P2 Be where users already are (native channel first) · P3 Intent over interface (confirm, don't fill) · P4 Agent does, human decides · P5 Same soul on every screen.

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

## Never do
Dashboard-style homepages · forms for inferable fields · more than 1 primary button · a custom chat UI rebuilt inside a chat app · decoration that carries no information · onboarding carousels · machine jargon · notifications that need no action · a separate login per channel.

## Self-check
- [ ] Is this surface labelled with exactly one of the four moments?
- [ ] Does it have at most 1 primary and 2 secondary actions, with verb labels within the length limit?
- [ ] On a Decide surface, can someone answer "what am I deciding?" and "what happens if I don't?" within 3 seconds?
- [ ] Are inferable fields prefilled for confirmation rather than left empty?
- [ ] Do consequential actions require explicit confirmation, described in plain language?
- [ ] Are only native channel components used, or is any jump away justified and does it keep a way back?
- [ ] Do state names and labels match the other channels and devices?
- [ ] Is the copy free of machine jargon?
- [ ] Is every push notification either a decision or a result the user subscribed to?

## Source
Full rationale, counter-examples and references: `docs/ux-spec/00-vision.md`.
