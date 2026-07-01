# Organization Profile — Northgate Community Bank (Fictional)

## Overview

Northgate Community Bank is a fictional single-branch community bank located in
a mid-sized U.S. metro area. It has approximately 60 employees and serves retail
and small-business banking customers. This profile is used to scope the risk
assessment in this project — it is not a real institution.

## Business Context

- **Industry:** Retail/community banking
- **Employees:** ~60
- **Customers:** ~12,000 retail, ~800 small-business accounts
- **Regulatory environment:** FDIC-insured; subject to GLBA, FFIEC guidance, and
  state banking regulations
- **IT staff:** 3 (1 IT Manager, 2 IT Support/Systems Administrators); no
  dedicated in-house security team — relies on a managed security service
  provider (MSSP) for monitoring

## Key Assets in Scope

| Asset | Description | Data Sensitivity |
|---|---|---|
| Core banking platform | Hosted core banking application (accounts, transactions, loans) | High — customer PII, financial data |
| Online/mobile banking portal | Customer-facing web and mobile banking access | High — customer PII, credentials |
| Active Directory / Identity systems | Employee authentication and access control | High — controls access to everything else |
| Employee endpoints (laptops/desktops) | ~65 managed devices | Medium — may cache sensitive data |
| Email system (Microsoft 365) | Corporate email and collaboration | Medium — contains PII, internal comms |
| Branch network infrastructure | Firewalls, switches, wireless access points | High — perimeter and internal segmentation |
| Backup systems | On-prem + cloud backup of core systems | High — recovery dependency |
| Third-party vendors | Core processor, MSSP, ATM network provider | High — significant third-party risk exposure |

## Assumed Environment Characteristics

- Hybrid on-prem/cloud environment (M365 cloud, on-prem core banking servers)
- Remote/hybrid work enabled for a subset of staff
- Limited internal security headcount — many controls depend on vendor/MSSP
  execution and oversight rather than in-house implementation
- Prior year had no formal, documented risk assessment on file

## Purpose of This Assessment

To identify and prioritize the organization's key information security risks,
map those risks to recognized control frameworks (NIST CSF 2.0, CIS Controls v8),
and produce actionable recommendations appropriate for a resource-constrained
community bank.
