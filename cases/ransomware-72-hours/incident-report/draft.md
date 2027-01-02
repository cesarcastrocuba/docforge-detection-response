# Security Incident Report: Ransomware in the Remaining Data Centre

*Encryption of the hypervisor cluster behind the northern distribution centre, 18 to 21 September 2026*

2026-10-23
<a id="sec-summary"></a>

# Summary

At 22:50 on Friday 18 September 2026 EDR precursor alerts fired on a jump server in the retailer's remaining on-premises data centre. An adversary had signed in through the legacy remote access service, due for retirement, with an IT contractor's account, and used the jump server, which was allowed to reach the isolated hypervisor management network. At 23:30 the hypervisor cluster hosting the northern distribution centre's warehouse management system, the label printing service and two file servers was encrypted. The incident commander isolated the data centre at 23:45 and declared level 1. A ransom note claimed 300 GB of stolen data [1].

The northern distribution centre, which replenishes about a third of the stores, could not pick orders. The crisis team kept the northern stores supplied with contingency picking for fresh lines and support from the southern centre, restored label printing at hour 20 and the warehouse system at hour 31 from the recovery vault, and confirmed at hour 14, with counsel and the insurer, that no ransom would be paid [1]. Every statutory notification met its deadline. A public statement at hour 10 said that no customer data had been affected; at hour 50 forensics found an export of about 18,000 loyalty customers' names and email addresses in the stolen files, and the statement was corrected [1]. The incident was closed on 22 October.

