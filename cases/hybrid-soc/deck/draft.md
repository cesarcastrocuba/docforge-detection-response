# Security operations: the hybrid model after its second full year

*Night containment in about 40 minutes, most incidents found by us, and one lesson about whose logs they are*

Chief information security officer · 2026-11-27
# Security operations: the hybrid model after its second full year

<sub>EXECUTIVE COMMITTEE REVIEW</sub>

Night containment in about 40 minutes, most incidents found by us, and one lesson about whose logs they are

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

In April 2024 this committee approved a hybrid model: our own team by day, an MDR provider at night with authority set by asset class. The provider's contract comes up for renewal, and the committee asked for a review before it does.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 2.6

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 2.6

<details>
<summary>Speaker notes</summary>

Isolating a laptop by mistake costs one employee an hour. Isolating a store server stops a store's receipts. Those decisions go to our on-call incident commander, who knows the business and can be woken up.

</details>

<sub>COVERAGE</sub>

## Every hour has someone who can act, and the riskiest calls stay ours

<a id="fig-deck-hours"></a>

![Coverage matrix with three columns. During internal day shifts on weekdays and at weekends, triage, pre-authorized containment, store and warehouse decisions and detection tuning are fully covered. At night, triage and pre-authorized containment are fully covered by the MDR provider, store and warehouse decisions are partly covered because they need a call to the internal on-call, and detection tuning is not done.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Who can act, by time of day

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 2.4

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 2.6

<details>
<summary>Speaker notes</summary>

The session was a supplier engineer on a new device, but the gap was real. We also added a joint night exercise with the provider every quarter. The playbook for supplier gateway sessions was rewritten within eight days.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Night containment here means the provider's pre-authorized action on overnight high-severity alerts. For significant incidents the scorecard counts an incident as contained only when every known access path is removed, which takes longer. The justified-escalation measure keeps the provider from meeting its time targets by escalating everything.

</details>

<sub>DETECTION</sub>

## We now find most of our significant incidents ourselves

### Found by us

- 2 of 8 at the baseline
- 9 of 11 by end of year two

### Validated alerting

- 9 of 30 techniques emulated
- 38 of 42 profiled now

### What moved it

- Detections as our own code
- Hunting and intelligence inside

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The coverage figures are not the same denominator: the baseline emulated 30 priority techniques, and the threat profile now lists 42. The direction is clear either way. None of this content belongs to a provider; it lives in our own repository.

</details>

<sub>COST</sub>

## Night cover costs 0.25 million euros a year more; the other 0.6 million built our own engineering

- MDR service: 0.4 M a year, against 0.15 M before
- Five more staff: about 0.6 M a year
- In-house shifts would have cost more: see the options
- Transition: about 60 person-days

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The like-for-like comparison is night cover with night cover: 0.25 million a year more for the MDR provider, against the 0.9 million a year more that in-house shifts were estimated at in April 2024. The five staff are the detection engineering and telemetry platform teams, an investment any model would have needed; together the two increases come to about 0.85 million a year.

</details>

<sub>THE LESSON</sub>

## We lost 13 months of logs because nobody asked for them back

- The old provider held our firewall and proxy logs
- Its contract let it delete them 30 days after exit
- A later investigation needed them; they were gone
- One question about a web shell has no answer

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

When the hunts in the acquired estate found the web shell on the old webshop server, with a dwell time of about seven months, the investigation needed proxy logs from that period to see what the adversary downloaded and from where. Nobody had asked the old provider for an export before it deleted them.

</details>

<sub>THE PROPOSAL</sub>

## Renew the MDR service with its terms tied to the scorecard and our data in our hands

- Service terms tied to the board scorecard measures
- Our data and detection content, exported before deletion
- Telemetry lands in our own lake first
- An export from every provider tested once a year

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Collecting telemetry into our own data lake first means providers receive copies and never hold the only one. The yearly export test proves that an exit would not cost us our history again.

</details>

## Keep the hybrid model, and keep our data

Decision asked: renew the MDR service on scorecard terms
