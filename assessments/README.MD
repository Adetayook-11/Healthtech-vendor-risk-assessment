# Vendor Assessment: Scores and Evidence

**Method:** the [questionnaire](../questionnaire/), scored 0–3 per question from public materials only (read on Dec 1, 2026).
**Vendors:** Doxy.me (video visits, TC-3) · athenahealth (EHR and practice management, TC-4) · Spruce Health (patient messaging, TC-5).
**Status:** Final. Claude drafted the first pass; the PM checked every row against its source on Dec 1. See [ai-method.md](ai-method.md).

**How to read the evidence column:** each row summarizes what the vendor says and gives the source page and section (listed under Sources).

**Checked in a browser:** some pages blocked automated reading, and parts of Spruce's long terms were first read as a summary. The PM opened those pages directly and confirmed each affected row.

## Score summary

| Vendor | Score /60 | Proposed rating | Read |
|---|---|---|---|
| Doxy.me | **34** | Medium | Most detailed public program: AES-256 at rest, TLS 1.2+, pen tests plus a bug bounty, annual risk assessments and training, nightly backups. The weak spot is that its latest public SOC 2 period ended Feb 2024. |
| Spruce Health | **21** | Medium | Strong contract terms (a BAA for every organization, a 60-day breach notice in the BAA) and annual SOC 2 Type II. Thin technical detail: no named encryption standard, MFA, testing or monitoring. |
| athenahealth | **14** | High (limited evidence) | HITRUST certified, with a contractual 99.7% uptime commitment, but publishes little else: customer BAA terms, encryption at rest, MFA and disaster recovery can't be confirmed from public sources. |

**Rating bands:** 40–60 Low · 20–39 Medium · 0–19 High. A low score means less public evidence, not proven weak controls. A real procurement would request the SOC 2 or HITRUST report before rejecting a vendor.

## Scoring sheet

| # | Doxy.me | Evidence | athenahealth | Evidence | Spruce Health | Evidence |
|---|---|---|---|---|---|---|
| 1 BAA with customers | 2 | Every user gets a free BAA; organizations get a Clinic BAA through support (D8, D4). | 0 | Readable pages only mention BAAs with athenahealth's own third parties, not customers (A1). | 2 | Every eligible organization automatically gets a BAA; it's Attachment A to the organization terms (C1 Q&A; C4 §VIII). |
| 2 Independent audit | 2 | SOC 2 Type 2 by BARR Advisory covering Security, Availability, Confidentiality and the HIPAA Security Rule. The period shown is Feb 9, 2023 – Feb 8, 2024, now stale (D2). Ask for the current report. | 3 | HITRUST CSF certified, continuously since 2013 (A5, A6). | 3 | SOC 2 Type II with an unqualified opinion (Skoda Minotti); says audits have continued every year since 2019 (C2, updated Sep 2026). No current period dates are given. |
| 3 Security leader | 1 | Has a Privacy and Security Officer, not named (D4). | 0 | No public evidence. | 0 | No public evidence. |
| 4 Written policies | 2 | Describes written procedures, e.g. access to the development environment and locking down database servers (D4). | 1 | Commits to up-to-date HIPAA security and privacy plans (A1). | 1 | Auditors examined its policies on network connectivity and firewalls; policies not published (C2). |
| 5 Risk assessments | 2 | Annual HIPAA/HITECH risk assessments with a third-party auditor (D3, D4). | 0 | No public evidence. | 0 | No public evidence. |
| 6 Fourth parties | 1 | Vendors must align with its standards and sign BAAs; no review process described (D1, D3). | 1 | Signs BAAs with third parties that need data access (A1). | 1 | BAA requires written agreements with subcontractors handling PHI (C4, Attachment A). |
| 7 Encrypted at rest | 2 | Full-volume encryption plus AES-256 on stored data; keys in AWS KMS (D3, D5). | 0 | No public evidence on readable pages. | 1 | "Strong encryption" at rest; no standard named (C1). |
| 8 Encrypted in transit | 2 | TLS 1.2+; video and audio use AES-128 (D3). | 2 | Data between offices and athenaOne uses 128-bit SSL (A1). "SSL" is outdated wording; confirm the TLS version. | 1 | Same homepage line as #7. Terms note that SMS, email, e-fax and voice may not be encrypted (C1; C4 §IV.B). |
| 9 MFA | 2 | MFA through Google or Facebook login, or SSO/SAML on clinic plans; staff database access uses two-factor. Not native, not required (D3, D4). | 0 | No public evidence. | 0 | No public evidence. |
| 10 Least privilege / unique IDs | 2 | Only employees who need customer data can access it; each provider must have their own account (D4, D9). | 2 | Accounts must belong to individual people; the customer manages permissions (A1). | 2 | Configurable permissions so users see only what they need; terms require uniquely identifiable logins (C1; C4 §VII). |
| 11 Workforce training | 2 | Ongoing HIPAA training for staff and contractors, annual per the SOC 2 article (D4, D2). | 0 | No public evidence. | 0 | No public evidence. |
| 12 Vuln testing / bug bounty | 2 | Regular pen tests by internal and third-party testers; runs a bug bounty (D4, D3). | 1 | Has a Responsible Vulnerability Disclosure Program page (A7). | 0 | No public evidence. |
| 13 Deletion at contract end | 1 | Shared photos and files are deleted after 15 minutes and calls aren't stored, but accounts aren't deleted unless the user does it; no contract-end process (D4, D9). | 0 | Only says media sent to athenahealth is destroyed, not returned (A1). | 2 | BAA requires returning or destroying PHI at termination (C4, Attachment A). |
| 14 Audit logs | 2 | Tracks all database access with an audit trail (D4). | 1 | Refers to athenaOne audit trails; PHI-access logging not described (A1). | 1 | Customer-facing message insights show viewers and timestamps; no internal PHI-access logging described (C1). |
| 15 24/7 monitoring | 2 | Intrusion detection constantly monitored (OSSEC, file-integrity and log monitoring); system health watched around the clock (D4, D3, D1). | 0 | Only published hours of operation, which isn't security monitoring (A2). | 0 | No public evidence. |
| 16 Data integrity | 1 | Says it uses industry-standard integrity and anti-tampering protocols; no mechanism named (D4). | 0 | No public evidence. | 0 | No public evidence. |
| 17 Incident response plan | 1 | Has breach response procedures; plan not published (D4). | 1 | Will cooperate in investigating security incidents (A1). | 1 | BAA requires reporting security incidents it becomes aware of (C4, Attachment A). |
| 18 Breach notice timeline | 1 | Breach notification procedures follow the Breach Notification Rule; no timeline (D4). | 0 | No public evidence on readable pages (A6). | 2 | BAA: notify without undue delay and no later than 60 days after discovery (C4, Attachment A). |
| 19 Backups / DR | 2 | Backup and DR policies in place; nightly backups replicated in real time (D3, D4). | 0 | No public evidence on readable pages. | 2 | Automatic multi-tier backups on redundant cloud infrastructure; SOC 2 auditors tested backup and DR (C1, C2). |
| 20 SLA / status page | 2 | Public status page with 90-day uptime; uptime commitments optional, no public number (D6, D1). | 2 | 99.7% monthly availability commitment with service credits (A2); public status page with alerts (A3). | 2 | Public status page with 90-day uptime; no SLA, and the terms say service isn't guaranteed uninterrupted (C3; C4 §XIII). |
| **Total /60** | **34** | | **14** | | **21** | |

