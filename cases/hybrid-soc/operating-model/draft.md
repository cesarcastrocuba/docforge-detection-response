---
title: "Operating Model: Security Operations Around the Clock"
doc_type: "operating-model"
subtitle: "From a business-hours team with a notification service to a hybrid model with an MDR provider"
organization: "Quillmere Retail Group, security operations"
value_proposition: "Intrusions that threaten online ordering, store trading or customer data are triaged and contained at any hour, by people with the authority to act"
horizon: "30 September 2024, end of the managed security service contract"
integration: "high"
standardization: "high"
version: "1.0.0"
status: "Approved"
owner: "Chief information security officer"
language: "en"
date: "2024-04-26"
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief information security officer"
  reviewers:
    - "Security operations manager"
    - "Chief information officer"
    - "Head of site reliability engineering"
    - "Head of procurement"
  approvers:
    - "Executive committee"
  history:
    - version: "1.0.0"
      date: "2024-04-26"
      author: "Security operations manager"
      changes: "Target model chosen from three options; approved with the tender for the night service"
---

# Strategy and Value Proposition {#sec-context}

The detection and response baseline of February 2024 found a capability that worked in office hours and stopped at night [@soc-handbook-1-6]. Nine analysts covered weekdays; a managed security service provider watched endpoint alerts overnight and sent notices by email. In the previous year it sent 312 overnight notices, 41 of them rated high, and the median time from notice to action was about nine hours, because nobody read the mailbox until the morning [@soc-handbook-2-2]. The provider could not see identity or cloud telemetry, so it could not investigate beyond a laptop. Its contract also has it archive the retailer's firewall and proxy logs for 13 months, against 30 days in the retailer's own SIEM; the provider stores them and does not watch them [@soc-assumptions]. Across all significant incidents the median time to contain was four days, and only two of eight had been found by the retailer itself [@soc-handbook-1-6] [@soc-handbook-23-6].

The board's impact tolerances set the standard the operating model must meet: online ordering restored within four hours, and store sales able to continue on offline tills for up to two hours [@soc-handbook-2-6]. An intrusion that reaches those services at 2 a.m. cannot wait for the morning. The 12-month plan of about 1.3 million euros that followed the baseline included a 24-hour operating model [@soc-handbook-1-6]; this document is that model. The provider's contract is due for renewal in five months, which sets the horizon [@soc-handbook-2-6].

<!-- standards -->

# Operating Model Type {#sec-type}

The value proposition needs two things at once. The night provider and the internal team must work on the same data, in the same case system, with the same severity scale, or the seams between them will be where intrusions get through: integration is high. And a laptop isolated at 3 a.m. by the provider must be handled the same way as one isolated at 3 p.m. by an analyst, with the same playbook, service levels and records: standardization is high. High integration with high standardization is unification. It applies to the function, not to the provider's internal organisation, which stays the provider's business.

<!-- operating-model-type -->

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

**Options compared.** Three models were costed against the value proposition [@soc-handbook-2-6].

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| In-house 24x7 | Hire about 11 more analysts to staff two seats around the clock | About 0.9 million euros a year more; hiring would take over a year |
| Fully managed | Outsource monitoring, triage and first response to an MDR provider | Loses business context; internal team reduced to coordination |
| Hybrid with MDR | Internal day shifts, detection engineering and incident command; MDR provider at night with pre-authorized containment | Seams between provider and internal team need design and exercises |

