# Incident Response Playbook: Ransomware and Extortion

*From the first precursor on a server to a restored business, without paying and without saying more than the evidence shows*

2026-11-06
<a id="sec-scope_and_trigger"></a>

# Scope and Trigger

Ransomware is the most disruptive threat the retailer faces. Modern groups steal data before they encrypt and extort twice, for decryption and for silence; some skip encryption altogether [1]. This playbook covers both. Hours or days usually separate the first precursor from encryption, and that window is where response is cheap, so the playbook starts at the precursor and not at the ransom note [1].

The playbook starts when any of these arrives, at any hour:

- a precursor detection on a server, a hypervisor host, a jump server or an identity system, and two or more of the four questions in R-02 answered yes;
- any precursor on the hypervisor management network, the backup administration domain or the identity infrastructure, whatever the answers;
- encryption observed on any system;
- a ransom note, a contact from extortionists or the retailer's name on a leak site.

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and ISO/IEC 27035-2:2023. It is aligned with their structure and vocabulary; it is not a certification of conformance.

The precursors are those the detection engineers built for: remote administration tools outside the approved list, credential access from memory, mass discovery, shadow copy deletion, attempts to disable EDR and changes to backup retention [1] [2]. Business email compromise, insider cases and destruction in cloud accounts have their own playbooks; when one of them finds encryption, this playbook takes over with the other's containment already done.

**Why this playbook changed.** Version 1.1.0 worked where it was followed and failed where the retailer had drifted from it. On Friday 18 September 2026 the precursor alerts fired on a jump server at 22:50, forty minutes before a hypervisor cluster was encrypted. Jump servers sat on the automatic isolation exception list with the backup servers, so the MDR provider phoned instead of isolating [3] [4]. The northern warehouse system came back seven hours after the minimum viable company objective because its restore had not been rehearsed since an upgrade, and a holding statement said that no customer data had been affected, which forensics disproved at hour 50 [3]. Version 2.0.0 closes each of these; the incident report INC-2026-039 and the review COM-2026-007 give the detail. The click and collect incident of 4 October, INC-2026-044, involved deletion and not encryption, and belongs to playbook PB-11; it was the first use of the new statement rule, which did not delay the storefront notice [4].

<a id="sec-severity_and_escalation"></a>

# Severity and Escalation

Severity uses the retailer's single four-level scale [5].

<a id="tbl-severity"></a>**Table 1.** Severity in this playbook

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | Encryption of any system supporting an important business service, a confirmed attempt on backups or the vault, domain compromise, or personal data taken at scale | Crisis team within the hour; retainer, insurer and counsel engaged |
| 2 | Precursors confirmed by R-02 and contained before encryption, with the adversary's access not yet fully scoped | CISO within the hour; retainer through counsel |
| 3 | A single precursor contained on one host, with no credential theft or lateral movement found | Incident response lead in the morning |
| 4 | Explained by an approved administrative change the detection did not match | Detection backlog |

The MDR provider triages a critical alert within 15 minutes and phones the internal on-call within 30 minutes of confirmation; pre-authorized containment finishes within an hour [6]. A page not acknowledged within 15 minutes goes to the security operations manager [4]. Precursor detections on servers isolate automatically; since October 2026 the only exception is the backup servers, whose own maintenance deletes snapshots, and jump servers are isolated like any other server [2] [4]. This rule is interim until the executive committee, which owns the authority table, decides on it on 27 November 2026 [4]. A level 1 or 2 is reclassified as the facts change; a precursor found later to have led to encryption is level 1 from the first alert.

<a id="sec-roles_and_contacts"></a>

# Roles and Contacts

<a id="tbl-roles"></a>**Table 2.** Roles and contacts

