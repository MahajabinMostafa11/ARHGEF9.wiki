---
type: concept
up: "[[ARHGEF9]]"
created: "2026-08-17"
timestamp: "2026-08-17T00:13:40-04:00"
hub: true
tags: [mechanism, synapse, gephyrin, gaba-a-receptor]
---

# Collybistin-Gephyrin Clustering

The mechanism by which collybistin recruits gephyrin to the postsynaptic membrane to cluster GABA<sub>A</sub> and glycine receptors at inhibitory synapses, and the domain-specific ways disease variants break it.

## The core interaction

Gephyrin is a hexameric/trimeric scaffolding protein that binds the intracellular loops of GABA<sub>A</sub> receptor β and glycine receptor β subunits, forming a submembranous lattice that traps receptors at inhibitory postsynaptic sites. On its own, gephyrin is largely cytoplasmic. Collybistin is the GDP-GTP exchange factor that activates and translocates gephyrin to the membrane, converting diffuse gephyrin into discrete postsynaptic clusters ([Harvey et al. 2004](Harvey-2004-Collybistin-Gephyrin-Clustering), `defines`).

## Domain-by-domain

- **SH3 domain** — autoinhibitory in the closed conformation; released by binding partners including neuroligin-2/4 and, critically, the GABA<sub>A</sub> receptor α2/α3 subunit intracellular M3–M4 loop ([Sassoe-Pognetto et al. 2010](https://doi.org/10.1074/jbc.M110.121368)). [Hines et al. 2022](Hines-2022-ARHGEF9-GABA-A-Alpha2-Phenocopy) showed that disrupting only the collybistin–GABA<sub>A</sub>R‑α2 binding interface — leaving GEF catalytic activity intact — is sufficient to phenocopy the full human ARHGEF9 intellectual-disability syndrome in mice, establishing receptor engagement (not just Cdc42 exchange activity) as the causal lesion class (*supports*).
- **DH domain** — catalytic GEF domain, exchanges GDP for GTP on Cdc42.
- **PH domain** — binds PI3P, targeting collybistin to the membrane. Variant p.G485S "markedly decreased" PI3P-binding activity in [Lee et al. 2026](Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation); p.R356Q, in the PH-domain PI3P-binding site, causes a comparatively mild ID phenotype (Kalscheuer/O'Mara/Harvey 2019, *Front Mol Neurosci*).
- **Splice isoforms** — SH3-domain-containing (CB<sub>SH3+</sub>) and SH3-lacking (CB<sub>SH3-</sub>) transcripts are both expressed in rodent brain, with CB<sub>SH3+</sub> predominant at the mRNA level (Bear et al. 2021, *J Neurochem*, doi 10.1111/jnc.15270).

## Variant-to-mechanism map (illustrative, not exhaustive)

| Variant | Domain | Reported effect |
|---|---|---|
| p.R290C | DH/near-SH3 region | Abnormal gephyrin clustering in COS-7 cells; reduced inhibitory synapse density in hippocampal neurons ([Lee et al. 2026](Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation)) |
| p.R290H | DH region | Lipid-binding defects, perturbed synaptogenic activity (Papadopoulos/Brose/Schemm 2015, *J Biol Chem*) |
| p.V374F | — | With R290C, defective inhibitory synaptic transmission ([Lee et al. 2026](Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation)) |
| p.G485S | PH domain | Markedly reduced PI3P binding ([Lee et al. 2026](Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation)) |
| p.R338W | PH domain | X-linked ID with variable macrocephaly/macro-orchidism (Tarpey/Johnson/Harvey 2015, *Front Mol Neurosci*) |
| p.R356Q | PH domain (PI3P site) | Mild ID (Kalscheuer/O'Mara/Harvey 2019, *Front Mol Neurosci*) |

## Upstream regulation

Collybistin also binds and inhibits mTORC1 signaling — a proposed second mechanism linking collybistin dysfunction to intellectual disability and autism independent of receptor clustering (Kok/Rosenberg/Machado 2016, *Eur J Hum Genet*, doi 10.1038/ejhg.2015.69).

## Downstream consequence: gephyrin phosphorylation

[Lee et al. 2026](Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation) links collybistin dysfunction to reduced gephyrin phosphorylation genome-wide (proteomics on mPFC-specific conditional knockout mice) — a newly proposed unifying downstream readout across multiple ASD-associated variants that otherwise act at different domains (*extends*).

## See also

- [ARHGEF9](ARHGEF9)
- [Harvey 2004 — Collybistin-Gephyrin Clustering (source)](Harvey-2004-Collybistin-Gephyrin-Clustering) — `definedBy`
- [Hines 2022 — GABA-A α2 Phenocopy (source)](Hines-2022-ARHGEF9-GABA-A-Alpha2-Phenocopy) — `supportedBy`
- [Zuberi 2024 — Axon Initial Segment (source)](Zuberi-2024-Axon-Initial-Segment-ARHGEF9-DEE) — `extendedBy`
- [Lee 2026 — ASD Gephyrin Phosphorylation (source)](Lee-2026-ARHGEF9-ASD-Gephyrin-Phosphorylation) — `extendedBy`
- [ARHGEF9-Related Disorder](ARHGEF9-Related-Disorder)
- [Publications (ARHGEF9)](Publications-ARHGEF9)
