# Screening log: DPP architecture review

Search and screening log for the PRISMA-based literature search (Fig. 1 of the paper). Search date: 2026-12-07.

## Files

| File | Content |
|---|---|
| `0_summary.csv` | Record counts per stage (matches Fig. 1) |
| `1_sources_and_queries.csv` | Databases, filters, and exact queries |
| `2_all_records.csv` | All 554 identified records, with deduplication decision |
| `3_deduplicated.csv` | 362 unique records screened on title/abstract |
| `4_excluded_title_abstract.csv` | 248 records excluded at screening |
| `5_excluded_eligibility.csv` | 107 records excluded at eligibility (criteria) |
| `6_eligible_and_included.csv` | 7 eligible approaches: 5 included, 2 not representative of their technology stack |

Records are linked across files by `Record_ID` (`R…`); `Raw_ID` (`S…`) identifies the raw export rows in `2_all_records.csv`.

## Counts (Fig. 1)

| Stage | n | Excluded |
|---|---|---|
| 1) Identification | 554 | 192 duplicates (DOI, title), incl. 6 earlier versions of the same work |
| 2) Screening | 362 | 248: E2 177, E3 32, E4 38, E1 1 |
| 3) Eligibility | 114 | 109: E5 27, E6 80, not representative of stack 2 |
| 4) Included | 5 | |

## Inclusion criteria

| Code | Criterion | Stage |
|---|---|---|
| IC1 | Reports a concrete DPP system architecture | Screening |
| IC2 | Includes an implementation (prototype, deployed system, or code) | Eligibility |
| IC3 | Describes technologies for at least 4 of the 5 layers of the common model | Eligibility |

## Exclusion codes

| Code | Reason | Stage |
|---|---|---|
| E1 | Not about DPPs | Screening |
| E2 | No DPP system architecture (conceptual, policy, adoption, data-model, or sector study); fails IC1 | Screening |
| E3 | Review or survey without original work | Screening |
| E4 | Not peer-reviewed, or no paper available | Screening |
| E5 | No implementation; fails IC2 | Eligibility |
| E6 | Fewer than 4 of 5 layers covered; fails IC3 | Eligibility |


## Selection of included approaches

Based on the full texts of the 7 eligible approaches, one representative is selected per technology stack: the more mature approach that covers the most layers of the common model. The 2 non-representative records (R060, R320) are listed in `6_eligible_and_included.csv` and counted with the eligibility exclusions in Fig. 1.

## Layers of the common model

Semantic · Traceability · Exchange & storage · Access control & regulatory · Identity & trust
