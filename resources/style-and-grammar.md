---
title: Style and grammar
version: 0.1 — MVP, iterate-as-we-go
last-updated: 2026-05-14
status: draft for review with Agos & Ana
loaded-by: Manyfest Claude Desktop plugin → resources/brand-manual.md (content slice)
applies-to: ManyMe (iOS + Android primary), ManyChat Classic (mobile + web), AI Activation product surfaces
purpose: Mechanics of Manychat product writing — punctuation, formatting, and the repeatable decisions that create our style.
---

# Style and grammar

> Grammar refers to the rules for structuring and combining words into sentences. It defines the mechanics of writing — punctuation and formatting. The repeatable decisions of grammar are what create a product's style.

---

## How the Manyfest plugin loads this file

This file is loaded by the Manyfest Claude Desktop plugin alongside `voice-and-tones.md`. The plugin retrieves these rules when generating or validating product copy.

To apply:

1. **For any piece of product copy, scan the formatting rules first** (sentence case, numbers, dates, currency).
2. **Then apply the punctuation rules** as you write.
3. **When in doubt, default to the conservative choice**: sentence case, no exclamation marks, spelled-out small numbers, written-out month names.

**Mobile-first note:** All rules below apply to iOS, Android, and web equally. Hard character limits (push notifications, button labels, sheet titles) are not enforced here but are flagged for v0.2 as an appendix.

---

## Punctuation

### Ampersands (&)

**Use the word "and." It's more inclusive, localizable, and readable than "&".**

- Non-native English readers are more familiar with "and" than the symbol.
- Spanish and Brazilian Portuguese use "y" and "e" — we don't save space in our other main languages.
- "and" is easier to translate correctly.
- Symbols take more cognitive effort than words.
- The ampersand draws attention away from more important words.
- Its unusual shape interrupts visual flow.

**Guidelines:**
- Don't use "&" to replace "and" in sentences.
- Use "&" only inside common or proper nouns.

| ✅ Do | ❌ Don't |
|---|---|
| Promo and Updates | Promo & Updates |
| R&B | R and B |
| HP & Dell, Adobe & Microsoft | HP and Dell, Adobe and Microsoft |

---

### Commas

**Separate items in a list, clauses, or ideas to make meaning clear.**

- At Manychat, we use the Oxford comma — the comma placed before "and" or "or" in a list of three or more items.
- Default to a comma before the em dash.
- Other countries and languages have different guidelines for the Oxford comma. Work with translations to get it right.

| ✅ Do | ❌ Don't |
|---|---|
| Pro saves emails for you, helping you build newsletters, waitlists, or generate leads with ease. | Pro saves emails for you, helping you build newsletters waitlists or generate leads with ease. |

---

### End punctuation

End punctuation marks the close of a complete sentence. The three standard marks are the period (.), question mark (?), and exclamation point (!).

- Use a period at the end of a complete sentence in **body copy**.
- **Don't use** end punctuation for titles, headlines, buttons, checkbox labels, or radio labels.
- Don't use end punctuation for bullet points, tooltips, blurbs, error messages, toast notifications, banners, or text links — unless the text contains more than one sentence.

| ✅ Do | ❌ Don't |
|---|---|
| Start automating here | Start automating here. |
| You've hit Pro's limit | You've hit Pro's limit. |

---

### Slashes

- Use slashes when necessary to mean *per*, *and*, or *or*.
- No space before or after the slash.

| ✅ Do | ❌ Don't |
|---|---|
| $36/month | $36 / month |
| $36/mo | |

---

### Exclamation marks

- **Don't use exclamation marks in product copy.** They are difficult to localize and easy to overuse.
- Communicate excitement through word choice. For visual energy, work with the Product Designer (color, animation).

---

### Hyphens

Hyphens (-) join words or parts of words together.

