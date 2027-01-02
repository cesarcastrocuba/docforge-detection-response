# Incident Postmortem: The holding statement that had to be corrected

*COM-2026-007, part of the response to INC-2026-039, 19 to 23 September 2026 (illustrative)*

2026-10-09
<a id="sec-summary"></a>

# Summary

At hour 10 of the ransomware crisis, the retailer's public holding statement said that no customer data had been affected. At hour 50 forensic review of the stolen files found an export of about 18,000 loyalty customers' names and email addresses on one of the encrypted file servers. The retailer corrected its statement, notified the supervisory authority with an explanation and notified the customers; the correction drew more press coverage than the original incident [1]. This review covers the statement, not the intrusion, which the incident report of INC-2026-039 will cover. Dates and times the handbook does not give are illustrative. The template's SEV-2 means only that this review follows the level 2 review rules, as part of level 1 incident INC-2026-039 [2]. It carries no severity of its own.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 1d 16h |
| Time to mitigate | Detected → Mitigated | 7h 45m |
| Time to resolve | Mitigated → Resolved | 2d 30m |
| Total duration | Started → Resolved | 4d 15m |
| Impact duration | Started → Mitigated | 1d 23h 45m |

The time to detect runs from publication to the forensic finding. The phrase was wrong from the moment it was published; nobody could have known it was wrong before the list of stolen files was reviewed, but nobody could have known it was right either.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The review followed the retailer's blameless format and its trained facilitators, the same as site reliability engineering uses, and names roles, not people [3]. It was held on 2 October, seven working days after customers were told and two later than the retailer's rule allows, because people it needed were resting after the crisis week [2]. Legal counsel agreed that this open summary carries the lessons and the actions, while the detailed analysis stays privileged [3].

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Statement live with the wrong claim | 47 hours 45 minutes, from Saturday 09:45 to Monday 09:30 |
| Customers whose data the claim covered | About 18,000 loyalty customers, names and email addresses |
| Media | The correction drew more coverage than the original incident |
| Regulators | The supervisory authority's notification had to explain the contradiction |
| Customer contact | About 4,500 calls in the week after the customer notice, against about 2,800 forecast |

The claim, the count and the press effect are those of the crisis record [1]; the duration follows from the times, and the call volumes come from customer service [2]. The customers' data had left before the statement; the statement did not change what they lost, it changed whether they could believe what the retailer told them next.

<a id="sec-root_causes"></a>

# Root Causes

The phrase was added during legal review late at night and departed from the approved template [1]. The template had been rewritten after the first executive exercise precisely to remove that phrase [4]. The review found that the system around the statement let a careful person make a reasonable-sounding addition that nobody with the facts checked.

<a id="tbl-factors"></a>**Table 3.** Contributing factors

| Category | Contributing factor | Evidence |
| :--- | :--- | :--- |
| Process | The approval chain for external statements was communications, legal and the crisis lead. Nobody in it held the forensic facts, and nobody was asked whether each claim was supported [2] | Statement drafts and approval at 09:30 |
| Process | The rule that every notification cites the fact sheet version it was drafted from covered notifications, not public statements; fact sheet version 2 said the data taken was unknown [5] [2] | Fact sheet version 2 at 03:45 |
| Process | The template did not separate customer systems from customer data. The reasoning behind the phrase, that customer systems run in the cloud and were not reached, was true; the conclusion drawn from it was not [2] | Legal review comments at 03:10 |
| Organization | Exports of customer data on operations file servers were invisible to the data inventory, so "customer data" seemed to mean "customer systems" [1] [2] | Loyalty export found at 01:45 Monday |
| People | The statement was reviewed at 03:10, hour 3, by people who had been working since Friday evening, with no shift plan yet [6] [2] | Crisis decision log |
| Process | The prepared statement for a leak site posting, issued at hour 36, repeated that customer systems were not affected and left the hour-10 claim standing; it went through the same chain, and nobody compared either statement with the fact sheet [2] | Statement drafts at hour 36 |

The categories follow the review template; each factor cites the evidence in the case [7].

The holding statement was also slow. A holding statement that says the organization is aware, is investigating, has engaged experts and will provide updates can go out within an hour of a declaration [4]. This one was drafted from the template at 01:30, gained the phrase in legal review at 03:10 and then waited for the crisis lead's approval at the morning meeting; it took ten hours, and a draft held overnight invites additions [2].

