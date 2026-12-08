# LCP — Pre-season ceramics briefing tool

A tool built on the [Levantine Ceramics Project (LCP)](https://www.levantineceramics.org/) database that helps an excavation team prepare for a new digging season.

For any site, it compares the ceramics already found there (from past seasons) with ceramics found at nearby sites, per period, so the team knows:

- what is **regionally normal** for the periods they are digging,
- what is **known nearby but not yet found** at the site,
- what would count as **exceptional** — a new type, an import, a period mismatch — and needs more investigation,
- what to **expect in earlier periods** if they dig deeper.

Tel Shadud (northern Israel) is the first example site, but the tool is meant for any excavation.

## Status

Design stage. No code yet. Blocked on getting an LCP API key.

## Documents

| File | Contents |
|---|---|
| [docs/01-lcp-overview.md](docs/01-lcp-overview.md) | What the LCP is, what data it holds, how the site is organized |
| [docs/02-lcp-api.md](docs/02-lcp-api.md) | What the LCP API offers, its gaps, and how a radius + period query would work |
| [docs/03-comparison-tool-concept.md](docs/03-comparison-tool-concept.md) | First concept: comparing one site's assemblage to its region |
| [docs/04-pre-season-briefing-design.md](docs/04-pre-season-briefing-design.md) | Current design: a general pre-season briefing generator for any excavation |

## Next steps

1. Request an API key from the LCP editors (Editors/Contact page), mentioning the excavation project; check the LCP terms of service on bulk download.
2. Build a prototype report for one site using hand-collected data, to settle the design with the team.
3. Build the data snapshot + report generator once the key arrives.
