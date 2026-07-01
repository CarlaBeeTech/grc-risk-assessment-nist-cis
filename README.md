# IT Risk Assessment & Control Mapping — Fictional Financial Services Org

**Author:** Carla Butler (Carla Bee) — CMB Enterprise Group LLC
**Frameworks used:** NIST Cybersecurity Framework (CSF) 2.0, CIS Critical Security Controls v8
**Status:** Portfolio / training project — fictional organization, no real data

## Project Overview

This project simulates a Governance, Risk, and Compliance (GRC) engagement for a
fictional small financial services company, **Northgate Community Bank ("Northgate")**.
It demonstrates the core workflow of an IT/security risk assessment: identifying
assets and threats, evaluating risk, mapping findings to industry-standard control
frameworks, and producing a findings-and-recommendations report a stakeholder could
act on.

This mirrors real GRC Analyst work — the kind involving NIST, CIS, and CRI-aligned
risk assessments, documentation of risks with mitigation strategies, and reporting
on control effectiveness.

## Why This Project

Built as a hands-on portfolio piece while studying for CompTIA Security+ (held),
CySA+, and CGRC/CISA, and preparing to start the Per Scholas Cybersecurity with AI
Tools cohort (August 2026). It's designed to show practical application of the
frameworks most commonly referenced in IT audit and GRC analyst roles, particularly
in banking/financial services environments.

## What's Included

| File | Description |
|---|---|
| `risk_register.xlsx` | Full risk register — identified risks, likelihood/impact scoring, calculated risk rating, and mapped controls |
| `docs/methodology.md` | Explains the risk assessment methodology and scoring model used |
| `docs/control_mapping.md` | Maps each identified risk to specific NIST CSF 2.0 and CIS Controls v8 safeguards |
| `docs/findings_and_recommendations.md` | Executive-style summary report: top risks, recommended remediations, priority order |
| `docs/org_profile.md` | Description of the fictional organization, its assets, and assumed environment |

## How to Reproduce / Extend This Project

1. **Define the organization profile** (`docs/org_profile.md`) — list key assets,
   systems, data types, and business context. This scopes what you're assessing.
2. **Identify risks** — for each asset, brainstorm plausible threats and
   vulnerabilities (use CIS Controls v8 categories as a checklist to make sure you've
   covered access control, asset management, vulnerability management, etc.)
3. **Score each risk** in the risk register using a Likelihood × Impact model
   (see `docs/methodology.md` for the exact scale used here).
4. **Map each risk to controls** — for every identified risk, cite the specific
   NIST CSF 2.0 function/category and CIS Control/Safeguard number that would
   mitigate it. This is the step hiring managers care most about — it shows you
   can translate a business risk into an actionable control.
5. **Write the findings report** — summarize top risks, current control gaps, and
   prioritized recommendations in plain language a non-technical stakeholder
   (e.g., a bank's board or a business owner) could understand and act on.
6. **Push to GitHub** — commit this folder as its own repo. Suggested repo name:
   `grc-risk-assessment-nist-cis`.

## Frameworks Referenced

- **NIST Cybersecurity Framework (CSF) 2.0** — organizes cybersecurity outcomes
  into six functions: Govern, Identify, Protect, Detect, Respond, Recover.
- **CIS Critical Security Controls v8** — 18 prioritized, actionable safeguards
  organizations should implement, grouped into Implementation Groups (IG1–IG3)
  by organizational maturity/resources.

## Disclaimer

Northgate Community Bank is a fictional entity created solely for this training
and portfolio project. No real organization, system, or data is represented.
