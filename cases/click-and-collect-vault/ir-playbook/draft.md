---
title: "Incident Response Playbook: Destructive Actions in Cloud Accounts"
subtitle: "From a mass deletion alert to a suspended identity, a scoped adversary and a restore from a clean copy"
doc_type: "ir-playbook"
playbook_id: "PB-11"
scenario: "An identity deletes databases, snapshots or backups in bulk, changes backup retention or schedules keys for deletion in the retailer's cloud accounts"
version: "2.0.0"
status: "Approved"
owner: "Incident response lead"
review_date: "2027-05-21"
language: "en"
date: "2026-11-20"
data:
  steps: "data/steps.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Incident response lead"
  reviewers:
    - "MDR provider's service manager"
    - "Cloud platform lead"
    - "Head of infrastructure"
    - "Data protection officer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2025-10-17"
      author: "Incident response lead"
      changes: "First version with the cloud detections: alert, page, manual containment through the containment role"
    - version: "2.0.0"
      date: "2026-11-20"
      author: "Incident response lead"
      changes: "After INC-2026-044: suspension by automation once the on-call commander approves; scoping of everything the identity created before any restore; recovery copies checked at once; the clean-room decision; denied or pending calls against the central backups added as a trigger; queues drained before integrations; monthly drill"
---

# Scope and Trigger {#sec-scope_and_trigger}

Destruction in the cloud is fast and often complete: deletion of backups and snapshots is one of the actions on objectives the retailer's cloud detections look for, and some, such as snapshot sharing, are instant [@cnc-handbook-9-2]. In October an adversary tried the central backups, was blocked, and then deleted click and collect's clusters, replicas and snapshots [@cnc-handbook-15-6] [@cnc-assumptions]. Several of these actions have no legitimate use in production and are blocked by organization policies, such as deleting the central backups' recovery points and, since November, deleting clusters and snapshots outside the pipeline identity [@cnc-assumptions]; for the rest, the retailer detects at high severity and links the most damaging to automated containment [@cnc-handbook-9-2].

The playbook starts when any of these arrives, at any hour:

- the mass deletion detection: database clusters, replicas or snapshots deleted in bulk, or any deletion on a resource tagged as holding an important service's data;
- a denied or pending call against the central backups: a deletion, a retention change waiting for the second administrator, or a lock removal. The detection is new since November (action AI-14 of INC-2026-044) and critical, because in October two such calls came 19 and 13 minutes before the deletion and alerted nobody [@cnc-assumptions];
- a key in the production key service scheduled for deletion outside the pipeline identity;
- a service owner's report that data or snapshots have disappeared.

<!-- standards -->

Ransomware that encrypts with the adversary's own keys starts in the same way in the cloud; when encryption is found, the ransomware playbook takes over at D-10, with this playbook's containment already done.

**Why this playbook changed.** Version 1.0.0 paged the on-call commander, who then contained the identity by hand through the containment role. On Sunday 4 October 2026 that took 28 minutes after a detection that itself came 12 minutes after the deletion; the data was gone before either. Two users the adversary had created 30 minutes earlier stayed usable until responders found them at 08:40 [@cnc-handbook-15-6] [@cnc-assumptions]. Version 2.0.0 makes containment an action the automation takes once the commander approves [@cnc-handbook-15-6], and makes scoping of everything the identity did from the start of its session the first analysis step [@cnc-assumptions].

# Severity and Escalation {#sec-severity_and_escalation}

Severity uses the retailer's single four-level scale [@cnc-handbook-4-3].

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | Data of an important business service deleted or encrypted, a recovery copy changed, or an adversary holding a role that can assign roles in production | CISO and crisis team within the hour; retainer engaged |
| 2 | Adversary activity confirmed in an account, with deletions limited to resources outside important services | CISO within one hour; retainer through counsel |
| 3 | A human identity's bulk deletion contained, explained by an error and with nothing restored | Incident response lead in the morning |
| 4 | Explained by a change the alert did not match | Detection backlog |

