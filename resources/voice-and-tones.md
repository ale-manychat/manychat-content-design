---
title: Voice and tones
version: 0.1 — MVP, iterate-as-we-go
last-updated: 2026-05-14
status: draft for review with Agos & Ana
supersedes: Tone and voice (renamed)
loaded-by: Manyfest Claude Desktop plugin → resources/brand-manual.md (content slice)
applies-to: ManyMe (iOS + Android primary), ManyChat Classic (mobile + web), AI Activation product surfaces
audience: Manychat creator archetypes (May 2024 framework); ManyMe V1 ICP profiles requested from PM team (see "Who we're writing for")
purpose: Single source of truth for Manychat product voice. Auto-loaded into every designer prototyping session.
---

# Voice and tones

> Voice is personality. Tone is how that voice shows up in a specific context. Voice stays constant; tone reads the moment.

---

## How the Manyfest plugin loads this file

This file is loaded by the Manyfest Claude Desktop plugin every prototyping session, alongside `foundations.md` (tokens) and the icon catalog. Designers don't open it — their Claude session reads it and applies it.

To apply this guide when generating or evaluating product copy:

1. **Identify the surface.** Use the **Surface → Context map** at the bottom of this page.
2. **Identify the context.** Functional, Human, or Brand?
3. **Apply the tone for that context** from the Tone table below.
4. **Hold all three Product voice principles** regardless of context.
5. **Use the Tone toolkit** (word choice + message structure) to land it.

If the surface is not in the map, **default to Human context.** Most product moments live there. Then flag the missing entry as a v0.2 candidate.

---

## Who we're writing for

### Working framework — Manychat creator archetypes (May 2024)

The most recent canonical Manychat audience framework (May 2024) identifies four creator archetypes:

- **Self-serve Creator** — produces content, typically solo, no team. Motivated by content that converts. *(Example in the framework: Mike, real estate educator, 108K followers — drives traffic to a landing page, captures leads via giveaways and offers, uses comment automation and keyword automation.)*
- **Creator Producer** — manages creator accounts as an advisor. Sometimes calls themselves "Instagram Mentor."
- **Bot Builder** — creates technical chatbot automations on behalf of customers. Works on one-time projects.
- **Agency** — marketing or PR agency focused on brand awareness and managing IG accounts for Creators.

### What's new in ManyMe V1 — not yet integrated here

The ManyMe V1 prototype tests three creator ICPs distinct from (but overlapping with) the May 2024 framework:

- **Infopreneur** — sells her own knowledge product (course, coaching, digital product, community).
- **Affiliate** — earns commission via tracked links.
- **Coach** — sells 1:1 sessions or group programs.

The Infopreneur is the dominant V1 evidence base.

> 📥 **Note for reviewers:** This section is intentionally minimal in v0.1. **Updated ICP profiles have been requested from the PM team** (Rafael, AlMonzer, Sena UXR). Until they arrive, anchor voice decisions to the May 2024 framework with the V1 prototype ICPs in mind as the evolving target. ICP-specific voice variants and per-ICP playbooks will be added in v0.2.

---

## Voice

> Voice is the personality the product manifests. It's constant across iOS, Android, and web.

**Manychat's voice archetype is the Jester.** Not the clown — the friend who has already done this work and is making it lighter for you. Confident. Playful. Warm. Turns work into wins.

The Jester is one voice. It shows up across every surface — push notification, chat bubble, settings label, milestone screen. **What changes from surface to surface is how much of the Jester is in the room** — full presence in expressive moments, restrained in emotional ones, just word choice in functional ones. That's tone (the next section).

### What Manychat sounds like

- ✅ Pick up where you left off
- ✅ You saved this. Want to pin it?
- ✅ Couldn't save. Try again
- ✅ Inbox cleared. That's it for now
- ✅ Done. Anything else?

Confident. One thought per line. The user doesn't have to work to understand. Warmth lives in the word choice without anyone performing it.

### What Manychat doesn't sound like

- ❌ Whoa! Looks like something's not quite right 🤔 *(failure: performative-warmth)*
- ❌ Operation failed. Error code 4002 *(failure: tech-cold-defaults)*
- ❌ Hey rockstar! Ready to crush some flows today? *(failure: creator-coded-hype)*
- ❌ Please be advised that your input could not be processed at this time *(failure: corporate-stiff)*

