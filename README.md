# FlytBase Outbound BDR Agent

A live, multi-agent outbound prospecting system built for the FlytBase Outbound BDR hackathon. Given a target vertical and a reference account, it identifies comparable companies, finds a real named contact at each, researches a genuine public signal, drafts channel-specific outreach, and routes each account to a concrete next action — overseen by a Manager Agent that reports on the run and can diagnose or fix issues live.

## Files

- **`index.html`** — the full working system. Open directly in a browser (inside Claude's published-artifact environment, no setup needed; standalone, paste an Anthropic API key into the field at the top).
- **`mindmap.html`** — the architecture / thought-process diagram, rendered with Mermaid.
- **`agent-mindmap.mermaid`** — the same diagram's raw source.

## Architecture

Five layers, each with a single responsibility:

1. **Agent 1 — Account Identification.** Two selectable modes: a simple single-search version, and a two-stage version that searches five independent signal categories (baseline comparability, hazard/safety incidents, regulatory/permitting, expansion/labor, technology adoption), merges duplicate mentions of the same company while preserving cross-category corroboration, then scores and shortlists the strongest candidates.
2. **Agent 2 — Contact Finder.** Searches public sources only (never scrapes or logs into LinkedIn) across an escalating role hierarchy and up to four independent search strategies, returning one of three explicit confidence tiers: `VERIFIED`, `CANDIDATE_FOUND` (a name surfaced but isn't fully confirmed), or `NOT_FOUND`.
3. **Agent 3 — Account Research & Outreach Drafting.** Grounds every draft in a single verified, dated public signal, and refuses to draft (`INSUFFICIENT_DATA`) if none is found. Produces three channel-specific messages — email, LinkedIn, WhatsApp — in a deliberately humble tone that frames the pitch around worker safety rather than job displacement.
4. **Agent 4 — Triage & Action Router.** Assigns a concrete next action (`SEND_NOW`, `QUICK_VERIFY`, `DEPRIORITIZE`, `NURTURE_LATER`, `DISCARD`) based on signal strength and contact confidence tier, so unconfirmed-but-promising leads are queued ahead of genuine dead ends.
5. **Manager Agent.** Reviews the full run, produces a plain-language executive summary and health report, and acts as a single point of contact — it can diagnose why a specific company didn't make the shortlist using the actual run data, or live-verify and add a named account on request.

## Known limitations

- Live web search is not fully deterministic; the exact same candidate list is not guaranteed run to run.
- Contact verification depends entirely on what's publicly indexed; some accounts will genuinely have no traceable contact.
- The standalone version (outside Claude's published-artifact environment) requires the user's own Anthropic API key, entered client-side only — never committed to this repository.
