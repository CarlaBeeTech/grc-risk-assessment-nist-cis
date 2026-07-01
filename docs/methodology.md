# Risk Assessment Methodology

## Approach

This assessment follows a standard qualitative risk assessment methodology,
consistent with approaches referenced in NIST SP 800-30 (Guide for Conducting
Risk Assessments) and commonly used in bank IT risk assessments.

Risk is calculated as:

```
Risk Rating = Likelihood × Impact
```

## Likelihood Scale (1–5)

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Unlikely to occur; no known precedent in similar organizations |
| 2 | Unlikely | Could occur but not expected under normal conditions |
| 3 | Possible | Reasonable chance of occurring within 1–2 years |
| 4 | Likely | Expected to occur at some point; known common attack pattern |
| 5 | Almost Certain | Actively occurring or observed in similar orgs regularly |

## Impact Scale (1–5)

| Score | Rating | Description |
|---|---|---|
| 1 | Negligible | Minimal operational or financial impact; no regulatory exposure |
| 2 | Minor | Limited disruption; contained to a single system or team |
| 3 | Moderate | Noticeable business disruption; possible minor regulatory scrutiny |
| 4 | Major | Significant business disruption, financial loss, or customer data exposure |
| 5 | Severe | Existential risk — major breach, regulatory action, reputational/financial collapse risk |

## Risk Rating Bands

| Rating Range | Risk Level | Recommended Response Time |
|---|---|---|
| 1–5 | Low | Monitor; address during routine maintenance cycles |
| 6–12 | Medium | Remediate within 90 days |
| 13–19 | High | Remediate within 30 days |
| 20–25 | Critical | Immediate remediation / executive escalation |

## Control Mapping Approach

For each identified risk, this assessment identifies:

1. The **NIST CSF 2.0 Function and Category** most relevant to mitigating the risk
   (e.g., PR.AA — Identity Management, Authentication, and Access Control)
2. The **CIS Control v8 number and Safeguard** that provides a concrete,
   actionable mitigation (e.g., CIS Control 6 — Access Control Management)

This dual-mapping approach reflects how many financial institutions actually
operate — NIST CSF provides the governance-level structure boards and examiners
expect to see, while CIS Controls provide the specific, implementable technical
safeguards that IT and security teams execute against.

## Limitations

This is a training/portfolio project based on a fictional organization. In a
real engagement, risk scoring would be informed by actual vulnerability scan
data, incident history, threat intelligence, and interviews with control owners
— not assumed values as used here.
