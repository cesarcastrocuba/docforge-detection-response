---
title: "Incident Postmortem: The holding statement that had to be corrected"
subtitle: "COM-2026-007, part of the response to INC-2026-039, 19 to 23 September 2026 (illustrative)"
doc_type: postmortem
incident_id: "COM-2026-007"
service: "Crisis communication"
severity: sev2
status: final
authors:
  - "Communications lead"
  - "Business continuity manager"
  - "Incident response lead"
date: "2026-10-09"
started: "2026-09-19T09:45:00+02:00"
detected: "2026-09-21T01:45:00+02:00"
mitigated: "2026-09-21T09:30:00+02:00"
resolved: "2026-09-23T10:00:00+02:00"
language: en
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Communications lead"
  reviewers:
    - "General counsel"
    - "Data protection officer"
    - "Retainer firm's lead examiner"
  approvers:
    - "Chief operating officer"
  history:
    - version: "1.0.0"
      date: "2026-10-09"
      author: "Communications lead"
      changes: "Final version after the facilitated review of 2 October 2026"
---

# Summary {#sec-summary}

At hour 10 of the ransomware crisis, the retailer's public holding statement said that no customer data had been affected. At hour 50 forensic review of the stolen files found an export of about 18,000 loyalty customers' names and email addresses on one of the encrypted file servers. The retailer corrected its statement, notified the supervisory authority with an explanation and notified the customers; the correction drew more press coverage than the original incident [@rw-handbook-17-6]. This review covers the statement, not the intrusion, which the incident report of INC-2026-039 will cover. Dates and times the handbook does not give are illustrative. The template's SEV-2 means only that this review follows the level 2 review rules, as part of level 1 incident INC-2026-039 [@rw-assumptions]. It carries no severity of its own.

<!-- postmortem-metrics -->

The time to detect runs from publication to the forensic finding. The phrase was wrong from the moment it was published; nobody could have known it was wrong before the list of stolen files was reviewed, but nobody could have known it was right either.

<!-- standards -->

The review followed the retailer's blameless format and its trained facilitators, the same as site reliability engineering uses, and names roles, not people [@rw-handbook-19-1]. It was held on 2 October, seven working days after customers were told and two later than the retailer's rule allows, because people it needed were resting after the crisis week [@rw-assumptions]. Legal counsel agreed that this open summary carries the lessons and the actions, while the detailed analysis stays privileged [@rw-handbook-19-1].

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Statement live with the wrong claim | 47 hours 45 minutes, from Saturday 09:45 to Monday 09:30 |
| Customers whose data the claim covered | About 18,000 loyalty customers, names and email addresses |
| Media | The correction drew more coverage than the original incident |
| Regulators | The supervisory authority's notification had to explain the contradiction |
| Customer contact | About 4,500 calls in the week after the customer notice, against about 2,800 forecast |

