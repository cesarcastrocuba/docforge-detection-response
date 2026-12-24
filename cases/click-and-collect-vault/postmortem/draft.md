---
title: "Incident Postmortem: Click and collect deleted and restored from the recovery vault"
subtitle: "INC-2026-044, Sunday 4 October 2026 (illustrative)"
doc_type: postmortem
incident_id: "INC-2026-044"
service: "Click and collect"
severity: sev1
status: final
authors:
  - "Incident response lead"
  - "Head of infrastructure"
  - "Click and collect product owner"
date: "2026-11-13"
started: "2026-10-04T05:40:00+02:00"
detected: "2026-10-04T05:52:00+02:00"
mitigated: "2026-10-04T19:30:00+02:00"
resolved: "2026-11-05T16:00:00+01:00"
language: en
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Incident response lead"
  reviewers:
    - "Chief digital officer"
    - "Cloud platform lead"
    - "Data protection officer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-11-13"
      author: "Incident response lead"
      changes: "Final version after the facilitated review of 12 November 2026"
---

# Summary {#sec-summary}

At 05:40 on Sunday 4 October an adversary using a platform engineer's stolen browser session deleted the click and collect databases, replicas and snapshots in its three production accounts. The retailer suspended the service at 06:30, rebuilt it in the recovery vault's clean room from the 02:00 copy and reopened it nationally at 19:30, 13 hours 50 minutes after the deletion. No data was lost permanently [@cnc-handbook-15-6]. Dates, the incident number and times the handbook does not give are illustrative [@cnc-assumptions].

<!-- postmortem-metrics -->

The time to mitigate is the outage customers saw. The time to resolve includes the move back to the primary cloud on 13 October and 30 days of heightened monitoring from 5 October, covering the clean room and, from 13 October, the primary accounts, with hunts after one week and one month: the retailer's closure criteria for level 1 incidents [@cnc-handbook-15-5] [@cnc-assumptions].

<!-- standards -->

This review follows the retailer's template for level 1 and level 2 incidents: timeline with decision points, technique-by-technique analysis, performance against service levels and contributing factors in four categories, each with evidence from the case [@cnc-handbook-19-2]. It names roles and systems, not people [@cnc-handbook-19-1]. The review was held on 12 November, five working days after closure [@cnc-assumptions].

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Click and collect unavailable | 13 hours 50 minutes, 05:40 to 19:30 |
| Orders placed between the 02:00 copy and the deletion | About 1,100, all reconstructed and checked against payment records |
| Text messages sent for orders already collected | About 4,000; several hundred calls to customer service |
| Lost click and collect sales | About 0.3 million euros, estimated |
| Response effort | About 90 person-days over three weeks, including the move back, and 30 retainer hours |
| Data lost permanently | None |