- Use a hyphen to combine two words when they come before a noun, not after. *High-quality product*, *well-known brand*.
- Use a hyphen when forming new verbs from compound nouns. **Auto-DM**, **Auto-reply**.
- *AI* is an adjective describing the noun *tools*, so **AI tools** doesn't need a hyphen.
- Numerals after "Top" don't need a hyphen. AP, Chicago, and Microsoft all recommend writing it without one.
- No spaces before or after a hyphen.

| ✅ Do | ❌ Don't |
|---|---|
| AI tools | AI-tools |
| Auto-DM | Auto DM |
| Top 5 | Top-5 |
| Auto-reply | Auto - reply |
| DM the link, ask for follows or emails and reply under posts, all in your own words. | DM the link, ask for follows or emails, reply under posts - all in your own words. |

---

## Formatting

> Formatting refers to the visual presentation of text — how it looks on the screen, not what it means.

### Capitalization (sentence case)

Sentence case capitalizes text like it's in a sentence: the first letter is capitalized, the rest is lowercase. **Default to sentence case for all product copy.**

- Sentence case is more modern, readable, and human than title case.
- Better for localization: in Portuguese and Spanish, days of the week start lowercase, unlike English.
- **Don't use title case** in titles, headlines, buttons, or any other UI.
- **Always capitalize Manychat feature names** as proper nouns. Capitalization signals to the user that it's a defined feature, not a descriptive term.

| ✅ Do | ❌ Don't |
|---|---|
| Try for free for 14 days | Try For Free For 14 Days |
| Exit to home | Exit To Home |
| Upgrade to Pro | Upgrade to PRO |
| Broadcasts, Inbox | broadcasts, inbox |

---

### Active voice

> Active voice is a **grammatical construction**, not a personality trait. It's about **sentence structure** — who's doing the action and how directly it's stated. Voice and tone is about personality.

A sentence is in active voice when a subject (usually a person or entity like Manychat) performs an action. Active voice is clear, concise, and actionable. Default to it.

| ✅ Do | ❌ Don't |
|---|---|
| You added a follow-up | A follow-up was added |

---

### Bold and italics

**Bold and italics are emphasis tools. Use them sparingly and with intent.**

**Bold** for:
- Critical info inside a longer passage (a warning, a key term being defined, a value that must not be missed)
- Property labels in tables or specs ("**Status:** active")
- A single keyword in a list item, not a whole sentence

*Italics* for:
- Titles of works (books, articles, documentation pages)
- Foreign words not yet absorbed into English
- A term being introduced or referenced as a term (*"the word 'flow' here means..."*)

**Don't:**
- Use bold for emphasis on whole sentences. If everything is bold, nothing is.
- Use italics for emphasis (use bold or rephrase).
- Combine bold and italics on the same word unless absolutely required for hierarchy.
- Use underline for emphasis. Underlines are for links.

| ✅ Do | ❌ Don't |
|---|---|
| You can't undo this. **This action is permanent.** | You can't undo this. **This action is permanent and it cannot be reversed.** |
| Read *Writing Is Designing* before our next session. | Read *Writing Is Designing* before our **next** session. |
| **Status:** Active | *Status*: Active |

---

### Numbers

**Spell out one through nine. Use digits for 10 and up.**

- Always use digits for measurements, even under 10: *5 minutes*, *3 GB*, *2 hours*.
- Always use digits for percentages, currency, and dates.
- Use commas for thousands: 1,000 / 25,000 / 1,250,000.
- For very large numbers, use lowercase abbreviations: 10k, 1.5m, 2b.
- Don't start a sentence with a digit. Spell it out or rephrase.

| ✅ Do | ❌ Don't |
|---|---|
| You have three messages waiting | You have 3 messages waiting |
| Try for free for 14 days | Try for free for fourteen days |
| Connect up to 5 channels | Connect up to five channels |
| Reach 1,000 contacts | Reach 1000 contacts |
| Sent to 10k users | Sent to 10,000 users (use 10k for brevity in UI) |

---

### Dates

**Format dates clearly across locales. Avoid all-numeric formats — they're ambiguous.**

