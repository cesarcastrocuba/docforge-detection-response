---
title: "Security operations: the hybrid model after its second full year"
subtitle: "Night containment in about 40 minutes, most incidents found by us, and one lesson about whose logs they are"
author: "Chief information security officer"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-11-27"
topic: "Reviewing a hybrid security operations model with an MDR provider"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Executive committee review
# Security operations: the hybrid model after its second full year
Night containment in about 40 minutes, most incidents found by us, and one lesson about whose logs they are

Note:
In April 2024 this committee approved a hybrid model: our own team by day, an MDR provider at night with authority set by asset class. The provider's three-year contract ends on 30 June 2027, and the committee asked for a review before deciding what follows it [@soc-assumptions].

---

<!-- layout: section -->
# Where we started
Covered at night on paper only

---

<!-- layout: cards -->
Kicker: Early 2024
# Our nights were covered by a mailbox that nobody read until morning

## The notices
- 312 a year, 41 high
- About 9 hours to action

## The reach
- Endpoint only
- No identity, no cloud

## The result
- 2 of 8 significant incidents
- Found by us

Source: [@soc-handbook, Section 23.6]

Note:
The old provider met its service levels every month, because its contract measured notification, not containment. Six of the eight significant incidents of the year before were reported to us by someone else.

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: April 2024
# We chose the model that kept business context and the authority to act inside

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| In-house around the clock | About 11 more analysts | 0.9 M euros a year more; a year to hire |
| Fully managed | MDR does everything | Loses business context |
| Hybrid with MDR {.highlight} | Our days, engineering and command; MDR nights | Seams to design and exercise |

Source: [@soc-handbook, Section 2.6]

Note:
The in-house option would have left the nights uncovered through a year of hiring. The fully managed option would have given away the judgment about whether an alert on a warehouse system matters on a Saturday in November.

---

<!-- layout: cards -->
Kicker: The design
# The provider acts alone at night only where a wrong action is cheap

## Acts at once
- Employee laptops and accounts
- Email and web blocks

## Calls us first
- Supplier gateway, store servers
- Warehouses, service accounts

## Never acts
- Payment systems
- Payment provider's procedure

Source: [@soc-handbook, Section 2.6]

Note:
Isolating a laptop by mistake costs one employee an hour. Isolating a store server stops a store's receipts. Those decisions go to our on-call incident commander, who knows the business and can be woken up.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Coverage
# Every hour has someone who can act, and the riskiest calls stay ours

```diagram
type: coverage-matrix
id: fig-deck-hours
title: "Who can act, by time of day"
legend: none
alt: "Coverage matrix with three columns. During internal day shifts on weekdays and at weekends, triage, pre-authorized containment, store and warehouse decisions and detection tuning are fully covered. At night, triage and pre-authorized containment are fully covered by the MDR provider, store and warehouse decisions are partly covered because they need a call to the internal on-call, and detection tuning is not done."
columns:
  - {id: weekday, label: "Weekday shifts", items: [{label: Triage, coverage: full}, {label: Laptop and account containment, coverage: full}, {label: Store and warehouse decisions, coverage: full}, {label: Detection tuning, coverage: full}]}
  - {id: weekend, label: "Weekend shifts", items: [{label: Triage, coverage: full}, {label: Laptop and account containment, coverage: full}, {label: Store and warehouse decisions, coverage: full}, {label: Detection tuning, coverage: full}]}
  - {id: night, label: "Nights, MDR", items: [{label: Triage, coverage: full}, {label: Laptop and account containment, coverage: full}, {label: Store and warehouse decisions, coverage: partial}, {label: Detection tuning, coverage: none}]}
```

Source: [@soc-handbook, Section 2.4]

Note:
Internal shifts run from 7 a.m. to 9 p.m. on weekdays and 9 a.m. to 5 p.m. at weekends. At night, store and warehouse decisions need a call to the on-call incident commander, which is why they show as partial. Detection tuning is a day job by design.

---

<!-- layout: content -->
Kicker: August 2024
# In August an alert waited five hours in a mailbox nobody watched

- 2 a.m.: anomalous sign-ins at the supplier gateway
- The runbook still pointed to the old shared mailbox
- The on-call was paged at 7 a.m., five hours later
- Now: paged call, second escalation, monthly test page

Source: [@soc-handbook, Section 2.6]

Note:
The session was a supplier engineer on a new device, but the gap was real. We also added a joint night exercise with the provider every quarter. The playbook for supplier gateway sessions was rewritten within eight days.

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: Before peak trading 2024
# Exercises cut the time to declare a level 1 incident from 95 minutes to 20

## September 2024
- 95 minutes to declare
- We debated the criteria

## November 2024
- 20 minutes to declare
- Target was within 30

## What else it found
- Out-of-band sign-in failed
- Now on its own identity

Source: [@soc-handbook, Section 4.6]

Note:
The times run from the first alert of the scenario. The 30-minute target counts from the inject that met the criteria, which in September took 65 minutes. The plan's criteria were simplified between the two tabletops. In the second, the facilitator took the corporate identity provider away, and nobody could reach the out-of-band tenant, because it used the same sign-in. It now has its own accounts and hardware keys, tested every quarter. The exercises also found that nobody owned the decision to isolate every store at once; the chief operating officer does now.

---

<!-- layout: section -->
# Two years on
What the model delivered

---

<!-- layout: cards -->
Kicker: Response
# At night we now contain in about 40 minutes instead of nine hours