The four failure modes — **performative-warmth, tech-cold-defaults, creator-coded-hype, corporate-stiff** — are all off-brand in different directions. Each ❌ example below is tagged with the failure it represents so the plugin can learn the association.

---

## Tone

> Tone is how voice shows up in a specific context. It changes from moment to moment.

### Three contexts cover the entire product

Don't think in levels (1–2–3 on a scale). Think in contexts. **Read the moment, write to the moment.**

| | ⚙️ **Functional** | 🤝 **Human** | ✨ **Brand** |
|---|---|---|---|
| **The user is...** | Completing a task: navigating, configuring, scanning | In an emotional moment: blocked, confused, making progress, starting over | In a high-attention moment: first run, milestone, upgrade, discovery |
| **Write with this tone** | Clear, neutral, efficient | Warm, direct, human | Expressive, full personality |
| **How much Jester** | Low. Personality through word choice, not expression. | Medium. The Jester's warmth and confidence, not the performance. | Full. Same voice, same register as marketing. |
| **The Jester here is...** | One well-chosen word. "Check this" not "Input invalid." "Couldn't do that" not "Operation failed." | Tone over vocabulary. "Couldn't save. Try again." not "Something went wrong." | Energy, warmth, personality. This is where product and marketing already sound the same. |
| **Avoid** | Tech defaults ("Invalid", "Error 404", "Operation failed") and over-expression ("Oops! Something's not quite right!") | Clinical detachment ("The operation could not be completed") and performative warmth ("You've got this!") | Generic or flat ("Feature enabled", "Setup complete", "Congratulations on completing your onboarding") |

### Where each context lives in the product

- **⚙️ Functional** → navigation, settings, button labels, badges, helper text, placeholders, toasts/snackbars, tooltips, status indicators, loading states, system messages
- **🤝 Human** → errors, empty states, modal headers, blocking dialogs, recovery flows, in-app messages with emotional context, form-level error inline
- **✨ Brand** → onboarding screens, milestone moments, upgrade prompts, what's-new sheets, first-run experiences, hero copy in marketing surfaces

*Mobile-native and ManyMe-agentic surfaces (push notifications, action sheets, chat bubbles, suggested reply chips, etc.) are documented in the Surface → Context map below.*

### Why contexts, not levels

A 1–2–3 spectrum implies a linear scale: formal at one end, casual at the other. Intuitive — but doesn't answer the question writers actually have: **when do I move on the scale?**

Contexts answer that. They tie the writing choice to the user's state, not the brand's mood.

**This is also what makes the guideline machine-readable.** *"Use tone level 2"* gives a language model nothing specific to apply. *"This is a Functional Toast: clear, neutral, single word or 2–4 words max, past tense"* gives it a precise, repeatable pattern.

References: Nielsen Norman Group on situational tone. Adobe Spectrum's contextual writing (functional / instructional / conversational). Mailchimp's "how the user feels right now."

---

## Closing the gap: brand voice in product

Brand voice and product voice are the same voice in different contexts. The gap this section closes:

- **Brand voice**: goal-driven, motivates people to become customers. Lives across every surface Manychat produces.
- **Product voice**: tactical, service-oriented. Same voice, narrower goals, stricter constraints.

The voice is consistent from the landing page to the flow builder to the ManyMe chat. **What scales is tone, not voice.** In Functional moments, voice lives in word choice. In Human moments, it's warmth and directness. In Brand moments, it's the full Jester.

### Be friendly, not bold

- ✅ Welcome back, Alejandro. Pick up where you left off
- ❌ Hey rockstar! Ready to crush some flows today? *(failure: creator-coded-hype + performative-warmth)*

- ✅ You saved this draft. Keep going whenever you're ready
- ❌ 💪 Boom! Drafts saved. Let's keep this energy going!! *(failure: performative-warmth)*

The Jester's warmth is in the structure — short, direct, addressed to the person. Not in punctuation or performance.

### Be creator-friendly, not creator-only

- ✅ Let's set up your first automation
- ❌ Let's get your creator flow rolling *(failure: creator-coded-hype)*

