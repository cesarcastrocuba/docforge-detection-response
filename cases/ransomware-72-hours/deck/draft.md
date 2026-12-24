---
title: "We kept the north going and did not pay; our first statement was wrong"
subtitle: "The ransomware crisis of September and what the board is asked to keep funding"
author: "Chief information security officer"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-10-30"
topic: "The ransomware incident in the remaining data centre, its public statement and the revised ransomware playbook"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Board
# We kept the north going and did not pay; our first statement was wrong
The ransomware crisis of September and what the board is asked to keep funding

Note:
This is the board's review of the ransomware incident of September, a week after the incident was closed. The incident report, the review of the public statement and the outline of the revised ransomware playbook are in the papers. The facilitated review of the incident itself took place on 28 October, after the report was written: it confirmed the report's causes and added no action [@rw-assumptions].

---

<!-- layout: section -->
# The weekend
From a contractor's sign-in on Friday night to a restored warehouse on Sunday

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: 18 to 21 September
# Encryption came forty minutes after the first alert; the vault brought the north back

```diagram
type: incident-timeline
id: fig-deck-weekend
title: "Friday 18 to Monday 21 September"
alt: "Timeline. Friday 22:50: precursor alerts on a jump server. 23:30: the hypervisor cluster behind the northern distribution centre is encrypted. 23:45: the data centre is isolated and level 1 declared. Saturday 09:45: public holding statement. Saturday 19:45: label printing restored and the NIS2 early warning sent. Sunday 06:45: the northern warehouse system restored from the vault. Monday 01:45: a loyalty customer export found among the stolen files."
phases: [{id: attack, label: Attack}, {id: respond, label: Respond}, {id: recover, label: Recover}]
events: [{id: alert, time: "Fri 22:50", label: Precursor alerts, phase: attack}, {id: enc, time: "Fri 23:30", label: Cluster encrypted, phase: attack}, {id: iso, time: "Fri 23:45", label: Data centre isolated, kind: action, phase: respond}, {id: stmt, time: "Sat 09:45", label: Holding statement, kind: action, phase: respond}, {id: labels, time: "Sat 19:45", label: Labels back; early warning, kind: action, phase: recover}, {id: wms, time: "Sun 06:45", label: Warehouse system back, kind: milestone, phase: recover}, {id: found, time: "Mon 01:45", label: Loyalty export found, phase: recover}]
```

Source: [@rw-handbook, Section 17.6]

Note:
The adversary signed in through the legacy remote access service with an IT contractor's account and reached the isolated hypervisor management network through a jump server. The cluster hosted the northern warehouse system, label printing and two file servers. Payments, stores' own systems and the online store were not touched. The click and collect incident of 4 October is a separate case, still open, with its own review in November. The retainer worked on both and found no link between them.

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: 00:40 Saturday
# We chose manual picking and help from the south over waiting or paying

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Wait for recovery | No northern replenishment until restored | Empty fresh shelves within a day |
| Contingency picking and southern support {.highlight} | Printed picking for fresh lines; the south covers top lines | Reduced range; heavy manual effort |
| Pay for decryption | Negotiate with the adversary | Against the board's position; no guarantee; sanctions risk |

Source: [@rw-handbook, Section 17.6]

Note:
The board's position held: no payment, confirmed at hour 14 with counsel and the insurer. It held because the recovery vault made it credible, and the vault restored both label printing and the warehouse system.

---

<!-- layout: cards -->
Kicker: Impact
# Three million euros, a third of the stores short, and seven hours over our objective

## Stores
- A third of stores on reduced range
- Warehouse back at hour 31

## Money
- About 0.9 million euros of response
- About 2.1 million euros of lost sales

## People
- About 3,100 employees notified
- About 18,000 loyalty customers notified

Source: [@rw-handbook, Section 17.6]

Note:
The minimum viable company objective is 24 hours. Replenishment came back at hour 31 because the warehouse system's restore had not been rehearsed since a version upgrade early in September. Lost sales were mostly in the first two days.

---

<!-- layout: section -->
# What went wrong
A way in that should have closed, and a sentence that should not have been written

---

<!-- layout: content -->
Kicker: Entry
# A service due for retirement and one permitted path undid our isolation

- Legacy remote access still open, password only
- Jump server allowed into hypervisor management
- Jump servers excepted from automatic isolation
- A customer export left on a file server

Source: [@rw-handbook, Section 17.6]

Note:
The service, the path and the export come from the forensic findings; the exception list is a finding of the incident report. With automatic isolation, the jump server would have been cut off at 22:50, forty minutes before encryption.

---

<!-- layout: content -->
Kicker: Hour 10
# "No customer data has been affected" was added in a night-time review and proved false at hour 50

- The approved template does not say it
- Added in legal review; nobody checked the facts
- Correction drew more coverage than the incident
- Authority told why we had said the opposite

Source: [@rw-handbook, Section 17.6]

Note:
The review of the statement found the phrase came from good intentions under pressure, not from evidence. The list of stolen files contained the export from the first night; nobody had yet reviewed it for personal data.

---

<!-- layout: section -->
# What changed
The path is closed and the statements have a second signature

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: Done
# The way in is shut and the warehouse restore is now tested every quarter

## Access
- Legacy remote access shut two months early
- Hypervisor management only from admin workstations

## Recovery
- Warehouse restores in the quarterly tests
- Re-run after every upgrade

## Statements
- Forensic lead approves every statement
- Holding statement within the hour

Source: [@rw-handbook, Section 17.6]

Note:
Jump servers came off the automatic isolation exception list on 16 October. Three actions are still open; they have their own slide.

---

<!-- layout: content -->
Kicker: Playbook
# The ransomware playbook will start earlier and say less

- Precursors on hypervisors start it at once
- Jump servers isolated like any other server
- Stolen files checked for personal data from day one
- Shift plan within six hours

Source: [@rw-assumptions]

Note:
The revised playbook goes to the chief operating officer and the general counsel for approval in the first week of November. It keeps the short shape the executive committee exercised.

---

<!-- layout: content -->
Kicker: Still open
# Three actions are open and the authority may still ask questions

- Revised ransomware playbook, due 6 November
- Remote access paths reviewed by 27 November
- File servers searched for customer exports by 18 December
- Authority's file and insurance claim still open

Source: [@rw-assumptions]

Note:
The first is close to done: the playbook goes for approval next week. None of the three leaves a known path for the same adversary: the legacy service is gone and the jump server path removed. The authority's questions, if any, will focus on the hour-10 statement, which the notification explained.

---

<!-- layout: content -->
Kicker: What we ask
# Keep the vault's rehearsal programme funded at its current pace

- The vault is why we did not have to pay
- Our objective failed on a restore nobody had rehearsed
- Warehouse restores now re-run after every upgrade
- Decision asked: no cut to the rehearsal budget in 2027

Source: [@rw-handbook, Section 17.6]

Note:
The objective was missed on its first real test for a reason a rehearsal would have found. The board is asked to keep the vault's rehearsal programme at its current pace rather than trim it now that the vault has proved itself.

---

<!-- layout: closing -->
# The vault held; the next statement waits for the facts
Next: the revised playbook in November and the file server search in December