<a id="sec-trigger"></a>

# Trigger

The trigger was the publication at 09:45 on Saturday of a statement whose claim the evidence could not yet support. The principle the claim broke is simple: never claim what the evidence cannot yet show, and say "we are investigating whether" rather than "no" [4].

<a id="fig-statement-gate"></a>

![Swimlane with four lanes. The communications lead drafts from the approved template. Legal counsel reviews it. The forensic lead checks every factual claim against the current fact sheet. If a claim does not match, the communications lead rewrites it and it goes back to the forensic lead's check. If every claim matches, the crisis lead approves the statement.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: How an external statement is approved now

[Figure 1](#fig-statement-gate) shows the chain in force since the review: the forensic lead checks every factual claim against the current fact sheet before the crisis lead approves, and a departure from the template needs the communications lead's and the forensic lead's agreement [1]. The rule was already agreed at the review of 2 October and had its first use two days later, when click and collect was suspended after a separate incident, INC-2026-044. The storefront notice went out within ten minutes of the decision with the forensic lead's check, and the apology for the wrong text messages the same evening; neither had to be corrected [2].

<a id="sec-resolution"></a>

# Resolution

The forensic lead told the incident commander and the communications lead within 45 minutes of the finding. At 06:00 the crisis team decided to correct the statement before the notification to the supervisory authority, rather than let the authority read the contradiction first [2]. The correction at 09:30 said what was taken, whose data it was, what the retailer was doing and when customers would hear from it; the forensic lead approved it for accuracy, anticipating the rule the review adopted. The notification at hour 60 explained the earlier statement; the customers were notified on Wednesday with plain-language notices and customer service scripts [8] [1].

<a id="sec-detection"></a>

# Detection

The wrong claim was found by the process that should have been asked before it was made: the review of the stolen file list for personal data [9]. Nobody looked for statements that the forensic findings contradicted. The prepared statement at hour 36 was a missed chance: it was drafted and approved without checking whether the hour-10 claim still held. The forensic lead recognised the conflict because the communications lead had circulated the statement in the crisis channel [2]. Detection was a matter of luck as much as process, which is why CO-08 adds the scenario to the next executive exercise.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| CO-01 · Add the forensic lead to the approval of every external statement, for factual accuracy; in force since 9 October, verified at the executive exercise of March 2027 | P0 · Prevent |
| CO-02 · Require the communications lead's and the forensic lead's agreement for any departure from an approved template; in force since 9 October, verified by the statement log of the March 2027 exercise | P0 · Prevent |
| CO-03 · Make every external statement cite the fact sheet version it was drafted from, as notifications already do; verified by an audit of the next three statements | P1 · Prevent |
| CO-04 · Publish the holding statement from the template within an hour of a level 1 declaration, without new assertions; in force since 9 October, verified at the executive exercise of March 2027 | P1 · Mitigate |
| CO-05 · Separate customer systems from customer data in every template, so that a statement about one is never read as the other; verified by the template review | P1 · Prevent |
| CO-06 · Propose a shift plan for the crisis team, legal and communications within six hours of a crisis likely to last over a day; verified in the next exercise | P1 · Process |
| CO-07 · Find and remove exports of customer data on file servers and block them outside approved systems; verified by a scan with no finding | P1 · Prevent |
| CO-08 · Add an inject to the next executive exercise in which forensics contradicts a published statement; verified by the exercise report | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| CO-01 | Communications lead | 2026-10-09 | Done | CRI-114 |
| CO-02 | Communications lead | 2026-10-09 | Done | CRI-115 |
| CO-03 | Communications lead | 2026-10-16 | Open | CRI-116 |
| CO-04 | Communications lead | 2026-10-09 | Done | CRI-117 |
| CO-05 | Communications lead | 2026-10-16 | Open | CRI-118 |
| CO-06 | Business continuity manager | 2026-10-30 | Open | BCM-81 |
| CO-07 | Data protection officer | 2026-12-18 | Open | DPO-63 |
| CO-08 | Business continuity manager | 2027-03-26 | Open | BCM-82 |

CO-01, CO-02 and CO-04 are also on the corrective action list kept in the INC-2026-039 case, as it stood on 9 October, as CA-04 and CA-09, CO-06 as CA-10 and CO-07 as CA-06 [2]. Actions from level 1 incidents overdue by more than a month go to the executive committee [10]. CO-01, CO-02 and CO-04 are marked done because they are in force; their verification waits for the executive exercise of March 2027 [2].

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The forensic review of the stolen file list was thorough enough to find one export among many files, within 50 hours.
- The crisis team corrected the statement itself, before a regulator or a journalist did.
- The notification to the supervisory authority explained the contradiction openly and met its deadline [11].
- Store managers and staff heard nothing that had to be retracted: their scripts came from templates and said only what was known [1] [2].

<a id="sec-went_wrong"></a>

## What went wrong

- A phrase the retailer had deliberately removed from its template came back through review at 03:10.
- The approval chain checked tone and legal exposure, not facts.
- The holding statement took ten hours instead of one.
- The fact sheet existed and said the right thing; neither statement was checked against it.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The leak site samples at hour 36 were employee documents, not the loyalty export; had the adversary published the export first, the retailer would have learned of its error from the press [2].
- The forensic lead happened to read the statement in the crisis channel.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -9:05 00:40+02:00 | The crisis team convenes in the out-of-band tenant; the communications lead is asked for a holding statement | Crisis decision log |
| -8:15 01:30+02:00 | The communications lead drafts the holding statement from the ransomware template: aware, investigating, experts engaged, updates to follow | Statement drafts |
| -6:35 03:10+02:00 | Legal review adds that no customer data has been affected, reasoning that customer systems run in the cloud and were not reached | Statement drafts |
| -6:00 03:45+02:00 | Fact sheet version 2: data claimed 300 GB, contents unknown; the file servers hold employee data; the holding statement draft is not checked against it | Fact sheet |
| -0:15 09:30+02:00 | At the morning crisis meeting the crisis lead approves the statement; the forensic lead is not in the approval chain | Crisis decision log |
| +0:00 09:45+02:00 | The holding statement is published on the website and social channels | Website change log |
| +26:00 2026-09-20 11:45+02:00 | Samples of employee documents appear on the leak site; staff are told first; the prepared statement acknowledges employee data and repeats that customer systems were not affected | Website change log |
| +30:00 2026-09-20 15:45+02:00 | Regional press covers empty shelves in the north; spokesperson interviews | Media monitoring |
| +40:00 2026-09-21 01:45+02:00 | Review of the list of stolen files finds an export of about 18,000 loyalty customers' names and email addresses on a file server | Forensic interim note |
| +40:45 2026-09-21 02:30+02:00 | The forensic lead tells the incident commander and the communications lead; fact sheet version 6 records the export | Fact sheet |
| +44:15 2026-09-21 06:00+02:00 | The crisis team decides to correct the statement before the notification to the supervisory authority | Crisis decision log |
| +47:45 2026-09-21 09:30+02:00 | The correction is published, approved by the forensic lead for accuracy | Website change log |
| +50:00 2026-09-21 11:45+02:00 | The supervisory authority is notified, with an explanation of the hour-10 statement | Notification register |
| +96:15 2026-09-23 10:00+02:00 | About 18,000 loyalty customers are notified; customer service has scripts and a volume forecast | Notification register |
| +316:15 2026-10-02 14:00+02:00 | Facilitated review of the statement with communications, legal, forensics and the crisis lead | Review record |

<a id="sec-supporting_information"></a>

# Supporting Information

- Crisis decision log and statement drafts of INC-2026-039, with the approval at 09:30.
- Fact sheet versions 2 and 6.
- The retainer's interim note on the stolen file list, held under legal privilege.
- Media monitoring summary for 19 to 25 September.
- Case INC-2026-039 with its corrective action list.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.6: Worked Example — Seventy-Two Hours of a Ransomware Crisis*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
2. DocForge detection and incident response examples (2026). *Seventy-two hours of a ransomware crisis case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ransomware-72-hours/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.1: Blameless Reviews for Security Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.3: Customer, Staff and Media Communication*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.3: Evidence and Records*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.2: Executive Decisions Under Pressure*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch17-crisis-management-communication.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.2: Causes and Contributing Factors*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.5: Notifying Customers and Partners*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 16.1: Ransomware and Extortion*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch16-incident-playbooks.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.3: Tracking Improvements*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
11. European Parliament and Council of the European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 33 and 34*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
