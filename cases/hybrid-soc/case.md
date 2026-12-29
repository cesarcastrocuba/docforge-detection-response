---
title: A hybrid security operations model
summary: The retailer replaces a night service that sent emails nobody read with an MDR provider whose authority is set by asset class, writes and exercises an incident response plan before peak trading, and two years later finds most of its significant incidents itself and contains them at night in about 40 minutes.
source:
  title: Detection and Incident Response Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
  section: "2.6"
---
# A hybrid security operations model

This is the brief the CISO and the security operations manager work from. Facts marked
*(handbook 2.6)* or similar come from the section of the *Detection and Incident Response
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs online ordering, 180 stores and its warehouses as important
business services *(assumed)*. Its board's impact tolerances require online ordering to be
restored within four hours and store sales to continue on offline tills for up to two hours
*(handbook 2.6)*. The detection and response baseline of early 2024 found nine analysts working
business hours, a managed provider watching endpoint alerts at night by email, a median time to
contain significant incidents of four days, and an incident response plan that had never been
exercised *(handbook 1.6)*.

## 2. Business context and drivers

- **Nights covered on paper.** The provider sent 312 overnight notices in a year, 41 rated
  high; the median time to action was about nine hours *(handbook 2.2)*.
- **Found by others.** Only two of eight significant incidents had been found by the retailer
  *(handbook 23.6)*.
- **A deadline.** The provider's contract is due for renewal in five months *(handbook 2.6)*;
  peak trading follows.
- **Regulation.** The retailer is an important entity under NIS2, with GDPR and payment card
  obligations *(handbook 4.6)*.

## 3. The problem

*How can the retailer triage and contain intrusions at any hour, with the authority to act,
without a year of hiring, and prove before peak trading that its incident response plan works?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Act at night | Median time from detection to containment, overnight high-severity alerts | From about nine hours to under one *(handbook 2.5)* |
| Escalate what matters | Escalations confirmed as justified | At least 70 percent *(handbook 2.5)* |
| Find our own incidents | Significant incidents detected internally | Most of them *(assumed)* |
| A plan that works | Time to declare level 1 in a tabletop | Within 30 minutes *(assumed)* |
| Keep the people | Analyst attrition | Below the one third of the past year *(handbook 2.4)* |

## 5. Scope

In scope: the operating model of security operations, the night service, the incident
response plan and its first executive tabletop, one playbook, and the review of the model
before the MDR renewal. Out of scope: telemetry architecture and detection content, which other
cases cover, and site reliability operations beyond the shared severity scale and rota.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Executive committee | Approves the model, the policy and the authority table |
| CISO | Owns the model and the plan |
| Security operations manager | Runs the service, the service review and the rota |
| MDR provider | Triage and containment at night |
| Site reliability engineering | Shares the severity scale and the incident commander rota |
| Head of stores, supply chain director | Business owners of store servers and warehouses |
| General counsel, data protection officer | Retainer engagement and notifications |

## 7. What is asked of the team

1. An **operating model** for 24-hour security operations.
2. An **incident response playbook** for the night path the provider and the on-call share.
3. An **exercise plan** for the first executive tabletop of the incident response plan.
4. A **presentation** of the model's review before the MDR renewal, with the renewal's price and its alternatives.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Operating model | Request 1 |
| Incident response playbook PB-04 | Request 2 |
| Exercise plan | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The retailer chose the hybrid model over in-house shifts, which would have cost about
0.9 million euros a year more and taken over a year to hire, and over a fully managed service,
which would have lost business context. The cost is the seams between the provider and the
internal team, which need design and exercises *(handbook 2.6)*.

## Epilogue: what happened

This section is written after the fact; the brief above is what the team started from. In the
second month of the MDR service an alert at the supplier gateway waited five hours in the old
contract's mailbox; escalation became a paged call *(handbook 2.6)*. The first tabletop took 95 minutes to declare level 1; after the criteria were simplified, the second, two months later, took 20 minutes, and
its identity provider inject showed the out-of-band tenant signed in through the corporate
identity provider *(handbook 4.6)*. Six months after the switch, night containment took about
40 minutes and 78 percent of escalations were justified *(handbook 2.6)*. After two years the
retailer found 9 of 11 significant incidents itself and had validated alerting for 38 of 42
profiled techniques; the old provider had deleted 13 months of logs 30 days after exit that a later investigation needed *(handbook 23.6)*. In the autumn of 2026 two level 1 incidents, told in the
ransomware and click and collect cases, tested the night path: the provider called within minutes
both times, and both times the damage was faster than a call *(assumed)*.

## Provenance

The figures come from Sections 1.6, 2.1 to 2.6, 4.1 to 4.6, 16.5, 20.1 and 23.6 of the
*Detection and Incident Response Handbook* v1.14.0; the rest is listed in `assumptions.yaml`.
