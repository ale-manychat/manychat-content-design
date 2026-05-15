# Manychat Content Design Skill

A Claude skill that applies Manychat's content design rules (voice, tone, style, AI content patterns, microcopy) when generating product copy.

This is the **content slice** of the broader Manyfest brand manual, scoped to align with the Manyfest plugin pipeline (per ADR 0001 by Long Thành Đỗ). Brand team's parent assets (motion, color philosophy, visual identity) are not in this slice.

## What's included

- **Voice and tones**: voice archetype (the Jester), the 3-context framework (Functional / Human / Brand), surface-to-context map (~34 surfaces), microcopy patterns (save confirmation, empty state, error inline, loading state, onboarding step, confirmation modal, destructive action).
- **Style and grammar**: punctuation (ampersands, commas, end punctuation, slashes, exclamations, hyphens), formatting (sentence case, active voice, bold/italics, numbers, dates, currency, lists).
- **AI Content guidelines**: universal AI writing rules (errors, transparency, onboarding, disclaimers, the five never-dos), Manychat Classic AI specifics (naming, word list, knowledge terminology), ManyMe agentic patterns (speaker persona, trust journey, three modes, seven agentic UX patterns).

## What's NOT included (yet)

- Motion principles, color philosophy, visual identity (Brand team's territory).
- Accessibility guidance (coming in v0.2).
- Localization rules.
- Full ICP-specific voice variants for ManyMe (pending PM team input on Infopreneur / Affiliate / Coach profiles).

## Install

### Claude Code

```bash
git clone https://github.com/ale-manychat/manychat-content-design ~/.claude/skills/manychat-content-design
```

The skill will be auto-detected by Claude Code on the next session. Verify with `/help` or by asking Claude about Manychat content design.

### Claude Desktop

Clone the repo to your skills directory:

```bash
git clone https://github.com/ale-manychat/manychat-content-design ~/Library/Application\ Support/Claude/skills/manychat-content-design
```

Or use the Claude Desktop UI: Settings → Skills → Add Skill → point at this repo.

## Usage

The skill activates automatically when you ask Claude for product copy, UI strings, AI feature copy, or related work. You can also force activation by mentioning "content design" or "Manychat copy" in your prompt.

### Example prompts

- "Write an empty state for an empty automation list."
- "Draft an inline error for an invalid email field."
- "Write a confirmation modal for publishing a flow."
- "Write a ManyMe agent message confirming it saved 8 reply drafts."
- "Write onboarding copy for a new AI Replies feature."
- "Validate this toast against the brand voice: [your copy]"

## Status

v0.1, first draft. Maintained by [@ale-manychat](https://github.com/ale-manychat).

Iterating based on designer feedback. Pull requests welcome.

## Source

The content slice that this skill packages lives in Notion as the canonical source:

- **Voice and tones** — voice, tone contexts, surface map, microcopy patterns
- **Style and grammar** — punctuation, formatting, mechanics
- **AI Content guidelines** — universal AI rules + Manychat Classic + ManyMe agentic patterns

When the canonical source changes, this skill repo gets updated to match.

## Roadmap

- **v0.2** — Brand team integration (motion, color, visual identity), accessibility guidance, ICP-specific voice variants once PM team ships profiles, character-limit appendix for mobile surfaces.
- **v1.0** — Migrate into the Manyfest plugin pipeline as `resources/brand-manual.md` per ADR 0001 (Phase 1).
