# Incident Response Playbook: Destructive Actions in Cloud Accounts

*From a mass deletion alert to a suspended identity, a scoped adversary and a restore from a clean copy*

2026-11-20
<a id="sec-scope_and_trigger"></a>

# Scope and Trigger

Destruction in the cloud is fast and often complete: deletion of backups and snapshots is one of the actions on objectives the retailer's cloud detections look for, and some, such as snapshot sharing, are instant [1]. In October an adversary tried the central backups, was blocked, and then deleted click and collect's clusters, replicas and snapshots [2] [3]. Several of these actions have no legitimate use in production and are blocked by organization policies, such as deleting the central backups' recovery points and, since November, deleting clusters and snapshots outside the pipeline identity [3]; for the rest, the retailer detects at high severity and links the most damaging to automated containment [1].

The playbook starts when any of these arrives, at any hour:

- the mass deletion detection: database clusters, replicas or snapshots deleted in bulk, or any deletion on a resource tagged as holding an important service's data;
- a denied or pending call against the central backups: a deletion, a retention change waiting for the second administrator, or a lock removal. The detection is new since November (action AI-14 of INC-2026-044) and critical, because in October two such calls came 19 and 13 minutes before the deletion and alerted nobody [3];
- a key in the production key service scheduled for deletion outside the pipeline identity;
- a service owner's report that data or snapshots have disappeared.

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and ISO/IEC 27035-2:2023. It is aligned with their structure and vocabulary; it is not a certification of conformance.

Ransomware that encrypts with the adversary's own keys starts in the same way in the cloud; when encryption is found, the ransomware playbook takes over at D-10, with this playbook's containment already done.

**Why this playbook changed.** Version 1.0.0 paged the on-call commander, who then contained the identity by hand through the containment role. On Sunday 4 October 2026 that took 28 minutes after a detection that itself came 12 minutes after the deletion; the data was gone before either. Two users the adversary had created 30 minutes earlier stayed usable until responders found them at 08:40 [2] [3]. Version 2.0.0 makes containment an action the automation takes once the commander approves [2], and makes scoping of everything the identity did from the start of its session the first analysis step [3].

<a id="sec-severity_and_escalation"></a>

# Severity and Escalation

Severity uses the retailer's single four-level scale [4].

<a id="tbl-severity"></a>**Table 1.** Severity in this playbook

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | Data of an important business service deleted or encrypted, a recovery copy changed, or an adversary holding a role that can assign roles in production | CISO and crisis team within the hour; retainer engaged |
| 2 | Adversary activity confirmed in an account, with deletions limited to resources outside important services | CISO within one hour; retainer through counsel |
| 3 | A human identity's bulk deletion contained, explained by an error and with nothing restored | Incident response lead in the morning |
| 4 | Explained by a change the alert did not match | Detection backlog |

The MDR provider triages a critical alert within 15 minutes and aims at five for this one; when a person is acting, it disables their identity provider account and isolates their laptop at once, actions pre-authorized for employee accounts and laptops at any hour [5] [6] [3]. The automation pages the on-call commander and the secondary together with the approval request for the cloud identity, which the provider may not touch alone. Either can approve, and the first answer closes the request. If neither has acknowledged after five minutes, the page goes to the security operations manager. In the retailer's other playbooks a page waits 15 minutes for an acknowledgement; here that wait would use up the whole 15 minutes allowed from alert to suspension [3].

<a id="sec-roles_and_contacts"></a>

# Roles and Contacts

<a id="tbl-roles"></a>**Table 2.** Roles and contacts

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

Responders act through the read-only investigation role and the narrow containment role deployed in every account by the landing zone, and collect evidence into the forensic account [7]. The vault is reached only through its own identity provider and two of four custodians [8].

<a id="sec-response_steps"></a>

# Response Steps

