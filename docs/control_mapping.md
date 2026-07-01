# Control Mapping Reference

This document summarizes how each identified risk in `risk_register.xlsx` maps
to NIST Cybersecurity Framework (CSF) 2.0 and CIS Critical Security Controls v8.
It's intended as a quick-reference companion to the full risk register.

## NIST CSF 2.0 Functions Referenced

| Function | Purpose |
|---|---|
| **GV — Govern** | Establishes and monitors cybersecurity risk management strategy, expectations, and policy |
| **ID — Identify** | Understand assets, risks, and the current state of cybersecurity posture |
| **PR — Protect** | Safeguards to manage cybersecurity risk to assets |
| **DE — Detect** | Activities to find cybersecurity events |
| **RS — Respond** | Actions taken when an incident is detected |
| **RC — Recover** | Activities to restore capabilities after an incident |

## Risk-to-Control Crosswalk

| Risk ID | Risk | NIST CSF 2.0 | CIS Control v8 |
|---|---|---|---|
| R-01 | No MFA on admin portal access | PR.AA-03 | 6.5 |
| R-02 | Unpatched core banking server | PR.PS-02 | 7.3 |
| R-03 | Phishing susceptibility | PR.AT-01 | 14.1 |
| R-04 | No vendor risk management program | GV.SC-01 | 15.1 |
| R-05 | No incident response plan | RS.MA-01 | 17.1 |
| R-06 | Weak password policy | PR.AA-01 | 5.2 |
| R-07 | Unencrypted backup media | PR.DS-01 | 11.3 |
| R-08 | Unsegmented guest network | PR.IR-01 | 12.6 |
| R-09 | No access recertification process | PR.AA-05 | 6.1 |
| R-10 | Outdated firewall firmware | PR.PS-02 | 12.1 |
| R-11 | No social engineering training | PR.AT-01 | 14.2 |
| R-12 | Shared admin accounts | PR.AA-01 | 5.4 |

## Coverage by NIST CSF Function

- **Govern (GV):** 1 risk (vendor risk management)
- **Protect (PR):** 10 risks — the large majority, consistent with the fact that
  most foundational security gaps at a resource-constrained organization tend to
  sit in the Protect function (access control, data protection, awareness, patching)
- **Respond (RS):** 1 risk (incident response planning)

This distribution is a useful talking point: it shows Northgate has essentially no
gaps identified yet in Identify, Detect, or Recover — which would be a natural
next phase of assessment work once the Protect-function gaps identified here are
remediated.

## Coverage by CIS Implementation Group (Informational)

Most controls referenced here (5.x, 6.x, 12.x, 14.x) fall within **CIS
Implementation Group 1 (IG1)** — the baseline safeguards CIS considers essential
for every organization, regardless of size or resources. This is intentional:
IG1 controls represent the highest-priority, most foundational fixes for a
resource-constrained organization like Northgate, and would typically be
addressed before more advanced IG2/IG3 safeguards.
