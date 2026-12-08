# Design v2 — Pre-season briefing generator (any excavation)

Most excavations are not new: they have had several seasons already. Before a new season starts, the team wants a comparison report of everything found at the site so far against the region, so they know what to expect:

- digging the **same periods** again — what would be "normal" and what would be an exception;
- digging **deeper into earlier periods** — what to expect, and what would be a new find (a new vessel type, an import, etc.).

## Input: any site

- Pick the site from the LCP site list (~1,600 sites), or enter coordinates for a site not yet in the LCP.
- Choose the radius and the periods of interest.
- Optionally upload the team's own records from past seasons — much of a site's material never reaches the LCP.

## Output: a pre-season report in two parts

### Part A — periods already known at the site

- **Site profile:** every ware, shape and fabric recorded at the site so far, by period (LCP + team records).
- **Regional context:** for each item — common, rare, or import, with production source if known.
- **Known nearby but not yet found here:** wares common at neighbouring sites in the same period but absent at this site. Realistic things to expect; their continued absence can itself be meaningful.
- **What would count as exceptional:** anything outside the regional profile, so unusual finds are noticed on site, not months later.

### Part B — earlier periods not yet reached

- **What to expect:** the regional assemblage per earlier period — typical wares, shapes, fabrics — ranked by how many nearby sites have them.
- **Known imports and exchange routes** in the region for those periods, with kilns and production areas.
- **What would be a new find:** a list of what is already known in the region, so the team can tell at once whether a find is new for the region or an unusual import.

Every item links to its LCP record and original publication, so the report doubles as a pre-season reading list.

## Beyond the report

- **During the season:** quick lookup for a single find — enter a ware or shape, see whether it's known nearby, in which period, and how close.
- **After the season:** new material goes back into the tool (and possibly into the LCP), updating the site profile for the next season.

## Technical decision: data snapshot

The API needs a personal key, which must not be embedded in a page shared with the team. Instead, the tool downloads a snapshot of the LCP data periodically (e.g. before each season), and the team works from that snapshot. Radius and period calculations then run locally and fast.

Check the LCP terms of service on bulk download, or tell the editors about the project when requesting a key.

## Next step

Until there is a key: build a **prototype report for one site** with data collected by hand from the map and LCP site pages, to show the team and settle the design before building the full version. Candidate: Tel Shadud, or a site with more LCP data.
