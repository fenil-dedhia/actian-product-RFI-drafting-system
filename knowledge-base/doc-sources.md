# Authoritative documentation sources

The registry of **where "what ships today" truth comes from** — the live doc repos and doc sites the agent reads before trusting any deck, prior RFI, or recollection — plus an example of what the local `references/` corpus looks like. Product documentation and the docs source repos outrank decks for current capability (decks outrank both for strategy); the full precedence rules live in [`../CLAUDE.md`](../CLAUDE.md) (Principle 3).

Keep this list current; refresh any link that goes stale (the per-cycle checklist in [`../SETUP-INSTRUCTIONS.md`](../SETUP-INSTRUCTIONS.md) prompts for this). It is the single home for these pointers, so no other file should duplicate them.

## Actian Data Intelligence Platform

- **Docs source repo (source of truth for shipped features):** https://github.com/ActianCorp/zeenea-platform-docs
- **Live documentation site:** https://docs.actian.com/data-intelligence-platform/

Covers: catalog, metamodel, glossary/semantic layer, lineage, data products & contracts, access requests, item lifecycle policies, MCP server, APIs, connectors, scanners.

## Actian Data Observability

- **Docs source repo (source of truth for shipped features):** https://github.com/ActianCorp/data-observability-docs

Covers: data profiling, monitors, data quality score, rules engine, PII detection, incidents, deployment models (SaaS and customer-VPC), integrations.

> **Both repositories above are public** — the agent can `git clone` or read them directly, no credentials required. Only a *private* source would need `gh` authentication or a token.

> **Some sources are team-confidential and live only in the drive.** Where a component has upstream / deep-reference documentation that must not be tracked in this public repo, its links and handling live in `OEM-disclosure-notes.md` — git-ignored, seeded from the restricted team drive (see [`../SETUP-INSTRUCTIONS.md`](../SETUP-INSTRUCTIONS.md)).

## Example — a populated `references/` corpus

Beyond the doc sources above, each cycle you drop non-doc source material into [`references/`](./references/) — the strategy deck (speaker notes are gold), roadmap slides, and positioning screenshots. For the Gartner Magic Quadrant for Data & Analytics Governance Platforms, a populated `references/` looked like this:

- **`references/`**
  - **`Data-Intelligence-Breakout-Session.pptx`** — strategy deck (speaker notes = gold)
  - **`roadmap/`** — refreshed every cycle
    - `data-intelligence-product-roadmap-1…5.jpg` — per-initiative roadmap slides
    - `data-intelligence-platform-initiatives.jpg`
  - `icp-producers.webp`, `icp-consumers.webp`, `icp-controllers.webp` — ICP / persona screenshots
  - `data-intelligence-product.webp` — product intro
  - `vision-platform.webp`, `vision-diagram.webp`, `vision-agentic.webp` — product vision details
  - `value-prop-data-marketplace.webp`, `value-prop-knowledge-graph.webp` — value-prop examples
