# Concept v1 — Regional comparanda tool

Starting case: the Tel Shadud excavation (northern Israel) collected ceramic samples from several periods. While analyzing them, we want to know what is common to nearby sites and what is exceptional and needs more investigation.

The tool builds the "regional normal" per period from nearby sites and checks the site's assemblage against it.

## 1. Build the regional reference set

- Center on the site's location, with a chosen radius (e.g. 15 / 30 / 50 km — rings help separate the immediate valley from the wider region).
- For each period, pull from the LCP the vessels, wares, petro-fabrics and kilns at every site inside the radius, with their references.
- Record each site's distance from the excavated site.

## 2. Regional profile per period

For each ware, shape and fabric: how many nearby sites have it, how close the nearest one is, and where it was made (if a kiln or petro-fabric gives a production area).

Count **sites with presence**, not vessels — the LCP is crowdsourced, so vessel counts mostly reflect who uploaded data.

## 3. Classify the site's material

Each item in the team's records (period, ware/type, shape, fabric) gets a tag:

| Tag | Meaning |
|---|---|
| Regionally common | Found at many nearby sites — expected; confirms dating and local picture |
| Regionally rare | Found at one or two nearby sites — worth a look |
| Known only from farther away | Possible import or exchange link; trace to kiln/production area |
| Not in the LCP nearby for this period | Exceptional — investigate; possibly a new LCP contribution |
| Period mismatch | Known in the region but from another period — recheck dating or stratigraphy |

## 4. Outputs

- A page per period: map of comparison sites, the classified list, links to every LCP record and publication.
- A combined "investigate" list across periods to share with the team.

## Things to settle

- **API key** — needed for everything.
- **Matching vocabularies** — the team's ware names won't always match LCP ware names. A mapping table, built once and reused, is where most of the expert judgment goes.
- **Absence of evidence** — "not in the LCP" may just mean nobody uploaded it. The tool should show coverage (how much data each nearby site has for that period).
