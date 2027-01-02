# Security operations: the hybrid model after its second full year

*Night containment in about 40 minutes, most incidents found by us, and one lesson about whose logs they are*

Chief information security officer · 2026-11-27
# Security operations: the hybrid model after its second full year

<sub>EXECUTIVE COMMITTEE REVIEW</sub>

Night containment in about 40 minutes, most incidents found by us, and one lesson about whose logs they are

Source: DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml

<details>
<summary>Speaker notes</summary>

In April 2024 this committee approved a hybrid model: our own team by day, an MDR provider at night with authority set by asset class. The provider's three-year contract ends on 30 June 2027, and the committee asked for a review before deciding what follows it.

</details>

## Where we started

Covered at night on paper only

<sub>EARLY 2024</sub>

## Our nights were covered by a mailbox that nobody read until morning

### The notices

- 312 a year, 41 high
- About 9 hours to action

### The reach

- Endpoint only
- No identity, no cloud

### The result

- 2 of 8 significant incidents
- Found by us

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The old provider met its service levels every month, because its contract measured notification, not containment. Six of the eight significant incidents of the year before were reported to us by someone else.

</details>

<sub>APRIL 2024</sub>

## We chose the model that kept business context and the authority to act inside

| Option | Approach | Main drawback |
|:--- |:--- |:--- |
| In-house around the clock | About 11 more analysts | 0.9 M euros a year more; a year to hire |
| Fully managed | MDR does everything | Loses business context |
| Hybrid with MDR | Our days, engineering and command; MDR nights | Seams to design and exercise |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 2.6

<details>
<summary>Speaker notes</summary>

The in-house option would have left the nights uncovered through a year of hiring. The fully managed option would have given away the judgment about whether an alert on a warehouse system matters on a Saturday in November.

</details>

<sub>THE DESIGN</sub>

## The provider acts alone at night only where a wrong action is cheap

### Acts at once

- Employee laptops and accounts
- Email and web blocks

### Calls us first

- Supplier gateway, store servers
- Warehouses, service accounts

### Never acts

- Payment systems
- Payment provider's procedure

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 2.6

<details>
<summary>Speaker notes</summary>

Isolating a laptop by mistake costs one employee an hour. Isolating a store server stops a store's receipts. Those decisions go to our on-call incident commander, who knows the business and can be woken up.

</details>

<sub>COVERAGE</sub>

## Every hour has someone who can act, and the riskiest calls stay ours

<a id="fig-deck-hours"></a>