: Operating models compared {#tbl-options}

The in-house option fails on time as much as on cost: a year of hiring leaves the nights uncovered through the next peak season, and night shifts are the hardest posts to fill and keep [@soc-handbook-2-4]. The fully managed option would give the nights to a provider but also the days, and with them the business context that decides whether an alert on a warehouse system matters on a Saturday in November. The hybrid model keeps that context, and the authority to act on it, inside the retailer.

**Where the current model falls short.** Four gaps follow from the canvas. Coverage at night exists on paper only: the contract measures notification, so the provider meets its service levels while nothing happens for nine hours [@soc-handbook-2-2]. Nobody outside office hours has the authority to act. Analysts who triage alerts cannot change the rules that produce them, so the same false positives return every day [@soc-handbook-2-3]. And the function burns people: three of nine analysts left in the past year, citing repetitive work and no career path [@soc-handbook-2-4].

# Target Operating Model {#sec-target}

**What the retailer keeps.** Detection engineering, threat intelligence, incident command and every business-specific detection stay internal [@soc-handbook-2-6]. The service catalogue, built from the FIRST CSIRT Services Framework, lists 23 candidate services: the function offers 14 itself, including incident coordination, detection engineering, threat intelligence and vulnerability coordination; buys 5, including overnight monitoring, advanced forensics and malware analysis; and does not offer 4 [@soc-handbook-2-1] [@soc-first-services]. Deep operational technology monitoring in stores is one of the four, recorded as a risk the CISO accepts for 12 months.

**What the provider does.** A competitive tender replaces the notification service with a managed detection and response service that works on the retailer's own platforms, with access to endpoint, identity and cloud telemetry [@soc-handbook-2-6]. Its authority is set by asset class, not case by case:

| Asset class | At night the provider |
| :--- | :--- |
| Employee laptops and employee accounts | May isolate the laptop or disable the account at any hour |
| Email and web gateways | May block indicators |
| Supplier remote access gateway | Must call the internal on-call before acting |
| Store servers, warehouse systems, service accounts | Must call the internal on-call before acting |
| Payment systems | Never acts; the payment provider's procedures apply |

: Pre-authorized actions by asset class {#tbl-authority}

The line follows the cost of a wrong action. Isolating a laptop by mistake costs one employee an hour; isolating a store server stops a store's receipts and loyalty, disabling a service account can stop a warehouse, and suspending a supplier at the gateway can stop the support a store or warehouse is waiting for. Those decisions need someone who knows the business and can be woken up. The incident response policy, to be written next and approved by the executive committee, will delegate the same authority by asset class to the internal incident commanders [@soc-assumptions].

@fig-night-path shows the path of an overnight high-severity alert. Only the provider's own lane runs without a call.

```diagram
type: swimlane
orientation: landscape
id: fig-night-path
title: "An overnight high-severity alert"
alt: "Swimlane with three lanes. The MDR provider triages the alert in the retailer's case system and decides by asset class. For employee laptops, employee accounts and email or web gateway blocks it contains at once. For the supplier gateway, store servers, warehouse systems and service accounts it phones the internal on-call incident commander, who decides. For payment systems the payment provider's procedure applies. Both the provider's containment and the on-call's decision go to the morning hand-over."
lanes:
  - {id: oncall, label: Internal on-call}
  - {id: mdr, label: MDR provider}
  - {id: payment, label: Payment provider}
steps:
  - {id: triage, lane: mdr, kind: task, label: "Triage in the case system", at: 0}
  - {id: asset, lane: mdr, kind: decision, label: "Asset class?", at: 1}
  - {id: contain, lane: mdr, kind: task, label: "Contain: laptop, account, mail or web block", at: 2}
  - {id: call, lane: oncall, kind: task, label: "Phone call; commander decides", at: 1}
  - {id: pay, lane: payment, kind: task, label: "Payment provider's procedure", at: 1}
  - {id: handover, lane: oncall, kind: task, label: "Morning hand-over", at: 3}
flows:
  - {from: triage, to: asset}
  - {from: asset, to: contain, label: "allowed"}
  - {from: asset, to: call, label: "supplier, store, warehouse, service"}
  - {from: asset, to: pay, label: "payment"}
  - {from: contain, to: handover}
  - {from: call, to: handover}
```

**How the internal team changes.** The two analyst tiers become three teams with explicit interfaces [@soc-handbook-2-3]. A detection and response operations team of seven analysts owns triage and the tuning of the detections it triages. A detection engineering team of four, two transfers from the analysts and two new hires, builds detection content as code and coaches the analysts. A telemetry platform team of three moves from IT with its existing staff and runs collection and the SIEM as a service. The function grows from nine to 14 people [@soc-handbook-23-6].

@fig-teams shows the change in numbers.

```diagram
type: units
id: fig-teams
title: "Security operations staff by team"
unit: "one person"
steps: ["Today", "Target"]
series: [{label: "Analysts", counts: [9, 7]}, {label: "Detection engineering", counts: [0, 4]}, {label: "Telemetry platform", counts: [0, 3]}]
```

Internal coverage runs from 7 a.m. to 9 p.m. on weekdays and 9 a.m. to 5 p.m. at weekends in two overlapping shifts, and a quarter of each analyst's time is reserved for detection tuning and engineering [@soc-handbook-2-4]. A rota of six incident commanders, three from security operations, two senior site reliability engineers and the IT operations manager, each on call one week in six with a secondary, replaces the CISO as the person who leads every significant incident [@soc-handbook-4-2].

**One management system.** Internal teams and the provider work to one set of service levels, each paired with a quality measure [@soc-handbook-2-5]:

| Measure | Target |
| :--- | :--- |
| Critical alerts triaged | Within 15 minutes |
| Escalation to the internal on-call, by phone | Within 30 minutes of confirmation |
| Pre-authorized containment | Within one hour of confirmation |
| Escalations confirmed as justified | At least 70 percent |

: Service levels for internal teams and the provider {#tbl-sla}

The justified-escalation measure keeps the provider from meeting its time targets by escalating everything. A monthly service review chaired by the security operations manager samples ten escalations and ten closed alerts and reviews them jointly with the provider [@soc-handbook-2-5].

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

The changes run in three steps to the horizon [@soc-handbook-23-6] [@soc-assumptions]:

1. **May and June 2024: tender and build.** Tender and contract for the night service; the new team structure and the service catalogue; detections rebuilt as code in the retailer's SIEM, because the old provider's rules cannot be exported.
2. **July and August 2024: parallel running.** Both providers receive alerts for eight weeks and their actions are compared. The MDR provider escalates but does not contain; pre-authorized containment is switched on per asset class at the end of the parallel run, once its escalations meet the service levels.
3. **September 2024: exit.** The old contract ends on 30 September.

Tender, contract work and integration are estimated at about 60 person-days over four months. The MDR service is expected to cost about 0.4 million euros a year against the current 0.15 million, and the two detection engineering hires are part of the 12-month plan [@soc-handbook-2-6] [@soc-handbook-1-6].

**Risks of the transition.** The seams between provider and internal team are the model's main weakness [@soc-handbook-2-6]. Three controls address them before the exit: an escalation runbook per asset class written jointly with the provider, a playbook for each priority scenario that names the provider's steps, and a joint exercise before peak trading. The incident response plan, which the CISO wants in place and exercised before the peak season, follows this model [@soc-handbook-4-6].

# Governance {#sec-governance}

The CISO owns the operating model and the executive committee approves changes to the authority table. The security operations manager runs the monthly service review and reports the service levels with the board scorecard's measures [@soc-handbook-1-6]. The model is reviewed at the end of the parallel run, six months after the exit, and before every renewal of the MDR contract; the accepted risk on store operational technology is reviewed at 12 months.
