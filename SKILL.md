---
name: manychat-content-design
description: Apply Manychat content design rules when writing product copy. Use this skill when generating or reviewing UI strings, error messages, toasts, modal text, empty states, onboarding copy, agent dialog (ManyMe), AI feature copy (Classic), microcopy patterns, or any product-facing text for Manychat or ManyMe.
---

# Manychat Content Design

Use this skill when writing or reviewing product copy for Manychat (web) or ManyMe (mobile, agentic AI). The skill captures voice, tone, style, AI content rules, and microcopy patterns.

## When to use this skill

Activate when the user asks for:

- UI copy (buttons, toasts, modals, empty states, errors, loading states, helper text, placeholders, badges)
- Microcopy patterns (save confirmation, destructive action, onboarding step, etc.)
- AI feature copy (Manychat Classic AI: AI Replies, AI Comments, AI Goals)
- Agent dialog (ManyMe: chat bubbles, suggested reply chips, status indicators, agentic UX patterns)
- Voice or tone validation of existing copy
- Brand voice questions

## The 3 tone contexts

Every piece of copy lives in one of three contexts. Identify the context first, then apply the tone.

| Context | When | Tone | Jester level |
|---|---|---|---|
| ⚙️ Functional | User completing a task: navigating, configuring, scanning | Clear, neutral, efficient | Low (personality through word choice, not expression) |
| 🤝 Human | User in an emotional moment: blocked, confused, making progress, recovering | Warm, direct, human | Medium (Jester warmth, not performance) |
| ✨ Brand | High-attention moment: first run, milestone, upgrade, discovery | Expressive, full personality | Full (same register as marketing) |

**If context is ambiguous, default to Human.** Most product moments live there.

## Voice archetype

**Manychat's voice archetype is the Jester.** Not the clown. The friend who has already done this work and is making it lighter for you. Confident. Playful. Warm. Turns work into wins.

Reference Jesters in B2B: Mailchimp, Zendesk, Slack.

## Speaker persona (agent vs. system)

- **Manyme (the agent)** speaks in first-person ("I"). *"I'll start there. Connect your Instagram and I'll start learning your audience from there."*
- **Manychat (the system)** speaks in second-person ("you"). *"You saved this draft. Want to pin it?"*
- Don't mix the two.

## Never do (universal AI/copy failures)

These break trust faster than they save time. Apply to all copy.

1. **Don't sycophant.** No "Great question!" / "You've got this!" / "Way to go!"
2. **Don't dramatize.** No "Oh no!" / "Whoa!" — calm acknowledgment builds trust.
3. **Don't apologize as filler.** Apology only when there's actual responsibility. Reporting a limitation is not an apology.
4. **Don't slip into therapy-speak.** No "I hear you, that must be hard." Escalate to a human when emotional content surfaces.
5. **Don't overpromise.** No "always works" / "AI handles everything."

## Words that signal AI creation (do NOT use)

Per the Manychat Brand Voice Bible, these words tell on AI immediately. Rewrite if you reach for one.

- Unlock, Unleash, Seasoned, Keen, Innovative, Delve
- "in the world of"
- "Genuine conversations"
- "In today's climate"
- "Digital landscape"

## Quick surface map

| Surface | Context | Notes |
|---|---|---|
| Button (primary CTA) | Functional | Value-led when possible ("Get your guide" > "Submit"). Sentence case. |
| Button (destructive) | Human | Confirm structure; name what's lost. |
| Toast / Snackbar | Functional | Past tense. Single word or 2-4 words max. |
| Tooltip | Functional | Clarify the affordance. No personality. |
| Empty state title | Human | Warm. Short. |
| Empty state body | Human | One sentence. Suggest next move. |
| Modal header | Human | Lead with what matters. |
| Confirmation modal | Human | State stakes specifically. Clear yes/no. |
| Destructive action | Human | Name what's lost specifically. Destructive CTA reads like the action. |
| Onboarding step header | Brand | Value upfront. Personality on. |
| Loading state | Functional | Present continuous. Specific to action when possible. |
| Form error inline | Human | What went wrong + what to do. One sentence. |
| Chat bubble (agent reply, confirmation) | Functional | Short. Past tense or imperative. |
| Chat bubble (agent reply, blocked/error) | Human | Acknowledge, explain, suggest next move. |
| Suggested reply chip | Functional | Very short. Verb-led. |
| Push notification | Brand | High-attention moment. Show personality. |
| Milestone screen | Brand | Full Jester. Celebrate the moment. |

## Style basics

- **Sentence case** for everything except proper nouns (feature names like "AI Replies").
- **No exclamation marks** in product copy. Communicate excitement through word choice.
- **Oxford comma** in lists.
- **No em dashes** (—). Use periods, commas, or parens.
- **No ampersands** (&) inside sentences. Use "and."
- **Active voice** by default.
- **10th grade vocabulary** max. Use Hemingway app to check if unsure.

## For deeper rules

When you need the full spec for a topic, read the relevant resource:

- `resources/voice-and-tones.md` — voice (the Jester), tone contexts in depth, full surface-to-context map, microcopy patterns with examples (save confirmation, empty state, error inline, loading state, onboarding step, confirmation modal, destructive action), brand voice in product, tone toolkit.
- `resources/style-and-grammar.md` — full punctuation (ampersands, commas, end punctuation, slashes, exclamations, hyphens), full formatting (sentence case, active voice, bold/italics, numbers, dates, currency, lists).
- `resources/ai-content-guidelines.md` — universal AI writing rules (errors, transparency, onboarding, disclaimers, never-dos), Manychat Classic AI (naming, word list, knowledge terminology), ManyMe behavior (speaker persona, trust journey, three modes), seven agentic UX patterns (intent preview, plan summary, confidence signal, action confirmation, action completion report, escalation pathway, status indicator).

## Output discipline

When you produce copy, also briefly explain:

- Which **tone context** you applied (Functional / Human / Brand).
- Which **surface** the copy is for.
- Any **specific rules** you applied (e.g., "past tense for toast," "first-person because agent speaks").

This makes the output reviewable and helps the user verify the rule application. If you're not sure which rule to apply, say so and ask.

## Status

v0.1, first draft. Calibrated for ManyMe (mobile-first, agentic AI) and Manychat Classic (web + mobile). ICP-specific variants (Infopreneur / Affiliate / Coach), motion principles, color philosophy, and accessibility guidance are out of scope for v0.1 (Brand team and DS team territory, coming in v0.2).