- ✅ Send messages to people who've engaged with your post
- ❌ Reach your fanbase where they hang out — your IG comments *(failure: creator-coded-hype)*

~30% of Manychat's audience is non-creator businesses. Default to neutral, inclusive copy. Save creator-coded language for surfaces where you know the audience.

---

## Product voice principles

Three rules that hold across every context, every platform.

### 1. Clear and trustworthy

Automation creates real anxiety for new users: *"will this come across fake and damage the trust I have with my audience?"* Our voice positions automation and AI as a backstage helper that supports authentic connection — never as a replacement for the human.

### 2. Compassionate and empowering

We speak like someone who understands how business owners and creators are stretched thin. Empathetic by default. Anything technical or robotic gets stripped out. Automation should feel like relief, not another task.

We build confidence. Our voice reminds users they can own and master these tools to unlock growth on their terms.

### 3. Warm and friendly

Approachable. Encouraging. Generous with tips. Never corporate. Never pedantic.

---

## Tone toolkit

Two levers writers (and agents) use to apply tone.

### 1. Word and phrase choice

Mobile-first surfaces with their natural shape.

| Surface | Word choice |
|---|---|
| Button (primary CTA) | ✅ Save changes |
| Toast / Snackbar | ✅ Changes saved |
| Push notification (title) | ✅ Your weekly report is ready |
| Sheet title | ✅ Choose a channel |
| Empty state title | ✅ Nothing here yet |
| Chat bubble (agent reply) | ✅ Done. Anything else? |
| Suggested reply chip | ✅ Try again |

### 2. Message structure

Microcopy vs. guided explanation. Same content, different shape.

| Context | Structure |
|---|---|
| Functional (toast) | ✅ Saved |
| Functional (button confirmation) | ✅ Save changes |
| Human (alert dialog) | ✅ We saved your changes. Want to keep editing or close? |
| Human (agent bubble) | ✅ Couldn't reach your inbox. Try again in a few minutes. |
| Brand (first-run sheet) | ✅ Your first flow is live. Share it, test it, or duplicate it. |

---

## Surface → Context map

The plugin uses this map to route a piece of copy to the right context. Organized in three groups: surfaces shared across products, mobile-specific patterns, and ManyMe agentic patterns.

### Shared (web + mobile, both Manychat Classic and ManyMe)

| Surface | Context | Notes |
|---|---|---|
| Button (primary CTA) | Functional | Value-led when product context allows ("Get your guide" > "Submit"). Sentence case. |
| Button (secondary) | Functional | Simple and familiar. "Continue," "Add to basket," "Pay." |
| Button (destructive) | Human | Confirm structure; explain what's lost. |
| Text link | Functional | Clear and relevant beats concise. Don't use for critical actions. |
| Modal header | Human | Lead with the thing that matters. |
| Modal body | Human | One paragraph max. Set up the CTA. |
| Modal CTA | Functional | Per button guidelines. |
| Badge | Functional | Single word ideally. Status, count, label. |
| Page title / Headline | Functional or Brand | Functional for settings, lists, configs. Brand for marketing surfaces, milestones, first-runs. |
| Subheadline / subtitle | Functional | One sentence. Supports the title. |
| Helper text | Functional | One sentence below the field. Hint, not instruction. |
| Placeholder | Functional | Hint at expected input. Disappears on focus. |
| Empty state title | Human | The user is in a quiet moment. Warm. |
| Empty state body | Human | One sentence. Suggest next move. |
| Loading state title | Functional | What's happening. Present continuous. |
| Loading state subtitle | Functional | Optional. More detail if the load is non-trivial. |
| Toast / Snackbar | Functional | Single word or 2–4 words max. Past tense. |
| Tooltip | Functional | Clarify the affordance. No personality. |
| Form error inline | Human | One sentence. What went wrong + what to do. |
| Settings label | Functional | Title-case feature names, sentence-case actions. |
| Banner / in-app message | Human or Brand | Depends on emotional state of the user. |
| Inbox row preview | Functional | Short. Truncatable. |
| Onboarding step header | Brand | Express the value. Personality on. |
| Milestone screen | Brand | Full Jester. Celebrate the moment. |
| What's-new sheet / modal | Brand | Brand-led. Same voice as marketing. |
| Upgrade prompt | Brand | Aspirational. Honest about value. |