## Questions to send each vendor (fills the gaps above)

- **Doxy.me:** Current SOC 2 Type 2 report (the public period ended Feb 2024); native MFA roadmap; data return and deletion at contract end; breach notification timeline.
- **athenahealth:** Current HITRUST letter and scope; customer BAA terms; encryption at rest; MFA; breach notification timeline; DR test results.
- **Spruce Health:** Current SOC 2 Type II report and period; whether it holds HITRUST (claimed in app-store listings, not on its own pages); encryption standards; MFA; pen-test cadence.

## Sources

**Doxy.me**
- D1. Security page: https://doxy.me/en/security (no date)
- D2. SOC 2 Type 2 and SOC 3 reports: https://help.doxy.me/en/articles/7895018-doxy-me-soc-2-type-2-and-soc-3-reports (Mar 26, 2026)
- D3. Is doxy.me secure?: https://help.doxy.me/en/articles/95911-is-doxy-me-secure (Jun 30, 2023)
- D4. Is doxy.me HIPAA compliant?: https://help.doxy.me/articles/95854-is-doxy-me-hipaa-compliant (Jun 30, 2023)
- D5. Does doxy.me meet FIPS 140-2?: https://help.doxy.me/en/articles/3673356-security-does-doxy-me-meet-fips-140-2-standards (Jun 30, 2023)
- D6. Status page: https://status.doxy.me/
- D8. BAA: how do I get a BAA?: https://help.doxy.me/en/articles/95880-baa-how-do-i-get-a-baa-with-doxy-me (Jun 30, 2023)
- D9. Terms of Service: https://doxy.me/en/terms-of-service (Jan 31, 2024)
- Not used in scoring: the trust center at https://trustcenter.doxy.me/ (no readable content).

**athenahealth**
- A1. User Guide — Security and HIPAA: https://help.athenahealth.com/Ohelp/Content/Features/Security_and_HIPAA_A.htm
- A2. User Guide — Minimum Service Commitment: https://help.athenahealth.com/Ohelp/Content/Features/Minimum_Service_Commitments_A.htm
- A3. athenahealth Status Page (help article): https://help.athenahealth.com/Ohelp/Content/Features/Status_Page_A.htm
- A5. Certifications (HITRUST): https://www.athenahealth.com/hitrust
- A6. Cybersecurity and reliability blog: https://www.athenahealth.com/resources/blog/ehr-cyber-attack
- A7. Responsible Vulnerability Disclosure Program: https://www.athenahealth.com/responsible-vulnerability-disclosure-program

**Spruce Health**
- C1. Home page: https://sprucehealth.com (no date)
- C2. Spruce and SOC 2 Type II: https://sprucehealth.com/blog/spruce-soc-2-type-ii-audit/ (Aug 21, 2019, updated Sep 16, 2026)
- C3. Status page: https://status.sprucehealth.com
- C4. Terms of Service for Organizations, incl. Attachment A (BAA): https://sprucehealth.com/terms-organizations/ (May 14, 2026)
- Not used in scoring: help.sprucehealth.com articles on HIPAA and BAA.
- Not used in scoring: the "HIPAA & Security" DocSend file linked from https://sprucehealth.com/primary-care. A follow-up review could close several of Spruce's gaps.

## Dropped vendors (Dec 1, 2026)
Securus Technologies (4/60) and Prosper Health (8/60) were scored first, then dropped. Securus's own site shows no telehealth product, and Prosper Health is a care provider rather than a vendor. Mention this in the findings memo; it shows scope control.