## Night containment
- About 9 hours before
- About 40 minutes now

## Escalations
- 78% justified
- Target at least 70%

## The team
- Attrition 3 of 9 before
- 1 of 14 now

Source: [@soc-handbook, Section 23.6]

Note:
Night containment here means the provider's pre-authorized action on overnight high-severity alerts. For significant incidents the scorecard counts an incident as contained only when every known access path is removed, which takes longer. The justified-escalation measure keeps the provider from meeting its time targets by escalating everything.

---

<!-- layout: cards -->
Kicker: Detection
# We now find most of our significant incidents ourselves

## Found by us
- 2 of 8 at the baseline
- 9 of 11 in two years

## Validated alerting
- 9 of 30 techniques emulated
- 38 of 42 profiled now

## What moved it
- Detections as our own code
- Hunting and intelligence inside

Source: [@soc-handbook, Section 23.6]

Note:
The two years run from July 2024 to June 2026. The coverage figures are not the same denominator: the baseline emulated 30 priority techniques, and the threat profile now lists 42. The direction is clear either way. None of this content belongs to a provider; it lives in our own repository.

---

<!-- layout: content -->
Kicker: Cost
# The model adds about half a million euros a year; three of the five extra posts moved from IT

- MDR service: 0.4 M a year, against 0.15 M before
- Two new detection engineers: about 0.24 M
- Three platform staff moved from IT: about 0.36 M, not new
- Transition: about 60 person-days, once

Source: [@soc-assumptions]

Note:
Security operations' own budget grew by about 0.85 million a year: 0.25 for the night service and 0.6 for five more staff. The three platform engineers came from IT with their budget, so the company pays about 0.49 million more. The like-for-like comparison is night cover with night cover: 0.25 million more for the provider, against the 0.9 million more that in-house shifts were estimated at in April 2024.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: This autumn
# In two level 1 incidents the provider called within minutes, and the damage was faster than a call

- 18 September: alert 22:50, call 23:05, encryption 23:30
- 4 October: databases deleted 05:40, alert 05:52, page 06:00
- Both systems were call-first or outside the table
- A call is too slow when the harm takes minutes

Source: [@soc-assumptions]

Note:
Both incidents were found by our own detections, and both calls met the service levels. On 18 September the jump server was excepted from automatic isolation, so the provider had to phone. On 4 October the provider contained the engineer's account and laptop alone in 18 minutes, but the cloud role waited for our commander until minute 28. The October postmortem also found an earlier warning that alerted nobody, two blocked calls against our central backups; that was a gap in our own detections, now closed. The board has the incident report on the first, and the risk committee receives the postmortem on the second next week; what they mean for this committee is the authority table.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: The lesson
# We lost 13 months of logs because nobody asked for them back

- The old provider held our firewall and proxy logs
- Its contract let it delete them 30 days after exit
- A later investigation needed them; they were gone
- One question about a web shell has no answer

Source: [@soc-handbook, Section 23.6]

Note:
When the hunts in the acquired estate found the web shell on the old webshop server, with a dwell time of about seven months, the investigation needed proxy logs from that period to see what the adversary downloaded and from where. The server was the acquired chain's and the archive held our own traffic, so it could not have answered everything. It could have shown whether the adversary's addresses and download sites had also appeared in our network. Nobody had asked the old provider for an export before it deleted them. The operating model of April 2024 noted that the provider archived these logs for 13 months while our own SIEM kept 30 days. Its exit plan covered the detections and the parallel run but not the archive.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: The proposal
# Renew the MDR service with its terms tied to the scorecard and our data in our hands

- Service terms tied to the board scorecard measures
- Our data exported before deletion; export tested yearly
- Authority table: jump servers isolate automatically
- Authority table: cloud identities suspended on one approval

Source: [@soc-assumptions]

Note:
This committee approves every change to the authority table. The two new rows are already in the ransomware and cloud playbooks as interim rules and need the committee's approval to stay. Letting the provider suspend cloud identities alone was considered and rejected: a wrong suspension can stop a deployment or an on-call fix, and one approval costs minutes. Collecting telemetry into our own data lake first means providers receive copies and never hold the only one. The yearly export test proves that an exit would not cost us our history again.

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: The renewal
# Three more years cost 0.43 million euros a year; a tender or a one-year extension gives us less

| Option | Terms | Main drawback |
| :--- | :--- | :--- |
| Renew to June 2030 {.highlight} | 0.43 M euros a year; scorecard terms, data export | Same provider for six years |
| New tender | Same terms, price unknown | 60 person-days; a new parallel run |
| Extend by one year | 0.40 M euros; today's terms | No scorecard terms, no export |

Source: [@soc-assumptions]

Note:
The contract ends on 30 June 2027. The renewal would run from 1 July 2027 to 30 June 2030, about 1.29 million euros in all, 0.03 million a year more than today. For that the provider returns a tenth of a quarter's fee when night containment or justified escalations miss their target, and exports our data on request and before any deletion. We rejected a tender because the service meets its measures and a change would repeat about 60 person-days of work and eight weeks of parallel running. We rejected the extension because it keeps the terms this review found wanting and brings the same decision back in a year. The quote is valid until 31 January 2027. If the committee declines it, a tender started then still fits before the contract ends, because the last change took about four months.

---

<!-- layout: closing -->
# Keep the hybrid model, and keep our data
Decisions asked: renew the MDR service to June 2030 at 0.43 million euros a year; add two rows to the authority table