### Mobile-specific (iOS + Android — native patterns)

| Surface | Context | Notes |
|---|---|---|
| Action sheet item | Functional | Verb-led. Parallel structure. |
| Sheet title (list/picker) | Functional | Neutral. |
| Sheet title (onboarding/explanation) | Human or Brand | Read the user's state. |
| Alert dialog (iOS) | Human | Brief. Acknowledge. Guide. |
| Push notification | Brand | High-attention moment. Show personality. |

### ManyMe agentic (conversational AI patterns)

| Surface | Context | Notes |
|---|---|---|
| Chat bubble (agent reply, confirmation) | Functional | Short. Past tense or imperative. |
| Chat bubble (agent reply, blocked/error) | Human | Acknowledge, explain, suggest next move. |
| Suggested reply chip | Functional | Very short. Verb-led. |

**If a surface isn't on this list, default to Human context** and flag the gap as a v0.2 candidate. The map will grow as designers raise gaps in real use.

---

## Microcopy patterns

Named patterns for the most common product UI moments. Each pattern has a voice rule, a typical surface, and example copy. Use these as starting templates; adapt to the specific situation.

### Save confirmation (toast)

**What it is:** Quick acknowledgment that a save action succeeded.

**When it appears:** After the user saves changes, applies a setting, or completes a small action that doesn't need elaboration.

**Voice rule:** Past tense. Single word or 2 to 4 words max. No personality.

> ✅ Saved

> ✅ Changes saved

> ✅ Settings updated

> ✅ Copied to clipboard

> ❌ Great! Your changes have been saved successfully! 🎉 *(failure: dramatize + performative-warmth)*

> ❌ Successfully completed the save operation. *(failure: corporate-stiff)*

### Empty state

**What it is:** Copy that fills a screen or section when no content exists yet.

**When it appears:** First-time use, empty list, empty inbox, no search results.

**Voice rule:** Title is warm and short. Body is one sentence that suggests the next action.

> ✅ Title: **Nothing here yet**
> Body: Start a new automation to fill this space.

> ✅ Title: **Your inbox is clear**
> Body: We'll surface conversations that need you.

> ❌ Title: **No data found.**
> Body: Please add some data to continue. *(failure: corporate-stiff)*

> ❌ Title: **Oh no! Looks empty here! 😢**
> Body: But don't worry, you can create something amazing! *(failure: dramatize + overpromise)*

### Error inline (form field)

**What it is:** Validation feedback below a form input.

**When it appears:** When the user submits invalid data or field requirements aren't met.

**Voice rule:** What went wrong + what to do. One sentence. Calm, direct.

> ✅ Email format isn't right. Try [name]@[domain].com.

> ✅ Password needs at least 8 characters.

> ✅ This URL doesn't look complete. Check for typos.

> ❌ Invalid input! *(failure: corporate-stiff. Doesn't say what's wrong.)*

> ❌ Please correct the errors in the form. *(failure: vague. The user has to hunt.)*

> ❌ Oh no, something went wrong! *(failure: dramatize)*

### Loading state

**What it is:** Copy that signals the system is working.

**When it appears:** During fetch, save, processing, generation, or any wait the user can see.

**Voice rule:** Present continuous. Specific to the action when possible. Subtitle only if the load is non-trivial.

> ✅ Title: **Loading your flows…**

> ✅ Title: **Saving…**

> ✅ Title: **Generating your draft…**
> Body: This usually takes a few seconds.

> ❌ Please wait. *(failure: too generic. No agency for the user.)*

> ❌ Loading… *(too generic when specifics are possible)*

### Onboarding step

**What it is:** A single screen or step in an onboarding flow.

**When it appears:** First-time use, after sign-up, when introducing a new feature.

**Voice rule:** Express the value upfront. Personality on (Brand context). Clear next action. One step at a time.

> ✅ Title: **Welcome to Manychat**
> Body: Let's connect your first channel. Takes about a minute.
> CTA: Connect Instagram