| Role | Who | How to reach |
| :--- | :--- | :--- |
| MDR analyst | The provider's analyst on shift | Retailer's case system; provider's phone line |
| On-call incident commander | From the incident response rota | Paging platform |
| Crisis lead | Chief operating officer; chief financial officer as deputy | Role card; out-of-band tenant |
| Crisis coordinator | Business continuity manager | Role card; out-of-band tenant |
| Head of infrastructure | Backups, the vault and the recovery runbooks | Paging platform |
| Forensic lead | The retailer's senior forensic analyst on call until the retainer's lead examiner, engaged through counsel, takes over | Paging platform; then through counsel |
| Communications lead | Statements, staff and store messages | Role card |
| Data protection officer, legal lead | Notification decisions; contact with authorities | Role cards |
| Insurer, cybercrime unit | Notification lines on the crisis lead's and legal lead's role cards | Role cards |

Crises run under one structure led by the chief operating officer, with the business continuity manager as crisis coordinator; level 1 convenes the crisis team within the hour [7]. Every role has a one-page card and two deputies, and the team meets in the out-of-band collaboration tenant when corporate email or chat may be affected [7] [8]. The retainer, the insurer and counsel are engaged in the order the plan sets, so that the forensic work stays under legal privilege and the policy's conditions are met [9].

<a id="sec-response_steps"></a>

# Response Steps

The steps are numbered in the order they start, and the table groups them by phase. Several run at the same time from the first hour: R-04 protects the backups and the vault while R-05 isolates, and R-06 declares the level and calls outside help without waiting for either to finish. Three checks hold later work back: evidence is taken before any rebuild (R-09), the way in is closed before a segment is reconnected (R-17), and the forensic lead checks the facts before any statement is published (R-07).

<a id="tbl-playbook-steps"></a>**Table 3.** Response steps by phase

