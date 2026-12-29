---
title: "Incident Response Playbook: Ransomware and Extortion"
subtitle: "From the first precursor on a server to a restored business, without paying and without saying more than the evidence shows"
doc_type: "ir-playbook"
playbook_id: "PB-01"
scenario: "Precursors of ransomware on servers, hypervisors or identity systems, encryption of systems, or a claim of stolen data with a demand for payment"
version: "2.0.0"
status: "Approved"
owner: "Chief information security officer"
review_date: "2027-05-07"
language: "en"
date: "2026-11-06"
data:
  steps: "data/steps.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Chief information security officer"
  reviewers:
    - "Incident response lead"
    - "MDR provider's service manager"
    - "Head of infrastructure"
    - "Business continuity manager"
    - "Communications lead"
    - "Data protection officer"
  approvers:
    - "Chief operating officer"
    - "General counsel"
  history:
    - version: "1.0.0"
      date: "2024-08-23"
      author: "Incident response lead"
      changes: "First version with the incident response plan: starts at precursors, pre-authorized isolation of store regions and data centre segments, backup protection first, links to the recovery runbooks and the crisis plan"
    - version: "1.1.0"
      date: "2025-03-14"
      author: "Incident response lead"
      changes: "After the ransomware tabletop of 20 February 2025, which confirmed the finding of the 2024 executive tabletops: the chief operating officer owns the decision to isolate all stores at once"
    - version: "2.0.0"
      date: "2026-11-06"
      author: "Chief information security officer"
      changes: "After INC-2026-039 and COM-2026-007: jump servers no longer excepted from automatic isolation; precursors on hypervisor management start the playbook at once; the forensic lead approves every statement; the holding statement within an hour; the file list reviewed for personal data from the first day; a shift plan within six hours; restores checked against the last upgrade. The incident's facilitated review of 28 October confirmed these changes and asked that each decision point open with its rule"
---

# Scope and Trigger {#sec-scope_and_trigger}

Ransomware is the most disruptive threat the retailer faces. Modern groups steal data before they encrypt and extort twice, for decryption and for silence; some skip encryption altogether [@rw-handbook-16-1]. This playbook covers both. Hours or days usually separate the first precursor from encryption, and that window is where response is cheap, so the playbook starts at the precursor and not at the ransom note [@rw-handbook-16-1].

The playbook starts when any of these arrives, at any hour:

- a precursor detection on a server, a hypervisor host, a jump server or an identity system, and two or more of the four questions in R-02 answered yes;
- any precursor on the hypervisor management network, the backup administration domain or the identity infrastructure, whatever the answers;
- encryption observed on any system;
- a ransom note, a contact from extortionists or the retailer's name on a leak site.

<!-- standards -->

The precursors are those the detection engineers built for: remote administration tools outside the approved list, credential access from memory, mass discovery, shadow copy deletion, attempts to disable EDR and changes to backup retention [@rw-handbook-16-1] [@rw-handbook-7-2]. Business email compromise, insider cases and destruction in cloud accounts have their own playbooks; when one of them finds encryption, this playbook takes over with the other's containment already done.

**Why this playbook changed.** Version 1.1.0 worked where it was followed and failed where the retailer had drifted from it. On Friday 18 September 2026 the precursor alerts fired on a jump server at 22:50, forty minutes before a hypervisor cluster was encrypted. Jump servers sat on the automatic isolation exception list with the backup servers, so the MDR provider phoned instead of isolating [@rw-handbook-17-6] [@rw-assumptions]. The northern warehouse system came back seven hours after the minimum viable company objective because its restore had not been rehearsed since an upgrade, and a holding statement said that no customer data had been affected, which forensics disproved at hour 50 [@rw-handbook-17-6]. Version 2.0.0 closes each of these; the incident report INC-2026-039 and the review COM-2026-007 give the detail. The click and collect incident of 4 October, INC-2026-044, involved deletion and not encryption, and belongs to playbook PB-11; it was the first use of the new statement rule, which did not delay the storefront notice [@rw-assumptions].

# Severity and Escalation {#sec-severity_and_escalation}