> ✅ Title: **Your first automation is live**
> Body: We'll show you what it captured each day. Want to add another?
> CTAs: Add another / Maybe later

> ❌ Title: **Step 1 of 5: Channel Configuration**
> Body: To begin using Manychat, you must first configure a channel. *(failure: corporate-stiff + meta-talk)*

### Confirmation modal (non-destructive)

**What it is:** Modal that asks the user to confirm an action with consequences but no data loss.

**When it appears:** Before publish, send, schedule, share, or any action that reaches outside the user's private workspace.

**Voice rule:** State what's about to happen specifically. Clear yes/no path. Don't bury the stakes.

> ✅ Title: **Send this broadcast?**
> Body: Going to 1,200 subscribers. You can't edit after sending.
> CTAs: Send broadcast / Keep editing

> ✅ Title: **Publish flow?**
> Body: Subscribers will start receiving it immediately.
> CTAs: Publish / Keep as draft

> ❌ Title: **Are you sure?**
> Body: This action will be performed. *(failure: vague-confirmation + corporate-stiff)*

### Destructive action

**What it is:** Modal that asks the user to confirm an action that can't be undone.

**When it appears:** Before delete, disconnect, permanent removal, irreversible operations.

**Voice rule:** Name what's lost specifically. Calmly direct. The destructive CTA reads like the action, not "OK." Default focus on the safe CTA.

> ✅ Title: **Delete this flow?**
> Body: Subscribers who triggered it won't be affected, but you can't recover the flow itself.
> CTAs: Delete flow / Keep flow

> ✅ Title: **Disconnect Instagram?**
> Body: Active automations will stop. You can reconnect anytime.
> CTAs: Disconnect / Stay connected

> ❌ Title: **Are you sure you want to delete?**
> Body: This action is permanent and cannot be undone. *(failure: vague + corporate-stiff)*

---

## Quick reference

| **Do** | **Avoid** |
|---|---|
| Use plain words first | Jargon and hype |
| Prefer verbs over nouns | Over-promising with AI |
| Front-load the action | Talking down to users |
| Write for scanning | Wall-of-text instructions |
| Add delight sparingly at key milestones | Emoji in critical error states |
| Address the person (you, second person) | Performative warmth ("You've got this!") |

---

## Sources

- Metts & Welfle — *Writing Is Designing: Words and the User Experience*
- Dr. Melanie Polkosky — *Toward a Social-Cognitive Psychology of Speech Technology*
- Jane Ruffino — Berghs School of Communication, class notes
- Nielsen Norman Group — Tone of voice in UX writing
- Adobe Spectrum — Content guidelines
- Mailchimp Content Style Guide

---

## Decisions made in this draft (for your review)

1. **Renamed** Tone and voice → Voice and tones.
2. **Integrated the Voice bridge tone-context table** directly into this section.
3. **Made the Jester explicit** at top of Voice section.
4. **Filled the two placeholder examples** ("Be friendly, not bold" / "Be creator-friendly, not creator-only").
5. **Fixed the Tone toolkit duplicate-example bug.**
6. **Moved "How the Manyfest plugin loads this file" to the top** — this is the runtime loading contract, not a footnote.
7. **Tagged all ❌ examples** with their failure mode so the plugin can learn the association.
8. **Added the Surface → Context map** at the bottom. Mobile-first (iOS + Android primary); web reads the same map.
9. **Kept the 3 Product voice principles unchanged** — solid per audit.
10. **Added "Who we're writing for" — minimal version.** Names the four Manychat creator archetypes (May 2024 framework) and the three ManyMe V1 prototype ICPs (Infopreneur / Affiliate / Coach). Voice variants per ICP and deeper context (fear test, trust journey, three Manyme modes, named failure modes) parked for v0.2 once PM team ships updated profiles. The section flags this explicitly to reviewers.

## Open items (v0.2 candidates)

- More before/after examples per context (2–3 → 5+).
- Specific surface playbooks (errors, empty states, onboarding).
- Localization-specific voice guidance.
- AI feature voice specifics → see AI Content guidelines.
- Character-limit appendix (push notification max title/body, button label max, sheet title max for iOS + Android).
- More surfaces in the Surface → Context map as gaps surface in real use.