The steps are numbered in the order they start, and the table groups them by phase. D-01 to D-03 are one path of 15 minutes from the alert: five to triage, ten to approve, and the suspension itself is automatic. Scoping (D-04) starts while the suspension waits for approval, and D-06 runs beside it, so that nobody chooses a restore before knowing what the adversary touched and what is left to restore from. Restores wait for D-05. A step with a dash under decision has none: its owner does it and records the evidence.

<a id="tbl-playbook-steps"></a>**Table 3.** Response steps by phase

| Phase | ID | Action | Owner | Decision | Evidence | Target time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Detect | D-01 | Triage the alert: deletion of database clusters, replicas or snapshots in bulk or on a resource tagged important; any call against the central backups, their retention or locks, also a denied or pending one; or a key scheduled for deletion. If the acting identity is a person, disable their identity provider account and isolate their laptop through EDR at once | MDR analyst | Explained by a pipeline deployment under an open change: close with the change number. Anything else, including a human identity acting outside the pipeline: go on | Alert, the acting identity's last hour of audit log and the EDR action in the case | 5 min |
| Analyse | D-04 | List every call the identity made from the start of its session across the organization: users, access keys, roles, trust and resource policies, key grants, functions, scheduled tasks, snapshot sharing, copies and exports, and deletions; then the calls of every identity it created | Incident responder | Any creation, trust or policy change: D-05 before anything else. Any sharing, copy or export: data exposure, and the data protection officer is told at once | Query and result exported to the case | 45 min |
| Analyse | D-06 | Check what is left to restore from: central backups and their locks, the vault's last clean copy of each affected dataset, escrowed keys; record every attempt the adversary made on them | Head of infrastructure | A recovery copy changed or gone: level 1 and the crisis team at once | Backup and vault status report | 60 min |
| Analyse | D-09 | Export the audit logs of the organization and the affected accounts with hashes to the forensic account; capture the memory of the human's device through EDR | Forensic lead | — | Evidence register entries with hashes | 4 hours |
| Contain | D-02 | Approve or refuse the suspension of the acting cloud identity that the automation proposes on the paging platform: the identity, its actions so far and the accounts | On-call incident commander | Approve unless the identity is the pipeline identity running an approved change. Commander and secondary are paged together and either approves. Neither acknowledges in 5 minutes: the platform pages the security operations manager, who can approve | Approval and its time in the case | 10 min from the page |
| Contain | D-03 | Attach the deny policy to the identity, revoke its role sessions issued before now, disable the human's accounts at the identity provider and revoke their refresh tokens | Automation | One identity per approval; break-glass accounts and more than 20 identities in an hour pause and page | Automation log | 15 min from the alert |
| Contain | D-05 | Disable every key and user the identity created, attach deny policies to them and remove trust relationships to accounts outside the inventory | Cloud responder | — | Before and after configuration of each object | 60 min |
| Contain | D-08 | Suspend the customer functions that depend on deleted data, with a message to customers; taking the whole online store offline needs the chief digital officer | Service owner | — | Storefront change record | 30 min from D-07 |
| Eradicate | D-12 | Reimage the human's device; revoke every session and token it held, including browser sessions to all services and command-line and repository tokens; rotate every secret the role could read; review every role assignment made in the affected domain since the session began | Cloud platform team | — | Rotation and review record | 48 hours |
| Eradicate | D-13 | Hunt across the organization for the incident's techniques by any identity: users and keys created outside the pipeline, trust changes, new functions and schedules | Threat hunting | A hit outside the known scope: back to D-04 for that identity | Hunt report | 72 hours |
| Recover | D-10 | Decide where to restore: in the primary accounts once verified, or in the vault's clean room | Crisis team | Accounts cannot be verified within six hours: clean room. Services whose recovery plan pre-approves the clean room start it without waiting | Crisis decision log | 2 hours from D-07 |
| Recover | D-11 | Run the service's cyber recovery plan, with outbound integrations disabled until queues are drained and data reconciled | Head of infrastructure | — | Recovery runbook record | Per the plan |
| Recover | D-15 | Commission the retainer's compromise assessment of the organization before a service moves back from the clean room | Incident response lead | No move back until it reports no further persistence | Retainer's report | Before the move back |
| Recover | D-16 | Run heightened monitoring for 30 days on the domain's identities with tripwires on rotated keys; hunt again after one week and one month | Detection engineering | Activity found: reopen at D-04 | Monitoring plan and hunt reports | 30 days |
| Communicate | D-07 | Set the level, inform the CISO and, at level 1, convene the crisis team within the hour | On-call incident commander | — | Declaration in the case | 30 min from D-03 |
| Communicate | D-14 | Record the notification decision with the data protection officer and legal: NIS2 early warning, GDPR, contracts, insurer | On-call incident commander | Borderline NIS2 significance: send the early warning | Notification register | 6 hours from declaration |
| Learn | D-17 | Hold the facilitated review and publish the open summary with actions | Incident response lead | — | Postmortem | Within five working days of closure |
| Learn | D-18 | Drill the suspension monthly: a test identity deletes a test snapshot in a randomly chosen account and the on-call approves | Detection engineering | Drill over 15 minutes: action in the detection backlog | Drill record | Monthly |

