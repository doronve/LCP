# Module — Site period conflicts between the IAA and the LCP

> **Build order:** this module comes **before** [06 — unpublished excavations gap](06-unpublished-excavations-gap.md). Both rely on the same infrastructure — **site matching** between the two databases and a **period crosswalk** between their period names — and the conflict check is a good way to validate that infrastructure before building on it.

## Idea

For a site that appears in both the Israel Antiquities Authority (IAA) records and the LCP, the two should agree on which periods are represented. This module flags **periods that appear in the LCP for a site but not in the IAA records** for that site.

This is not about different interpretations of the same vessel — it is about whole periods present in one source and absent in the other.

Working assumption: the IAA records are the more complete source, so an LCP-only period is often an error in the LCP. That holds in many cases, but not all (see conflict types below).

The reverse direction — periods in the IAA records that are missing from the LCP — is module 06.

## Shared infrastructure

1. **Site matching:** each IAA site/excavation is matched to an LCP site primarily by **coordinates**, with names (Hebrew / Arabic / English variants) used to confirm. Kept as a reviewed alias table.
2. **Period crosswalk:** a table mapping LCP period names and dates (https://www.levantineceramics.org/periods) to IAA period names, including differences in resolution (e.g. LCP "Iron IIA" ⊂ IAA "Iron Age II").

## Method

1. For every site present in both sources: list of periods according to the LCP vs. list of periods according to the IAA, both normalized through the period crosswalk.
2. Every LCP period with no matching IAA period is a **conflict**.
3. Next to each conflict, show the specific LCP records behind it (vessels, petrographic samples, contributor, bibliographic source), so they can be checked directly.

## Conflict types

The report does not say "LCP error" — it says **"conflict to check"**, with the most likely type:

| Type | What happened | Where the fix belongs |
|---|---|---|
| **LCP error** | Wrong period, or a vessel attributed to the wrong site | In the LCP — contact the contributor or the editors; every change there is kept in the edit history |
| **Wrong site match** | Two nearby or similarly named sites were mixed up | In this tool's site-matching table |
| **Period definition difference** | E.g. "Iron IIA" in the LCP vs. "Iron Age II" in the IAA — same period, different resolution | In the period crosswalk; not a real conflict |
| **Out-of-context sherds** | Earlier sherds found in a later layer, or survey sherds: the IAA records only the strata, the LCP records the sherd itself | Nothing to fix — this is real information |
| **Gap in the IAA database** | An excavation (e.g. a university dig) whose data hasn't reached the National Archaeological Database yet | No error in the LCP |

Conflicts caused by period definitions are filtered out automatically once the crosswalk is built, leaving mainly the cases that genuinely need checking.

## Output

A per-site report:

- periods in both sources (agreement);
- **conflicts to check** — LCP-only periods, each with its likely type and the LCP records behind it (links to vessels, samples, contributor, references);
- combined with module 06 on the same matching: for each site, one picture of what is **missing** from the LCP and what appears there and is **questionable**.

## Next steps

1. Build the period crosswalk (LCP periods list ↔ IAA period names).
2. Build coordinate-based site matching (needs the LCP API key and the IAA National Archaeological Database structure — see module 06).
3. Run on a pilot region and review the conflicts by hand to tune the type classification.
