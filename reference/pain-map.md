# Pain Map — n8n/Make Agency → Decouplr

Maps the ICP's real pains to what Decouplr solves. The specialist uses this to pick the angle for any given prospect.

---

## How to read this file

Each pain has four parts:

- **Pain:** what the prospect feels.
- **Signal:** how to spot it in their public footprint.
- **Decouplr fit:** what Decouplr does about it.
- **Hook line:** an opening angle the specialist can adapt — never copy verbatim.

---

## Pain 1 — Project revenue ceiling

**Pain:** Every dollar earned is a dollar built. Stop building, stop earning. Wants MRR but every "productize this" attempt dies in the gap between n8n prototype and shippable Python service.

**Signal:**
- LinkedIn posts about "trading time for money", "want to launch a SaaS", "productized service experiment".
- Skool / Twitter posts asking how others made the leap from agency to product.
- A pinned case study with strong client outcomes but no productized version.

**Decouplr fit:** Scaffolds the Python service layer in minutes — folder structure, config, cron, infra, safety rails. The bridge from "we built this for one client" to "we sell this to fifty."

**Hook line angle:** Lead with the ceiling. Name the gap between n8n prototype and shippable product. Position Decouplr as the bridge, not a competitor to n8n.

---

## Pain 2 — n8n / Make scaling wall

**Pain:** Visual workflows hit limits — webhook quotas, self-hosting cost, debugging hell, custom logic that needs real code, multi-tenant client deployments. Has already started writing Python glue around n8n and the boilerplate is killing them.

**Signal:**
- Posts about n8n self-hosting cost, queue mode setup, version upgrades breaking flows.
- "Had to rewrite this in Python" / "n8n couldn't do X".
- Hiring posts for Python or full-stack devs.
- Github commits with hand-rolled Python automation projects.

**Decouplr fit:** Eliminates ~80% of the Python boilerplate they're already writing. Folder layout, env management, logging, scheduling — done. They write the actual logic.

**Hook line angle:** Lead with the boilerplate they already know they hate. This persona doesn't need convincing that Python is the answer — they need the on-ramp.

---

## Pain 3 — White-label / multi-tenant deployment

**Pain:** Each client gets a custom n8n instance or Make scenario. Updating one means updating all. No clean way to ship a single product with per-client config. Every onboarding is bespoke.

**Signal:**
- Service pages mentioning "custom builds for each client".
- Posts complaining about copying scenarios between client workspaces.
- Asking community about "multi-tenant n8n" / "white-label automation".

**Decouplr fit:** Scaffolds proper config separation, env management, deployment patterns. Real software architecture instead of duplicated visual workflows.

**Hook line angle:** Lead with the cost of bespoke. Frame productization as the way out of bespoke client builds. Show what one product → fifty deployments looks like.

---

## Pain 4 — Hiring gap

**Pain:** Found product-market fit on a workflow but the team can't ship it as software. Founder isn't a Python dev. Junior automators can't architect a real service. Hiring a senior Python dev takes 3 months and burns runway.

**Signal:**
- Active Python / full-stack job post on LinkedIn or AngelList.
- Founder posting "looking for a technical co-founder" / "need a CTO type".
- Recently joined an accelerator or raised pre-seed — capital pressure to ship.

**Decouplr fit:** Lets a non-senior engineer (or a careful founder) ship a production-grade Python service. The scaffolding enforces the patterns a senior dev would set up.

**Hook line angle:** Lead with the hiring delay. Position Decouplr as 3 months of senior-dev architecture, available today. Useful even if they still hire — gives the new hire a clean starting point.

---

## Pain 5 — Demo-to-production decay

**Pain:** Sales demo on n8n looks great. Client signs. Then production deployment hits edge cases the visual flow can't handle — error retries, partial failures, audit logging, compliance — and the team rebuilds the same thing in code, slowly, under pressure.

**Signal:**
- Posts about "moving X to production" / "going from POC to prod".
- Case studies that mention edge cases discovered post-launch.
- Posts about debugging n8n in production, error handling pain.

**Decouplr fit:** Production-grade defaults baked into every scaffolded project — retries, logging, env config, safety rails. The "rewrite under pressure" never has to happen.

**Hook line angle:** Lead with the rewrite tax. Most agencies have lived this at least once. Frame Decouplr as the way to skip the rewrite entirely.

---

## Pain priority by persona

| Persona | Top pain | Secondary pain |
|---|---|---|
| Founder-Operator | Pain 1 (revenue ceiling) | Pain 3 (white-label) or Pain 4 (hiring gap) |
| Technical Lead | Pain 2 (scaling wall) | Pain 5 (demo-to-prod decay) |

The specialist should default to the persona's top pain unless a stronger behavioural signal in the prospect's footprint points to a different one.

---

## How the specialist uses this file

1. After ICP qualification (`icp.md`), scan the prospect's public footprint for signals listed under each pain.
2. Pick the **strongest single pain** — never combine more than one in an outbound message.
3. Use the matched **Hook line angle** as the opening direction. Adapt the wording — copying verbatim is a banned move (see `rules.md`).
4. Tie the pain to one Decouplr capability. One pain, one capability, one ask.
