# Taxonomy of Architecturally Significant Functional Requirements: Codebook and Gold Standard

This repository contains the codebook and the gold-standard set of a taxonomy that classifies functional requirements by their impact on software architecture. The codebook defines the 24 codes of the taxonomy and gives the rules for choosing between them. The gold standard is a set of 183 atomic functional requirements labelled with those codes.

It is intended for software architects, requirements engineers and researchers who want to identify which functional requirements matter to the architecture, and why.

## Contents

| File | Content |
|---|---|
| `Codebook_v1.5` | Overview of the taxonomy, instructions for use, definition of every code, decision rules for each dimension, and a worked example |
| `Gold_Standard_Consolidated_v1.5` | 183 atomic functional requirements with the independent labels of two coders and the consensus labels |

## The taxonomy

Each atomic functional requirement receives exactly one code in each of four dimensions.

| Dimension | Question it answers | Scale | Codes |
|---|---|---|---|
| **D1** Architectural impact category | What does the requirement do? | Nominal | `DM` `CT` `CI` `CW` `SA` `AM` `UP` `OTH` |
| **D2** Architectural significance level | How strongly does it shape the architecture? | Ordinal | `NEU` < `CON` < `DRV` |
| **D3** Behavioural trigger | When does the behaviour execute? | Nominal | `EVT` `STA` `TMP` `CNT` |
| **D4** Implied quality-attribute coupling | Which quality attribute is it tied to? | Nominal | `PERF` `REL` `SEC` `CMP` `MNT` `FLEX` `SAFE` `IXN` `NONE` |

<details>
<summary>Names of the codes</summary>

| Dimension | Code | Name |
|---|---|---|
| D1 | `DM` | Data management / persistence |
| D1 | `CT` | Computation / transformation |
| D1 | `CI` | Communication / integration |
| D1 | `CW` | Control / workflow |
| D1 | `SA` | Security / access control |
| D1 | `AM` | Audit / monitoring / reporting |
| D1 | `UP` | User interaction / presentation |
| D1 | `OTH` | Other (designed residual) |
| D2 | `NEU` | Architecturally neutral |
| D2 | `CON` | Style-constraining |
| D2 | `DRV` | Style-driving |
| D3 | `EVT` | Event |
| D3 | `STA` | State |
| D3 | `TMP` | Temporal / scheduled |
| D3 | `CNT` | Continuous |
| D4 | `PERF` | Performance efficiency |
| D4 | `REL` | Reliability |
| D4 | `SEC` | Security |
| D4 | `CMP` | Compatibility |
| D4 | `MNT` | Maintainability |
| D4 | `FLEX` | Flexibility |
| D4 | `SAFE` | Safety |
| D4 | `IXN` | Interaction capability |
| D4 | `NONE` | No coupling |

The D4 codes other than `NONE` are the eight non-functional top-level characteristics of ISO/IEC 25010:2023.

</details>

## How to use the codebook

1. **Prepare the requirement.** Check that it is a functional requirement. If it is compound, split it into atomic requirements: one action on one object, under one trigger, attributed to one initiator.
2. **Assign one code in each dimension**, D1 to D4, using the definitions and decision rules in the codebook.
3. **Check the result.** Every code must rest on what the requirement states, not on a likely implementation.

## Example

> On a failed login attempt, the system shall record the attempt in an audit log and notify the security administrator.

This requirement is compound, so it is split into two atomic requirements.

| Atomic requirement | D1 | D2 | D3 | D4 |
|---|---|---|---|---|
| On a failed login attempt, record the attempt in an audit log | `AM` | `NEU` | `EVT` | `SEC` |
| On a failed login attempt, notify the security administrator | `CI` | `NEU` | `EVT` | `NONE` |

The codebook explains the reason for each code.

## Gold standard

The set contains 183 atomic requirements derived from 140 functional requirements. Two coders classified the atomic requirements independently, then resolved their disagreements by consensus.

| Column | Meaning |
|---|---|
| `Atom_ID` | Identifier of the atomic requirement |
| `Source_ID` | Identifier of the original requirement it was derived from |
| `Cons_D1` to `Cons_D4` | Consensus labels |

**Source of the requirements.** The requirement texts come from the public *FR_NFR_dataset* by S. Sonali and S. Thamada (Mendeley Data, V1, 2024, [doi:10.17632/4ysx9fyzv4.1](https://doi.org/10.17632/4ysx9fyzv4.1)), published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Compound requirements were split into atomic requirements for this study, and the labels were added.

## Version

The current version of the codebook is **v1.5**. Any later change to a code or a decision rule will be released under a new version number.

## Citation

The codebook and the gold standard accompany a manuscript under double-anonymous review. Citation details will be added after the review.