: Impact {#tbl-impact}

The figures are those of the incident record [@cnc-handbook-15-6]. Home delivery runs on a separate service and kept trading. Sunday collections already booked, about 14,000 [@cnc-assumptions], were served by staff who looked orders up in the order service, which the adversary had not touched [@cnc-handbook-15-6].

**Relation to INC-2026-039.** The ransomware incident of 18 September was still open, under heightened monitoring, when this one began. Two level 1 incidents in sixteen days made a link the first question for the retainer, which had worked on both. It found none: the ransomware operators came in with a contractor's reused password through the legacy remote access service, which had been offline since that night; this adversary came in with a session copied from an engineer's laptop on 3 October. The addresses, tools and accounts do not overlap, and the engineer held no role in the remaining data centre. The assessment was repeated before each case closed, and a shared indicator would reopen both [@cnc-assumptions]. The two incidents did share people. The crisis team met for the second time in a month, and the commander of September's incident was kept off the 4 October rota. The clean room was free because the warehouse system and label printing had moved back to their rebuilt cluster on 27 September [@cnc-assumptions].

The incident was declared at level 1 because an adversary held a role that could assign roles across the order domain, which threatened online ordering, an important business service, beyond its tolerance [@cnc-handbook-4-3]. Under the retailer's NIS2 interpretation an incident that stops online orders for more than two hours is significant, and level 1 incidents almost always are [@cnc-handbook-18-2]; the decision was recorded at 11:40, within six hours of declaration, and the early warning went to the national CSIRT at 15:00, followed by the notification on 6 October and the final report on 5 November [@cnc-assumptions].

The deletion was a personal data breach, a loss of availability of customer records [@cnc-gdpr]. The data protection officer did not notify the supervisory authority, on a stated assumption: the database audit logs, streamed to the central log platform and so not deleted with the clusters, show no queries between 04:58 and 05:40 from any identity other than the service's own, the secrets manager's audit log shows no read of the database credentials during the session, and no snapshot was shared or copied out. If customer data from the service appears anywhere, the assessment is reopened [@cnc-handbook-18-2] [@cnc-assumptions].

# Root Causes {#sec-root_causes}

No single cause explains the incident [@cnc-handbook-19-2]. Three conditions in prevention made the deletion possible, four in detection and response let it run and stay unseen longer, and one in recovery made the recovery worse. @fig-pm-paths shows the paths the adversary needed and where the defences stood that morning.

```diagram
type: attack-tree
id: fig-pm-paths
title: "Make click and collect unrecoverable"
alt: "Attack tree. To make click and collect unrecoverable the adversary needed three things together. First, privileged access: a stolen console session, with no device binding, and a standing elevated role in the order domain, an exception to just-in-time access. Second, the deletion of the clusters, replicas and in-account snapshots, which a detection saw twelve minutes later. Third, removal of every way back: the central backups, protected by organization policies and the two-administrator rule, which held, and the vault's copy, out of reach in a separate organization, which held."
nodes:
  - {id: goal, label: "Make click and collect unrecoverable", gate: and}
  - {id: access, label: "Gain privileged access", parent: goal, gate: and}
  - {id: steal, label: "Steal a console session", parent: access, feasibility: high, mitigations: ["Device binding: absent"]}
  - {id: role, label: "Use a standing elevated role", parent: access, feasibility: high, mitigations: ["Just-in-time: exception"]}
  - {id: delete, label: "Delete clusters and snapshots", parent: goal, feasibility: high, mitigations: ["Detection: 12 min late"]}
  - {id: noway, label: "Remove every way back", parent: goal, gate: and}
  - {id: backups, label: "Delete central backups", parent: noway, feasibility: low, mitigations: ["Org policy; two admins"]}
  - {id: vault, label: "Reach the vault copy", parent: noway, feasibility: low, mitigations: ["Separate org; pull only"]}
```

| Category | Contributing factor | Evidence |
| :--- | :--- | :--- |
| Prevention | A cloud console session was not bound to the managed device it was issued to, so a cookie copied by malware worked from a hosting provider's address [@cnc-handbook-8-3]. After federation the console session is the provider's own, which the identity provider's replay detection never sees again [@cnc-assumptions] | Audit log: same session, new network owner at 04:58 |
| Prevention | Platform engineers in the order domain kept a standing elevated role, including the right to assign roles, as an exception to just-in-time access [@cnc-handbook-15-6] [@cnc-assumptions] | Role inventory of 1 October |
| Prevention | Nothing made the deletion itself fail: the clusters had no deletion protection, no final snapshot was kept, and no organization policy limited cluster and snapshot deletion to the pipeline identity, as it already did for the central backups [@cnc-handbook-9-2] [@cnc-assumptions] | Cluster configuration; organization policies |
| Detection | Users created outside the pipeline identity raised medium-severity alerts queued for morning triage, although such creations are rare in production and deserve a page [@cnc-handbook-9-2] [@cnc-assumptions] | Alert queue: alerts at 05:06 and 05:14 |
| Detection | No rule watched for blocked calls against the central backups. The policy and the two-administrator rule stopped the denied deletion and the pending retention change, both were logged, and nobody was alerted, although neither call has a legitimate use [@cnc-assumptions] | Cloud audit log at 05:21; backup service log at 05:27 |
| Detection | The EDR agent recorded the read of the browser's cookie store but no rule raised it to an alert [@cnc-handbook-7-2] [@cnc-assumptions] | EDR event of 3 October |
| Response | Scoping started from the deletion, not from the start of the session, so the two users the adversary created stayed live for 2 hours 20 minutes after the identity was contained [@cnc-assumptions] | Case INC-2026-044 at 08:40 |
| Recovery | The recovery runbook disabled outbound integrations at the start, but restored the notification outbox with the database and did not drain it before the integration was enabled [@cnc-handbook-15-6] [@cnc-assumptions] | Messaging provider log at 17:20 |

: Contributing factors {#tbl-factors}

The 4,000 messages trace back to the runbook, not to the engineer who enabled the integration: the runbook said when to enable it and nothing about what was waiting in its queue.

# Trigger {#sec-trigger}

The trigger was the use of the stolen session at 04:58 to act in the order domain accounts, ending with the deletion at 05:40 [@cnc-handbook-15-6]. Techniques are listed with what prevented, detected and answered each, with the identifiers of ATT&CK v20 [@cnc-attack].

| Technique | Prevention | Detection | Response |
| :--- | :--- | :--- | :--- |
| T1539 Steal Web Session Cookie | None on the laptop | Low-severity EDR event only | Laptop isolated, memory captured, reimaged |
| T1550.004 Web Session Cookie | Session not bound to device | None | Session revoked at 06:20 |
| T1136.003 Create Account: Cloud Account | Role allowed it | Medium alerts, queued | Users found and blocked at 08:40 |
| T1490 Inhibit System Recovery | Organization policy; two-administrator rule | None: a denied deletion and a pending retention change, logged without an alert | Held by the controls; found in the scoping |
| T1485 Data Destruction | None in the three accounts | Mass deletion detection, 12 minutes | Clean-room recovery |

: Techniques {#tbl-techniques}

# Resolution {#sec-resolution}

The MDR analyst disabled the engineer's identity provider account and isolated the laptop under the provider's pre-authorized actions for employee accounts and laptops [@cnc-handbook-2-6]. The incident commander then had the console session revoked and a deny policy attached to the role, which takes effect whatever credentials the adversary holds [@cnc-handbook-9-5] [@cnc-assumptions]. That contained the identity, not everything it had made: a user disabled while the keys it created stay valid is the gap containment playbooks warn against [@cnc-handbook-15-1]. Scoping from the start of the session found the two users at 08:40. Their keys had not been used; they were disabled and denied. The audit log from 04:58 shows no snapshot sharing, copies, exports, resource policy changes or key grants [@cnc-assumptions].

At 07:30 the crisis team compared three ways back [@cnc-handbook-15-6]:

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Restore in the primary cloud | Wait until the order domain accounts are verified, then restore from central backups | Verification estimated at two to three days |
| Restore in the clean room | Build the service from vault images and code with the 02:00 copy | About 3 hours 40 minutes of orders to reconcile; a temporary environment |
| Manual operation in stores | Serve collections from order records by hand | Only orders already placed; no new orders |

: Recovery options {#tbl-options}

It chose the clean room while stores served existing collections. Two of the four custodians approved at 07:50, the clean room was ready at 09:55, the database came from the 02:00 copy after a malware scan and a record-count check, and the service from vault images and infrastructure code [@cnc-handbook-15-6]. The copy had been scanned at ingest; it was scanned again because it was taken after the session was stolen, inside the compromise window. Data from inside the window can be restored once scanned and checked, while executables and configuration came from the vault's trusted rebuild material [@cnc-handbook-15-4]. The storefront was re-pointed through the edge configuration, integrations were enabled one at a time, and the service opened to internal users, one region and then the country [@cnc-handbook-15-6].

The service moved back nine days later, after the retainer's compromise assessment found no further persistence [@cnc-handbook-15-6]. The laptop was reimaged, every session and token it held was revoked, and every secret the role could read was rotated.

# Detection {#sec-detection}

The mass deletion detection worked as designed: it alerted 12 minutes after the deletion, and the role was contained 28 minutes later [@cnc-handbook-15-6]. Twelve minutes was too late for the data; most of it is the detection's ten-minute evaluation batch [@cnc-assumptions]. The 42 minutes before the deletion produced two medium-severity alerts that nobody was paged for, and two calls against the central backups that raised no alert at all. The denied call at 05:21 was the clearest sign of destructive intent, 19 minutes before the deletion. Had it paged at once, a suspension within 15 minutes, the limit this review proposes for PB-11, would have ended the session by 05:36 [@cnc-assumptions]. It would not have stopped the keys of the two users created at 05:06 and 05:14, which PB-11 must close by scoping from the start of the session (steps D-04 and D-05 of its next version). AI-14 makes both calls page. The detection now suspends the acting identity automatically once the on-call commander approves, a human-in-the-loop action because suspending a platform identity by mistake can stop a deployment [@cnc-handbook-13-3] [@cnc-handbook-15-6].

| Measure | Target | Achieved |
| :--- | :--- | :--- |
| Critical alert triaged and confirmed | 15 minutes | 8 minutes |
| Escalation by phone after confirmation | 30 minutes | At once |
| Page acknowledged | 15 minutes | 4 minutes |
| Pre-authorized containment of the employee account and laptop | One hour | 18 minutes |
| Role contained after the alert | None set in PB-11 1.0.0 | 28 minutes |
| Crisis team convened after declaration | Within the hour | 30 minutes |
| Notification decision recorded after declaration | 6 hours | 5 hours 20 minutes |

: Performance against service levels {#tbl-performance}

The service levels are the hybrid service's and the crisis structure's [@cnc-handbook-2-5] [@cnc-handbook-17-1]; the acknowledgement and notification targets come from the retailer's playbooks, and the times are those of the paging and case records [@cnc-assumptions]. Every target was met; none of them covered the minutes that mattered, which is why PB-11 2.0.0 adds one for containment.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

Actions live in the owning teams' backlogs with the common label, and level 1 actions overdue by a month go to the executive committee [@cnc-handbook-19-3]. Each action names how it is verified; an action that is done but not yet verified stays on the weekly report until its test passes [@cnc-handbook-19-3].

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The controls on the central backups held: an organization policy denied the deletion and the retention change waited for a second administrator who never came.
- The vault turned a recovery estimated in days into one of hours; the clean room's two-hour build matched its design [@cnc-handbook-15-4].
- Integrations were enabled one at a time, so the wrong messages came from one integration and stopped within 25 minutes, before any customer could order [@cnc-handbook-15-6].
- Reconciliation from the event stream and payment records recovered every order in the gap.
- The forensic lead checked the storefront notice and the apology against the fact sheet before they went out, the rule proposed after September's incorrect statement; neither had to be corrected [@cnc-assumptions].

## What went wrong {#sec-went_wrong}

- Two warnings in the 42 minutes before the deletion waited in a queue.
- The clearest warning, an attempt on the central backups 19 minutes before the deletion, was blocked and logged but alerted nobody.
- The two users the adversary created stayed usable for 2 hours 20 minutes after the identity was contained.
- Reconciliation read the production event stream from the clean room through a temporary route, a dependency on the environment the plan treats as untrusted [@cnc-assumptions].
- The decision between the three options took 90 minutes between declaration and the custodians' approval, because the plan had no pre-approved answer.
- The restored outbox sent about 4,000 wrong messages, and customers came to stores for orders they already had [@cnc-handbook-15-6].

## Where we got lucky {#sec-got_lucky}

- The adversary deleted rather than encrypted with its own keys, and did not reach the order service that stores used for lookups.
- Click and collect had joined the vault's scope three weeks before; a month earlier the only way back was the two to three days of verification [@cnc-assumptions].
- The clean room and its custodians were free. Eight days earlier the northern warehouse system was still running there, and a second service would have competed for the same people [@cnc-assumptions].
- The keys of the two users were not used; a role trusting an external account would have survived every rotation [@cnc-handbook-9-2].

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Case INC-2026-044 with the decision log, the evidence register and the crisis decision log.
- The retainer's forensic report on the laptop and the compromise assessment, held under legal privilege; this summary is the open part of the two-part format [@cnc-handbook-19-1].
- Cloud audit logs of the three accounts and the organization, exported with hashes to the forensic account by the collection scripts [@cnc-handbook-14-3].
- The recovery runbook record, the reconciliation report and the notification register.
- Actions AI-04, AI-06, AI-07, AI-09, AI-11 and AI-14 change playbook PB-11 and the click and collect cyber recovery plan; their next versions carry them.
