# In June's tabletop nobody knew who could switch the agent off; in October it took minutes

*What the tabletop showed, what changed in the playbook, the behaviour detection and the first agent incident*

Security operations manager · 2026-10-30
# In June's tabletop nobody knew who could switch the agent off; in October it took minutes

<sub>AI GOVERNANCE BOARD</sub>

What the tabletop showed, what changed in the playbook, the behaviour detection and the first agent incident

<details>
<summary>Speaker notes</summary>

This reports on the two gaps the security architecture team left to security operations in April: the agent incident playbook was a draft, and nothing watched the agent's behaviour except a weekly review. The playbook, the exercise plan and the detection specification are in the papers.

</details>

<sub>JANUARY TO OCTOBER</sub>

## Nine months from a weekly review finding split refunds to an alert within the hour

<a id="fig-deck-year"></a>

![Timeline. 19 January: the weekly review finds split refunds three days after the last one. 29 May: the board funds behaviour baselines. 12 June: playbook PB-14 1.0.0 approved. 25 June: tabletop exercise. 17 July: PB-14 1.1.0 after the exercise. 25 September: detection DET-0138 goes live. 14 October: INC-2026-047, alert in 52 minutes.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: January to October 2026

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The January finding is the security architecture team's, on split refunds from late December to mid-January; the dates after it are ours. The board's funding in May paid for the baselines the detection needed.

</details>

## The tabletop

A fraud ring, long queues and a cloned voice

<sub>25 JUNE</sub>

## The tabletop kept the refund tool on for 2 hours 40 of scenario time, partly on a cloned voice's word

### Authority

- Commander and contact centre each waited
- Platform on-call not paged

### Evidence

- Tool calls in the audit log
- Case text not in the audit log
- 110 refunds gone before anyone stopped them

### Pressure

- Cloned voice asked to keep the tool on
- Acted on before it was verified

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The 2 hours 40 minutes are on the scenario clock, which jumps between injects. They cannot be compared with the minutes of a real incident; what they show is that two people each waited for the other. Twelve players worked through a scenario of 410 fraudulent goodwill refunds in a day, among about 260 genuine ones, 388 of the 410 to accounts created in the previous three weeks, noticed next morning by payments reconciliation. The regulatory assessment was right: the agent is not a high-risk AI system and no personal data breach occurred. The exercise left eleven findings.

</details>

<sub>JULY</sub>

## The playbook now lets the incident commander switch an agent off without asking its owner

- The commander decides; the owner is informed
- The AI platform on-call is paged at declaration
- Evidence snapshot first if under ten minutes
- Steering text searched in case management
- Payments operations stops the refund release within the hour
- Re-enabling only on an authenticated channel

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Nine of the eleven findings were closed by version 1.1.0 of the playbook on 17 July. It also names deputies: a page nobody acknowledges within 15 minutes goes to the security operations manager and to the role's deputy. The tenth was the behaviour detection, closed in September. The eleventh is the first ask at the end: the agent's context is kept 30 days, outside the audit log.

</details>

## Detection

Seeing in an hour what the weekly review saw in a week

<sub>DET-0138</sub>

## Four rules watch the agent's own baseline, and refunds to new accounts is the one a careful ring cannot avoid

| Rule | Alerts on | Threshold | Normal |
|:--- |:--- |:--- |:--- |
| R1 volume | Refunds per agent per hour | 60 (45 Sunday) | p99 34 |
| R4 new accounts | Refunds to accounts under 30 days | 10 an hour | p99 3 |
| R2 denials | Policy denials in 15 minutes | 20 | Peak 9 |
| R3 one person | Confirmations per staff member | 18 an hour | p99 12 |

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

A ring that keeps each refund small and each order separate stays under every limit of the agent, but it has to send the money to accounts it controls, and those are new. A carrier-failure flag set by the duty manager suppresses R1 for a day and never R4. Two weeks in monitoring mode produced nine matches, none of them from R4.

</details>

<sub>14 OCTOBER</sub>

## The first agent incident alerted 28 minutes after the first refund and was stopped 18 minutes later

<a id="fig-deck-inc"></a>

![Timeline. 11:00: emails asking for a 15-euro goodwill refund, with an instruction to the agent, start arriving. 11:24: the first fraudulent refund executes. 11:52: rule R4, refunds to new accounts, alerts. 11:58: the analyst declares an incident and everyone is paged. 12:04: the incident commander sets level 2. 12:10: the refund tool is switched off; the agent's other tools stay on.](draft_files/diagram-2.svg)

Figure 2. Incident timeline diagram: INC-2026-047, 14 October 2026

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The target is an alert within an hour of the first unusual action, and this one took 28 minutes. R4 fired alone. Refund volume reached R1's 60 an hour only in the next run, at 12:07, when the commander had already set level 2. The ring used the cheapest pattern the agent's limits leave open, the one the tabletop had assumed; the review found no sign that the scenario had leaked. The platform's injection screening did not know the phrasing and was updated the same day. The commander switched off only the refund tool, so staff kept the agent's reading and drafting.

</details>

<sub>INC-2026-047</sub>

## 64 refunds of about 960 euros went out; 51 were cancelled and about 200 euros lost

### Harm

- 51 card refunds cancelled in the hold
- 13 wallet refunds spent and written off

### Scope

- Injected text in 143 case histories
- Found with the case management search

### Playbook

- Switched off 12 minutes after declaration
- Only the refund tool switched off

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The 12 minutes run from the analyst's declaration at 11:58 to the switch-off at 12:10, against a limit of 30. 58 of the 64 refunds went to accounts younger than 30 days. Payments operations stopped the release of all the agent's card refunds at 12:40, 42 minutes after the declaration, cancelled the 51 fraudulent ones and released the genuine ones the same evening. The notification decision was recorded at 16:30: no personal data left the retailer and no important service was affected, so nobody outside had to be notified. The tabletop had shown that the case text is not in the audit log, so the search is now a step of the playbook.

</details>

<sub>OPEN RISKS</sub>

## Slow abuse, aged accounts and harm without refunds remain outside the detection

- A pattern spread over days stays under hourly thresholds
- Accounts aged past 30 days escape R4
- A draft with a bad link moves no money
- The agent's context is kept only 30 days
- Call-back works only if people use it under pressure

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The aggregate limit on the order's total and the weekly review stay for slow abuse. The AI platform's output rules watch drafts. The pattern of December and January, 37 orders over 19 days, would not have alerted, and the specification says so.

</details>

<sub>ASKS</sub>

## We ask the board for three decisions so the next acting agent starts where this one is now

- Keep each agent's context, pseudonymized, as long as its audit log, subject to a DPIA
- No acting agent live without a switch-off, owner on call, thresholds and an exercised playbook
- Owners of the next two agents approve their thresholds this quarter

Source: DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The first ask closes the tabletop's last open finding; the context holds customers' personal data, so the data protection officer's assessment comes first and the period matches the audit log's 13 months for money actions. The second makes what this agent learned a condition of registration.

</details>

## The playbook and the detection worked the first time; make them a condition for every acting agent

Questions and decisions