: Severity in this playbook {#tbl-severity}

The MDR provider triages a critical alert within 15 minutes and aims at five for this one; when a person is acting, it disables their identity provider account and isolates their laptop at once, actions pre-authorized for employee accounts and laptops at any hour [@cnc-handbook-2-5] [@cnc-handbook-2-6] [@cnc-assumptions]. The automation pages the on-call commander and the secondary together with the approval request for the cloud identity, which the provider may not touch alone. Either can approve, and the first answer closes the request. If neither has acknowledged after five minutes, the page goes to the security operations manager. In the retailer's other playbooks a page waits 15 minutes for an acknowledgement; here that wait would use up the whole 15 minutes allowed from alert to suspension [@cnc-assumptions].

# Roles and Contacts {#sec-roles_and_contacts}

| Role | Who | How to reach |
| :--- | :--- | :--- |
| MDR analyst | The provider's analyst on shift | Retailer's case system; provider's phone line |
| On-call incident commander | From the rota of six | Paging platform |
| Secondary on-call | Same pool; paged with the commander; either approves the suspension; keeps the decision log | Paging platform |
| Cloud responder | On-call engineer with the containment role | Paging platform |
| Head of infrastructure | Owns backups and the recovery plans; runs recovery from the vault | Paging platform |
| Security operations manager | Second escalation; can approve the suspension | Paging platform |
| Vault custodians | Four named engineers, any two approve | Vault's own identity provider |
| Service owner | Named per service in the recovery plan | Phone, from the plan |
| Retainer | Four hours remote | Through counsel |

: Roles and contacts {#tbl-roles}

Responders act through the read-only investigation role and the narrow containment role deployed in every account by the landing zone, and collect evidence into the forensic account [@cnc-handbook-9-5]. The vault is reached only through its own identity provider and two of four custodians [@cnc-sec-21-6].

# Response Steps {#sec-response_steps}

The steps are numbered in the order they start, and the table groups them by phase. D-01 to D-03 are one path of 15 minutes from the alert: five to triage, ten to approve, and the suspension itself is automatic. Scoping (D-04) starts while the suspension waits for approval, and D-06 runs beside it, so that nobody chooses a restore before knowing what the adversary touched and what is left to restore from. Restores wait for D-05. A step with a dash under decision has none: its owner does it and records the evidence.

<!-- playbook-steps -->

<!-- playbook-owners -->

@fig-suspend shows steps D-01 to D-03, the path that has to finish before the adversary's next call.

```diagram
type: sequence
id: fig-suspend
title: "From a mass deletion alert to a suspended identity"
alt: "The cloud organization's mass deletion detection alerts the MDR analyst, who confirms that no pipeline change explains it and asks the automation to propose a suspension. The automation pages the on-call incident commander and the secondary together with the identity, its actions and the accounts. The first of them to answer approves. The automation attaches a deny policy and revokes the identity's sessions in the cloud organization, then tells the analyst, who starts scoping from the start of the session."
participants:
  - {id: cloud, kind: container, label: Cloud organization}
  - {id: mdr, kind: person, label: MDR analyst}
  - {id: soar, kind: container, label: Automation}
  - {id: ic, kind: person, label: Commander or secondary}
messages:
  - {from: cloud, to: mdr, label: Mass deletion alert}
  - {from: mdr, to: soar, label: "No change explains it; propose"}
  - {from: soar, to: ic, label: "Approve suspension? 10 min"}
  - {from: ic, to: soar, label: Approved, kind: reply}
  - {from: soar, to: cloud, label: "Deny policy; revoke sessions"}
  - {from: soar, to: mdr, label: "Suspended; scope from session start", kind: reply}
```

# Decision Points {#sec-decision_points}

**Approve the suspension (D-02).** Approve, unless the identity is the pipeline identity running an approved change. A human identity acting outside the pipeline is not a reason to wait, even a senior engineer's. The person's account and laptop are already contained in D-01.

Automation pauses and pages if it would act on more than 20 identities in an hour, and never acts on break-glass accounts [@cnc-handbook-8-4]. The cloud action waits for a person because suspending a platform identity by mistake can stop a deployment or an on-call fix; a deletion that carries on while the approval waits is the price [@cnc-handbook-13-3]. In October the stolen session looked exactly like a senior engineer at work.

**Contain everything the identity holds (D-03, D-05).** Contain every user, key, role and trust relationship the identity created since its session began, before any restore starts. The deny policy of D-03 takes effect at once whatever credentials the adversary used [@cnc-handbook-9-5], but disabling a user and not the keys it created leaves the door open [@cnc-handbook-15-1], and a role that trusts an external account survives every rotation inside the organization [@cnc-handbook-9-2].

**Where to restore (D-10).** Choose the clean room when the affected accounts cannot be verified within six hours [@cnc-assumptions]. Waiting for the primary accounts keeps one environment but can take days; the clean room restores within hours while responders keep verifying, at the cost of integrations to re-point and a move back to plan [@cnc-handbook-15-4]. Where a service's recovery plan pre-approves the clean room, as the click and collect plan's next version proposes, the head of infrastructure starts it and the crisis team confirms [@cnc-assumptions].

**Which restore point (D-11).** Take data from the latest copy that passes a malware scan and a record-count check, even one from inside the compromise window; take executables and configuration only from the vault's rebuild material. The incident commander records the choice [@cnc-handbook-15-4].

# Communication {#sec-communication}

Inside the retailer, the service owner tells stores and customer service what is suspended and what to do instead, such as serving existing collections from the order service. At level 1 the crisis team, led by the chief operating officer, meets within the hour and keeps the decision log [@cnc-handbook-17-1]; the decision papers prepared for an offline online store and for invoking continuity plans apply [@cnc-handbook-17-2].

Outside, the notification decision is recorded within six hours of declaration. Bulk deletion of customer data is a personal data breach even when nothing was read, because availability was lost [@cnc-gdpr]; the data protection officer decides whether the risk requires notifying the authority, and states the assumption the decision rests on, such as database audit logs showing no reads. Under the retailer's interpretation, an incident that stops online orders for more than two hours is significant, and a borderline NIS2 case gets the early warning within 24 hours rather than a late one [@cnc-handbook-18-2]. The insurer is told as the policy requires before the retainer starts work.

# Evidence Handling {#sec-evidence_handling}

The cloud audit log is the main evidence and is outside the adversary's reach only once exported: the collection scripts copy the organization's and the accounts' logs with hashes to the forensic account in D-09, using the read-only and forensic roles [@cnc-handbook-14-3]. Deleted resources leave only their audit trail, so the export covers the whole session from its first call. The human's device is isolated through EDR and its memory captured before reimaging, because the stolen session came from it [@cnc-handbook-14-3]. Every item enters the evidence register in the case.

# Recovery and Closure {#sec-recovery_and_closure}

Recovery follows the service's recovery plan. Every plan starts with outbound integrations disabled; since October, queues restored with a database are drained and checked against order status before any integration is enabled, and reconciliation includes a dry run that counts the messages each integration would send [@cnc-handbook-15-6] [@cnc-handbook-15-4].

A service runs from the clean room until the retainer's compromise assessment of the organization finds no further persistence; then it moves back in a low-traffic window [@cnc-handbook-15-6]. The incident closes when the level 1 and 2 criteria are met: rebuilt or verified systems, rotated credentials, the root cause fixed, business sign-off, 30 days of heightened monitoring with no adversary activity and hunts after one week and one month [@cnc-handbook-15-5].

# Post-Incident Review {#sec-post_incident_review}

Every level 1 and 2 use gets a facilitated review within five working days of closure, the retailer's rule for every playbook [@cnc-handbook-19-1] [@cnc-assumptions]. Actions go to the owning teams' backlogs with the common label [@cnc-handbook-19-3].

The monthly drill in D-18 keeps the suspension path working: a test identity deletes a test snapshot in a randomly chosen account, the on-call commander approves on the real paging platform, and the time from alert to suspension is recorded. Short, frequent drills catch drift in roles and permissions that a yearly exercise would not [@cnc-handbook-9-5]. The playbook is reviewed after every level 1 or 2 use, after a drill over 15 minutes and at least every six months.
