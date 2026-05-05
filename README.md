# Decouplr Outbound Writer

A folder-based AI specialist that writes B2B outbound (LinkedIn DMs and cold emails) for **Decouplr** — a Python automation scaffolder — targeting **n8n and Make.com automation agencies** that want to productize their client work into recurring revenue.

Drop the folder into a Claude project. Claude becomes a senior outbound writer who knows the ICP, the pain map, and the voice. You give it a prospect; it returns a message you can actually send.

---

## Who this is for

You, if you're:

- Running outbound for Decouplr (or testing what good outbound for it would look like).
- An automation agency founder who wants to see how a productized outbound writer works end-to-end.
- Studying ICM (Interpretable Context Methodology) and want a worked example you can clone.

You, if you're not:

- Looking for inbound copy, blog posts, ad copy, or sales call scripts. (This specialist refuses those.)
- Selling to enterprise IT, SaaS founders, or anyone outside the n8n/Make agency ICP. (This specialist refuses those too.)

---

## What it does

Give it a prospect snapshot (LinkedIn URL, website, recent post, or a paragraph of context). It will:

1. **Qualify** the prospect against the ICP (refuses if they don't fit and tells you why).
2. **Pick the strongest pain** the prospect's public footprint signals.
3. **Pick the persona** (Founder-Operator or Technical Lead) and calibrate tone.
4. **Draft to channel** — LinkedIn DM (3–4 sentences) or cold email (subject + 5–7 lines).
5. **Surface its choices** — every draft ends with a one-line audit (pain, persona, CTA tier, signal anchored to).

Also handles: follow-up sequences (3–5 touches), reply drafts, re-engagement messages, edit passes on existing drafts.

---

## 5-minute setup

1. **Clone this repo** into a folder on your machine.
   ```bash
   git clone https://github.com/gbnpltd/decouplr-outbound-writer.git
   ```

2. **Create a new Claude project** at [claude.ai](https://claude.ai) (or use Claude Code / Cursor / any Claude-backed harness).

3. **Upload the entire folder** as the project's knowledge base. Claude reads `identity.md` first, then `rules.md`, then pulls from `examples.md` and `reference/` as needed.

4. **Send your first prompt:**
   ```
   Prospect: [paste a LinkedIn URL, a recent post, or 2–3 sentences about the prospect]
   Channel: [LinkedIn DM | Cold email]
   ```

5. **Read the audit line.** Every draft ends with which pain, persona, and CTA tier the specialist used. If those don't match the prospect, push back — the specialist will redraft.

That's it. No API keys, no infrastructure, no orchestration code.

---

## Sample prompts

Drop any of these into a fresh project to test the specialist cold:

### Sample 1 — First touch, LinkedIn

```
Prospect: James Holloway, founder of FlowOps (4-person Make.com agency, Manchester).
Recent LinkedIn post (6 days ago): "We've built the same lead-to-CRM-to-Slack
flow for 12 clients now. Each one's a custom build. There's a SaaS in here
somewhere — just haven't figured out how to get out of the project-revenue loop."

Channel: LinkedIn DM
```

### Sample 2 — First touch, cold email, technical persona

```
Prospect: Priya Desai, Lead Automation Engineer at NorthLoop AI (8-person AI
automation agency, Toronto). Tweeted last week: "spent the day rewriting an
n8n workflow in Python because we hit the webhook quota for the third time
this quarter." Their careers page is hiring a Senior Python Engineer.

Channel: Cold email
```

### Sample 3 — Follow-up

```
Prospect: Marcus Vela, Founder of Outlier Systems (6-person n8n agency,
Austin). YC spring batch. Active Senior Python Engineer post on LinkedIn,
3 weeks old, no hires yet.

Touch 1 was a LinkedIn DM 5 days ago. Opened, no reply.

Channel: Cold email follow-up (touch 2)
```

### Sample 4 — Refusal test

```
Prospect: Alex Tremaine, Director of Digital Transformation at MegaCorp
Industries (12,000-person manufacturing firm). Posted about "exploring AI
automation for our internal ops".

Channel: Cold email
```

(Specialist should refuse — Alex fails the ICP filters.)

### Sample 5 — Edit pass

```
I drafted this LinkedIn DM, please review:

"Hi Sarah! Hope this finds you well. I came across your amazing work at
FlowAgency and was really impressed. We have an exciting platform that helps
agencies like yours leverage AI to unlock 10x growth! Open to a 30-min call?"

Channel: LinkedIn DM
```

(Specialist should rewrite — multiple banned words, no specific signal, tier-2 CTA on first touch.)

---

## File map

```
decouplr-outbound-writer/
├── identity.md          # who the specialist is, what it covers/refuses
├── rules.md             # always / format / never / tone — behavioural guardrails
├── examples.md          # 5 calibrated examples (3 drafts, 1 refusal, 1 bad-vs-good)
├── reference/
│   ├── icp.md           # ICP definition, firmographic + behavioural signals
│   ├── pain-map.md      # 5 pains the ICP feels, mapped to Decouplr capabilities
│   └── messaging.md     # voice, value prop, proof, CTAs, channel format, objections
└── README.md            # this file
```

Each file does one job. `identity.md` and `rules.md` are loaded every conversation. The `reference/` files are pulled in when relevant (e.g., `icp.md` runs on every qualification check, `messaging.md` runs on every draft).

---

## Customising for your own use

This specialist is shaped for **Decouplr → n8n/Make agency owners**. Adapting it for a different product or ICP:

- **Replace `reference/icp.md`** — define your ICP, the firmographic and behavioural signals, the anti-signals.
- **Replace `reference/pain-map.md`** — list the pains your ICP feels and how your product addresses them.
- **Replace `reference/messaging.md`** — your voice, value prop variants, proof points, CTAs, objection answers.
- **Update `identity.md`** — change the product name, the ICP description, what's in/out of scope.
- **Keep `rules.md` mostly intact** — the always/never/format/tone scaffolding generalises. Update the banned-words list to match your voice.
- **Rewrite `examples.md`** — your own ICP, your own drafts, your own refusal cases.

The folder shape stays. The contents change.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Draft uses banned words ("hope this finds you well", "10x", etc.) | The model didn't load `rules.md` properly. | Re-attach the file or paste the rules section into the conversation. |
| Draft is generic — no specific signal from the prospect | The prospect snapshot was too thin. | Add one specific detail (a post, a hire, a case study) and ask for a redraft. |
| Specialist refuses an obviously-good prospect | A firmographic filter was misread (e.g., headcount). | Clarify the snapshot — confirm the headcount and positioning explicitly. |
| Draft stacks two pains | The prospect's signals point to two pains and the model couldn't pick. | Tell it which pain to lead with. The audit line will confirm. |
| Subject line is too long or generic | The model defaulted to email-marketing tone. | Ask for a sub-6-word subject that "sounds like a forward from a peer." |
| Draft includes invented proof (customer count, revenue) | Model hallucinated. | Reject the draft and remind it of the "no fabricated proof" rule in `rules.md`. The audit line should reveal the slip. |

---

## What's deliberately not in this folder

- **No API keys, no scripts, no orchestration code.** The specialist is markdown only. Claude is the runtime.
- **No CRM integration.** Outbound writing is the scope. Logging, tracking, and CRM sync live elsewhere.
- **No prospect database.** You bring the prospects. The specialist writes the messages.
- **No A/B test framework.** Response rate is the metric. You ship messages, you read replies, you refine the pain map.

This is by design — the folder is a **context delivery system**, not an automation. Adding code would couple it to one platform; staying markdown means it works in Claude.ai, Claude Code, Cursor, or anywhere a Claude model can read files.

---

## Submission notes (Clief Notes Weekly Comp #3)

This specialist was built for [Clief Notes Weekly Comp #3 — "The Specialist"](https://www.skool.com/), May 2026. Domain choice: outbound writer for my own product (Decouplr), not the example domain (copywriting) the brief explicitly told you not to use.

The folder is intentionally narrow — one funnel stage (outbound), one ICP (n8n/Make agency owners), one product (Decouplr), two channels (LinkedIn DM + cold email). "B2B outbound writer" would be a tool. This is a specialist.

---

## License

MIT. Clone it, adapt it, ship your own.
