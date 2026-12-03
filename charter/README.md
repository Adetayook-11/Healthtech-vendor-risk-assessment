# Project Charter: HealthTech Vendor Security Risk Assessment

| | |
|---|---|
| **Organization** | Telehealth Company (simulated) |
| **Project manager** | Adetayo Okeowo, PMP, CSM, Security+ |
| **Dates** | Nov 30 to Dec 3, 2026 (one sprint) |
| **Status** | Approved for execution |

> This is a personal portfolio project. The company and its stakeholders are fictional. The three vendors are real companies, assessed only on what they publish: Doxy.me, athenahealth and Spruce Health. Scores reflect public materials only; a low score means less public evidence, not weak security.

## 1. Background

Telehealth Company delivers care entirely online. Every visit depends on outside vendors for video visits, electronic health records and patient messaging, and each of those vendors handles protected health information (PHI). In 2024, business associates filed 16% of healthcare breach reports to HHS but accounted for 66% of breached patient records (Bluesight 2025 Breach Barometer). Leadership wants to know which vendors it can trust before it signs or renews contracts.

## 2. Purpose

Assess three candidate vendors against a security questionnaire built on NIST CSF 2.0 and the HIPAA Security Rule. Then give leadership a clear recommendation: which vendor to choose, and what security terms to require in its contract.

## 3. Objectives

1. Build a 20-question vendor security questionnaire mapped to NIST CSF 2.0 and the HIPAA Security Rule by **Nov 30**.
2. Score all three vendors with cited public evidence and a human check on every score by **Dec 1**.
3. Log every gap found as a RAID risk with an owner and mitigation by **Dec 1**.
4. Deliver a one-page findings memo with a vendor recommendation and contract requirements by **Dec 2**.
5. Publish the project on GitHub and LinkedIn by **Dec 3**.

## 4. Scope

**In scope**
- Three vendor categories, one vendor in each: video visits (Doxy.me), EHR and practice management (athenahealth), patient messaging (Spruce Health).
- Review of public security materials only: trust pages, SOC 2 or HITRUST summaries, HIPAA and BAA statements, security whitepapers.
- Questionnaire, scored assessment, RAID log, findings memo, AI method notes.
- Sprint tracking in Jira.

**Out of scope**
- Contacting vendors or requesting confidential reports (such as full SOC 2 reports under NDA).
- Penetration testing, scanning or any technical testing of vendor systems.
- Legal review of contract language.
- Pricing, feature or clinical-quality comparisons.
- AWS-hosted findings page (moved to a later sprint).

## 5. Deliverables

| Deliverable | File | Due |
|---|---|---|
| Project charter | `charter/README.md` | Nov 30 |
| RAID log | `charter/raid-log.csv` | Nov 30, updated Dec 1 and Dec 2 |
| Vendor security questionnaire | `questionnaire/README.MD` | Nov 30 |
| Scored assessment | `assessments/README.MD` | Dec 1 |
| AI method and corrections | `assessments/ai-method.md` | Dec 1 |
| Findings memo | `findings/README.md` | Dec 2 |
| README and Jira screenshot | `README.md`, `jira-board.png` | Dec 2 |

## 6. Stakeholders (simulated)

| Role | Interest | Involvement |
|---|---|---|
| CEO (sponsor) | Pick vendors that won't put patients or the business at risk | Approves charter and final recommendation |
| Chief Medical Officer | Visits and prescriptions keep working | Consulted on which vendors are critical to care |
| Head of IT / Security | Vendor controls meet the company's security baseline | Reviews questionnaire and scores |
| Compliance and Privacy Officer | HIPAA obligations and BAAs are in place | Reviews HIPAA mapping and contract terms |
| Procurement | Contract terms are clear and enforceable | Receives contract requirements |
| Project manager | Delivers on time and to scope | Runs the sprint, owns RAID and final scores |

## 7. Milestones

| Milestone | Date |
|---|---|
| Charter, RAID log and questionnaire drafted | Mon, Nov 30 |
| All three vendors scored and validated | Tue, Dec 1 |
| Findings memo and README complete | Wed, Dec 2 |
| Published on GitHub and LinkedIn | Thu, Dec 3 |
| Backup publish date | Fri, Dec 4 |

## 8. Success criteria

- All 20 questions are answered for all three vendors, each with cited evidence or marked "no public evidence."
- Every AI-drafted score is reviewed by the PM, and every correction is recorded.
- The memo gives one clear recommendation and at least three contract security requirements.
- Delivered by Dec 3 with no scope added mid-sprint.

## 9. Assumptions and constraints

- Public materials are enough for a first-pass screen. A real procurement would follow up with the vendor.
- "No public evidence" means unverified, not that the control is missing.
- Budget is $0: Jira free plan, GitHub and Claude.
- One person, about 2 to 3 hours per day.

## 10. High-level risks

See `raid-log.csv` for the full log. The main ones: thin public evidence, AI misreading a source, and publicly grading real companies (handled by citing a public source for every score and stating that a low score means less public evidence, not weak security).

## 11. Approval

| Name | Role | Decision | Date |
|---|---|---|---|
| CEO (simulated) | Sponsor | Approved | Nov 30, 2026 |
| Adetayo Okeowo | Project manager | Accepted | Nov 30, 2026 |

## 12. Change log

| Date | Change | Reason |
|---|---|---|
| Dec 1, 2026 | Replaced Securus Technologies and Prosper Health with Doxy.me and Spruce Health; the e-prescribing category became EHR and practice management (athenahealth) | Securus's own site shows no telehealth product, and Prosper Health is a care provider, not a vendor. Vendor count stayed at three, so scope did not grow. |
| Dec 2, 2026 | Vendors named publicly instead of as Vendor A, B and C | Every score cites a public source and is labeled as public evidence only (RAID R3) |
