# Executive Summary
> PayGuard has 8 months to pass a QSA audit.
> Seven findings would stop it passing.
> This document tells you what they are and what to do about them.

---

> **Note:** PayGuard Financial Technologies is a fictional company. Its people,
> interviews, bank deadline and business figures are invented for this case study.
> Stripe is a real company; its role as PayGuard's token vault is part of the
> scenario.

## Table of Contents
- [Situation](#situation)
- [What We Found](#what-we-found)
- [What's At Risk](#whats-at-risk)
- [What Needs to Happen](#what-needs-to-happen)
- [The Path to a Report on Compliance](#the-path-to-a-report-on-compliance)
- [Contact](#contact)

---

## Situation

PayGuard processes $2.4B in annual payment volume for 350
mid-market businesses. Because it handles payments for other
businesses, it is a PCI DSS service provider, and it is already above
Visa's Level 1 threshold for service providers (more than 300,000
transactions a year). Level 1 requires an annual Report on Compliance
from a Qualified Security Assessor (QSA). PayGuard has only ever
self-assessed, and its acquiring bank has given it 8 months to pass
a QSA audit.

This assessment evaluated PayGuard's current PCI DSS v4.0.1
compliance posture. The finding: PayGuard is partially compliant.
Tokenization is in place, network segmentation exists, and basic
controls are operational. But seven findings would stop it passing the QSA audit, and one of
them must be commissioned today.

---

## What We Found

**24 findings. 7 are QSA audit blockers.**

| Status | Count | Meaning |
|--------|-------|---------|
| Critical — QSA blockers | 7 | PayGuard cannot pass the audit without resolving these |
| High — audit readiness | 12 | Required before QSA audit begins |
| Moderate — sustained compliance | 5 | Required for ongoing compliance |

**The four most significant findings:**

| Finding | Why it matters |
|---------|---------------|
| Penetration test overdue 12 months | PayGuard cannot pass without current pentest results — must be commissioned immediately |
| CDE logging gaps unresolved 18 months | Open finding from prior SAQ — first thing a QSA will examine |
| Shared service accounts in CDE | Active PCI DSS Requirement 8 violation — no individual accountability, no audit trail |
| Debug logs not audited for PAN capture | PANs may exist in plain text in application logs — silent violation that may already be reportable |

---

## What's At Risk

**Three categories of harm — in order of immediacy:**

**1. Audit failure**
A QSA audit that identifies the penetration test gap, the logging
gap, and the shared account violation will find PayGuard not
compliant. Without a compliant Report on Compliance, PayGuard cannot
demonstrate compliance to enterprise customers — and risks losing
the ability to process card payments through its acquiring bank.

**2. Reportable incident**
If the debug log audit reveals PANs stored in plain text,
PayGuard may have a security incident that must be reported to its
acquiring bank and the card brands, even without a known breach.
That can lead to forensic investigation and fines.

**3. Revenue impact**
PayGuard has lost deals because it has no QSA-validated Report on
Compliance. Every month the audit is delayed is a month
enterprise prospects choose compliant competitors. The cost
of remediation is significantly lower than the cost of
continued lost revenue.

---

## What Needs to Happen

**Seven critical actions — the first one starts today:**

| Priority | Action | Owner | Timeline |
|----------|--------|-------|---------|
| 1 | Commission penetration test — include segmentation validation | CTO | Today |
| 2 | Audit all debug logs for PAN capture | Engineering Lead | This week |
| 3 | Resolve CDE logging gaps — 18-month open finding | Engineering Lead | 30 days |
| 4 | Eliminate shared service accounts — enforce unique IDs + MFA | Engineering Lead | 30 days |
| 5 | Review and document customer dashboard CDE connection | Head of Engineering | 30 days |
| 6 | Enforce MFA on all remaining CDE access points | Engineering Lead | 30 days |
| 7 | Establish an incident response plan — basic version before the log audit | CTO + Legal | 30 days |

*Full remediation roadmap with all 24 findings, owners,
timelines, and PCI DSS requirement mappings in
[remediation-roadmap.md](remediation-roadmap.md).*

---

## The Path to a Report on Compliance

**QSA audit readiness in 6 months — Report on Compliance in 8.**

| Milestone | Timeline |
|-----------|---------|
| Penetration test commissioned | Week 1 |
| Penetration test results received | Week 3–5 |
| Phase 1 complete — 7 QSA blockers resolved | Month 1 |
| Phase 2 complete — 12 high findings resolved | Month 3 |
| Phase 3 complete — 5 moderate findings resolved | Month 6 |
| QSA assessment — document review, interviews and testing | Month 7 |
| Report on Compliance and Attestation of Compliance completed | Month 8 |

**The business case:**
PayGuard's average enterprise contract value in the embedded
payments space ranges from $100K–$500K annually. A compliant Report
on Compliance removes the primary barrier to closing enterprise
deals. A single enterprise contract won as a result covers the
entire cost of the compliance program.

**One additional note:**
The change management bypass behavior documented in this
assessment is a cultural risk that technical controls alone
will not fix. The Head of Engineering and engineering team
should be involved in designing the new change management
process — not just informed of it. Controls designed with
the people who must use them are more durable than controls
handed down for implementation.

*This note reflects the human-centered security methodology
documented in
[risk-assessment-methodology](https://github.com/DaraStaysCurious/risk-assessment-methodology).*

---

## Contact

**Dara Thomas** — GRC Analyst & Consultant | Human-Centered Risk & Compliance

[LinkedIn](https://www.linkedin.com/in/darafthomas/) · dara.thomas.grc@gmail.com · [GitHub Portfolio](https://github.com/DaraStaysCurious)

---

*Part of the [grc-payguard-pcidss](README.md) repository.*
*Return to: [README.md](README.md)*
