---
title: Restoring click and collect from the recovery vault
summary: A stolen browser session deletes the click and collect databases and their snapshots on a Sunday morning; the retailer restores the service in the recovery vault's clean room and reopens it 13 hours 50 minutes later, then learns from 4,000 text messages for orders already collected.
source:
  title: Detection and Incident Response Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
  section: "15.6"
---
# Restoring click and collect from the recovery vault

This is the brief the incident response lead and the head of infrastructure work from after the
incident. Facts marked *(handbook 15.6)* or similar come from the section of the *Detection and
Incident Response Handbook* named in brackets; *(Security Architecture Handbook 21.6)* marks the
vault's own design. Figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group built a cyber recovery vault between October 2025 and July 2026: a
separate cloud organization with its own identity provider, daily copies that production cannot
reach, escrowed keys and a clean room that can be built in about two hours
*(Security Architecture Handbook 21.6; handbook 15.4; assumed)*. The vault exists to restore the
minimum viable company after a destructive attack. Click and collect is not part of the minimum
viable company, but in September 2026 the CISO, who owns the vault, approved it as the first
service outside it whose database, images and infrastructure code are kept in the vault
*(assumed)*. The vault's own recovery plan, in the security architecture cases, added that
exception in its version of 4 December 2026. Security operations works in
the hybrid model, with an MDR provider at night and an on-call incident commander
*(handbook 2.6)*.

## 2. The incident

At 05:40 on Sunday 4 October 2026 *(assumed)* an adversary using a stolen browser session of a
platform engineer deleted the database clusters, replicas and in-account snapshots of click and
collect in its three production accounts. Organization policies and the two-administrator rule had blocked the adversary's earlier attempts to delete the central backups and shorten their retention, but nobody was alerted to them *(assumed)*. A
detection for mass deletion of databases alerted at 05:52, the session and the engineer's
accounts were revoked by 06:20, and the incident was declared at level 1. Click and collect was
suspended at 06:30 and reopened nationally at 19:30 from the vault's clean room, 13 hours
50 minutes after the deletion *(handbook 15.6)*.

It was the second level 1 incident in sixteen days. The ransomware incident INC-2026-039 of
18 September was contained and restored but still open, under heightened monitoring. The retainer
compared the two and found different ways in, different infrastructure and no shared indicators,
so they were run as separate cases *(assumed)*.

## 3. The problem

*How should the retailer learn from an incident it recovered from in under fourteen hours, make
the next destructive action in a cloud account stop sooner, and turn a recovery that worked once
into a plan that works again without the side effects?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Stop it sooner | Time from a mass deletion alert to the acting identity suspended | Within 15 minutes, with the commander's approval *(handbook 15.6; assumed)* |
| Recover faster | Declaration to national reopening from the clean room | 12 hours *(assumed)* |
| No side effects | Customer messages sent from replayed queues after a restore | None *(handbook 15.6)* |
| No standing power | Platform engineers with standing elevated roles in production accounts | None within six weeks *(handbook 15.6)* |

## 5. Scope

In scope: the post-incident review, the playbook for destructive actions in cloud accounts, the
click and collect recovery plan and the presentation to the risk committee. Out of scope: the
vault's own plan for the minimum viable company, which the security architecture cases hold,
and the retainer's compromise assessment.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Incident response lead | Runs the review and owns the playbook |
| CISO | Owns the vault and approved click and collect's place in it |
| Head of infrastructure | Runs recovery from the vault; owns the recovery plan |
| Chief digital officer | Owns click and collect and its tolerance |
| Cloud platform team | Owns the accounts, roles and the move back |
| Customer service, store operations | Took the calls and served collections by hand |
| Data protection officer, general counsel | Notification decisions |
| Risk committee | Receives the review and the plan |

## 7. What is asked of the team

1. A **postmortem** of incident INC-2026-044 for the record and the risk committee.
2. An **incident response playbook** for destructive actions in cloud accounts, with the new
   automatic suspension.
3. A **recovery plan** for click and collect from the vault, rewritten from what the incident
   measured.
4. A **presentation** to the risk committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Postmortem INC-2026-044 | Request 1 |
| Incident response playbook PB-11 | Request 2 |
| Click and collect cyber recovery plan | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The crisis team chose to run click and collect from a temporary environment rather than wait two
to three days for the primary accounts to be verified. The cost was about 3 hours 40 minutes of
orders to reconcile, integrations to re-point and a move back to plan nine days later
*(handbook 15.6)*.

## Epilogue: what happened

This section is written after the fact. The service moved back to the primary cloud nine days
later, after a compromise assessment found no further persistence; no data was lost
permanently. Nothing found before either case closed linked the incident to September's ransomware
*(assumed)*. Lost click and collect sales were estimated at about 0.3 million euros
*(handbook 15.6)*.

## Provenance

The figures come from Sections 2.5, 2.6, 4.3, 7.2, 8.3, 8.4, 9.2, 9.5, 13.3, 14.3, 15.1,
15.4, 15.5, 15.6, 17.1, 17.2, 18.2, 19.1, 19.2 and 19.3 of the *Detection and Incident Response
Handbook* v1.14.0 and Section 21.6 of the *Security Architecture Handbook* v1.14.0; the rest is
listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Data engineering cases*: [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html)
- *Cloud and network architecture cases*: [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html)
- *Infrastructure engineering cases*: [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html)
