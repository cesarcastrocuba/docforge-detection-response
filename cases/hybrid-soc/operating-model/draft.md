# Operating Model: Security Operations Around the Clock

*From a business-hours team with a notification service to a hybrid model with an MDR provider*

2024-04-26
<a id="sec-context"></a>

# Strategy and Value Proposition

The detection and response baseline of February 2024 found a capability that worked in office hours and stopped at night [1]. Nine analysts covered weekdays; a managed security service provider watched endpoint alerts overnight and sent notices by email. In the previous year it sent 312 overnight notices, 41 of them rated high, and the median time from notice to action was about nine hours, because nobody read the mailbox until the morning [2]. The provider could not see identity or cloud telemetry, so it could not investigate beyond a laptop. Its contract also has it archive the retailer's firewall and proxy logs for 13 months, against 30 days in the retailer's own SIEM; the provider stores them and does not watch them [3]. Across all significant incidents the median time to contain was four days, and only two of eight had been found by the retailer itself [1] [4].

The board's impact tolerances set the standard the operating model must meet: online ordering restored within four hours, and store sales able to continue on offline tills for up to two hours [5]. An intrusion that reaches those services at 2 a.m. cannot wait for the morning. The 12-month plan of about 1.3 million euros that followed the baseline included a 24-hour operating model [1]; this document is that model. The provider's contract is due for renewal in five months, which sets the horizon [5].

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

The value proposition needs two things at once. The night provider and the internal team must work on the same data, in the same case system, with the same severity scale, or the seams between them will be where intrusions get through: integration is high. And a laptop isolated at 3 a.m. by the provider must be handled the same way as one isolated at 3 p.m. by an analyst, with the same playbook, service levels and records: standardization is high. High integration with high standardization is unification. It applies to the function, not to the provider's internal organisation, which stays the provider's business.

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | Coordination | **Unification** (chosen) |
| Low integration | Diversification | Replication |

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | Intrusions that threaten online ordering, store trading or customer data are triaged and contained at any hour, by people with the authority to act |
| **Processes** | The work, as value delivery chains | Overnight monitoring and triage; Out-of-hours containment; Escalation to the internal on-call; Detection content; Incident command |
| **Organisation** | Who does the work: structure, roles and decision rights | Analysts; Detection engineering; Telemetry platform |
| **Locations** | Where the work is done, and the assets it needs | Internal coverage; Out-of-hours work |
| **Information** | Information systems and data that support the work | Telemetry the night provider sees; Firewall and proxy log archive; Case records and severity; Service catalogue |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Night service; Payment systems |
| **Management system** | Planning, budgeting, performance, risk and governance | Service levels; Service review |

<a id="sec-current"></a>

# Current Operating Model

**Options compared.** Three models were costed against the value proposition [5].

<a id="tbl-options"></a>**Table 3.** Operating models compared

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| In-house 24x7 | Hire about 11 more analysts to staff two seats around the clock | About 0.9 million euros a year more; hiring would take over a year |
| Fully managed | Outsource monitoring, triage and first response to an MDR provider | Loses business context; internal team reduced to coordination |
| Hybrid with MDR | Internal day shifts, detection engineering and incident command; MDR provider at night with pre-authorized containment | Seams between provider and internal team need design and exercises |

The in-house option fails on time as much as on cost: a year of hiring leaves the nights uncovered through the next peak season, and night shifts are the hardest posts to fill and keep [6]. The fully managed option would give the nights to a provider but also the days, and with them the business context that decides whether an alert on a warehouse system matters on a Saturday in November. The hybrid model keeps that context, and the authority to act on it, inside the retailer.

**Where the current model falls short.** Four gaps follow from the canvas. Coverage at night exists on paper only: the contract measures notification, so the provider meets its service levels while nothing happens for nine hours [2]. Nobody outside office hours has the authority to act. Analysts who triage alerts cannot change the rules that produce them, so the same false positives return every day [7]. And the function burns people: three of nine analysts left in the past year, citing repetitive work and no career path [6].

<a id="sec-target"></a>

# Target Operating Model

**What the retailer keeps.** Detection engineering, threat intelligence, incident command and every business-specific detection stay internal [5]. The service catalogue, built from the FIRST CSIRT Services Framework, lists 23 candidate services: the function offers 14 itself, including incident coordination, detection engineering, threat intelligence and vulnerability coordination; buys 5, including overnight monitoring, advanced forensics and malware analysis; and does not offer 4 [8] [9]. Deep operational technology monitoring in stores is one of the four, recorded as a risk the CISO accepts for 12 months.

**What the provider does.** A competitive tender replaces the notification service with a managed detection and response service that works on the retailer's own platforms, with access to endpoint, identity and cloud telemetry [5]. Its authority is set by asset class, not case by case:

