# Screening Log: Digital Product Passport Architectures in Practice

Supplementary data for the paper *"A Literature Review of Digital Product Passport~Architectures"*

## Content

`Screening_process.xlsx` documents the literature search and selection, following the flow shown in Fig. 2 of the paper.

| Tab | Content | n |
|---|---|---|
| 1 Sources & queries | Databases, search dates, filters, queries, records per source; selection flow with counts | 554 |
| 2 All records | All exported records with source, abstract, DOI and deduplication status | 554 |
| 3 Deduplicated | Records after duplicate removal, with the databases each was found in | 364 |
| 4 Excluded T-A | Records excluded at title/abstract screening, with code and reason | 246 |
| 5 Excluded elig. | Records excluded at eligibility, with code and reason | 111 |
| 6 Eligible + included | Eligible approaches, layer mapping, maturity and selection rationale; included approaches highlighted | 7 / 5 |

## Method in brief

- **Search (7 Dec 2026):** Lens.org, IEEE Xplore, ACM Digital Library, Web of Science; 2022–2026; English.
- **Deduplication:** by DOI and normalised title; the peer-reviewed version is kept where a preprint also exists.
- **Screening and eligibility:** on titles and abstracts.
- **Selection:** one approach per technology family (data space, AAS, blockchain, self-sovereign identity, GS1/EPCIS). Families are assigned by where DPP data primarily resides. Within a family, the approach covering the most layers is kept, with ties broken by implementation maturity, peer-reviewed venue and recency.

## Exclusion codes

| Code | Stage | Meaning |
|---|---|---|
| E1 | Title/abstract | Not about DPPs |
| E2 | Title/abstract | No DPP system architecture (conceptual, policy, adoption, data-model or sector study) |
| E3 | Title/abstract | Review or survey |
| E4 | Both | Not peer-reviewed or no paper |
| E5 | Eligibility | No implementation (IC2) |
| E6 | Eligibility | Fewer than 4 of 5 layers (IC3); includes records without an abstract whose title does not indicate a multi-layer implementation |
| E8 | Eligibility | Superseded version of another record |
