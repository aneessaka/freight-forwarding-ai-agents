# Upwork proposal — AI Automation & Agent Developer for Freight Forwarding & Logistics

Paste the block below as the cover letter. Attach the two n8n JSON files and
`guardrail-engine.js`. Put the demo link in the first line — that is the part
that gets read.

---

## Cover letter (paste this)

Hi — I built a working sandbox for this before writing to you. It's live here, no install needed:

**[DEMO LINK]**

It runs one real-shape import file end to end — Yantian → Vancouver → Brampton on MSC:

• Parses a Bill of Lading, commercial invoice, packing list and a scanned arrival notice into structured JSON with per-field confidence, and lets you click any extracted field to see where in the document it came from.

• Runs ten deterministic guardrails across those documents. Three of them fire on this file:
 – the commercial invoice declares USD 51,555.00 but its four line items total USD 51,255.00, so the customs entry is held rather than filed at a misdeclared value
 – the arrival notice container reads MSCU4567898, which fails its ISO 6346 check digit — an 8 misread for a 5 on a 200 dpi fax. It is auto-corrected only because the corrected number matches the container already on the B/L, and the correction is written to the audit log
 – the B/L is marked Freight Prepaid under an FOB incoterm, which is how a forwarder ends up billing the consignee for carriage the shipper already paid

• Exposes all of it to a task-oriented agent that answers tracking, last-free-day, customs and rate questions, with its tool calls shown so you can see where every figure came from.

On your zero-tolerance requirement: the LLM reads and locates fields, it never decides whether a shipment is releasable. Check digits, cross-document arithmetic, weight tolerances and incoterm logic are plain code with tests — so a rule that passes today cannot quietly start failing after a model update. The engine is attached; it produces exactly the findings you see on the demo page.

The architecture diagram you asked for is on the demo page. I have also attached two importable n8n workflows: the document lane with that guardrail engine in it, and the carrier-event lane that normalises to DCSA codes (GTOT / GTIN / LOAD / DISC / DEPA / ARRI with ACT/PLN/EST classifiers), dedupes on an event hash, and runs last-free-day, ETA-slip and hold rules.

On scope — $300 is a fair Phase 1, and I would rather be straight about that than promise all three phases at that number. Phase 1 gets you: the logistics process audit, the system architecture, the API mapping against whatever your TMS actually exposes, and the document parser working on your two highest-volume document types with your real files. Phases 2 and 3 I would quote once the audit shows what we are integrating with — CargoWise eAdaptor and a Magaya REST integration are very different pieces of work, and neither is honestly scopeable before I have seen your stack.

Two questions I would need answered either way: which TMS are you on, and do you already have a container visibility feed (Terminal49, Vizion, direct carrier APIs) or is that part of the build?

Happy to walk through the demo live whenever suits Toronto hours.

— Muhammad Anees

---

## Short version (if you want it tighter)

Hi — rather than describe what I'd build, I built it. Live sandbox, no install:

**[DEMO LINK]**

One real-shape import file (Yantian → Vancouver → Brampton, MSC) parsed end to end: B/L, commercial invoice, packing list, scanned arrival notice → structured JSON with per-field confidence → ten deterministic guardrails → tracking agent.

Three guardrails fire on this file: an invoice whose lines total USD 51,255.00 against a declared USD 51,555.00; an arrival notice container that fails its ISO 6346 check digit; and a Freight Prepaid marking under an FOB incoterm. That last one is a double-bill waiting to happen.

The LLM reads fields. It never decides whether a shipment is releasable — check digits, cross-document arithmetic and incoterm logic are plain code with tests. Engine attached — it reproduces the demo's findings from raw input.

Architecture diagram is on the page. Two importable n8n workflows attached: document lane, and carrier events normalised to DCSA codes with dedupe and exception rules.

On scope: $300 is a fair Phase 1 — audit, architecture, API mapping, and the parser live on your two highest-volume document types. I'd quote Phases 2 and 3 after the audit, because CargoWise and Magaya are very different integrations and I'm not going to guess.

Which TMS are you on, and do you have a visibility feed already?

— Muhammad Anees

---

## Notes before you send

**Read on the job, so you go in with eyes open.** $300 fixed for a three-phase build
(audit → agent + document pipeline + integrations → sandbox testing, production deploy,
documentation, handover) is heavily underpriced. Client history: $480 total spent across
4 hires, 3 jobs posted, member since Aug 2025 — average spend is roughly $120 a hire. The
"ongoing project" framing is most likely the actual offer: a small first payment, retainer
implied. That is not automatically bad — a Toronto freight forwarder with real operational
volume is a good long-term client — but bidding as though $300 covers all three phases is
how you deliver $3,000 of work for $300.

That is why both versions above scope the $300 explicitly to Phase 1. It also differentiates
you: with 15–20 proposals in, most will have quoted the whole thing at $300 and the client
will discount every one of them as either naive or lying.

**Connects:** 13 required, you have 47.

**Before you send:**
1. Replace `[DEMO LINK]` with the published demo URL.
2. Attach `n8n-01-document-ingestion.json`, `n8n-02-carrier-events.json`, `guardrail-engine.js`.
3. Do not attach the demo as a file — the link is the point; it opens in a browser with nothing installed.
4. If you record a Loom, keep it under 90 seconds and spend it on the guardrails section, not the parsing. Parsing is table stakes in this market; catching a USD 300 misdeclaration is not.

**If they reply asking for all three phases at $300:** the honest counter is Phase 1 at $300
as written, with Phases 2 and 3 quoted after the audit. If they will not move, this is a
portfolio piece you keep — the demo is reusable for every logistics job that comes up, and
this niche posts constantly.
