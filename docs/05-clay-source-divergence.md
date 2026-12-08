# Module — Clay-source divergence between neighbouring sites

## Idea

Neighbouring settlements usually draw clay for their pottery from the same nearby sources. If two close sites share clay sources in one period but use **different** sources in another — while distance and geology stay the same — that change may reflect a breakdown in relations between them (e.g. conflict blocking access to shared land or sources). In periods of peace, both settlements take raw material from the same places; in periods of conflict, from different places.

The module looks for such divergence episodes and presents them as ranked **hypotheses** for researchers to examine — not as conclusions.

## Data in the LCP

- **Petrographic samples** (~6,500): each linked to a site, a period and a petro-fabric.
- **Petro-fabrics** (121): many have a geological source / production area — where the raw material came from.
- **Chemical composition data** (NAA etc.) on the companion site: can separate nearby sources that petrography alone cannot.

## Method

1. For every pair of sites within the chosen radius and every period: which raw-material sources each site used, and in what proportions.
2. **Overlap score** per pair and period: 100% = same sources, 0% = completely separate sources (e.g. Jaccard on presence, or a proportion-similarity measure where counts allow).
3. Track the score across periods. The signal is **change**: a pair that shared sources in one period and separated in the next, with no change in distance or geology.
4. Display:
   - a map per period, with lines between sites showing shared sources;
   - a timeline chart of the overlap score for each site pair.

## Alternative explanations — check before inferring conflict

Source separation is a reason to investigate, not proof. The module must filter or at least display:

| Factor | Why it matters | How the module handles it |
|---|---|---|
| **Vessel type** | Cooking pots and storage jars are often made from different clays; a change in vessel mix looks like a change in sources. | Compare like with like: same shape / functional category only. |
| **Organization of production** | Shift from household to workshop production, or a change in potting tradition, changes sources without any political cause. | Flag periods with known changes in production (kilns, workshops in LCP). |
| **Source exhaustion** | A clay source may run out or become inaccessible for natural reasons. | Check whether the "lost" source disappears from all sites in the region, not just one. |
| **Sample size** | Most sites have few samples per period in the LCP. | Show the number of samples behind every comparison; no inference from 2–3 samples. |
| **Geological resolution** | Two sites on the same geological formation can't be separated by petrography. | Mark pairs where sources are petrographically indistinguishable; bring in chemical data where available. |

## Corroboration with independent evidence

When a divergence is found, show alongside it independent evidence from the same period:

- destruction layers;
- new fortifications;
- written sources — for the Late Bronze Age, e.g. the Amarna letters, which record disputes between Canaanite city-states. The petrographic study of the Amarna tablets themselves (Goren, Finkelstein & Na'aman, *Inscribed in Clay*, 2004) is a precedent for using petrography to answer questions of political geography.

When several independent lines of evidence point the same way, the hypothesis becomes much stronger.

## Output

A **ranked list of hypotheses**: site pairs and periods with clay-source divergence, each with

- the overlap score before and after,
- number of samples and vessel types compared,
- confidence level,
- supporting and contradicting evidence,
- links to the LCP records and publications.

Interpretation — what indicates conflict — stays with the researchers.
