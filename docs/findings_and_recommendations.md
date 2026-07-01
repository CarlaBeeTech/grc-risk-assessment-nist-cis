# Findings & Recommendations Report

**Organization (Fictional):** Northgate Community Bank
**Assessment Type:** IT / Cybersecurity Risk Assessment
**Frameworks Applied:** NIST CSF 2.0, CIS Controls v8
**Prepared by:** Carla Butler (Carla Bee), CMB Enterprise Group LLC

---

## Executive Summary

This assessment identified **12 distinct risks** across Northgate Community
Bank's core banking platform, network infrastructure, identity systems, and
third-party vendor relationships. Of these:

- **3 Critical risks** requiring immediate remediation
- **6 High risks** requiring remediation within 30–60 days
- **3 Medium risks** requiring remediation within 60–90 days
- **0 Low risks**

The majority of findings fall under the NIST CSF **Protect** function,
indicating that Northgate's most urgent gaps are in foundational safeguards —
access control, patch management, and security awareness — rather than in more
advanced detection or response capabilities. This is a common and expected
pattern for a community bank without a dedicated in-house security team, and it
means remediation effort here will produce a high return on risk reduction.

## Top 3 Priority Risks

### 1. No MFA on Online Banking Admin Portal (R-01) — Critical
Administrative access to the online/mobile banking portal is protected only by
a username and password. This is the single highest-leverage fix available:
enabling MFA closes one of the most commonly exploited gaps in financial
services environments at minimal cost.

**Recommendation:** Enforce MFA for all administrative accounts within 30 days.

### 2. No Documented Incident Response Plan (R-05) — Critical
Northgate has no formal, tested plan for responding to a security incident.
Without one, response time and coordination during an actual event will be
significantly degraded, increasing both operational and regulatory exposure.

**Recommendation:** Develop and table-top test a formal incident response plan
within 60 days, with clearly defined roles and an escalation path.

### 3. Unpatched Core Banking Server (R-02) — Critical
The core banking platform — the organization's most sensitive system — is not
on a current patch cycle, leaving it exposed to known, exploitable
vulnerabilities.

**Recommendation:** Establish an automated patch management process with a
monthly review cadence within 30 days.

## Risk Distribution

| Risk Level | Count | % of Total |
|---|---|---|
| Critical | 3 | 25% |
| High | 6 | 50% |
| Medium | 3 | 25% |
| Low | 0 | 0% |

## Thematic Observations

- **Access control is the most common weakness area**, appearing across four
  separate risks (R-01, R-06, R-09, R-12) — MFA gaps, weak password policy, no
  access recertification, and shared admin accounts. A single Identity &
  Access Management initiative could resolve most of these together.
- **Security awareness training is absent entirely**, contributing to two
  separate risks (R-03, R-11). A single quarterly training program addresses
  both.
- **Third-party/vendor risk is unmanaged** (R-04) — notable given how much of
  Northgate's technical operations already depend on external vendors (MSSP,
  core processor). This is a governance-level gap, not just a technical one.

## Recommended Remediation Sequence

1. **Immediate (0–30 days):** R-01 (MFA), R-02 (patching), R-07 (backup
   encryption), R-12 (eliminate shared admin accounts)
2. **Short-term (30–60 days):** R-03 (awareness training), R-05 (incident
   response plan), R-06 (password policy), R-08 (network segmentation), R-09
   (access recertification)
3. **Medium-term (60–90 days):** R-04 (vendor risk program), R-10 (firmware
   updates), R-11 (social engineering training)

## Conclusion

Northgate's risk profile reflects common, addressable gaps for an organization
of its size and resourcing — nothing identified here requires large capital
investment to remediate. Prioritizing the three Critical risks first, followed
by a consolidated Identity & Access Management initiative and a security
awareness program, would meaningfully reduce the organization's overall risk
exposure within one quarter.

*This report and the underlying risk register are part of a self-directed
training project and reference a fictional organization. Methodology and
scoring model are documented in `docs/methodology.md`.*