<a id="tbl-playbook-owners"></a>**Table 4.** Steps by owner

| Owner | Steps | IDs | Phases |
| :--- | ---: | :--- | :--- |
| MDR analyst | 1 | D-01 | Detect |
| On-call incident commander | 3 | D-02, D-07, D-14 | Contain, Communicate |
| Automation | 1 | D-03 | Contain |
| Incident responder | 1 | D-04 | Analyse |
| Cloud responder | 1 | D-05 | Contain |
| Head of infrastructure | 2 | D-06, D-11 | Analyse, Recover |
| Service owner | 1 | D-08 | Contain |
| Forensic lead | 1 | D-09 | Analyse |
| Crisis team | 1 | D-10 | Recover |
| Cloud platform team | 1 | D-12 | Eradicate |
| Threat hunting | 1 | D-13 | Eradicate |
| Incident response lead | 2 | D-15, D-17 | Recover, Learn |
| Detection engineering | 2 | D-16, D-18 | Recover, Learn |

[Figure 1](#fig-suspend) shows steps D-01 to D-03, the path that has to finish before the adversary's next call.

<a id="fig-suspend"></a>

![The cloud organization's mass deletion detection alerts the MDR analyst, who confirms that no pipeline change explains it and asks the automation to propose a suspension. The automation pages the on-call incident commander and the secondary together with the identity, its actions and the accounts. The first of them to answer approves. The automation attaches a deny policy and revokes the identity's sessions in the cloud organization, then tells the analyst, who starts scoping from the start of the session.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: From a mass deletion alert to a suspended identity

<a id="sec-decision_points"></a>

# Decision Points

**Approve the suspension (D-02).** Approve, unless the identity is the pipeline identity running an approved change. A human identity acting outside the pipeline is not a reason to wait, even a senior engineer's. The person's account and laptop are already contained in D-01.

Automation pauses and pages if it would act on more than 20 identities in an hour, and never acts on break-glass accounts [9]. The cloud action waits for a person because suspending a platform identity by mistake can stop a deployment or an on-call fix; a deletion that carries on while the approval waits is the price [10]. In October the stolen session looked exactly like a senior engineer at work.

**Contain everything the identity holds (D-03, D-05).** Contain every user, key, role and trust relationship the identity created since its session began, before any restore starts. The deny policy of D-03 takes effect at once whatever credentials the adversary used [7], but disabling a user and not the keys it created leaves the door open [11], and a role that trusts an external account survives every rotation inside the organization [1].

**Where to restore (D-10).** Choose the clean room when the affected accounts cannot be verified within six hours [3]. Waiting for the primary accounts keeps one environment but can take days; the clean room restores within hours while responders keep verifying, at the cost of integrations to re-point and a move back to plan [12]. Where a service's recovery plan pre-approves the clean room, as the click and collect plan's next version proposes, the head of infrastructure starts it and the crisis team confirms [3].

**Which restore point (D-11).** Take data from the latest copy that passes a malware scan and a record-count check, even one from inside the compromise window; take executables and configuration only from the vault's rebuild material. The incident commander records the choice [12].

<a id="sec-communication"></a>

# Communication

Inside the retailer, the service owner tells stores and customer service what is suspended and what to do instead, such as serving existing collections from the order service. At level 1 the crisis team, led by the chief operating officer, meets within the hour and keeps the decision log [13]; the decision papers prepared for an offline online store and for invoking continuity plans apply [14].

Outside, the notification decision is recorded within six hours of declaration. Bulk deletion of customer data is a personal data breach even when nothing was read, because availability was lost [15]; the data protection officer decides whether the risk requires notifying the authority, and states the assumption the decision rests on, such as database audit logs showing no reads. Under the retailer's interpretation, an incident that stops online orders for more than two hours is significant, and a borderline NIS2 case gets the early warning within 24 hours rather than a late one [16]. The insurer is told as the policy requires before the retainer starts work.

<a id="sec-evidence_handling"></a>

# Evidence Handling

The cloud audit log is the main evidence and is outside the adversary's reach only once exported: the collection scripts copy the organization's and the accounts' logs with hashes to the forensic account in D-09, using the read-only and forensic roles [17]. Deleted resources leave only their audit trail, so the export covers the whole session from its first call. The human's device is isolated through EDR and its memory captured before reimaging, because the stolen session came from it [17]. Every item enters the evidence register in the case.

<a id="sec-recovery_and_closure"></a>

# Recovery and Closure

Recovery follows the service's recovery plan. Every plan starts with outbound integrations disabled; since October, queues restored with a database are drained and checked against order status before any integration is enabled, and reconciliation includes a dry run that counts the messages each integration would send [2] [12].

A service runs from the clean room until the retainer's compromise assessment of the organization finds no further persistence; then it moves back in a low-traffic window [2]. The incident closes when the level 1 and 2 criteria are met: rebuilt or verified systems, rotated credentials, the root cause fixed, business sign-off, 30 days of heightened monitoring with no adversary activity and hunts after one week and one month [18].

<a id="sec-post_incident_review"></a>

# Post-Incident Review

Every level 1 and 2 use gets a facilitated review within five working days of closure, the retailer's rule for every playbook [19] [3]. Actions go to the owning teams' backlogs with the common label [20].

The monthly drill in D-18 keeps the suspension path working: a test identity deletes a test snapshot in a randomly chosen account, the on-call commander approves on the real paging platform, and the time from alert to suspension is recorded. Short, frequent drills catch drift in roles and permissions that a yearly exercise would not [7]. The playbook is reviewed after every level 1 or 2 use, after a drill over 15 minutes and at least every six months.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 9.2: Detecting Cloud Attack Paths*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch09-cloud-saas-detection.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.6: Worked Example — Restoring Click and Collect from the Recovery Vault*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
3. DocForge detection and incident response examples (2026). *Click and collect recovery case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/click-and-collect-vault/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.3: Severity and Classification*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.5: Governance and Service Levels*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.6: Worked Example — Choosing a Hybrid SOC*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 9.5: Response Permissions Across Clouds*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch09-cloud-saas-detection.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: Worked Example — A Cyber Recovery Vault for Important Business Services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 8.4: Automated Identity Response*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch08-identity-threat-detection.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 13.3: Human-in-the-Loop and Safety*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch13-automation-orchestration.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.1: Containment Strategies*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.4: Restoring Services Safely*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.1: Crisis Structures*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.2: Executive Decisions Under Pressure*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
15. European Parliament and Council of the European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 4(12) and 33*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.2: Assessing Significance and Materiality*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 14.3: Endpoint, Memory and Cloud Forensics*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch14-digital-forensics.qmd
18. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.5: Verifying Recovery*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
19. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.1: Blameless Reviews for Security Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
20. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.3: Tracking Improvements*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