| Phase | ID | Action | Owner | Decision | Evidence | Target time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Detect | R-01 | Triage a precursor alert on a server, hypervisor host, jump server or identity system: a remote administration tool outside the approved list, credential access from memory, mass discovery, shadow copy deletion, an attempt to disable EDR or a change to backup retention. Confirm that automatic isolation acted; since October only backup servers are excepted | MDR analyst | Explained by an approved change with its number: close. Anything else: R-02 | Alert, host timeline and isolation action in the case | 15 min |
| Analyse | R-02 | Answer the four precursor questions across hosts and identities: credential theft, lateral movement, defence evasion, data staging or exfiltration | MDR analyst | Two or more yes, or any precursor on hypervisor management, backup or identity systems: start this playbook and phone the on-call incident commander. One yes: investigate at level 2 | Answers and the queries behind them in the case | 30 min from confirmation |
| Analyse | R-09 | Preserve evidence before anything is rebuilt: do not power off encrypted hosts or hypervisors; keep the hypervisor management logs; capture memory and disk of the first hosts, the remote access service's logs, a copy of encrypted machines and the ransom note, all hashed into the forensic store | Incident response lead with the jump kits, under the forensic lead | Restore needs a host before it is imaged: the incident commander decides and records the gap | Evidence register | Before any rebuild |
| Analyse | R-10 | Establish what left from network, remote access and file server logs; rebuild the list of files taken and review every file for personal, payment and confidential data, starting with exports and spreadsheets | Forensic lead with the data protection officer | Personal data found: new fact sheet version and the notification decision revisited the same day | Exfiltration evidence; file list with each file's classification | First pass within 24 h |
| Contain | R-03 | Disable the accounts the adversary used and cut its way in: the account and its sessions at the identity provider, the remote access path it came through and any remote administration tool it installed | On-call incident commander | Supplier or contractor account: disable at once and tell the supplier manager afterwards; never wait for the supplier | Account, path and time of each action | 1 h from the alert |
| Contain | R-04 | Protect recovery first: check the backup administration domain, the hypervisor management network and the recovery vault for sign-ins and changes since the first precursor | Head of infrastructure | Any attempt on backups or the vault: level 1; backup administration only from the separate backup identity domain and vault replication paused by two custodians | Sign-in and change logs of the three, exported to the case | 1 h from the page |
| Contain | R-05 | Isolate as broadly as the evidence requires: the affected hosts, the data centre segment or the whole data centre, one store region or all stores; block lateral movement protocols between segments | On-call incident commander | Encryption observed or domain compromise: isolate the segment or site without waiting for scope. All stores at once: chief operating officer | Isolation actions with times; decision log entry | 15 min from encryption observed |
| Contain | R-06 | Declare the level against the shared scale and engage outside help in the planned order: counsel, the insurer under the policy's terms, then the retainer through counsel | On-call incident commander | Level 1: crisis team convened within the hour, in the out-of-band tenant if corporate email or chat is in doubt | Declaration, engagement times and policy reference | 1 h from the page |
| Eradicate | R-17 | Close the entry path for good and rebuild affected systems from known-good images; rotate every credential the adversary could have read, starting with administrative and service accounts | Head of infrastructure | Path cannot be closed yet: compensating control and the CISO's signed acceptance | Change records and rotation log | Before reconnecting a segment |
| Recover | R-13 | Decide how the business keeps going while systems are down: the continuity plan of each affected site, such as contingency picking, support from another distribution centre or offline trading in stores | Chief operating officer | Decision paper options; the choice and its review time in the decision log | Decision paper and log entry | First crisis meeting |
| Recover | R-14 | Take the ransom decision against the board's position: no payment unless the crisis committee with counsel decides otherwise; sanctions screening of the actor, the insurer's view and law enforcement's input. Any contact with the extortionists only through counsel and a negotiator | Chief operating officer with general counsel | Default: no payment, confirmed in the log. Exception: crisis committee only, with screening complete | Decision paper, screening result and the committee's decision | 24 h from level 1 |
| Recover | R-18 | Restore in business priority order from the last copy verified clean, executables from the vault's rebuild material. Before starting, confirm the restore runbook was rehearsed since the system's last upgrade | Head of infrastructure | Runbook not rehearsed since the last upgrade: tell the crisis team the time it adds and assign the application team before the restore starts | Restore log, verification checks and the runbook version | Within the minimum viable company objective |
| Recover | R-19 | Verify recovery and close: rebuilt or verified systems, rotated credentials, root cause fixed, business sign-off, 30 days of heightened monitoring and hunts after one week and one month | Incident response lead | Adversary activity during monitoring: reopen at the level found; activity the forensic lead attributes to a separate incident does not restart the period if a hunt for both sets of indicators is clean | Closure checklist signed by the business owner | 30 days from the start of heightened monitoring |
| Communicate | R-07 | Publish the holding statement from the approved template where disruption is visible or media attention likely: aware, investigating, experts engaged, updates to follow. Legal review; the forensic lead checks every claim against the fact sheet; the crisis lead approves | Communications lead | Verbatim template: publish within the hour once the forensic lead has checked it. Any sentence not in the template needs the communications lead's and the forensic lead's agreement | Statement, template version, fact sheet version and each approval in the decision log | 1 h from level 1 |
| Communicate | R-08 | Tell staff before the public: message to all employees on the channels that work without corporate systems; scripts to affected store managers on their managed phones | Communications lead | Stores or sites isolated: managers get what to do instead, such as offline trading or contingency picking | Messages, channels and times | 3 h from level 1 |
| Communicate | R-11 | Keep one fact sheet of record, versioned and separating what the evidence shows from what is unknown; every statement and notification cites its version | Crisis coordinator | A statement or notice that needs a fact not on the sheet waits for the sheet | Fact sheet versions in the decision log | From the first crisis meeting |
| Communicate | R-12 | Propose a shift plan for the crisis team and responders with named deputies; handovers recorded in the case | Business continuity manager | Crisis likely to last more than a day: plan agreed at the second crisis meeting | Shift plan and handover notes | 6 h from level 1 |
| Communicate | R-15 | Run the notification map: the cybercrime unit, NIS2 early warning, notification and final report, the GDPR authority and data subjects, contracts; record the decision and its reasons | Data protection officer with the legal lead | DC replenishment stopped over 8 h, online orders over 2 h, more than 10 stores over 4 h, more than 10,000 people's data or the financial threshold: significant under NIS2. Personal data breach, of confidentiality or availability: authority within 72 h of awareness, and a high-risk assessment for telling the people affected | Notification decision table and each sent notice | Decision within 6 h; deadlines from awareness |
| Communicate | R-16 | Watch for the actor's leak site through the threat intelligence provider and issue the statement prepared for a posting; prepare customer service with scripts and a volume forecast before any customer notice | Communications lead | Samples posted: compare with the file list before saying what they contain | Monitoring alerts and statements | Prepared before a posting |
| Learn | R-20 | Hold the facilitated review within five working days of closure, including every external statement checked against the evidence of the time; replay the techniques in the next purple team exercise | Incident response lead | Actions to the owning teams' backlogs; L1 or L2 action over a month late goes to the executive committee | Review record and actions | 5 working days from closure |

