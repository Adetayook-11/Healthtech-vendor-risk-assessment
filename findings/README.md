# Findings Memo: Telehealth Vendor Security Assessment

**To:** CEO (sponsor)
**Cc:** Head of IT / Security · Compliance and Privacy Officer · Procurement
**From:** Adetayo Okeowo, Project Manager
**Date:** December 2, 2026

## Recommendation

**Choose Doxy.me**, and sign only after its contract includes the seven security requirements below. Doxy.me scored highest and showed the most detailed public security program. Its gaps can all be closed through contract terms.

## What we found

We scored three vendors that would handle patient health information (PHI). We used 20 questions based on NIST CSF 2.0 and the HIPAA Security Rule, scored from 0 to 3, using only public materials as of Dec 1. The PM checked every score against its source.

| Vendor | Score /60 | Rating | Summary |
|---|---|---|---|
| **Doxy.me** | **34** | Medium | AES-256 encryption at rest and TLS 1.2+ in transit; penetration tests and a bug bounty; annual risk assessments and HIPAA training; intrusion monitoring; nightly backups; a free BAA for every user. |
| Spruce Health | 21 | Medium | Annual SOC 2 Type II audit and a BAA with a 60-day breach notice, but little technical detail. Its terms say SMS, email, fax and voice messages may not be encrypted. |
| athenahealth | 14 | High (limited evidence) | HITRUST certified, but publishes little else. Customer BAA, encryption at rest, MFA and disaster recovery can't be confirmed from public sources. |

A low score means less public evidence, not proof of weak security. This is a first-pass screen, not a full audit.

## Doxy.me's gaps

- Its latest public SOC 2 Type 2 audit covers Feb 2023 to Feb 2024, so it is out of date (RAID R8).
- Multi-factor authentication (MFA) works only through Google or Facebook sign-in or single sign-on (SSO). It isn't built in or required (R9).
- It commits to no breach notification timeline (R11), and has no process to return or delete data when the contract ends (R10).

## Contract requirements for Doxy.me

1. **Signed Clinic BAA** before any PHI enters the platform.
2. **Current SOC 2 Type 2 report** and a bridge letter before signing, then a new report every year (R8).
3. **Clinic plan with company SSO**, with MFA enforced for every staff account. No personal Google or Facebook sign-in (R9).
4. **Breach notice within 5 business days** of discovery, written into the BAA. HIPAA allows up to 60 days (R11).
5. **Return or destroy all PHI within 30 days** of termination, with a written certificate of destruction (R10).
6. **Subcontractor list** for PHI, with notice before any new subcontractor is added (R21).
7. **Uptime commitment with service credits**, backed by the public status page (Q20).

## Next steps

| Action | Owner | Due |
|---|---|---|
| Approve recommendation | CEO | Dec 3 |
| Request current SOC 2 report and review it | Head of IT / Security | Dec 9 |
| Add requirements 1, 4 and 6 to the BAA | Compliance and Privacy Officer | Dec 9 |
| Negotiate requirements 3, 5 and 7 | Procurement | Dec 11 |

Supporting files: [questionnaire](../questionnaire/), [scored assessment and sources](../assessments/), [RAID log](../charter/raid-log.csv) (R8–R22).
