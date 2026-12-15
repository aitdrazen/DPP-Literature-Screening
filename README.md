# Screening log: "A Literature Review of Digital Product Passport Architectures"

Search and screening log for the literature search (Fig. 1 of the paper). Search date: 2026-12-07.

## Files

| File | Content |
|---|---|
| `0_summary.csv` | Record counts per stage (matches Fig. 1) |
| `1_sources_and_queries.csv` | Databases, filters, and exact queries |
| `2_all_records.csv` | All 554 identified records, with deduplication decision |
| `3_deduplicated.csv` | 364 unique records screened on title/abstract |
| `4_excluded_title_abstract.csv` | 246 records excluded at screening |
| `5_excluded_eligibility.csv` | 111 records excluded at eligibility |
| `6_eligible_and_included.csv` | 7 eligible approaches: 5 included, 2 not representative of their technology stack |

Records are linked across files by `Record_ID` (`R…`); `Raw_ID` (`S…`) identifies the raw export rows in `2_all_records.csv`.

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
| E4 | Not peer-reviewed, or no paper available | Screening, Eligibility |
| E5 | No implementation; fails IC2 | Eligibility |
| E6 | Fewer than 4 of 5 layers covered; fails IC3 | Eligibility |
| E8 | Superseded version of another record | Eligibility |

## Selection of included approaches

From the eligible approaches, one representative is selected per technology stack:

1. Most layers of the common model covered.
2. Ties: maturity of the implementation.

The 2 non-representative records (R060, R320) are listed in `6_eligible_and_included.csv`. Fig. 1 counts them with the eligibility exclusions (111 + 2 = 113).

## Layers of the common model

Semantic · Traceability · Exchange & storage · Access control & regulatory · Identity & trust