![Coverage matrix with three columns. During internal day shifts on weekdays and at weekends, triage, pre-authorized containment, store and warehouse decisions and detection tuning are fully covered. At night, triage and pre-authorized containment are fully covered by the MDR provider, store and warehouse decisions are partly covered because they need a call to the internal on-call, and detection tuning is not done.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Who can act, by time of day

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 2.4

<details>
<summary>Speaker notes</summary>

Internal shifts run from 7 a.m. to 9 p.m. on weekdays and 9 a.m. to 5 p.m. at weekends. At night, store and warehouse decisions need a call to the on-call incident commander, which is why they show as partial. Detection tuning is a day job by design.

</details>

<sub>AUGUST 2024</sub>

## In August an alert waited five hours in a mailbox nobody watched

- 2 a.m.: anomalous sign-ins at the supplier gateway
- The runbook still pointed to the old shared mailbox
- The on-call was paged at 7 a.m., five hours later
- Now: paged call, second escalation, monthly test page

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 2.6

<details>
<summary>Speaker notes</summary>

The session was a supplier engineer on a new device, but the gap was real. We also added a joint night exercise with the provider every quarter. The playbook for supplier gateway sessions was rewritten within eight days.

</details>

<sub>BEFORE PEAK TRADING 2024</sub>

## Exercises cut the time to declare a level 1 incident from 95 minutes to 20

### September 2024

- 95 minutes to declare
- We debated the criteria

### November 2024

- 20 minutes to declare
- Target was within 30

### What else it found

- Out-of-band sign-in failed
- Now on its own identity

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 4.6

<details>
<summary>Speaker notes</summary>

The times run from the first alert of the scenario. The 30-minute target counts from the inject that met the criteria, which in September took 65 minutes. The plan's criteria were simplified between the two tabletops. In the second, the facilitator took the corporate identity provider away, and nobody could reach the out-of-band tenant, because it used the same sign-in. It now has its own accounts and hardware keys, tested every quarter. The exercises also found that nobody owned the decision to isolate every store at once; the chief operating officer does now.

</details>

## Two years on

What the model delivered

<sub>RESPONSE</sub>

## At night we now contain in about 40 minutes instead of nine hours

### Night containment

- About 9 hours before
- About 40 minutes now

### Escalations

- 78% justified
- Target at least 70%

### The team

- Attrition 3 of 9 before
- 1 of 14 now

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Night containment here means the provider's pre-authorized action on overnight high-severity alerts. For significant incidents the scorecard counts an incident as contained only when every known access path is removed, which takes longer. The justified-escalation measure keeps the provider from meeting its time targets by escalating everything.

</details>

<sub>DETECTION</sub>

## We now find most of our significant incidents ourselves

### Found by us

- 2 of 8 at the baseline
- 9 of 11 in two years

### Validated alerting

- 9 of 30 techniques emulated
- 38 of 42 profiled now

### What moved it

- Detections as our own code
- Hunting and intelligence inside

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The two years run from July 2024 to June 2026. The coverage figures are not the same denominator: the baseline emulated 30 priority techniques, and the threat profile now lists 42. The direction is clear either way. None of this content belongs to a provider; it lives in our own repository.

</details>

<sub>COST</sub>

## The model adds about half a million euros a year; three of the five extra posts moved from IT

- MDR service: 0.4 M a year, against 0.15 M before
- Two new detection engineers: about 0.24 M
- Three platform staff moved from IT: about 0.36 M, not new
- Transition: about 60 person-days, once

Source: DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Security operations' own budget grew by about 0.85 million a year: 0.25 for the night service and 0.6 for five more staff. The three platform engineers came from IT with their budget, so the company pays about 0.49 million more. The like-for-like comparison is night cover with night cover: 0.25 million more for the provider, against the 0.9 million more that in-house shifts were estimated at in April 2024.

</details>

<sub>THIS AUTUMN</sub>

## In two level 1 incidents the provider called within minutes, and the damage was faster than a call

- 18 September: alert 22:50, call 23:05, encryption 23:30
- 4 October: databases deleted 05:40, alert 05:52, page 06:00
- Both systems were call-first or outside the table
- A call is too slow when the harm takes minutes

Source: DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Both incidents were found by our own detections, and both calls met the service levels. On 18 September the jump server was excepted from automatic isolation, so the provider had to phone. On 4 October the provider contained the engineer's account and laptop alone in 18 minutes, but the cloud role waited for our commander until minute 28. The October postmortem also found an earlier warning that alerted nobody, two blocked calls against our central backups; that was a gap in our own detections, now closed. The board has the incident report on the first, and the risk committee receives the postmortem on the second next week; what they mean for this committee is the authority table.

</details>

<sub>THE LESSON</sub>

## We lost 13 months of logs because nobody asked for them back

- The old provider held our firewall and proxy logs
- Its contract let it delete them 30 days after exit
- A later investigation needed them; they were gone
- One question about a web shell has no answer

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

When the hunts in the acquired estate found the web shell on the old webshop server, with a dwell time of about seven months, the investigation needed proxy logs from that period to see what the adversary downloaded and from where. The server was the acquired chain's and the archive held our own traffic, so it could not have answered everything. It could have shown whether the adversary's addresses and download sites had also appeared in our network. Nobody had asked the old provider for an export before it deleted them. The operating model of April 2024 noted that the provider archived these logs for 13 months while our own SIEM kept 30 days. Its exit plan covered the detections and the parallel run but not the archive.

</details>

<sub>THE PROPOSAL</sub>

## Renew the MDR service with its terms tied to the scorecard and our data in our hands

- Service terms tied to the board scorecard measures
- Our data exported before deletion; export tested yearly
- Authority table: jump servers isolate automatically
- Authority table: cloud identities suspended on one approval

Source: DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml

<details>
<summary>Speaker notes</summary>

This committee approves every change to the authority table. The two new rows are already in the ransomware and cloud playbooks as interim rules and need the committee's approval to stay. Letting the provider suspend cloud identities alone was considered and rejected: a wrong suspension can stop a deployment or an on-call fix, and one approval costs minutes. Collecting telemetry into our own data lake first means providers receive copies and never hold the only one. The yearly export test proves that an exit would not cost us our history again.

</details>

<sub>THE RENEWAL</sub>

## Three more years cost 0.43 million euros a year; a tender or a one-year extension gives us less

| Option | Terms | Main drawback |
|:--- |:--- |:--- |
| Renew to June 2030 | 0.43 M euros a year; scorecard terms, data export | Same provider for six years |
| New tender | Same terms, price unknown | 60 person-days; a new parallel run |
| Extend by one year | 0.40 M euros; today's terms | No scorecard terms, no export |

Source: DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The contract ends on 30 June 2027. The renewal would run from 1 July 2027 to 30 June 2030, about 1.29 million euros in all, 0.03 million a year more than today. For that the provider returns a tenth of a quarter's fee when night containment or justified escalations miss their target, and exports our data on request and before any deletion. We rejected a tender because the service meets its measures and a change would repeat about 60 person-days of work and eight weeks of parallel running. We rejected the extension because it keeps the terms this review found wanting and brings the same decision back in a year. The quote is valid until 31 January 2027. If the committee declines it, a tender started then still fits before the contract ends, because the last change took about four months.

</details>

## Keep the hybrid model, and keep our data

Decisions asked: renew the MDR service to June 2030 at 0.43 million euros a year; add two rows to the authority table
