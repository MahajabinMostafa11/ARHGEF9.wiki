---
type: index
up: "[[Home_ARHGEF9]]"
timestamp: "2026-08-17T00:13:56-04:00"
---

# Log — ARHGEF9

Chronological record of wiki activity.

## [2026-08-16] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] ingest | raw sources/publications_arhgef9.json (58-record bibliography)
- by: Mahajabin Mostafa via claude-code
- Added `created`/`mondo: "MONDO:0010375"` to Home_ARHGEF9.md frontmatter (confirmed label via MONDO/OLS lookup: "developmental and epileptic encephalopathy, 8" / hyperekplexia-epilepsy syndrome)
- Built the first wiki structure: entity pages [[ARHGEF9]] and [[ARHGEF9-Related-Disorder]]; concept pages [[Collybistin-Gephyrin-Clustering]], [[Hyperekplexia-and-Glycinergic-Disorders]], [[ARHGEF9-Animal-Models]], [[ARHGEF9-in-Cancer-and-Non-Neuronal-Contexts]]
- Catalogued the full 58-paper bibliography in [[Publications-ARHGEF9]], with an honest corpus-composition note: ~44 records are genuinely ARHGEF9-focused, ~14 are peripheral hits from unrelated bioinformatic screens (cancer, TCM, psychiatric biomarkers, sheep breeding, T2DM, etc.) swept up by the automated search pipeline, and 3 are ARHGEF9-specific but non-neurodevelopmental (cancer/MS contexts)
- Wrote 6 landmark source-summary pages for the highest-impact/most load-bearing papers: [[Harvey-2004-Collybistin-Gephyrin-Clustering]], [[Marco-2009-ARHGEF9-Chromosomal-Translocation]], [[Kalscheuer-2017-ARHGEF9-Phenotype-Review]], [[Hines-2022-ARHGEF9-GABA-A-Alpha2-Phenocopy]], [[Zuberi-2024-Axon-Initial-Segment-ARHGEF9-DEE]], [[Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation]]
- Updated index_ARHGEF9.md and Home_ARHGEF9.md Categories section; ran the Verification Gate (frontmatter, link resolution, inbound/outbound link counts) over all 13 new/edited pages before committing

## [2026-08-17] lint | Post-ingest health check
- by: Mahajabin Mostafa via claude-code
- Ran `scripts/wiki-reciprocity.py`: 17 one-way links flagged. 12 were spokes linking into [[ARHGEF9]], [[ARHGEF9-Related-Disorder]], and [[Collybistin-Gephyrin-Clustering]] — marked all three `hub: true` since enumerating every inbound spoke on a hub page isn't the intent
- Added the 5 remaining genuine missing back-references (Hines2022<->AnimalModels, Hines2022<->Kalscheuer2017, Kalscheuer2017<->Marco2009, Lee2026<->Zuberi2024, AnimalModels<->CancerContexts); reciprocity script now reports 0 violations
- Renamed `Publications_ARHGEF9.md` -> `Publications-ARHGEF9.md`: underscore-namespacing is reserved for `Home_`/`index_`/`log_`/`SCHEMA_`, and this is a `source-summary` content page, not a nav file — updated ~14 inbound links across the wiki and this log
- Indexed `SCHEMA_ARHGEF9` and `Edge-Types` under a new Reference category in `index_ARHGEF9.md` (pre-existing gap, predates the 2026-08-17 ingest)
- No orphans, no dead links, no `type: untyped` pages, no missing concept pages, no stale claims found (wiki had no prior content to contradict). `SCHEMA_ARHGEF9.md` has an unrelated uncommitted edit predating this session — left untouched, not part of this lint pass