Severity uses the retailer's single four-level scale [@rw-handbook-4-3].

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | Encryption of any system supporting an important business service, a confirmed attempt on backups or the vault, domain compromise, or personal data taken at scale | Crisis team within the hour; retainer, insurer and counsel engaged |
| 2 | Precursors confirmed by R-02 and contained before encryption, with the adversary's access not yet fully scoped | CISO within the hour; retainer through counsel |
| 3 | A single precursor contained on one host, with no credential theft or lateral movement found | Incident response lead in the morning |
| 4 | Explained by an approved administrative change the detection did not match | Detection backlog |

: Severity in this playbook {#tbl-severity}

The MDR provider triages a critical alert within 15 minutes and phones the internal on-call within 30 minutes of confirmation; pre-authorized containment finishes within an hour [@rw-handbook-2-5]. A page not acknowledged within 15 minutes goes to the security operations manager [@rw-assumptions]. Precursor detections on servers isolate automatically; since October 2026 the only exception is the backup servers, whose own maintenance deletes snapshots, and jump servers are isolated like any other server [@rw-handbook-7-2] [@rw-assumptions]. This rule is interim until the executive committee, which owns the authority table, decides on it on 27 November 2026 [@rw-assumptions]. A level 1 or 2 is reclassified as the facts change; a precursor found later to have led to encryption is level 1 from the first alert.

# Roles and Contacts {#sec-roles_and_contacts}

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

: Roles and contacts {#tbl-roles}

Crises run under one structure led by the chief operating officer, with the business continuity manager as crisis coordinator; level 1 convenes the crisis team within the hour [@rw-handbook-17-1]. Every role has a one-page card and two deputies, and the team meets in the out-of-band collaboration tenant when corporate email or chat may be affected [@rw-handbook-17-1] [@rw-handbook-4-5]. The retainer, the insurer and counsel are engaged in the order the plan sets, so that the forensic work stays under legal privilege and the policy's conditions are met [@rw-handbook-4-4].

# Response Steps {#sec-response_steps}

The steps are numbered in the order they start, and the table groups them by phase. Several run at the same time from the first hour: R-04 protects the backups and the vault while R-05 isolates, and R-06 declares the level and calls outside help without waiting for either to finish. Three checks hold later work back: evidence is taken before any rebuild (R-09), the way in is closed before a segment is reconnected (R-17), and the forensic lead checks the facts before any statement is published (R-07).

<!-- playbook-steps -->

<!-- playbook-owners -->

@fig-precursor shows steps R-01 to R-06 when encryption follows the precursors, the path that the 18 September incident ran without automatic isolation.

```diagram
type: sequence
id: fig-precursor
title: "From a precursor on a server to a convened crisis team"
alt: "EDR detects a precursor on a server and isolates the host automatically, then alerts the MDR analyst. The analyst answers the four precursor questions, finds two or more positive and phones the on-call incident commander. The commander isolates the data centre segment through EDR and the network once encryption is seen, declares level 1 to the crisis lead and asks to convene the crisis team. The crisis lead convenes the team in the out-of-band tenant within the hour and asks the commander for the first situation report."
participants:
  - {id: edr, kind: container, label: EDR}
  - {id: mdr, kind: person, label: MDR analyst}
  - {id: ic, kind: person, label: On-call commander}
  - {id: coo, kind: person, label: Crisis lead}
messages:
  - {from: edr, to: mdr, label: "Precursor; host isolated"}
  - {from: mdr, to: ic, label: "Two of four yes: phone"}
  - {from: ic, to: edr, label: "Isolate the segment"}
  - {from: edr, to: ic, label: "Segment isolated", kind: reply}
  - {from: ic, to: coo, label: "Level 1 declared"}
  - {from: coo, to: ic, label: "Team convened; first report", kind: reply}
```

# Decision Points {#sec-decision_points}

**How broadly to contain (R-05).** Contain at once, as broadly as the evidence in @tbl-breadth calls for. The incident commander is pre-authorized for the first two positions, up to a whole data centre or one store region; the third is the chief operating officer's decision. Ransomware is the main case where immediate, broad containment beats careful scoping, because harm is ongoing and fast [@rw-handbook-16-1].

| Position | When | Who decides | Consequence |
| :--- | :--- | :--- | :--- |
| Affected hosts only | A single host and no sign of spread | Incident commander | Least disruption; the adversary may hold other access |
| The segment or site: a data centre segment, the whole data centre or one store region | Several hosts or credential theft observed | Incident commander | Stops spread within reach; the site is disrupted |
| All sites, including all stores | Encryption observed beyond one segment, or domain compromise | Chief operating officer, on the commander's proposal | Most protection; major business disruption |

: Breadth of containment {#tbl-breadth}

The positions are adapted from a published decision table [@rw-handbook-16-1]: the retailer reads encryption confined to one isolated segment as a segment decision, so that one encrypted cluster does not by itself isolate every store [@rw-assumptions]. Stores can be isolated by region because each can trade offline for a time. The technical limit is about four hours [@rw-handbook-15-1]; the board tolerates two [@rw-handbook-2-6], so the commander asks the crisis lead for a decision before the second hour ends. Who may isolate all stores at once was the gap the executive tabletop found in the first year; the decision is the chief operating officer's, and the commander isolates region by region while waiting for it [@rw-handbook-16-1] [@rw-assumptions].

**Protect recovery before anything else (R-04).** Check backup administration and the hypervisor management network, and lock backups down to the separate backup identity domain if needed, before any other recovery step [@rw-handbook-16-1]. The vault's custodians pause replication when anything touches it [@rw-sec-21-6]; it is the reason the retailer can refuse to pay. The hypervisor network joined the check after INC-2026-039, when a path into it turned one jump server into a whole encrypted cluster [@rw-handbook-17-6].

**What the business does while systems are down (R-13).** The crisis team chooses between waiting for recovery, running on the continuity plans and, in principle, paying. Distribution centres hold printed contingency picking procedures, and the continuity plans link each cyber scenario to its recovery runbooks [@rw-handbook-17-5]. Decision papers with options and criteria exist for the most likely decisions, so the first meeting decides rather than drafts [@rw-handbook-17-2].

**The ransom (R-14).** No ransom is paid unless the crisis committee, with legal counsel, decides otherwise: that is the board's position [@rw-handbook-16-1]. Paying funds criminal groups and guarantees neither working decryption nor deletion of data [@rw-handbook-16-1] [@rw-cisa]. An exception still needs sanctions screening of the actor, the insurer's view and law enforcement's input, and all contact with extortionists goes through counsel and a negotiator, never through the security team [@rw-handbook-16-1]. In September the position was confirmed at hour 14 [@rw-handbook-17-6].

**What to say (R-07, R-11).** Say only what the fact sheet supports, and publish nothing the forensic lead has not approved for factual accuracy [@rw-handbook-17-6]. A holding statement goes out within an hour: the retailer is aware, is investigating, has engaged experts and will give updates. It says "we are investigating" rather than "no data was affected" [@rw-handbook-17-3]. Any departure from an approved template needs the communications lead's and the forensic lead's agreement [@rw-handbook-17-6].

So that the rule cannot delay the first statement, the forensic lead role is held from the first hour by the retailer's senior forensic analyst on call and handed to the retainer's lead examiner when the retainer arrives [@rw-assumptions]. The hour-10 statement in September, sent before these rules existed, would have failed both, and its correction drew more coverage than the incident [@rw-handbook-17-6].

# Communication {#sec-communication}

Staff hear first, through channels that work without corporate systems; store managers receive scripts on their managed phones [@rw-handbook-17-3]. Statements follow the fixed crisis rhythm and come from one fact sheet of record; every notification cites the fact sheet version it was drafted from [@rw-handbook-17-1] [@rw-handbook-18-3]. Statements are prepared for the adversary's likely moves, such as a posting on a leak site, which the threat intelligence provider watches for [@rw-handbook-17-3] [@rw-handbook-16-1].

Outside, the notification map names the regimes in advance [@rw-handbook-18-1]. Under the retailer's interpretation of NIS2, an incident that stops replenishment from a distribution centre for more than eight hours, online orders for more than two hours or more than ten stores for more than four hours is significant, and so is an incident affecting the data of more than 10,000 people or passing the financial threshold; when in doubt the retailer notifies [@rw-handbook-18-2]. The early warning is due within 24 hours of awareness and the notification within 72 [@rw-nis2]; the data protection authority within 72 hours of awareness of a personal data breach, unless the breach is unlikely to result in a risk to the people concerned, a judgement recorded in the decision table [@rw-gdpr]. The clock runs whether confidentiality or availability is lost, so encrypted personal data starts it before anything is known to have left. Affected people are told without undue delay where the risk to them is high [@rw-gdpr]. The notification decision is recorded within six hours of declaration [@rw-assumptions]. Customer service receives scripts and a volume forecast before any customer notice goes out [@rw-handbook-18-5]. The cybercrime unit is reported to through the contact on the legal lead's role card [@rw-handbook-17-4].

# Evidence Handling {#sec-evidence_handling}

Forensic evidence of what was taken is the foundation of every extortion decision: established from network, remote access and file server logs, it lets the retailer assess the data at risk instead of relying on the extortionists' claim [@rw-handbook-16-1]. In September the claim was 300 GB and the evidence about 41 GB [@rw-handbook-17-6] [@rw-assumptions]. R-10 now reviews the reconstructed file list for personal data from the first day, exports and spreadsheets first, because the loyalty export found at hour 50 had left on the first night and was on the list from hour 33 [@rw-assumptions].

Encrypted hosts and the hypervisors are not powered off, and the hypervisor management logs are kept; memory and disk of the first hosts, the remote access logs and a copy of encrypted machines are hashed into the forensic store before anything is rebuilt, by the incident response team with its jump kits under the forensic lead's direction; every item enters the evidence register in the case [@rw-handbook-4-5]. The forensic report separates what the logs show from what is inferred, and is held under legal privilege [@rw-handbook-14-5] [@rw-handbook-4-4].

# Recovery and Closure {#sec-recovery_and_closure}

Recovery runs in business priority order, with a lead for each stream (identity, infrastructure, applications, stores) reporting to the incident commander [@rw-handbook-16-1]. Data comes from the last copy verified clean and executables from the vault's rebuild material [@rw-handbook-15-4]. Before a restore starts, R-18 checks that its runbook was rehearsed since the system's last upgrade; warehouse system restores are now in the quarterly restore tests and re-run after every upgrade [@rw-handbook-17-6] [@rw-assumptions].

A major ransomware incident is a business crisis lasting weeks, not hours, so the crisis coordinator proposes a shift plan within the first six hours of a crisis likely to last longer than a day, and handovers are recorded in the case [@rw-handbook-17-2] [@rw-handbook-16-1]. The incident closes when the level 1 and 2 criteria are met: rebuilt or verified systems, rotated credentials, the root cause fixed, business sign-off, 30 days of heightened monitoring with no adversary activity, and hunts after one week and one month [@rw-handbook-15-5]. The 30 days run from the start of heightened monitoring [@rw-assumptions]. Activity that the forensic lead attributes to a separate incident does not restart them, if a hunt for both sets of indicators is clean [@rw-assumptions].

# Post-Incident Review {#sec-post_incident_review}

Every level 1 and 2 use gets a facilitated, blameless review within five working days of closure, the retailer's rule for every playbook [@rw-handbook-19-1] [@rw-assumptions]. The review checks every external statement against the evidence available when it was made, the gap that let the September statement go unchallenged until hour 50 [@rw-assumptions]. Actions go to the owning teams' backlogs; actions of a level 1 or 2 incident more than a month overdue go to the executive committee, and the incident's techniques are replayed in the next purple team exercise [@rw-handbook-19-3].

The playbook keeps to four pages and twenty steps for the night [@rw-handbook-16-1] [@rw-assumptions]. It links to the recovery runbooks and the crisis plan for the days after [@rw-handbook-16-1]. It was first exercised with the executive committee in its first year [@rw-handbook-16-1]; it is now exercised in one of the two executive tabletops held each year, and reviewed after every level 1 or 2 use and at least every six months [@rw-assumptions]. The CISA #StopRansomware guide is the external reference for preparation and response [@rw-cisa].