<a id="tbl-authority"></a>**Table 4.** Pre-authorized actions by asset class

| Asset class | At night the provider |
| :--- | :--- |
| Employee laptops and employee accounts | May isolate the laptop or disable the account at any hour |
| Email and web gateways | May block indicators |
| Supplier remote access gateway | Must call the internal on-call before acting |
| Store servers, warehouse systems, service accounts | Must call the internal on-call before acting |
| Payment systems | Never acts; the payment provider's procedures apply |

The line follows the cost of a wrong action. Isolating a laptop by mistake costs one employee an hour; isolating a store server stops a store's receipts and loyalty, disabling a service account can stop a warehouse, and suspending a supplier at the gateway can stop the support a store or warehouse is waiting for. Those decisions need someone who knows the business and can be woken up. The incident response policy, to be written next and approved by the executive committee, will delegate the same authority by asset class to the internal incident commanders [3].

[Figure 1](#fig-night-path) shows the path of an overnight high-severity alert. Only the provider's own lane runs without a call.

<a id="fig-night-path"></a>

![Swimlane with three lanes. The MDR provider triages the alert in the retailer's case system and decides by asset class. For employee laptops, employee accounts and email or web gateway blocks it contains at once. For the supplier gateway, store servers, warehouse systems and service accounts it phones the internal on-call incident commander, who decides. For payment systems the payment provider's procedure applies. Both the provider's containment and the on-call's decision go to the morning hand-over.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: An overnight high-severity alert

**How the internal team changes.** The two analyst tiers become three teams with explicit interfaces [7]. A detection and response operations team of seven analysts owns triage and the tuning of the detections it triages. A detection engineering team of four, two transfers from the analysts and two new hires, builds detection content as code and coaches the analysts. A telemetry platform team of three moves from IT with its existing staff and runs collection and the SIEM as a service. The function grows from nine to 14 people [4].

[Figure 2](#fig-teams) shows the change in numbers.

<a id="fig-teams"></a>

![Elements: units-rule (units), unit-1-1-1 (units), unit-1-1-2 (units), unit-1-1-3 (units), unit-1-1-4 (units), unit-1-1-5 (units), unit-1-1-6 (units), unit-1-1-7 (units), unit-1-1-8 (units), unit-1-1-9 (units), unit-1-2-1 (units), unit-1-2-2 (units), unit-1-2-3 (units), unit-1-2-4 (units), unit-1-2-5 (units), unit-1-2-6 (units), unit-1-2-7 (units), unit-2-2-1 (units), unit-2-2-2 (units), unit-2-2-3 (units), unit-2-2-4 (units), unit-3-2-1 (units), unit-3-2-2 (units), unit-3-2-3 (units).](draft_files/diagram-2.svg)

Figure 2. Units diagram: Security operations staff by team

Internal coverage runs from 7 a.m. to 9 p.m. on weekdays and 9 a.m. to 5 p.m. at weekends in two overlapping shifts, and a quarter of each analyst's time is reserved for detection tuning and engineering [6]. A rota of six incident commanders, three from security operations, two senior site reliability engineers and the IT operations manager, each on call one week in six with a secondary, replaces the CISO as the person who leads every significant incident [10].

**One management system.** Internal teams and the provider work to one set of service levels, each paired with a quality measure [11]:

<a id="tbl-sla"></a>**Table 5.** Service levels for internal teams and the provider

| Measure | Target |
| :--- | :--- |
| Critical alerts triaged | Within 15 minutes |
| Escalation to the internal on-call, by phone | Within 30 minutes of confirmation |
| Pre-authorized containment | Within one hour of confirmation |
| Escalations confirmed as justified | At least 70 percent |

The justified-escalation measure keeps the provider from meeting its time targets by escalating everything. A monthly service review chaired by the security operations manager samples ten escalations and ten closed alerts and reviews them jointly with the provider [11].

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 6.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Overnight monitoring and triage** | The managed provider watches endpoint alerts only and sends an email notice; its contract measures notification, not investigation | The MDR provider triages endpoint, identity and cloud alerts in the retailer's case system; critical alerts triaged within 15 minutes | Security operations manager |
| Processes | **Out-of-hours containment** | Nobody acts until an analyst reads the mailbox in the morning, about nine hours after the notice | Pre-authorized actions by asset class within one hour of confirmation; a call to the on-call first for the asset classes outside the delegation | CISO |
| Processes | **Escalation to the internal on-call** | Email to a shared mailbox | A phone call to the on-call incident commander within 30 minutes of confirmation | Security operations manager |
| Processes | **Detection content** | Analysts cannot change rules; requests to IT take weeks; the provider's correlation rules are proprietary | Detections written as code in the retailer's own SIEM; analysts tune the rules they triage | Detection engineering lead |
| Processes | **Incident command** | The CISO leads every significant incident with the same two senior analysts | A rota of six incident commanders, each on call one week in six with a secondary | CISO |
| Organisation | **Analysts** | Nine analysts in two tiers | A detection and response operations team of seven analysts who own triage and tuning, with a quarter of their time reserved for engineering | Security operations manager |
| Organisation | **Detection engineering** | None | A team of four: two transfers from the analysts and two hires | Security operations manager |
| Organisation | **Telemetry platform** | A SIEM team in IT | A telemetry platform team of three, moved from IT with its staff, that runs collection and the SIEM as a service | CIO and CISO |
| Locations | **Internal coverage** | Weekdays 8 a.m. to 6 p.m. | Weekdays 7 a.m. to 9 p.m. and weekends 9 a.m. to 5 p.m., in two overlapping shifts | Security operations manager |
| Locations | **Out-of-hours work** | The provider works from its own SIEM; the internal team only in the office | The MDR provider works remotely on the retailer's platforms; the on-call works from anywhere through the paging platform | Security operations manager |
| Information | **Telemetry the night provider sees** | Endpoint alerts | Endpoint, identity and cloud telemetry | Telemetry platform lead |
| Information | **Firewall and proxy log archive** | 30 days in the retailer's SIEM; 13 months in an archive the managed provider keeps and does not watch | 30 days in the SIEM; a longer history in the retailer's own platform, to be settled by the telemetry evaluation of September 2024 | Telemetry platform lead |
| Information | **Case records and severity** | Provider portal and email; a security scale separate from site reliability's | One case system and one four-level severity scale for the provider, the internal team and site reliability | Security operations manager |
| Information | **Service catalogue** | None: nobody can say what security operations is responsible for | 23 services from the FIRST framework: 14 offered, 5 bought, 4 not offered | Security operations manager |
| Suppliers | **Night service** | Managed security service, notification only, about 0.15 million euros a year | MDR service chosen by tender, about 0.4 million euros a year, with pre-authorized containment | CISO |
| Suppliers | **Payment systems** | The payment provider's procedures apply | Unchanged: neither the provider nor the internal team acts on payment systems | Head of payments |
| Management system | **Service levels** | Notification times only, reported as monthly totals nobody reads | One set of service levels for internal teams and the provider, each paired with a quality measure | Security operations manager |
| Management system | **Service review** | None | A monthly review chaired by the security operations manager, with ten escalations and ten closed alerts sampled jointly | Security operations manager |

The changes run in three steps to the horizon [4] [3]:

1. **May and June 2024: tender and build.** Tender and contract for the night service; the new team structure and the service catalogue; detections rebuilt as code in the retailer's SIEM, because the old provider's rules cannot be exported.
2. **July and August 2024: parallel running.** Both providers receive alerts for eight weeks and their actions are compared. The MDR provider escalates but does not contain; pre-authorized containment is switched on per asset class at the end of the parallel run, once its escalations meet the service levels.
3. **September 2024: exit.** The old contract ends on 30 September.

Tender, contract work and integration are estimated at about 60 person-days over four months. The MDR service is expected to cost about 0.4 million euros a year against the current 0.15 million, and the two detection engineering hires are part of the 12-month plan [5] [1].

**Risks of the transition.** The seams between provider and internal team are the model's main weakness [5]. Three controls address them before the exit: an escalation runbook per asset class written jointly with the provider, a playbook for each priority scenario that names the provider's steps, and a joint exercise before peak trading. The incident response plan, which the CISO wants in place and exercised before the peak season, follows this model [12].

<a id="sec-governance"></a>

# Governance

The CISO owns the operating model and the executive committee approves changes to the authority table. The security operations manager runs the monthly service review and reports the service levels with the board scorecard's measures [1]. The model is reviewed at the end of the parallel run, six months after the exit, and before every renewal of the MDR contract; the accepted risk on store operational technology is reviewed at 12 months.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 1.6: The Retailer's Detection and Response Baseline*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch01-detection-and-response-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.2: Sourcing: In-House, Hybrid and Managed*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
3. DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 23.6: Moving from a Managed SOC to a Hybrid Model*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch23-evolving-capability.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.6: Choosing a Hybrid SOC*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.4: Staffing, Shifts and Sustainability*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.3: From Tiers to Engineering-Led Teams*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.1: Functions and Services*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
9. Forum of Incident Response and Security Teams (2026). *FIRST CSIRT Services Framework, version 2.1*. https://www.first.org/standards/frameworks/csirts/FIRST_CSIRT_Services_Framework_v2.1.0.pdf
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.2: Roles and On-Call*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.5: Governance and Service Levels*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.6: Writing the Incident Response Plan*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