All times in the text are local (CEST, UTC+2) and hours count from the declaration at 23:45; the generated timeline and notification tables show UTC. Dates and the incident number are illustrative [2].

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), [NIS2 Directive (EU) 2022/2555 (Article 23)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj), [GDPR (EU) 2016/679 (Articles 33–34)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) and [Commission Implementing Regulation (EU) 2024/2690](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 1.** Impact

| Area | Impact |
| :--- | :--- |
| Stores | About a third of stores without normal replenishment from the northern centre for 31 hours; reduced range from contingency picking and southern support |
| Systems | One hypervisor cluster encrypted: the northern warehouse management system, label printing and two file servers |
| Employees | Personal data of about 3,100 current and former employees in the northern region, held on the file servers |
| Customers | Names and email addresses of about 18,000 loyalty customers in an export left on a file server; no payment data |
| Money | About 0.9 million euros of response costs, including the retainer and external counsel; about 2.1 million euros of lost sales in the northern region, mostly in the first two days |
| Objective | Replenishment returned at hour 31, missing the minimum viable company's 24-hour objective by seven hours |

The figures are those of the crisis record [1]. The adversary claimed 300 GB; the retainer established from the file servers' logs and the remote access service's records that about 41 GB left through the remote access session, all of it from the two file servers [2]. Customer-facing systems, payments and stores' own systems were not affected: store back-office servers sit in their own tier, and the online store runs in the cloud [2].

<a id="sec-timeline"></a>

# Timeline

<a id="fig-incident-timeline"></a>

![Timeline of the incident in 8 entries.](draft_files/diagram-1.svg)

Figure 1. Incident timeline

<a id="tbl-incident-timeline"></a>**Table 2.** Incident timeline

| Time (UTC) | Event | Kind | Phase |
| :--- | :--- | :--- | :--- |
| 2026-09-18 20:05 | Contractor account signs in through the legacy remote access service | Event | Detect |
| 2026-09-18 20:50 | Precursor alerts on a jump server | Milestone | Detect |
| 2026-09-18 21:30 | Hypervisor cluster encrypted | Event | Detect |
| 2026-09-18 21:45 | Data centre isolated; level 1 | Milestone | Respond |
| 2026-09-19 17:45 | NIS2 early warning; label printing back | Response action | Respond |
| 2026-09-20 04:45 | Warehouse system back for the north | Milestone | Recover |
| 2026-09-20 23:45 | Loyalty export found in the stolen files | Event | Recover |
| 2026-10-16 08:00 | NIS2 final report sent | Milestone | Recover |

The 72 hours, counted from the declaration [1]:

<a id="tbl-hours"></a>**Table 3.** The first 72 hours

| Hour | Local time | Event |
| :--- | :--- | :--- |
| 1 | Sat 00:40 | Crisis team convened in the out-of-band tenant; counsel engaged; insurer and retainer notified |
| 3 | Sat 02:45 | Message to all employees; scripts to northern store managers on their managed phones |
| 8 | Sat 07:45 | Report to the national cybercrime unit |
| 10 | Sat 09:45 | Public holding statement on the website and social channels |
| 14 | Sat 13:45 | No-payment position confirmed with counsel and the insurer |
| 20 | Sat 19:45 | NIS2 early warning; label printing restored in the clean room |
| 31 | Sun 06:45 | Warehouse system restored for the northern centre from the vault |
| 36 | Sun 11:45 | Samples on the adversary's leak site; prepared statement issued |
| 40 | Sun 15:45 | Regional press coverage of empty shelves; spokesperson interviews |
| 50 | Mon 01:45 | Loyalty export found in the list of stolen files |
| 60 | Mon 11:45 | Notification to the data protection supervisory authority |
| 70 | Mon 21:45 | About 3,100 current and former employees notified |

<a id="sec-detection_and_response"></a>

# Detection and Response

**Detection.** The precursor detections fired on the jump server at 22:50: a remote administration tool outside the approved list and credential access from memory, two of the priority techniques the detection engineers built for [3]. Precursor detections on servers isolate automatically, but jump servers were on the exception list with the backup servers, because their administrators' tools set off precursor rules every week [3] [2]. The MDR provider therefore phoned the on-call incident commander instead of isolating, at 23:05, fifteen minutes after the alert and inside the 30 minutes its service levels allow [4] [2]. The commander joined the case at 23:15, confirmed the remote administration tool was not approved and was asking the jump server's administrators whether it was theirs when encryption began at 23:30 [2]. Forty minutes separated the first alert from encryption [1].

**Containment.** The commander isolated the whole data centre at 23:45, fifteen minutes after encryption began, under the playbook's pre-authorization to isolate data centre segments when encryption is observed [5]. The commander read it as covering the whole data centre; version 2.0.0 now says so explicitly [2]. Broad containment before scoping is the right default for ransomware, because harm is ongoing and fast [5]. Backup protection came first in the checklist: the backup administration domain and the vault were checked within the hour and showed no access attempts [5] [2]. The contractor's account was disabled and the legacy remote access service was taken offline on the night of 18 September, and decommissioned on 2 October [2]. Every credential used on the jump server since 22:05 was rotated by hour 24, including the hypervisor management and service accounts [2]. The rotation ran from a privileged access workstation, and its log is in the case [2].

**The supply decision.** At the first crisis meeting the crisis team weighed three ways to keep the northern stores supplied [1]:

<a id="tbl-options"></a>**Table 4.** Supply options at the first crisis meeting

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Wait for recovery | Northern stores go without replenishment until the warehouse system is restored | Empty fresh food shelves within a day |
| Contingency picking and southern support | Printed contingency picking for fresh lines in the north; the southern centre covers top lines | Reduced range; heavy manual effort |
| Pay for decryption | Negotiate with the adversary | Against the board's position; no guarantee; sanctions risk |

The team chose contingency picking with southern support and restoration from the vault. Distribution centres hold printed contingency picking procedures for exactly this, and the continuity plans link cyber scenarios to the recovery runbooks [6]. The ransom decision followed the board's prepared position and its decision paper, with sanctions screening and the insurer's view, and was confirmed at hour 14 with counsel and the insurer [5] [7] [1]; the retainer's sanctions screening of the group found no listed entity [2].

**Recovery.** Label printing was restored in the vault's clean room at hour 20 and the northern warehouse system at hour 31 [1]. The warehouse system took seven hours longer than the minimum viable company objective allows, because its restore had not been rehearsed since a version upgrade early in September; the runbook's steps for the database schema no longer matched [1] [2]. Data came from the last copy verified clean and executables from the vault's rebuild material [8]. The two file servers were rebuilt and their data restored once forensics had copied them [2].

**Scope.** The retainer worked under counsel's engagement and established the entry, the path and what left [9]. The forensic report separates what the logs show from what is inferred [10]. The list of exfiltrated files was reconstructed from the remote access service's transfer records by hour 33, Sunday morning, and reviewed file by file for personal data from then on; employee files were confirmed among them at hour 34, and at hour 50 the review reached a loyalty export left on one file server by a marketing analyst [1] [2].

**Communication.** The crisis structure worked as designed: the team convened in the out-of-band tenant within the hour, staff heard at hour 3, store managers had scripts on their managed phones, and the leak site posting at hour 36 was met with a prepared statement [1] [11] [12]. Staff were told that employee files had been taken before that statement acknowledged it [2]. The statements themselves did not work as designed. The holding statement came at hour 10, nine hours later than a template allows, and carried a phrase that was not in the template [13] [1]; the prepared statement at hour 36 repeated that customer systems were not affected and left that phrase standing [2]. The separate review, COM-2026-007, covers both.

**The second incident.** Label printing and the warehouse system moved from the clean room back to the rebuilt hypervisor cluster on Sunday 27 September. On 4 October, during this incident's heightened monitoring, an adversary deleted the click and collect databases (INC-2026-044). The retainer, which worked on both, found no shared addresses, tools or accounts: the legacy remote access service had been offline since the first night, and the second adversary used a session copied from an engineer's laptop. This incident was closed on 22 October only after a hunt on 21 October had looked for the indicators of both. INC-2026-044 is still open and has its own review [2].

<a id="sec-root_cause"></a>

# Root Cause

The adversary entered through the legacy remote access service with an IT contractor's account [1]. The retainer found the contractor's password in a public collection of credentials from an unrelated breach of a personal account, reused for the service; the service's logs for the previous 90 days show no other sign-in from the adversary's addresses, so the sign-in at 22:05 is taken as the first access [2]. Four conditions turned that sign-in into encryption and theft:

1. **A service past its time.** The legacy remote access service was scheduled for retirement and still accepted the contractor's account with a password alone, because it predated the identity rollout and was expected to close before the contractor's renewal [1] [2].
2. **A path into an isolated network.** The jump server was permitted to reach the hypervisor management network that was otherwise isolated, so one jump server gave control of a whole cluster [1].
3. **An exception wider than its reason.** Jump servers were excepted from automatic isolation along with backup servers. The exception was meant for backup maintenance; jump servers were added to quiet alerts from administrators' tools [2].
4. **Data where it should not be.** An export of loyalty customers sat on an operations file server, outside any system that holds customer data by design [1].

Two further conditions made the crisis worse: the warehouse system's restore had not been rehearsed since its upgrade [1], and the holding statement departed from the approved template late at night without a check against the facts [1]. Techniques mapped from the forensic report include T1133 External Remote Services, T1078 Valid Accounts, T1219 Remote Access Tools, T1003 OS Credential Dumping, T1041 Exfiltration Over C2 Channel, through the remote access session, and T1486 Data Encrypted for Impact, with the identifiers of ATT&CK v20 [14] [2].

<a id="sec-notifications"></a>

# Notifications

The notification map named the regimes in advance, and the decision log records the moment of awareness for each with its reasoning [15] [2]:

<a id="tbl-awareness"></a>**Table 5.** Moment of awareness per regime

| Regime | Aware | Reasoning |
| :--- | :--- | :--- |
| NIS2 | Fri 23:45, declaration | Level 1 incidents are almost always significant; the eight-hour replenishment criterion was certain to be met, so the clock was started at declaration rather than at hour 8 |
| GDPR, employees | Fri 23:45, declaration | File servers holding employee data were encrypted, a breach of availability, and their theft was claimed |
| GDPR, loyalty customers | Mon 01:45, hour 50 | The export was found in the list of stolen files; nobody knew it existed before |

Under the retailer's interpretation, an incident that stops replenishment from a distribution centre for more than eight hours is significant [16]. The early warning went out at hour 20, inside its 24 hours, once the facts known by then were on the fact sheet [17].

<a id="tbl-notification-deadlines"></a>**Table 6.** Notification deadlines

| Obligation | Recipient | Due (UTC) | Sent (UTC) | State | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Other notification | Cyber insurer (policy condition: within 48 hours) | — | 2026-09-18 22:40 | Sent | Through the notification line on the crisis lead's role card at hour 1 |
| Other notification | National cybercrime unit | — | 2026-09-19 05:45 | Sent | Report at hour 8; contact on the legal lead's role card |
| NIS2 early warning (Art. 23(4)(a)) | National CSIRT | 2026-09-19 21:45 | 2026-09-19 17:45 | On time | Suspected malicious cause; no known cross-border impact |
| GDPR notification to the supervisory authority (Art. 33) | Lead supervisory authority | 2026-09-21 21:45 | 2026-09-21 09:45 | On time | About 3100 employees and about 18000 loyalty customers; explains the hour-10 statement |
| NIS2 incident notification (Art. 23(4)(b)) | National CSIRT | 2026-09-21 21:45 | 2026-09-21 16:00 | On time | Initial assessment with indicators and the recovery state |
| GDPR communication to data subjects (Art. 34) | About 3100 current and former employees (email) | Without undue delay | 2026-09-21 19:45 | Sent | Email to current staff and to former staff with a known address |
| GDPR communication to data subjects (Art. 34) | Former employees without an email address (letters) | Without undue delay | 2026-09-22 08:00 | Sent | Letters posted |
| GDPR communication to data subjects (Art. 34) | About 18000 loyalty customers | Without undue delay | 2026-09-23 08:00 | Sent | Email; information page in the app and on the website |
| NIS2 final report (Art. 23(4)(d)) | National CSIRT | 2026-10-21 16:00 | 2026-10-16 08:00 | On time | Final report with root cause and measures |

The supervisory authority was notified at hour 60, inside 72 hours of the earlier awareness [18]. The notification covered the employees' data, known from the file servers' contents since the first day, and the loyalty customers found at hour 50, and explained why the public statement at hour 10 had said the opposite. Staff were told at hour 36 that employee files had been taken. Individual notices went to the about 3,100 affected people at hour 70, once the retainer had matched the files to named people, with letters to former staff posted the next day [2]. Customers were notified on Wednesday with plain-language notices and an information page in the app and on the website; customer service had scripts and a volume forecast at least four hours ahead [19] [2]. Every notification cited the fact sheet version it was drafted from, the rule adopted after the earlier distribution centre incident [20]. The NIS2 final report of 16 October went in once the incident had been handled, with only the heightened monitoring period outstanding [2]. The cybercrime unit received its report at hour 8 through the contact on the legal lead's role card [21].

<a id="sec-corrective_actions"></a>

# Corrective Actions

<a id="tbl-actions"></a>**Table 7.** Corrective actions

| ID | Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| CA-01 | Shut down the legacy remote access service, two months ahead of plan | Head of infrastructure | 2026-10-02 | Done |
| CA-02 | Remove the jump server's path to the hypervisor management network; hypervisor management only from privileged access workstations | Head of infrastructure | 2026-09-30 | Done |
| CA-03 | Add warehouse system restores to the quarterly restore tests, and re-run the restore after every upgrade | Head of infrastructure | 2026-10-30 | Done |
| CA-04 | Require the forensic lead's approval of every external statement for factual accuracy; departures from approved templates need the communications lead's and the forensic lead's agreement | Communications lead | 2026-10-09 | Done |
| CA-05 | Remove jump servers from the automatic isolation exception list; tune the administrators' tools instead | Detection engineering lead | 2026-10-16 | Done |
| CA-06 | Search every file server for exports of customer data and move or delete them; block such exports outside approved systems | Data protection officer | 2026-12-18 | In progress |
| CA-07 | Review every remaining remote access path in the data centre against the identity standard | Head of infrastructure | 2026-11-27 | In progress |
| CA-08 | Revise the ransomware playbook (PB-01 2.0.0) with these changes | CISO | 2026-11-06 | In progress |
| CA-09 | Holding statement within an hour of a level 1 declaration from the template, without new assertions | Communications lead | 2026-10-09 | Done |
| CA-10 | Shift plan for the crisis team and responders proposed within six hours of a crisis likely to last over a day | Business continuity manager | 2026-10-30 | Done |
| CA-11 | Rotate every credential exposed on the jump server | Head of infrastructure | 2026-09-19 | Done |

CA-01 to CA-04 come from the handbook [1]; CA-09 and CA-10 from the guidance on statements and fatigue [13] [7]. The others, their owners and dates are the retailer's own. CA-03 was closed by the first warehouse restore test on 21 October and CA-10 by version 3.2 of the crisis plan on 16 October [2].

<a id="sec-lessons_learned"></a>

# Lessons Learned

**What went well.** Broad containment fifteen minutes after encryption kept the damage to one cluster. The crisis structure, the out-of-band tenant, the printed contingency picking procedures and the prepared decision papers turned a night of uncertainty into a plan by hour 1 [11] [6]. The no-payment position held because the vault made it credible [5]. Every notification met its deadline from one fact sheet; the public statements, which were not drafted from it, are the exception the review COM-2026-007 deals with.

**What went wrong.** A service due for retirement was still the way in, and a path from a jump server undid the isolation of the hypervisor network. The warehouse system's restore, the step the stores depended on, was the one not rehearsed since its upgrade. The holding statement came nine hours late and claimed what the evidence could not show; the correction drew more press coverage than the original incident [1].

**What comes next.** The facilitated review of INC-2026-039 is planned for 28 October, within the five working days after closure that the retailer allows itself. Its findings go into the revised playbook, due on 6 November, and any new action joins the table above [2].

**What this report asks of the board.** The minimum viable company objective was missed by seven hours on its first real test, for a reason an exercise would have found. The board receives this report with the review of the statement and the outline of the revised playbook, and is asked to keep the vault's rehearsal programme funded at its current pace [22].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.6: Worked Example — Seventy-Two Hours of a Ransomware Crisis*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
2. DocForge detection and incident response examples (2026). *Seventy-two hours of a ransomware crisis case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ransomware-72-hours/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 7.2: Behavioural Detections*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch07-endpoint-workload-detection.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.5: Governance and Service Levels*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 16.1: Ransomware and Extortion*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch16-incident-playbooks.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.5: Coordination with Business Continuity*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.2: Executive Decisions Under Pressure*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.4: Restoring Services Safely*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.4: Retainers, Insurance and Legal Privilege*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 14.5: Reporting for Legal and Regulatory Use*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch14-digital-forensics.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.1: Crisis Structures*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.5: Out-of-Band Communication and Tooling*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.3: Customer, Staff and Media Communication*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
14. The MITRE Corporation (2026). *MITRE ATT&CK Enterprise matrix*. https://attack.mitre.org/
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.1: The Notification Map*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.2: Assessing Significance and Materiality*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
17. European Parliament and Council of the European Union (2022). *Directive (EU) 2022/2555 (NIS2), Article 23: Reporting obligations*. https://eur-lex.europa.eu/eli/dir/2022/2555/oj
18. European Parliament and Council of the European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 33 and 34*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
19. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.5: Notifying Customers and Partners*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
20. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.3: Evidence and Records*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
21. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.4: Law Enforcement and Authorities*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
22. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: Worked Example — A Cyber Recovery Vault for Important Business Services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
