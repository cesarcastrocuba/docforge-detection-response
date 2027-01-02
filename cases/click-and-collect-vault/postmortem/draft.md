# Incident Postmortem: Click and collect deleted and restored from the recovery vault

*INC-2026-044, Sunday 4 October 2026 (illustrative)*

2026-11-13
<a id="sec-summary"></a>

# Summary

At 05:40 on Sunday 4 October an adversary using a platform engineer's stolen browser session deleted the click and collect databases, replicas and snapshots in its three production accounts. The retailer suspended the service at 06:30, rebuilt it in the recovery vault's clean room from the 02:00 copy and reopened it nationally at 19:30, 13 hours 50 minutes after the deletion. No data was lost permanently [1]. Dates, the incident number and times the handbook does not give are illustrative [2].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 12m |
| Time to mitigate | Detected → Mitigated | 13h 38m |
| Time to resolve | Mitigated → Resolved | 31d 21h 30m |
| Total duration | Started → Resolved | 32d 11h 20m |
| Impact duration | Started → Mitigated | 13h 50m |

The time to mitigate is the outage customers saw. The time to resolve includes the move back to the primary cloud on 13 October and 30 days of heightened monitoring from 5 October, covering the clean room and, from 13 October, the primary accounts, with hunts after one week and one month: the retailer's closure criteria for level 1 incidents [3] [2].

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review follows the retailer's template for level 1 and level 2 incidents: timeline with decision points, technique-by-technique analysis, performance against service levels and contributing factors in four categories, each with evidence from the case [4]. It names roles and systems, not people [5]. The review was held on 12 November, five working days after closure [2].

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Click and collect unavailable | 13 hours 50 minutes, 05:40 to 19:30 |
| Orders placed between the 02:00 copy and the deletion | About 1,100, all reconstructed and checked against payment records |
| Text messages sent for orders already collected | About 4,000; several hundred calls to customer service |
| Lost click and collect sales | About 0.3 million euros, estimated |
| Response effort | About 90 person-days over three weeks, including the move back, and 30 retainer hours |
| Data lost permanently | None |

The figures are those of the incident record [1]. Home delivery runs on a separate service and kept trading. Sunday collections already booked, about 14,000 [2], were served by staff who looked orders up in the order service, which the adversary had not touched [1].

**Relation to INC-2026-039.** The ransomware incident of 18 September was still open, under heightened monitoring, when this one began. Two level 1 incidents in sixteen days made a link the first question for the retainer, which had worked on both. It found none: the ransomware operators came in with a contractor's reused password through the legacy remote access service, which had been offline since that night; this adversary came in with a session copied from an engineer's laptop on 3 October. The addresses, tools and accounts do not overlap, and the engineer held no role in the remaining data centre. The assessment was repeated before each case closed, and a shared indicator would reopen both [2]. The two incidents did share people. The crisis team met for the second time in a month, and the commander of September's incident was kept off the 4 October rota. The clean room was free because the warehouse system and label printing had moved back to their rebuilt cluster on 27 September [2].

The incident was declared at level 1 because an adversary held a role that could assign roles across the order domain, which threatened online ordering, an important business service, beyond its tolerance [6]. Under the retailer's NIS2 interpretation an incident that stops online orders for more than two hours is significant, and level 1 incidents almost always are [7]; the decision was recorded at 11:40, within six hours of declaration, and the early warning went to the national CSIRT at 15:00, followed by the notification on 6 October and the final report on 5 November [2].

The deletion was a personal data breach, a loss of availability of customer records [8]. The data protection officer did not notify the supervisory authority, on a stated assumption: the database audit logs, streamed to the central log platform and so not deleted with the clusters, show no queries between 04:58 and 05:40 from any identity other than the service's own, the secrets manager's audit log shows no read of the database credentials during the session, and no snapshot was shared or copied out. If customer data from the service appears anywhere, the assessment is reopened [7] [2].

<a id="sec-root_causes"></a>

# Root Causes

