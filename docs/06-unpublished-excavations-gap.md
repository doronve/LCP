# Module — Finding excavated sites missing from the LCP

## Idea

The LCP is still thin in many areas. Many sites in Israel were excavated, but their ceramics never reached the LCP:

- very old excavations whose pottery may still be in Israel Antiquities Authority (IAA) storerooms;
- excavations whose work stopped midway;
- salvage excavations that had no resources for full processing and publication.

The module cross-references IAA excavation records with the LCP and produces a ranked **work list** of excavations worth checking — material that exists but has not been studied or shared.

**Scope:** sites under IAA jurisdiction (Israel). Sites outside Israel, or without access for Israeli researchers, are skipped for now. Judea and Samaria fall under the Civil Administration's Archaeology Unit — a separate authority that can be added later.

## Sources on the IAA side

| Source | What it gives | Access |
|---|---|---|
| **Israel National Archaeological Database** — https://discover.iaa.org.il | ~3.9 million records (~964k objects, ~1.2M images, ~15k 3D models), excavation reports, publications, archive documents. Search by site, period, find type, or by drawing an area on a map. | Public website. **Unknown:** whether there is an API or export, and which fields an excavation record has (publication status?). To be checked. |
| **Hadashot Arkheologiyot – Excavations and Surveys in Israel (HA-ESI)** — https://www.hadashot-esi.org.il | Preliminary reports of excavations and surveys, and final reports of small ones. Most are salvage excavations. Searchable by keyword and interactive map. | Public, online since vol. 116 (2004); earlier volumes in print / JSTOR. |
| **'Atiqot** | Final excavation reports. | Public (online). |
| **Archaeological Survey of Israel** | Survey sites, with pottery collected in surveys. | Public website. |
| **IAA Scientific Archive** | Scientific files from the British Mandate to the latest excavations, including permit files and annual field reports (required by law at the end of each season). | In person only, by appointment. Not automatable — the target for manual follow-up on strong candidates. |

## Method

1. **Collect excavations** in Israel from the National Archaeological Database and HA-ESI: site, year(s), director, periods, location, publication references.
2. **Match each excavation to an LCP site.** The hard part: the same site has Hebrew, Arabic and English names in several spellings (e.g. Tel Shadud / Tell Shadud / Tel Sarid). Match primarily by **coordinates** (within a tolerance), use names only to confirm, and keep a reviewed alias table.
3. **Classify** each excavation:

   | Category | Meaning |
   |---|---|
   | Site not in the LCP | No LCP record at all |
   | Site in the LCP, periods missing | Reports mention periods the LCP has no data for at this site |
   | Preliminary report, no final report | HA-ESI report exists, no final publication found — pottery likely in storage, unprocessed. **Best candidates.** |
   | Old, partially published excavation | Decades old, publication incomplete |

4. **Rank** by the user's interests: distance from a chosen site, periods of interest, amount of pottery reported, age of excavation.

## Output

A **work list** of excavations to check, each with:

- site, excavation year(s), director, periods;
- category (above) and rank;
- links to the reports found (National Database, HA-ESI, 'Atiqot);
- the matched LCP site (if any) and what is missing there;
- suggested follow-up: which IAA archive files to request, and contacting the IAA National Treasures Department, which holds the finds.

The list can also serve as a source of student projects that would study the material and enter it into the LCP.

## Open questions / next steps

1. Explore discover.iaa.org.il in a browser: excavation record fields, whether publication status is recorded, and whether the web app uses an API that can be queried (check the IAA terms of use).
2. Check whether HA-ESI reports can be listed systematically (by volume or via the map) with coordinates.
3. Build the coordinate-based site matching against the LCP site list (needs the LCP API key).
