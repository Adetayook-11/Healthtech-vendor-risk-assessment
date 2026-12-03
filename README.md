# Healthtech Vendor Risk Assessment

A third-party security risk assessment of three telehealth vendors, using a questionnaire built on **NIST CSF 2.0** and the **HIPAA Security Rule**.

## Purpose
Telehealth companies depend on vendors that handle protected health information (PHI). This project shows how to assess those vendors in a structured, repeatable way and turn the results into clear risk ratings and recommendations.

## Scope
- **Vendors assessed:** Doxy.me (video visits), athenahealth (EHR and practice management), Spruce Health (patient messaging)
- **Sources:** public information only (security pages, trust centers, privacy policies, published certifications), read on Dec 1, 2026
- **Out of scope:** confidential vendor documents and any patient data

> **Note:** Scores reflect public materials only. A low score means less public evidence, not weak security. This is a first-pass screen, not an audit; a real procurement would request each vendor's audit reports.

## Results

| Vendor | Score /60 | Risk rating |
|---|---|---|
| Doxy.me | 34 | Medium |
| Spruce Health | 21 | Medium |
| athenahealth | 14 | High (limited evidence) |

**Recommendation:** choose Doxy.me, with seven security requirements in its contract. See the [findings memo](findings/).

## Method
1. Build a 20-question questionnaire mapped to the six NIST CSF 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover) and the HIPAA Security Rule safeguards (administrative, physical, technical).
2. Score each question 0–3 for each vendor from public sources, citing the source for every answer. Claude drafted the first pass; I checked every score.
3. Rate each vendor **Low / Medium / High** risk and log each gap as a risk with an owner and mitigation.
4. Summarize the results and recommendation in a one-page findings memo.

## Repository layout
| Folder | Contents |
|---|---|
| [`charter/`](charter/) | Project charter and RAID log |
| [`questionnaire/`](questionnaire/) | The NIST CSF 2.0 / HIPAA question set and scoring method |
| [`assessments/`](assessments/) | Scored assessment of all three vendors, with sources, and the AI method notes |
| [`findings/`](findings/) | One-page findings memo with the recommendation and contract requirements |
| [`linkedin/`](linkedin/) | The LinkedIn post sharing the project |

## Status
| Deliverable | Status |
|---|---|
| Charter and RAID log | Done |
| Questionnaire | Done |
| Vendor assessments (3) | Done |
| Findings memo | Done |
| LinkedIn post | Publishing Dec 3 |

Completed **December 3, 2026**, in a 4-day Jira sprint (Nov 30 to Dec 3).

## Author
**Adetayo Okeowo** · [LinkedIn](https://www.linkedin.com/in/adetayo-okeowo)

## License
MIT. See [LICENSE](LICENSE).
