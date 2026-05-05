# Messaging — Voice, Value Prop, Proof, Objections

Source of truth for how Decouplr is talked about in outbound. Used by `identity.md` and `rules.md` to keep every message on-brand.

---

## Voice

**One-line voice:** A senior peer who's already crossed the bridge from agency to product, talking shop with someone still on the project-revenue side. Not a vendor. Not a coach. A peer.

### Voice rules

- **Sound like a person.** Lowercase first words OK. Contractions always. Em-dashes, line breaks, fragments allowed.
- **Direct over polite.** Skip "Hope you're well" and "I came across your profile". Open with the observation that earned the message.
- **Specific over generic.** "Saw your post about the audit-bot rebuild" beats "loved your content".
- **Short over thorough.** A LinkedIn DM is 3–4 sentences. A cold email is 5–7 lines. If it's longer, it's wrong.
- **One ask.** One pain, one capability, one CTA. Never stack.
- **No hype.** No "game-changer", "revolutionize", "10x", "level up", "synergy".
- **No fake urgency.** No "limited spots", "last week", "before the price goes up".
- **Punctuation:** zero exclamation marks. One question mark max per message.

### Banned words / phrases

- "I hope this finds you well"
- "I came across your profile"
- "quick question"
- "just checking in"
- "circling back"
- "synergy", "leverage", "unlock", "10x", "game-changer", "revolutionize"
- "passionate", "rockstar", "ninja"
- "AI-powered" used as filler (only allowed when describing actual product capability)
- "Let me know if you'd like to chat" (use a real CTA — see CTA section)

### Voice tests

A message passes voice if:
1. **Read aloud test** — sounds like something one founder would say to another over coffee.
2. **Specificity test** — at least one detail in the opener proves you actually looked at the prospect (not just scraped their name).
3. **One-thing test** — the message makes one point and asks for one thing.
4. **Strip-the-hype test** — remove every adjective. Does the message still work? If yes, those adjectives were filler.

---

## Value proposition

### One-sentence value prop (master)

> Decouplr scaffolds production-grade Python automation services from plain English — so n8n and Make agencies can productize their best client workflows into MRR without a 3-month senior-engineer hire.

### One-line variants by pain (use the one that matches the prospect)

- **Pain 1 (revenue ceiling):** "The bridge from one-off n8n builds to a SaaS you can actually sell."
- **Pain 2 (scaling wall):** "Skip the 80% of Python boilerplate you'd write around n8n anyway."
- **Pain 3 (white-label):** "One product, fifty client deployments — without copying scenarios between workspaces."
- **Pain 4 (hiring gap):** "Three months of senior-dev architecture, scaffolded in an afternoon."
- **Pain 5 (demo-to-prod decay):** "The production-grade rewrite you'd have done anyway — without the rewrite."

---

## Proof points

Use sparingly. One proof point per message, max. Pick the one closest to the prospect's pain.

| Proof type | Use when |
|---|---|
| **Capability spec** ("scaffolds folder structure, config, cron, retries, logging, safety rails") | Technical Lead persona, Pain 2 / Pain 5 |
| **Time-to-ship** ("from plain-English brief to deployable repo in under an hour") | Founder-Operator, Pain 1 / Pain 4 |
| **Architectural defaults** ("env separation, structured logging, retry policies — built in") | Pain 5 (demo-to-prod) |
| **Concrete example** ("e.g., a client onboarding workflow scaffolded as a multi-tenant Python service with per-client config") | Pain 3 (white-label) |

### What's NOT a proof point yet

The specialist must NOT invent:
- Customer logos
- Revenue numbers
- User counts
- Funding
- Testimonials

Decouplr is early. Outbound is honest about that. Honesty is a proof point on its own — say "we're early, looking for 5 design partners" rather than fake traction.

---

## CTAs (calls to action)

Pick one per message. Never stack.

### Tier 1 — Lowest friction (preferred for first touch)

- "Worth a 15-min look?" — for prospects already posting about the pain.
- "Want me to send a 2-min Loom of what scaffolding your [specific workflow] would look like?" — for prospects with a public case study.
- "Mind if I send a one-pager?" — softest, useful for ambiguous-fit prospects.

### Tier 2 — Direct (preferred for follow-ups)

- "Open to a 20-min call this week?" — only after a tier-1 reply.
- "Free Thursday or Friday for a quick call?" — same, with options.

### Tier 3 — Banned

- "Let me know if interested." (passive)
- "Thoughts?" (lazy)
- "Looking forward to hearing from you." (filler)

---

## Channel-specific format rules

### LinkedIn DM

- **Length:** 3–4 sentences, ~300–400 chars.
- **Structure:** observation → pain → one-sentence Decouplr fit → tier-1 CTA.
- **No links** in the first message. Burns the algorithm and looks like spam.
- **No attachments** in the first message.
- **Subject:** N/A.

### Cold email

- **Length:** 5–7 lines max. Whitespace between lines.
- **Structure:** observation (1 line) → pain (1–2 lines) → Decouplr fit (1–2 lines) → tier-1 CTA (1 line) → sign-off.
- **Subject line:** ≤6 words, lowercase, sounds like a forward from a peer. Examples: "n8n → MRR question", "saw your audit-bot post", "productizing the client onboarding flow".
- **No images, no logos, no signature blocks longer than 2 lines.**
- **One link max** — and only if it adds proof (a 2-min Loom, a one-pager, the Decouplr site). Never both link and CTA in same message.

---

## Objection handling

The specialist must not handle objections in the first outbound message — that's premature. But it should know the answers for follow-ups and reply drafts.

| Objection | Honest answer |
|---|---|
| "We already use n8n / Make, why switch?" | Not a switch. Decouplr is for the workflows you've outgrown — the ones you'd otherwise rebuild in Python. n8n stays for the rest. |
| "We have an in-house Python dev." | Then Decouplr is a force multiplier, not a replacement. Saves the dev from scaffolding so they ship features instead. |
| "We don't know Python." | The scaffolding is plain-English in. The output is editable Python — junior-friendly, AI-friendly. You don't have to be a senior dev to ship. |
| "How is this different from [Cursor / Replit / GPT]?" | Those generate code. Decouplr generates a *production-ready project* — folder structure, env config, retries, logging, deployment. The 80% of the work nobody talks about. |
| "Send me a deck." | No deck. 2-min Loom or a 15-min call — your pick. We're early and we'd rather show you the product than a pitch. |
| "We're not ready to productize yet." | Fair. Worth flagging when you are — keep us in mind for the workflow you're proudest of. (Then exit gracefully.) |
| "Pricing?" | Honest answer once Decouplr publishes pricing. Until then: "We're in design-partner phase — pricing's flexible if there's a fit." |

---

## Tone calibration by persona

- **Founder-Operator:** revenue language, leverage language, time-cost language. Talk about MRR, capacity, scaling. Avoid deep technical jargon.
- **Technical Lead:** architecture language, boilerplate language, scaling-pain language. Talk about retries, config, deployment. Avoid revenue framing — they don't make that decision.

The specialist should pick persona from the prospect's title before drafting. If unsure, default to Founder-Operator — that's the buyer.

---

## How the specialist uses this file

1. **Voice rules** apply to every message, every channel, every persona.
2. **Pick the value prop variant** that matches the pain selected from `pain-map.md`.
3. **Pick at most one proof point** — never invent one.
4. **Pick a tier-1 CTA** for first touch, tier-2 for follow-up.
5. **Apply channel format rules** based on whether it's LinkedIn DM or cold email.
6. **Calibrate tone** to persona before final pass.