: Impact {#tbl-impact}

The claim, the count and the press effect are those of the crisis record [@rw-handbook-17-6]; the duration follows from the times, and the call volumes come from customer service [@rw-assumptions]. The customers' data had left before the statement; the statement did not change what they lost, it changed whether they could believe what the retailer told them next.

# Root Causes {#sec-root_causes}

The phrase was added during legal review late at night and departed from the approved template [@rw-handbook-17-6]. The template had been rewritten after the first executive exercise precisely to remove that phrase [@rw-handbook-17-3]. The review found that the system around the statement let a careful person make a reasonable-sounding addition that nobody with the facts checked.

| Category | Contributing factor | Evidence |
| :--- | :--- | :--- |
| Process | The approval chain for external statements was communications, legal and the crisis lead. Nobody in it held the forensic facts, and nobody was asked whether each claim was supported [@rw-assumptions] | Statement drafts and approval at 09:30 |
| Process | The rule that every notification cites the fact sheet version it was drafted from covered notifications, not public statements; fact sheet version 2 said the data taken was unknown [@rw-handbook-18-3] [@rw-assumptions] | Fact sheet version 2 at 03:45 |
| Process | The template did not separate customer systems from customer data. The reasoning behind the phrase, that customer systems run in the cloud and were not reached, was true; the conclusion drawn from it was not [@rw-assumptions] | Legal review comments at 03:10 |
| Organization | Exports of customer data on operations file servers were invisible to the data inventory, so "customer data" seemed to mean "customer systems" [@rw-handbook-17-6] [@rw-assumptions] | Loyalty export found at 01:45 Monday |
| People | The statement was reviewed at 03:10, hour 3, by people who had been working since Friday evening, with no shift plan yet [@rw-handbook-17-2] [@rw-assumptions] | Crisis decision log |
| Process | The prepared statement for a leak site posting, issued at hour 36, repeated that customer systems were not affected and left the hour-10 claim standing; it went through the same chain, and nobody compared either statement with the fact sheet [@rw-assumptions] | Statement drafts at hour 36 |

: Contributing factors {#tbl-factors}

The categories follow the review template; each factor cites the evidence in the case [@rw-handbook-19-2].

The holding statement was also slow. A holding statement that says the organization is aware, is investigating, has engaged experts and will provide updates can go out within an hour of a declaration [@rw-handbook-17-3]. This one was drafted from the template at 01:30, gained the phrase in legal review at 03:10 and then waited for the crisis lead's approval at the morning meeting; it took ten hours, and a draft held overnight invites additions [@rw-assumptions].

# Trigger {#sec-trigger}

The trigger was the publication at 09:45 on Saturday of a statement whose claim the evidence could not yet support. The principle the claim broke is simple: never claim what the evidence cannot yet show, and say "we are investigating whether" rather than "no" [@rw-handbook-17-3].

```diagram
type: swimlane
orientation: landscape
id: fig-statement-gate
title: "How an external statement is approved now"
alt: "Swimlane with four lanes. The communications lead drafts from the approved template. Legal counsel reviews it. The forensic lead checks every factual claim against the current fact sheet. If a claim does not match, the communications lead rewrites it and it goes back to the forensic lead's check. If every claim matches, the crisis lead approves the statement."
lanes:
  - {id: comms, label: Communications lead}
  - {id: legal, label: Legal counsel}
  - {id: forensic, label: Forensic lead}
  - {id: crisis, label: Crisis lead}
steps:
  - {id: draft, lane: comms, kind: task, label: "Draft from the template", at: 0}
  - {id: review, lane: legal, kind: task, label: "Legal review", at: 1}
  - {id: check, lane: forensic, kind: decision, label: "Facts match?", at: 2}
  - {id: rewrite, lane: comms, kind: task, label: "Rewrite the claim", at: 3}
  - {id: approve, lane: crisis, kind: task, label: "Approve and publish", at: 2}
flows:
  - {from: draft, to: review}
  - {from: review, to: check}
  - {from: check, to: rewrite, label: "no"}
  - {from: check, to: approve, label: "yes"}
  - {from: rewrite, to: check}
```

@fig-statement-gate shows the chain in force since the review: the forensic lead checks every factual claim against the current fact sheet before the crisis lead approves, and a departure from the template needs the communications lead's and the forensic lead's agreement [@rw-handbook-17-6]. The rule was already agreed at the review of 2 October and had its first use two days later, when click and collect was suspended after a separate incident, INC-2026-044. The storefront notice went out within ten minutes of the decision with the forensic lead's check, and the apology for the wrong text messages the same evening; neither had to be corrected [@rw-assumptions].

# Resolution {#sec-resolution}

The forensic lead told the incident commander and the communications lead within 45 minutes of the finding. At 06:00 the crisis team decided to correct the statement before the notification to the supervisory authority, rather than let the authority read the contradiction first [@rw-assumptions]. The correction at 09:30 said what was taken, whose data it was, what the retailer was doing and when customers would hear from it; the forensic lead approved it for accuracy, anticipating the rule the review adopted. The notification at hour 60 explained the earlier statement; the customers were notified on Wednesday with plain-language notices and customer service scripts [@rw-handbook-18-5] [@rw-handbook-17-6].

# Detection {#sec-detection}

The wrong claim was found by the process that should have been asked before it was made: the review of the stolen file list for personal data [@rw-handbook-16-1]. Nobody looked for statements that the forensic findings contradicted. The prepared statement at hour 36 was a missed chance: it was drafted and approved without checking whether the hour-10 claim still held. The forensic lead recognised the conflict because the communications lead had circulated the statement in the crisis channel [@rw-assumptions]. Detection was a matter of luck as much as process, which is why CO-08 adds the scenario to the next executive exercise.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

CO-01, CO-02 and CO-04 are also on the corrective action list kept in the INC-2026-039 case, as it stood on 9 October, as CA-04 and CA-09, CO-06 as CA-10 and CO-07 as CA-06 [@rw-assumptions]. Actions from level 1 incidents overdue by more than a month go to the executive committee [@rw-handbook-19-3]. CO-01, CO-02 and CO-04 are marked done because they are in force; their verification waits for the executive exercise of March 2027 [@rw-assumptions].

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The forensic review of the stolen file list was thorough enough to find one export among many files, within 50 hours.
- The crisis team corrected the statement itself, before a regulator or a journalist did.
- The notification to the supervisory authority explained the contradiction openly and met its deadline [@rw-gdpr].
- Store managers and staff heard nothing that had to be retracted: their scripts came from templates and said only what was known [@rw-handbook-17-6] [@rw-assumptions].

## What went wrong {#sec-went_wrong}

- A phrase the retailer had deliberately removed from its template came back through review at 03:10.
- The approval chain checked tone and legal exposure, not facts.
- The holding statement took ten hours instead of one.
- The fact sheet existed and said the right thing; neither statement was checked against it.

## Where we got lucky {#sec-got_lucky}

- The leak site samples at hour 36 were employee documents, not the loyalty export; had the adversary published the export first, the retailer would have learned of its error from the press [@rw-assumptions].
- The forensic lead happened to read the statement in the crisis channel.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Crisis decision log and statement drafts of INC-2026-039, with the approval at 09:30.
- Fact sheet versions 2 and 6.
- The retainer's interim note on the stolen file list, held under legal privilege.
- Media monitoring summary for 19 to 25 September.
- Case INC-2026-039 with its corrective action list.