No single cause explains the incident [4]. Three conditions in prevention made the deletion possible, four in detection and response let it run and stay unseen longer, and one in recovery made the recovery worse. [Figure 1](#fig-pm-paths) shows the paths the adversary needed and where the defences stood that morning.

<a id="fig-pm-paths"></a>

![Attack tree. To make click and collect unrecoverable the adversary needed three things together. First, privileged access: a stolen console session, with no device binding, and a standing elevated role in the order domain, an exception to just-in-time access. Second, the deletion of the clusters, replicas and in-account snapshots, which a detection saw twelve minutes later. Third, removal of every way back: the central backups, protected by organization policies and the two-administrator rule, which held, and the vault's copy, out of reach in a separate organization, which held.](draft_files/diagram-1.svg)

Figure 1. Attack tree diagram: Make click and collect unrecoverable

<a id="tbl-factors"></a>**Table 3.** Contributing factors

| Category | Contributing factor | Evidence |
| :--- | :--- | :--- |
| Prevention | A cloud console session was not bound to the managed device it was issued to, so a cookie copied by malware worked from a hosting provider's address [9]. After federation the console session is the provider's own, which the identity provider's replay detection never sees again [2] | Audit log: same session, new network owner at 04:58 |
| Prevention | Platform engineers in the order domain kept a standing elevated role, including the right to assign roles, as an exception to just-in-time access [1] [2] | Role inventory of 1 October |
| Prevention | Nothing made the deletion itself fail: the clusters had no deletion protection, no final snapshot was kept, and no organization policy limited cluster and snapshot deletion to the pipeline identity, as it already did for the central backups [10] [2] | Cluster configuration; organization policies |
| Detection | Users created outside the pipeline identity raised medium-severity alerts queued for morning triage, although such creations are rare in production and deserve a page [10] [2] | Alert queue: alerts at 05:06 and 05:14 |
| Detection | No rule watched for blocked calls against the central backups. The policy and the two-administrator rule stopped the denied deletion and the pending retention change, both were logged, and nobody was alerted, although neither call has a legitimate use [2] | Cloud audit log at 05:21; backup service log at 05:27 |
| Detection | The EDR agent recorded the read of the browser's cookie store but no rule raised it to an alert [11] [2] | EDR event of 3 October |
| Response | Scoping started from the deletion, not from the start of the session, so the two users the adversary created stayed live for 2 hours 20 minutes after the identity was contained [2] | Case INC-2026-044 at 08:40 |
| Recovery | The recovery runbook disabled outbound integrations at the start, but restored the notification outbox with the database and did not drain it before the integration was enabled [1] [2] | Messaging provider log at 17:20 |

The 4,000 messages trace back to the runbook, not to the engineer who enabled the integration: the runbook said when to enable it and nothing about what was waiting in its queue.

<a id="sec-trigger"></a>

# Trigger

The trigger was the use of the stolen session at 04:58 to act in the order domain accounts, ending with the deletion at 05:40 [1]. Techniques are listed with what prevented, detected and answered each, with the identifiers of ATT&CK v20 [12].

<a id="tbl-techniques"></a>**Table 4.** Techniques

| Technique | Prevention | Detection | Response |
| :--- | :--- | :--- | :--- |
| T1539 Steal Web Session Cookie | None on the laptop | Low-severity EDR event only | Laptop isolated, memory captured, reimaged |
| T1550.004 Web Session Cookie | Session not bound to device | None | Session revoked at 06:20 |
| T1136.003 Create Account: Cloud Account | Role allowed it | Medium alerts, queued | Users found and blocked at 08:40 |
| T1490 Inhibit System Recovery | Organization policy; two-administrator rule | None: a denied deletion and a pending retention change, logged without an alert | Held by the controls; found in the scoping |
| T1485 Data Destruction | None in the three accounts | Mass deletion detection, 12 minutes | Clean-room recovery |

<a id="sec-resolution"></a>

# Resolution

The MDR analyst disabled the engineer's identity provider account and isolated the laptop under the provider's pre-authorized actions for employee accounts and laptops [13]. The incident commander then had the console session revoked and a deny policy attached to the role, which takes effect whatever credentials the adversary holds [14] [2]. That contained the identity, not everything it had made: a user disabled while the keys it created stay valid is the gap containment playbooks warn against [15]. Scoping from the start of the session found the two users at 08:40. Their keys had not been used; they were disabled and denied. The audit log from 04:58 shows no snapshot sharing, copies, exports, resource policy changes or key grants [2].

At 07:30 the crisis team compared three ways back [1]:

<a id="tbl-options"></a>**Table 5.** Recovery options

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Restore in the primary cloud | Wait until the order domain accounts are verified, then restore from central backups | Verification estimated at two to three days |
| Restore in the clean room | Build the service from vault images and code with the 02:00 copy | About 3 hours 40 minutes of orders to reconcile; a temporary environment |
| Manual operation in stores | Serve collections from order records by hand | Only orders already placed; no new orders |

It chose the clean room while stores served existing collections. Two of the four custodians approved at 07:50, the clean room was ready at 09:55, the database came from the 02:00 copy after a malware scan and a record-count check, and the service from vault images and infrastructure code [1]. The copy had been scanned at ingest; it was scanned again because it was taken after the session was stolen, inside the compromise window. Data from inside the window can be restored once scanned and checked, while executables and configuration came from the vault's trusted rebuild material [16]. The storefront was re-pointed through the edge configuration, integrations were enabled one at a time, and the service opened to internal users, one region and then the country [1].

The service moved back nine days later, after the retainer's compromise assessment found no further persistence [1]. The laptop was reimaged, every session and token it held was revoked, and every secret the role could read was rotated.

<a id="sec-detection"></a>

# Detection

The mass deletion detection worked as designed: it alerted 12 minutes after the deletion, and the role was contained 28 minutes later [1]. Twelve minutes was too late for the data; most of it is the detection's ten-minute evaluation batch [2]. The 42 minutes before the deletion produced two medium-severity alerts that nobody was paged for, and two calls against the central backups that raised no alert at all. The denied call at 05:21 was the clearest sign of destructive intent, 19 minutes before the deletion. Had it paged at once, a suspension within 15 minutes, the limit this review proposes for PB-11, would have ended the session by 05:36 [2]. It would not have stopped the keys of the two users created at 05:06 and 05:14, which PB-11 must close by scoping from the start of the session (steps D-04 and D-05 of its next version). AI-14 makes both calls page. The detection now suspends the acting identity automatically once the on-call commander approves, a human-in-the-loop action because suspending a platform identity by mistake can stop a deployment [17] [1].

<a id="tbl-performance"></a>**Table 6.** Performance against service levels

| Measure | Target | Achieved |
| :--- | :--- | :--- |
| Critical alert triaged and confirmed | 15 minutes | 8 minutes |
| Escalation by phone after confirmation | 30 minutes | At once |
| Page acknowledged | 15 minutes | 4 minutes |
| Pre-authorized containment of the employee account and laptop | One hour | 18 minutes |
| Role contained after the alert | None set in PB-11 1.0.0 | 28 minutes |
| Crisis team convened after declaration | Within the hour | 30 minutes |
| Notification decision recorded after declaration | 6 hours | 5 hours 20 minutes |

The service levels are the hybrid service's and the crisis structure's [18] [19]; the acknowledgement and notification targets come from the retailer's playbooks, and the times are those of the paging and case records [2]. Every target was met; none of them covered the minutes that mattered, which is why PB-11 2.0.0 adds one for containment.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 7.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| AI-01 · Disable the two users the adversary created; revoke every session and token the laptop held, including browser sessions to all services and command-line and repository tokens; rotate every secret the role could read; verified by a search for use of any old credential | P0 · Mitigate |
| AI-02 · Replace standing elevated roles in production accounts with just-in-time elevation for all platform engineers; role assignment only through the pipeline identity; verified by a report with no standing elevated role | P0 · Prevent |
| AI-03 · Bind cloud console sessions to managed devices; verified by replaying a session cookie from an unmanaged device in a test account | P0 · Prevent |
| AI-04 · Extend the mass deletion detection to suspend the acting identity automatically after the on-call incident commander approves; verified by a replay in a test account | P0 · Detect |
| AI-06 · Change the recovery runbook: drain restored queues and check them against order status before any outbound integration is enabled; verified in the next rehearsal with integrations | P0 · Prevent |
| AI-12 · Turn on deletion protection for the click and collect clusters, keep a final snapshot on deletion, and deny cluster and snapshot deletion outside the pipeline identity by organization policy; verified by a denied deletion from an elevated human role in a test account | P0 · Prevent |
| AI-14 · Raise a critical alert, as the event arrives, on any denied or pending call against the central backups, and page the on-call through PB-11; verified by replaying the calls of 05:21 and 05:27 in a test account | P0 · Detect |
| AI-05 · Raise users and access keys created outside the pipeline identity to high severity with a page; verified by replaying the incident's two creations | P1 · Detect |
| AI-07 · Add a dry run to reconciliation that counts the messages each integration would send, with a threshold the service owner signs; verified by a replay of the 4 October outbox in the lab | P1 · Prevent |
| AI-08 · Raise an alert when a process other than the browser reads browser cookie stores on engineering laptops; verified with the infostealer's sample in the lab | P1 · Detect |
| AI-09 · Pre-approve the clean-room option for click and collect when the primary accounts cannot be verified within six hours, in the recovery plan and the crisis team's decision papers; verified in the crisis team's next exercise | P1 · Process |
| AI-10 · Rehearse the click and collect restore with its integrations in the clean room every quarter; verified by the first rehearsal's report against the plan's targets | P1 · Process |
| AI-11 · Pull the storefront order event stream into the vault every five minutes and keep it 35 days, as long as the copies, so reconciliation never reads production; verified by a rebuild of one day's orders from the export and payment records | P1 · Mitigate |
| AI-13 · Cut the mass deletion detection's latency by evaluating audit events as they stream instead of in ten-minute batches; verified by the monthly drill's alert time under two minutes | P1 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 8.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| AI-01 | Cloud platform team | 2026-10-05 | Done | SEC-2210 |
| AI-02 | Cloud platform team | 2026-11-15 | Done | CPT-1184 |
| AI-03 | Identity team | 2026-10-23 | Done | IAM-933 |
| AI-04 | Detection engineering | 2026-10-30 | Done | DET-0131 |
| AI-06 | Head of infrastructure | 2026-10-16 | Done | INF-702 |
| AI-12 | Cloud platform team | 2026-11-06 | Done | CPT-1190 |
| AI-14 | Detection engineering | 2026-11-06 | Done | DET-0133 |
| AI-05 | Detection engineering | 2026-10-09 | Done | DET-0132 |
| AI-07 | Click and collect team | 2026-10-30 | Done | CNC-388 |
| AI-08 | Detection engineering | 2026-12-18 | Open | DET-0141 |
| AI-09 | Business continuity manager | 2026-11-27 | Open | BCM-77 |
| AI-10 | Head of infrastructure | 2027-01-29 | Open | INF-715 |
| AI-11 | Digital platform team | 2027-01-15 | Open | DPT-541 |
| AI-13 | Detection engineering | 2026-12-11 | Open | DET-0131 |

Actions live in the owning teams' backlogs with the common label, and level 1 actions overdue by a month go to the executive committee [20]. Each action names how it is verified; an action that is done but not yet verified stays on the weekly report until its test passes [20].

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The controls on the central backups held: an organization policy denied the deletion and the retention change waited for a second administrator who never came.
- The vault turned a recovery estimated in days into one of hours; the clean room's two-hour build matched its design [16].
- Integrations were enabled one at a time, so the wrong messages came from one integration and stopped within 25 minutes, before any customer could order [1].
- Reconciliation from the event stream and payment records recovered every order in the gap.
- The forensic lead checked the storefront notice and the apology against the fact sheet before they went out, the rule proposed after September's incorrect statement; neither had to be corrected [2].

<a id="sec-went_wrong"></a>

## What went wrong

- Two warnings in the 42 minutes before the deletion waited in a queue.
- The clearest warning, an attempt on the central backups 19 minutes before the deletion, was blocked and logged but alerted nobody.
- The two users the adversary created stayed usable for 2 hours 20 minutes after the identity was contained.
- Reconciliation read the production event stream from the clean room through a temporary route, a dependency on the environment the plan treats as untrusted [2].
- The decision between the three options took 90 minutes between declaration and the custodians' approval, because the plan had no pre-approved answer.
- The restored outbox sent about 4,000 wrong messages, and customers came to stores for orders they already had [1].

<a id="sec-got_lucky"></a>

## Where we got lucky

- The adversary deleted rather than encrypted with its own keys, and did not reach the order service that stores used for lookups.
- Click and collect had joined the vault's scope three weeks before; a month earlier the only way back was the two to three days of verification [2].
- The clean room and its custodians were free. Eight days earlier the northern warehouse system was still running there, and a second service would have competed for the same people [2].
- The keys of the two users were not used; a role trusting an external account would have survived every rotation [10].

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 9.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -10:10 2026-10-03 19:30+02:00 | Information-stealing malware is installed on a platform engineer's managed laptop with a trojanised command-line utility; EDR records the read of the browser's cookie store as a low-severity event that no rule raises to an alert | Retainer's forensic report |
| -0:42 04:58+02:00 | The adversary uses the engineer's stolen cloud console session from a hosting provider's address; the session carries a standing elevated role in the order domain accounts that includes the right to assign roles | Cloud audit log |
| -0:34 05:06+02:00 | The adversary creates a user with an access key in another order domain account; a medium-severity rule queues an alert for morning triage | Cloud audit log; alert queue |
| -0:26 05:14+02:00 | The adversary creates a second user with an access key in a further order domain account; a second medium-severity alert is queued | Cloud audit log; alert queue |
| -0:19 05:21+02:00 | An attempt to delete recovery points in the central backups is denied by an organization policy; the denied call raises no alert | Cloud audit log |
| -0:13 05:27+02:00 | An attempt to shorten the central backups' retention waits for a second administrator and is never approved; it raises no alert | Backup service log |
| +0:00 05:40+02:00 | The database clusters, replicas and in-account snapshots of click and collect are deleted in its three production accounts | Cloud audit log |
| +0:12 05:52+02:00 | The mass deletion detection alerts | Alert |
| +0:20 06:00+02:00 | The MDR analyst confirms the alert and pages the on-call incident commander, who acknowledges at 06:04 | Paging platform |
| +0:30 06:10+02:00 | The MDR analyst disables the engineer's identity provider account and isolates the laptop through EDR under its pre-authorized actions | MDR action log |
| +0:40 06:20+02:00 | The console session is revoked and a deny policy is attached to the role; the incident is declared at level 1 | Case INC-2026-044 |
| +0:50 06:30+02:00 | Click and collect is suspended on the storefront; home delivery continues on its own service | Storefront change log |
| +1:10 06:50+02:00 | The crisis team convenes under the chief operating officer | Crisis decision log |
| +1:30 07:10+02:00 | The forensic lead captures the laptop's memory through EDR and starts the export of the organization's audit logs to the forensic account | Evidence register |
| +1:50 07:30+02:00 | The crisis team compares a restore in the primary cloud, a restore in the vault's clean room and manual operation in stores, and chooses the clean room | Crisis decision log |
| +2:10 07:50+02:00 | Two of the four vault custodians approve access; the clean room build starts; stores serve the day's existing collections by looking orders up in the order service | Vault approval record |
| +3:00 08:40+02:00 | Scoping from the start of the session finds the two users the adversary created; their keys had not been used; responders disable the keys and attach deny policies | Case INC-2026-044 |
| +4:15 09:55+02:00 | The clean room is built | Vault deployment log |
| +6:00 11:40+02:00 | The notification decision is recorded: a significant incident under the retailer's NIS2 interpretation because online orders stopped for more than two hours; no GDPR notification, with the assumption and its revision trigger | Notification register |
| +6:55 12:35+02:00 | The database is restored from the 02:00 copy after a malware scan and a record-count check against the previous days | Recovery runbook record |
| +7:50 13:30+02:00 | The service is deployed in the clean room from vault images and infrastructure code | Vault deployment log |
| +9:20 15:00+02:00 | The NIS2 early warning is sent to the national CSIRT | Notification register |
| +10:40 16:20+02:00 | About 1,100 orders placed between 02:00 and the deletion are reconstructed from the storefront's order event stream and checked against payment provider records | Reconciliation report |
| +11:20 17:00+02:00 | Internal users test the service in the clean room | Test record |
| +11:30 17:10+02:00 | The store picking feed is enabled | Recovery runbook record |
| +11:40 17:20+02:00 | The notification integration is enabled; the restored service sends "your order is ready"" text messages for about 4 | 000 orders already collected" |
| +12:05 17:45+02:00 | The notification integration is disabled; the outbox is drained by hand and checked against order status | Recovery runbook record |
| +12:35 18:15+02:00 | Payment capture is enabled; notifications are re-enabled from the drained outbox | Recovery runbook record |
| +12:50 18:30+02:00 | Click and collect opens in one store region; an apology message goes to the customers who received the wrong text | Storefront change log |
| +13:50 19:30+02:00 | Click and collect reopens nationally from the clean room | Storefront change log |
| +58:20 2026-10-06 16:00+02:00 | The NIS2 notification is sent, with the initial assessment and the restored state | Notification register |
| +172:20 2026-10-11 10:00+02:00 | The one-week hunt across the order domain and the organization finds no further adversary activity | Hunt report |
| +204:20 2026-10-12 18:00+02:00 | The retainer's compromise assessment of the organization finds no further persistence | Retainer's report |
| +233:20 2026-10-13 23:00+02:00 | Click and collect moves back to the primary cloud in a low-traffic window | Change record |
| +749:20 2026-11-04 11:00+02:00 | The one-month hunt finds no adversary activity | Hunt report |
| +774:20 2026-11-05 12:00+02:00 | The NIS2 final report is sent with the root cause and the measures | Notification register |
| +779:20 2026-11-05 17:00+02:00 | The incident commander closes the incident: 30 days of heightened monitoring since 5 October, covering the clean room and, from 13 October, the primary accounts, with no adversary activity; business sign-off | Case INC-2026-044 |

<a id="sec-supporting_information"></a>

# Supporting Information

- Case INC-2026-044 with the decision log, the evidence register and the crisis decision log.
- The retainer's forensic report on the laptop and the compromise assessment, held under legal privilege; this summary is the open part of the two-part format [5].
- Cloud audit logs of the three accounts and the organization, exported with hashes to the forensic account by the collection scripts [21].
- The recovery runbook record, the reconciliation report and the notification register.
- Actions AI-04, AI-06, AI-07, AI-09, AI-11 and AI-14 change playbook PB-11 and the click and collect cyber recovery plan; their next versions carry them.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.6: Worked Example — Restoring Click and Collect from the Recovery Vault*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
2. DocForge detection and incident response examples (2026). *Click and collect recovery case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/click-and-collect-vault/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.5: Verifying Recovery*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.2: Causes and Contributing Factors*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.1: Blameless Reviews for Security Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.3: Severity and Classification*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.2: Assessing Significance and Materiality*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
8. European Parliament and Council of the European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 4(12) and 33*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 8.3: Session and Token Abuse*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch08-identity-threat-detection.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 9.2: Detecting Cloud Attack Paths*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch09-cloud-saas-detection.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 7.2: Behavioural Detections*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch07-endpoint-workload-detection.qmd
12. The MITRE Corporation (2026). *MITRE ATT&CK Enterprise matrix*. https://attack.mitre.org/
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.6: Worked Example — Choosing a Hybrid SOC*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 9.5: Response Permissions Across Clouds*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch09-cloud-saas-detection.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.1: Containment Strategies*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.4: Restoring Services Safely*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 13.3: Human-in-the-Loop and Safety*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch13-automation-orchestration.qmd
18. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.5: Governance and Service Levels*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
19. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.1: Crisis Structures*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
20. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.3: Tracking Improvements*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
21. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 14.3: Endpoint, Memory and Cloud Forensics*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch14-digital-forensics.qmd
