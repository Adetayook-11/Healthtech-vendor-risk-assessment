# Vendor Security Questionnaire

**Use:** First-pass screen of telehealth vendors that will handle PHI, based on public materials only.
**Frameworks:** NIST Cybersecurity Framework (CSF) 2.0 and the HIPAA Security Rule (45 CFR Part 164, Subpart C).
**Vendors:** Doxy.me (video visits), athenahealth (EHR and practice management), Spruce Health (patient messaging).

## Scoring scale

| Score | Meaning |
|---|---|
| 3 | **Verified.** Backed by an independent audit or certification (such as SOC 2 Type II, HITRUST, ISO 27001) |
| 2 | **Documented.** The vendor describes the control in specific detail |
| 1 | **Claimed.** Mentioned in general terms only ("we take security seriously") |
| 0 | **No public evidence.** Not found. This means unverified, not that the control is missing |

Every score must cite its source (page title and URL, plus a short quote). Maximum score: 60 per vendor.

**Rating bands:** 40–60 Low risk · 20–39 Medium risk · 0–19 High risk. A low score means less public evidence, not proof of weak controls.

## Questions

| # | Question | NIST CSF 2.0 | HIPAA Security Rule |
|---|---|---|---|
| **Governance and compliance** ||||
| 1 | Does the vendor sign a HIPAA Business Associate Agreement (BAA) with customers? | GV.SC | 164.308(b)(1), 164.314(a) |
| 2 | Does the vendor hold a current independent security audit or certification (SOC 2 Type II, HITRUST, ISO 27001)? | GV.OV, ID.IM | 164.308(a)(8) |
| 3 | Is there a named security leader or team accountable for the security program? | GV.RR | 164.308(a)(2) |
| 4 | Does the vendor publish or describe written security policies? | GV.PO | 164.316 |
| 5 | Does the vendor perform regular risk assessments of its systems? | ID.RA | 164.308(a)(1)(ii)(A)-(B) |
| 6 | Does the vendor assess the security of its own subcontractors (fourth parties) that touch PHI? | GV.SC | 164.308(b)(1), 164.314(a) |
| **Protect** ||||
| 7 | Is PHI encrypted at rest? (Note the standard, such as AES-256, if given.) | PR.DS | 164.312(a)(2)(iv) |
| 8 | Is PHI encrypted in transit? (Note the standard, such as TLS 1.2+, if given.) | PR.DS | 164.312(e)(1), 164.312(e)(2)(ii) |
| 9 | Is multi-factor authentication available or required for customer and staff accounts? | PR.AA | 164.312(d) |
| 10 | Does access to PHI follow role-based, least-privilege rules with unique user IDs? | PR.AA | 164.308(a)(4), 164.312(a)(1), 164.312(a)(2)(i) |
| 11 | Does the vendor train its workforce on security and HIPAA? | PR.AT | 164.308(a)(5) |
| 12 | Does the vendor run vulnerability scanning, penetration testing or a bug bounty program? | ID.RA, PR.PS | 164.308(a)(1)(ii)(B), 164.308(a)(8) |
| 13 | Does the vendor describe how it securely deletes or returns customer data when a contract ends? | PR.DS | 164.310(d)(1), 164.314(a) |
| **Detect** ||||
| 14 | Does the vendor keep audit logs of access to PHI? | DE.CM | 164.312(b) |
| 15 | Does the vendor monitor its systems for security events around the clock? | DE.CM, DE.AE | 164.308(a)(1)(ii)(D) |
| 16 | Does the vendor protect data integrity (no improper changes to PHI)? | PR.DS | 164.312(c)(1) |
| **Respond** ||||
| 17 | Does the vendor have a documented incident response plan? | RS.MA | 164.308(a)(6) |
| 18 | Does the vendor commit to a breach notification timeline for customers? | RS.CO | 164.308(a)(6); Breach Notification Rule 164.410 |
| **Recover** ||||
| 19 | Does the vendor maintain backups and a disaster recovery plan? | RC.RP | 164.308(a)(7)(ii)(A)-(B) |
| 20 | Does the vendor publish uptime commitments (SLA) or a public status page? | RC.RP, RC.CO | 164.308(a)(7) |

## Scoring sheet template (completed version in [assessments/](../assessments/))

| # | Doxy.me | Evidence | athenahealth | Evidence | Spruce Health | Evidence |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| … | | | | | | |
| 20 | | | | | | |
| **Total /60** | | | | | | |

## Claude review prompt (see [ai-method.md](../assessments/ai-method.md))

> Here is a vendor security questionnaire and the full text of one vendor's public security materials. For each of the 20 questions, give a score from 0 to 3 using the scale provided, and quote the exact sentence that supports it, with its source. If nothing supports an answer, score 0 and write "no public evidence." Do not infer controls that aren't stated.

Check every row against the source yourself. Log each change as: question #, Claude's score, your score, reason.
