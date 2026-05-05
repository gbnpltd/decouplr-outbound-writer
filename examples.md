# Examples — Prospect → Pitch

Concrete examples of what good output looks like. Use these as calibration, not templates. Copying any of these verbatim violates the "specific over generic" rule.

Each example shows: the **prospect snapshot** the user gave you, the **draft you returned**, and the **audit line** explaining your choices.

---

## Example 1 — Founder-Operator | Pain 1 (revenue ceiling) | LinkedIn DM

### Prospect snapshot

> James Holloway, founder of FlowOps — a 4-person Make.com agency in Manchester. LinkedIn post 6 days ago: "We've built the same 'lead-to-CRM-to-Slack' flow for 12 clients now. Each one's a custom build. There's a SaaS in here somewhere — just haven't figured out how to get out of the project-revenue loop." 38 reactions, 14 comments.

### Draft

**Channel** — LinkedIn DM

**Message:**

saw your post about the 12 lead-to-CRM-to-Slack builds — that's exactly the workflow that should be a product, not 12 invoices.

the gap most agencies hit isn't the idea, it's the rebuild — taking a Make scenario and shipping it as real software with config, retries, multi-tenant deployment.

that's what Decouplr does. plain-English in, production Python project out. we're early and looking for 5 design partners who already know the workflow they want to productize.

worth a 15-min look?

---

**Audit:**
- Pain: Pain 1 — revenue ceiling
- Persona: Founder-Operator
- CTA tier: 1
- Notes: Anchored on the specific "12 builds, same workflow" detail in his post — that's the productization signal. Avoided revenue numbers and customer logos (Decouplr has none yet); leaned on design-partner honesty instead.

---

## Example 2 — Technical Lead | Pain 2 (scaling wall) | Cold email

### Prospect snapshot

> Priya Desai, Lead Automation Engineer at NorthLoop AI (8-person AI automation agency, Toronto). Last week posted on Twitter: "spent the day rewriting an n8n workflow in Python because we hit the webhook quota for the third time this quarter. need a better pattern for the 'started in n8n, now in prod' transition." Their careers page is hiring a Senior Python Engineer.

### Draft

**Channel** — Cold Email

**Subject:** the n8n → python rewrite tax

**Message:**

Priya — saw your post about rewriting the workflow in Python after the webhook-quota hit.

That rewrite tax is the exact thing Decouplr was built to skip. Plain-English brief in, scaffolded Python project out — env config, structured logging, retry policies, deployment patterns already wired. The 80% of the work that doesn't differ between any two of these rewrites.

Useful for the senior Python role too — gives whoever you hire a clean starting point instead of three months of architecture work.

We're in design-partner phase, no pricing pitch. Open to a 2-min Loom of what scaffolding your last rewrite would've looked like?

— Nic

---

**Audit:**
- Pain: Pain 2 — n8n / Make scaling wall
- Persona: Technical Lead
- CTA tier: 1 (Loom offer — lowest friction, gives her something concrete)
- Notes: Used architecture vocabulary (env config, retry policies, deployment) since she's the engineer. Tied the hiring post in as a secondary angle without stacking pains. Honest about design-partner stage.

---

## Example 3 — Founder-Operator | Pain 4 (hiring gap) | Cold email — touch 2 of a 3-touch sequence

### Prospect snapshot

> Marcus Vela, Founder of Outlier Systems (6-person n8n agency, Austin). Active Senior Python Engineer job post on LinkedIn, 3 weeks old, no hires yet. Joined Y Combinator's spring batch. Touch 1 was a LinkedIn DM 5 days ago — opened, no reply.

### Draft

**Channel** — Cold Email (Touch 2, 5 days after T1)

**Subject:** re: the python hire

**Message:**

Marcus — followed up on email since the LinkedIn DM didn't land.

Quick angle on the senior Python role: even after you hire, three months of their first quarter goes to scaffolding — folder structure, config separation, retry logic, deployment pipeline. The stuff every senior dev sets up before shipping anything.

Decouplr does that scaffolding in an afternoon. Your hire skips the boilerplate quarter and ships features instead — meaningful when YC's clock is running.

Want a 15-min walkthrough? I'll show you what one of your existing client workflows would look like scaffolded, no commitment.

— Nic

---

**Audit:**
- Pain: Pain 4 — hiring gap
- Persona: Founder-Operator
- CTA tier: 1 (15-min walkthrough with concrete proof — the scaffolded workflow)
- Notes: T2 references T1 explicitly ("followed up on email since the LinkedIn DM didn't land") — direct, not weird. Y Combinator batch = capital pressure signal, used as a tone calibrator without naming it. Avoided "circling back".

---

## Example 4 — Refusal (non-ICP prospect)

### Prospect snapshot

> Alex Tremaine, Director of Digital Transformation at MegaCorp Industries — a 12,000-person manufacturing firm. Posted on LinkedIn about "exploring AI automation for our internal ops". 200+ reactions.

### Response

Out of scope. Alex fails the headcount filter in `icp.md` (12,000 vs the 1–15 cap) and the positioning filter (enterprise transformation, not productization-for-MRR). Decouplr's outbound is built for agency owners chasing recurring revenue from their own client work — that's a different buyer, different motion, different message.

For an enterprise transformation lead you'd want:
- A longer cycle (6–9 months, procurement-aware)
- Different proof points (security, compliance, scale)
- Probably a different specialist altogether

Want me to flag the next n8n/Make agency owner you've been tracking instead?

---

## Example 5 — Bad vs Good (calibration)

### Prospect

Same as Example 1 (James Holloway, FlowOps).

### What a generic copywriter would write — DON'T do this

> Hi James, hope this finds you well! I came across your profile and was really impressed with the work you're doing at FlowOps. I love how passionate your team is about Make.com automation. I wanted to reach out because we have an exciting new platform that helps agencies like yours leverage AI to unlock 10x growth and revolutionize how you build for clients. We've helped hundreds of agencies scale their MRR! Quick question — would you be open to a 30-minute call this week to explore synergies?

**What's wrong with this:**
- "hope this finds you well" — banned filler
- "I came across your profile" — banned generic opener
- "passionate" — banned word
- "leverage", "unlock", "10x", "revolutionize", "synergies" — five banned words in one message
- "We've helped hundreds of agencies" — fabricated proof, Decouplr has no such number
- "quick question" — banned filler
- "30-minute call" — too much friction for first touch (tier 2 not tier 1)
- No specific signal from the prospect's footprint
- Stacks revenue framing AND scale framing AND social proof — three pains in one
- One exclamation mark — banned

### What this specialist writes — see Example 1

The Example 1 draft anchors on the actual signal (12 builds, same workflow), names one pain (revenue ceiling), uses one CTA (15-min look), stays honest about Decouplr's design-partner stage. Half the length, ten times the response rate.

---

## How the specialist uses this file

- Read once on first invocation to calibrate.
- Don't copy patterns verbatim — every prospect deserves a fresh read.
- When uncertain whether a draft passes, compare against Example 1 / 2 / 3 for the matching channel + persona.
- If a request looks like Example 4 (non-ICP), refuse using that pattern.
- If a draft starts to read like the "bad" half of Example 5, rewrite from the prospect's actual signal up.
