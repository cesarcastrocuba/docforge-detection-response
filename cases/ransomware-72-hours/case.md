---
title: Seventy-two hours of a ransomware crisis
summary: Ransomware encrypts the hypervisor cluster behind the northern distribution centre on a Friday night; the retailer keeps a third of its stores supplied by hand, restores from the recovery vault without paying, meets every notification clock, and corrects a public statement that said no customer data was affected.
source:
  title: Detection and Incident Response Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
  section: "17.6"
---
# Seventy-two hours of a ransomware crisis

This is the brief the CISO, the crisis coordinator and the communications lead work from after the
crisis. Facts marked *(handbook 17.6)* or similar come from the section of the *Detection and
Incident Response Handbook* named in brackets; figures marked *(assumed)* are illustrative and
listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group still runs one on-premises data centre while its exit continues, and its
hypervisor management network is isolated from the rest *(handbook 17.6; assumed)*. The cyber
recovery vault has been in service since July 2026; its first full exercise in August did not
prove the 24-hour objective for the minimum viable company *(assumed)*. The operational resilience plan's fix for offline replenishment was due by 30 September, with the ERP order and stock cutover. Until then, replenishment fell back on manual lists *(assumed)*. Crises run under one
structure led by the chief operating officer, with the business continuity manager as crisis
coordinator *(handbook 17.1)*. The board's position is that no ransom is paid unless the crisis
committee, with legal counsel, decides otherwise *(handbook 16.1)*.

## 2. The incident

At 22:50 on Friday 18 September 2026 *(assumed)* EDR precursor alerts fired on a jump server in
the data centre. An adversary had signed in through the legacy remote access service with an IT
contractor's account and used the jump server to reach the hypervisor management network. At
23:30 the cluster hosting the northern distribution centre's warehouse management system, the
label printing service and two file servers was encrypted; at 23:45 the incident commander
isolated the data centre and declared level 1. A ransom note claimed 300 GB of stolen data
*(handbook 17.6)*.

## 3. The problem

*How should the retailer account for a three-day crisis to its regulators, its board and itself,
fix the ransomware playbook where the night exposed it, and learn from a public statement that
had to be corrected?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Meet every clock | Statutory notifications within their deadlines | All *(handbook 18.2)* |
| Restore what feeds the stores | Replenishment back within the minimum viable company objective | 24 hours *(handbook 17.6)* |
| Say only what is known | External statements corrected after publication | None *(handbook 17.3)* |
| Close the path | Legacy remote access shut down; jump server path to hypervisor management removed | Both *(handbook 17.6)* |

## 5. Scope

In scope: the incident report, the review of the hour-10 public statement, the ransomware
playbook and the presentation to the board. Out of scope: the forensic report, held under legal
privilege, and the notifications themselves.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Chief operating officer | Crisis lead |
| CISO | Owns the incident report and the playbook |
| Business continuity manager | Crisis coordinator; contingency picking |
| Communications lead, general counsel | Statements and their review |
| Forensic lead (retainer) | What was taken; now approves statements for accuracy |
| Supply chain director | Northern and southern distribution centres |
| Data protection officer | Notifications to the authority, staff and customers |
| Board | Ransom position; receives the review |

## 7. What is asked of the team

1. An **incident report** for the board, the record and the regulators' questions.
2. A **postmortem** of the public statement that had to be corrected.
3. A revised **ransomware playbook**.
4. A **presentation** to the board.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Incident report INC-2026-039 | Request 1 |
| Postmortem COM-2026-007 | Request 2 |
| Incident response playbook PB-01 | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The crisis team chose contingency picking in the north with support from the southern centre,
and restoration from the vault, over waiting for recovery or paying for decryption. The cost was
a reduced range and heavy manual effort in the north for the thirty-one hours until the warehouse system returned
*(handbook 17.6)*.

## Epilogue: what happened

This section is written after the fact. Response costs were about 0.9 million euros and lost
sales in the northern region about 2.1 million euros. The legacy remote access service was shut
down two months ahead of plan *(handbook 17.6)*. The warehouse system and label printing moved from the
clean room back to the rebuilt cluster on 27 September. The vault's recovery plan records the restores of 19 and 20 September as its first real use. The ERP order and stock cutover of 26–27 September went ahead after the crisis team confirmed it did not depend on the northern cluster *(assumed)*. A week later, on 4 October, with this
incident still open, an adversary deleted the click and collect databases. The retainer found no
link between the two, and the second incident, INC-2026-044, has its own case *(assumed)*.

## Provenance

The figures come from Sections 2.5, 2.6, 4.3, 4.4, 4.5, 7.2, 14.5, 15.1, 15.4, 15.5, 16.1, 17.1, 17.2, 17.3,
17.4, 17.5, 17.6, 18.1, 18.2, 18.3, 18.5, 19.1, 19.2 and 19.3 of the *Detection and Incident
Response Handbook* v1.14.0 and Section 21.6 of the *Security Architecture Handbook* v1.14.0; the
rest is listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Secure software delivery cases*: [19 of 19: an emergency patch that was not running](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/emergency-patch/index.html)
- *Data governance cases*: [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html)
- *Cloud and network architecture cases*: [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html)