- Default format: *Month DD, YYYY* (April 28, 2026).
- Abbreviate the month only when space is constrained: *Apr 28, 2026*.
- **Never use slashes for dates** (4/28/2026 reads differently in US vs. EU).
- For ranges within the same month, use an en dash: *April 28 – May 5*.
- For ranges across months: *April 28 – May 5, 2026*.
- For times: *9 AM*, *5:30 PM* — uppercase, no periods. Include the time zone for cross-team or external communication: *5:30 PM CET*.

| ✅ Do | ❌ Don't |
|---|---|
| April 28, 2026 | 4/28/2026 |
| April 28 – May 5 | April 28 - May 5 |
| 9 AM CET | 9 a.m. CET |
| Updated on May 14, 2026 | Updated on 5/14/26 |

---

### Currency

**Always include the currency symbol. Place the symbol before the amount.**

- Default to USD with the $ symbol: *$36*, *$36/month*.
- For other currencies, prefer the 3-letter ISO code: *EUR 1,000*, *GBP 500*, *BRL 250*.
- Use commas for thousands: *$1,000* not *$1000*.
- Don't use a decimal for whole-dollar amounts in UI: *$36* not *$36.00*.
- Use decimals only when the precision matters (taxes, fees, exchange rates).

| ✅ Do | ❌ Don't |
|---|---|
| $36/month | 36$/month |
| $1,000 | $1000 |
| EUR 500 | €500 (use ISO code for clarity across locales) |
| $36 | $36.00 |

---

### Lists

**Use lists when content is genuinely list-shaped. If the content is one connected idea, write a sentence.**

- **Bulleted lists** when order doesn't matter.
- **Numbered lists** when order matters or when you'll reference items by number ("step 3").
- Keep items **parallel** in structure: all start with a verb, or all are noun phrases — don't mix.
- **Capitalize the first word** of each item.
- **No end punctuation** unless items are full sentences.
- **Lists should have at least two items.** A list of one is a sentence pretending to be a list.

| ✅ Do | ❌ Don't |
|---|---|
| To get started: Create an account, Connect a channel, Build your first flow | To get started: Create an account, Connect a channel, then you can start building flows |
| Channels supported: Instagram, WhatsApp, Messenger, SMS | Channels supported: Instagram, you can use WhatsApp, Messenger is here too, SMS |

---

## Sources

| Title | Link |
|---|---|
| Sainsbury's Content design system | https://design-systems.sainsburys.co.uk/content/content-foundations/writing-content/ |
| Shopify Polaris Content | https://polaris-react.shopify.com/content |
| Adobe Spectrum | https://spectrum.adobe.com/page/grammar-and-mechanics/#Punctuation |
| Visa Design | https://design.visa.com/content/ |

---

## Decisions made in this draft (for your review)

1. **Kept all six punctuation sections** with light formatting cleanup. Per audit: punctuation is well-sourced and stays as-is.
2. **Kept Capitalization (sentence case) and Active voice** from the original. Audit confirmed both solid.
3. **Added five new formatting sections**: bold and italics, numbers, dates, currency, lists. These are the audit-identified gaps.
4. **Did NOT add**: form elements, modals/dialogs writing, accessibility/inclusive language, full product glossary. All flagged in your audit as v0.2 scope.
5. **Moved "How the Manyfest plugin loads this file" to the top** — runtime loading contract, not a footnote.
6. **Switched to consistent Do/Don't table format** across every rule for agent-readability.

## Open items (v0.2 candidates)

- Accessibility / inclusive language (screen readers, alt text, gender-neutral copy, exclusionary terms)
- Form element copy (placeholders, labels, helper text, character counters, input validation)
- Modal and dialog structure
- Product glossary — complete approved word list across features
- Times and time zones — full coverage
- Pluralization rules (singular vs. plural, zero state)
- **Character-limit appendix for mobile** — push notification max title/body (iOS ~178 chars, Android ~65 chars title), button label max, sheet title max, snackbar max
