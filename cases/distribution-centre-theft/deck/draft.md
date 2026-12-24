---
title: "The distribution centre theft: three and a half hours, five clocks"
subtitle: "What happened in one June night, what it cost, and the five conditions behind it"
author: "Chief information security officer"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-07-18"
topic: "An intrusion and data theft at a distribution centre, from the first alert to the notifications"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Executive committee
# The distribution centre theft: three and a half hours, five clocks
What happened in one June night, what it cost, and the five conditions behind it

Note:
This is the review of the incident for the executive committee, a week after the final report to the national CSIRT. The register of the risks it exposed goes to the logistics board next week.

---

<!-- layout: section -->
# The night
From one alert to a scoped incident

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: 11 and 12 June
# One alert at 23:40 became a scoped, contained intrusion by 03:10

```diagram
type: incident-timeline
id: fig-deck-night
title: "The first three and a half hours"
alt: "Timeline. At 23:40 an alert fires for credential access on a distribution centre server. Minutes later the MDR analyst finds a remote service created on a second server by a service account. At 00:25 the on-call incident commander declares level 2 and chooses silent partial containment: known adversary addresses blocked, accounts watched. Scoping finds nine hosts, two accounts, the file transfer server as entry point and 1.2 GB of manifests already sent. At 03:10 all nine hosts are isolated together, both accounts disabled, the file transfer server taken offline and carriers moved to the backup route; the incident becomes level 1."
phases: [{id: detect, label: Detect}, {id: scope, label: Scope silently}, {id: contain, label: Contain}]
events: [{id: alert, time: "2025-06-11 23:40", label: Credential access alert, phase: detect}, {id: svc, time: "2025-06-11 23:46", label: Remote service on a second server, phase: detect}, {id: l2, time: "2025-06-12 00:25", label: Level 2; silent containment, kind: action, phase: scope}, {id: block, time: "2025-06-12 00:30", label: Adversary addresses blocked, kind: action, phase: scope}, {id: found, time: "2025-06-12 03:00", label: Nine hosts and two accounts, phase: scope}, {id: together, time: "2025-06-12 03:10", label: All contained together, kind: milestone, phase: contain}, {id: l1, time: "2025-06-12 03:10", label: Level 1, kind: action, phase: contain}]
```

Source: [@dc-handbook, Section 12.6]

Note:
The analyst found the second step by asking what the account did next, one of the standard triage questions shared with the MDR provider. The commander chose not to isolate the first host at once: an adversary with administrative rights who sees one host cut off uses the others.

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: 00:25
# Isolating one host would have warned the adversary; isolating the site would have stopped shipping

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Isolate the alerting server | Contain the known host now | Adversary elsewhere changes tactics |
| Isolate the whole site | Cut it off until scoped | Stops shipping beyond tolerance |
| Silent scoping, then contain together {.highlight} | Block known infrastructure, watch accounts, contain at once | Hours of exposure; a disciplined night team |

Source: [@dc-handbook, Section 12.6]

Note:
The commander blocked the adversary's known addresses at once, so nothing more could go to them while the team scoped. Outbound shipping never stopped: carriers moved to the backup exchange route at 03:10.

---

<!-- layout: cards -->
Kicker: Impact
# About 85,000 customers' names and addresses left; shipping continued with several hours of disruption

## Data
- 1.2 GB of manifests sent
- About 85,000 customers' names and delivery addresses

## Operations
- Outbound shipping never stopped
- Replenishment and home delivery disrupted for several hours

## Not affected
- No payment data
- Not stored on those servers

Source: [@dc-handbook, Section 18.6]

Note:
The theft happened before the first alert; the response could limit the adversary's stay, not undo the transfer. Payment data was ruled out by the forensic examination of the servers, not assumed. Lorries kept leaving on the backup exchange route from 03:10, but shipment files had to be sent to the carriers again, so some store replenishment and home deliveries ran hours late.

---

<!-- layout: section -->
# The clocks
Five notification deadlines from one moment of awareness

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: From 03:10 on 12 June
# Every deadline was met; one notice did not use the fact sheet

## Day one
- Insurer at 04:30
- NIS2 early warning, 14:00

## Day three
- Supervisory authority, 11:00
- NIS2 notification, 16:00

## Later
- Customers on day seven
- NIS2 final report, day 29

Source: [@dc-handbook, Section 18.6]

Note:
Waiting for final forensic results would have missed the early warning; notifying everyone on day one would have sent customers notices with an uncertain scope. About 12,000 customers without an email address received a letter. Customer service took about 6,000 calls that week, within the capacity planned.

---

<!-- layout: content -->
Kicker: What went wrong
# We told two authorities two different numbers

- Supervisory authority: about 85,000 customers
- CSIRT, five hours later: about 92,000 "records"
- The second counted duplicate entries
- Both authorities asked which was right

Source: [@dc-handbook, Section 18.6]

Note:
The compliance team drafted the NIS2 notification from the forensic interim report, not from the fact sheet the data protection officer used. Every level 1 and level 2 incident now has a fact sheet of record with each figure's derivation, and every notification cites the version it was drafted from.

---

<!-- layout: content -->
Kicker: What went wrong
# A second foothold stayed two days because we scoped one site

- Scoping searched the first site's tools and addresses
- The administrator account was traced at that site only
- A technique hunt found a tenth host at another site
- Now: accounts traced estate-wide, techniques searched

Source: [@dc-handbook, Section 12.6]

Note:
The tenth host had a different remote access tool, installed with the same administrator account before it was disabled. A search for tools would never have found it; a search for what the account did, everywhere, did. Every compromised account is now traced across the estate, and both of the incident's movement steps, the service account's and the administrator's, become one detection that runs at every site from August.

---

<!-- layout: section -->
# Why it was possible
Four conditions behind the theft, one behind the delay

---

<!-- layout: cards -->
Kicker: Root cause
# An exposed server, a roaming account, old files and an unseen upload; then a narrow scope

## Entry and movement
- File transfer server exploited
- Service account reused

## Theft
- No alert on 1.2 GB leaving
- Manifests kept after delivery

## Response
- Scope stopped at one site
- Two days for a tenth host

Source: [@dc-assumptions]

Note:
The analysis of why each step was possible comes from the post-incident review. The logistics board receives the risk register with an owner and a measure for each condition.

---

<!-- layout: content -->
Kicker: What we ask
# Fund the remaining treatments, and measure them, not their tickets

- Exchange servers only behind the supplier access gateway
- Service accounts lose rights they never use
- An alert on large uploads from servers
- Manifests deleted 30 days after delivery

Source: [@dc-assumptions]

Note:
A risk in the register closes only when its measure is met once: a replayed upload alerts, the daily test of the incident's two steps passes at every site, no manifest on a warehouse server is older than 30 days.

---

<!-- layout: closing -->
# Contained in hours; next time across every site
Next: the distribution centre risk register at the logistics board