<a id="tbl-playbook-owners"></a>**Table 4.** Steps by owner

| Owner | Steps | IDs | Phases |
| :--- | ---: | :--- | :--- |
| MDR analyst | 2 | R-01, R-02 | Detect, Analyse |
| On-call incident commander | 3 | R-03, R-05, R-06 | Contain |
| Head of infrastructure | 3 | R-04, R-17, R-18 | Contain, Eradicate, Recover |
| Communications lead | 3 | R-07, R-08, R-16 | Communicate |
| Incident response lead with the jump kits, under the forensic lead | 1 | R-09 | Analyse |
| Forensic lead with the data protection officer | 1 | R-10 | Analyse |
| Crisis coordinator | 1 | R-11 | Communicate |
| Business continuity manager | 1 | R-12 | Communicate |
| Chief operating officer | 1 | R-13 | Recover |
| Chief operating officer with general counsel | 1 | R-14 | Recover |
| Data protection officer with the legal lead | 1 | R-15 | Communicate |
| Incident response lead | 2 | R-19, R-20 | Recover, Learn |

[Figure 1](#fig-precursor) shows steps R-01 to R-06 when encryption follows the precursors, the path that the 18 September incident ran without automatic isolation.

<a id="fig-precursor"></a>

![EDR detects a precursor on a server and isolates the host automatically, then alerts the MDR analyst. The analyst answers the four precursor questions, finds two or more positive and phones the on-call incident commander. The commander isolates the data centre segment through EDR and the network once encryption is seen, declares level 1 to the crisis lead and asks to convene the crisis team. The crisis lead convenes the team in the out-of-band tenant within the hour and asks the commander for the first situation report.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: From a precursor on a server to a convened crisis team

<a id="sec-decision_points"></a>

# Decision Points

**How broadly to contain (R-05).** Contain at once, as broadly as the evidence in [Table 5](#tbl-breadth) calls for. The incident commander is pre-authorized for the first two positions, up to a whole data centre or one store region; the third is the chief operating officer's decision. Ransomware is the main case where immediate, broad containment beats careful scoping, because harm is ongoing and fast [1].

<a id="tbl-breadth"></a>**Table 5.** Breadth of containment

| Position | When | Who decides | Consequence |
| :--- | :--- | :--- | :--- |
| Affected hosts only | A single host and no sign of spread | Incident commander | Least disruption; the adversary may hold other access |
| The segment or site: a data centre segment, the whole data centre or one store region | Several hosts or credential theft observed | Incident commander | Stops spread within reach; the site is disrupted |
| All sites, including all stores | Encryption observed beyond one segment, or domain compromise | Chief operating officer, on the commander's proposal | Most protection; major business disruption |

The positions are adapted from a published decision table [1]: the retailer reads encryption confined to one isolated segment as a segment decision, so that one encrypted cluster does not by itself isolate every store [4]. Stores can be isolated by region because each can trade offline for a time. The technical limit is about four hours [10]; the board tolerates two [11], so the commander asks the crisis lead for a decision before the second hour ends. Who may isolate all stores at once was the gap the executive tabletop found in the first year; the decision is the chief operating officer's, and the commander isolates region by region while waiting for it [1] [4].

**Protect recovery before anything else (R-04).** Check backup administration and the hypervisor management network, and lock backups down to the separate backup identity domain if needed, before any other recovery step [1]. The vault's custodians pause replication when anything touches it [12]; it is the reason the retailer can refuse to pay. The hypervisor network joined the check after INC-2026-039, when a path into it turned one jump server into a whole encrypted cluster [3].

**What the business does while systems are down (R-13).** The crisis team chooses between waiting for recovery, running on the continuity plans and, in principle, paying. Distribution centres hold printed contingency picking procedures, and the continuity plans link each cyber scenario to its recovery runbooks [13]. Decision papers with options and criteria exist for the most likely decisions, so the first meeting decides rather than drafts [14].

**The ransom (R-14).** No ransom is paid unless the crisis committee, with legal counsel, decides otherwise: that is the board's position [1]. Paying funds criminal groups and guarantees neither working decryption nor deletion of data [1] [15]. An exception still needs sanctions screening of the actor, the insurer's view and law enforcement's input, and all contact with extortionists goes through counsel and a negotiator, never through the security team [1]. In September the position was confirmed at hour 14 [3].

**What to say (R-07, R-11).** Say only what the fact sheet supports, and publish nothing the forensic lead has not approved for factual accuracy [3]. A holding statement goes out within an hour: the retailer is aware, is investigating, has engaged experts and will give updates. It says "we are investigating" rather than "no data was affected" [16]. Any departure from an approved template needs the communications lead's and the forensic lead's agreement [3].

So that the rule cannot delay the first statement, the forensic lead role is held from the first hour by the retailer's senior forensic analyst on call and handed to the retainer's lead examiner when the retainer arrives [4]. The hour-10 statement in September, sent before these rules existed, would have failed both, and its correction drew more coverage than the incident [3].

<a id="sec-communication"></a>

# Communication

Staff hear first, through channels that work without corporate systems; store managers receive scripts on their managed phones [16]. Statements follow the fixed crisis rhythm and come from one fact sheet of record; every notification cites the fact sheet version it was drafted from [7] [17]. Statements are prepared for the adversary's likely moves, such as a posting on a leak site, which the threat intelligence provider watches for [16] [1].

Outside, the notification map names the regimes in advance [18]. Under the retailer's interpretation of NIS2, an incident that stops replenishment from a distribution centre for more than eight hours, online orders for more than two hours or more than ten stores for more than four hours is significant, and so is an incident affecting the data of more than 10,000 people or passing the financial threshold; when in doubt the retailer notifies [19]. The early warning is due within 24 hours of awareness and the notification within 72 [20]; the data protection authority within 72 hours of awareness of a personal data breach, unless the breach is unlikely to result in a risk to the people concerned, a judgement recorded in the decision table [21]. The clock runs whether confidentiality or availability is lost, so encrypted personal data starts it before anything is known to have left. Affected people are told without undue delay where the risk to them is high [21]. The notification decision is recorded within six hours of declaration [4]. Customer service receives scripts and a volume forecast before any customer notice goes out [22]. The cybercrime unit is reported to through the contact on the legal lead's role card [23].

<a id="sec-evidence_handling"></a>

# Evidence Handling

Forensic evidence of what was taken is the foundation of every extortion decision: established from network, remote access and file server logs, it lets the retailer assess the data at risk instead of relying on the extortionists' claim [1]. In September the claim was 300 GB and the evidence about 41 GB [3] [4]. R-10 now reviews the reconstructed file list for personal data from the first day, exports and spreadsheets first, because the loyalty export found at hour 50 had left on the first night and was on the list from hour 33 [4].

Encrypted hosts and the hypervisors are not powered off, and the hypervisor management logs are kept; memory and disk of the first hosts, the remote access logs and a copy of encrypted machines are hashed into the forensic store before anything is rebuilt, by the incident response team with its jump kits under the forensic lead's direction; every item enters the evidence register in the case [8]. The forensic report separates what the logs show from what is inferred, and is held under legal privilege [24] [9].

<a id="sec-recovery_and_closure"></a>

# Recovery and Closure

Recovery runs in business priority order, with a lead for each stream (identity, infrastructure, applications, stores) reporting to the incident commander [1]. Data comes from the last copy verified clean and executables from the vault's rebuild material [25]. Before a restore starts, R-18 checks that its runbook was rehearsed since the system's last upgrade; warehouse system restores are now in the quarterly restore tests and re-run after every upgrade [3] [4].

A major ransomware incident is a business crisis lasting weeks, not hours, so the crisis coordinator proposes a shift plan within the first six hours of a crisis likely to last longer than a day, and handovers are recorded in the case [14] [1]. The incident closes when the level 1 and 2 criteria are met: rebuilt or verified systems, rotated credentials, the root cause fixed, business sign-off, 30 days of heightened monitoring with no adversary activity, and hunts after one week and one month [26]. The 30 days run from the start of heightened monitoring [4]. Activity that the forensic lead attributes to a separate incident does not restart them, if a hunt for both sets of indicators is clean [4].

<a id="sec-post_incident_review"></a>

# Post-Incident Review

Every level 1 and 2 use gets a facilitated, blameless review within five working days of closure, the retailer's rule for every playbook [27] [4]. The review checks every external statement against the evidence available when it was made, the gap that let the September statement go unchallenged until hour 50 [4]. Actions go to the owning teams' backlogs; actions of a level 1 or 2 incident more than a month overdue go to the executive committee, and the incident's techniques are replayed in the next purple team exercise [28].

The playbook keeps to four pages and twenty steps for the night [1] [4]. It links to the recovery runbooks and the crisis plan for the days after [1]. It was first exercised with the executive committee in its first year [1]; it is now exercised in one of the two executive tabletops held each year, and reviewed after every level 1 or 2 use and at least every six months [4]. The CISA #StopRansomware guide is the external reference for preparation and response [15].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 16.1: Ransomware and Extortion*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch16-incident-playbooks.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 7.2: Behavioural Detections*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch07-endpoint-workload-detection.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.6: Worked Example — Seventy-Two Hours of a Ransomware Crisis*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
4. DocForge detection and incident response examples (2026). *Seventy-two hours of a ransomware crisis case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ransomware-72-hours/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.3: Severity and Classification*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.5: Governance and Service Levels*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.1: Crisis Structures*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.5: Out-of-Band Communication and Tooling*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.4: Retainers, Insurance and Legal Privilege*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.1: Containment Strategies*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.6: Worked Example — Choosing a Hybrid SOC*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: Worked Example — A Cyber Recovery Vault for Important Business Services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.5: Coordination with Business Continuity*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.2: Executive Decisions Under Pressure*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
15. Cybersecurity and Infrastructure Security Agency and partners (2023). *#StopRansomware Guide*. https://www.cisa.gov/resources-tools/resources/stopransomware-guide
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.3: Customer, Staff and Media Communication*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.3: Evidence and Records*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
18. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.1: The Notification Map*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
19. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.2: Assessing Significance and Materiality*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
20. European Parliament and Council of the European Union (2022). *Directive (EU) 2022/2555 (NIS2), Article 23: Reporting obligations*. https://eur-lex.europa.eu/eli/dir/2022/2555/oj
21. European Parliament and Council of the European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 33 and 34*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
22. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.5: Notifying Customers and Partners*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
23. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.4: Law Enforcement and Authorities*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
24. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 14.5: Reporting for Legal and Regulatory Use*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch14-digital-forensics.qmd
25. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.4: Restoring Services Safely*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
26. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.5: Verifying Recovery*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
27. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.1: Blameless Reviews for Security Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
28. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.3: Tracking Improvements*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
