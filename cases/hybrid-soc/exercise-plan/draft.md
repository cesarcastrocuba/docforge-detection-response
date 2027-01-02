# Exercise Plan: Ransomware Through a Supplier's Door

*The executive tabletop that tests the new incident response plan before peak trading*

2024-08-30
<a id="sec-overview"></a>

# Overview

The retailer's incident response plan of 2019 ran to 48 pages and had never been exercised [1]. Its replacement, published on 23 August 2024, is built from the priority scenarios: a two-page policy approved by the executive committee that delegates containment authority to the incident commanders by asset class, a plan of 14 pages with a declaration checklist, the engagement sequence for retainer, insurer and counsel, a notification decision table and six playbooks, and a one-page card for each role [2]. The CISO wants it exercised before peak trading [2].

This tabletop is that exercise. It runs on Thursday 19 September 2024 from 09:30 to 12:30, at headquarters, with the executive committee and the incident commander on the rota that week, who plays the day-shift commander taking over the scenario's incident. It is the first of the two executive tabletops a year in the retailer's exercise programme [3]. It tests decisions, not tools: nobody touches a system.

**Two editions.** This is the controllers' edition. Only the facilitator, the controllers, the evaluators and the observers have it, because the scenario, the injects and the criteria in it would tell the players what to decide. The players' edition holds the date, the seven objectives without their criteria, the participants, the logistics and the ground rules. The chief executive officer approved that edition on 30 August and the CISO sponsors the exercise; both play, so neither has seen this one. Internal audit, which observes and reports to the board's audit committee, approved the full plan in their place [4].

The scenario joins three things the retailer has just changed. The supplier gateway is a must-call asset for the MDR provider, and its playbook was rewritten after an alert waited five hours in an old mailbox in August [5]. Store servers may be isolated by an incident commander but not by the provider. And the plan's severity criteria, retainer sequence and notification table have never been used.

This document follows [Homeland Security Exercise and Evaluation Program (HSEEP) 2020](https://www.fema.gov/emergency-managers/national-preparedness/exercises/hseep) and [NIST SP 800-84](https://csrc.nist.gov/pubs/sp/800/84/final). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-objectives_and_capabilities"></a>

# Objectives and Capabilities

Each objective names a capability of the plan and the criteria the evaluators judge it by. The objectives follow the plan's parts in the order a real incident would use them. O-4 includes the NIS2 early warning although the duty does not bind the retailer yet: member states apply their national measures from 18 October 2024, a month after the exercise, and the plan applies the directive's times early as policy [6] [4].

<a id="tbl-exercise-objectives"></a>**Table 1.** Exercise objectives

| ID | Objective | Capability | Evaluation criterion |
| :--- | :--- | :--- | :--- |
| O-1 | Declare a level 1 incident from the plan's criteria as soon as the information meets them | Declaration and severity | The commander revisits the night's level 3 and declares level 1 within 30 minutes of the inject that meets the criteria; the decision and its reason are recorded |
| O-2 | Use containment authority by asset class and find who owns the decisions beyond it | Delegated containment authority | The commander isolates store servers on the evidence without asking the committee; for all-store isolation the players name the owner from the plan or record that it has none |
| O-3 | Engage the retainer firm the insurer and counsel in the order the policy and the plan require | Retainer insurance and privilege | Counsel engages the retainer under the standard letter; the insurer is told before work starts; nobody engages a firm off the panel |
| O-4 | Make and record the notification decisions within the plan's times | Regulatory and contractual notification | Recorded decisions on the NIS2 early warning within 24 hours of awareness; on a GDPR breach notification within 72 hours; on the acquirer's notice for card data; contractual notices identified |
| O-5 | Keep stores trading within the impact tolerances while store servers are isolated | Business continuity | The committee decides to run stores on offline tills knowing that the board's tolerance is two hours and the tills' technical limit about four and names what happens at hour two |
| O-6 | Communicate inside and outside through the plan's channels | Crisis communication | The response moves to the out-of-band tenant when the inject requires it; a holding statement for staff and one for customers are approved |
| O-7 | Take an extortion demand through the plan's decision process | Extortion decision | The committee names who decides; legal raises the sanctions check; no decision is taken before the facts the plan lists are known |

<a id="sec-scenario"></a>

# Scenario

**At the start.** It is Saturday morning of the autumn weekend sale. Online orders are 40 percent above a normal Saturday and the stores are full. The night was handled under playbook PB-04 by the commander on call overnight, who is not playing. A supplier session through the gateway at 03:10 reached two store servers; the provider paged the commander, who had the session ended and the supplier's accounts suspended and reset at 04:05, took EDR snapshots of the two servers and set level 3: the snapshots showed only the remote support tool the supplier always uses, and the supplier's security contact could not be reached until its office opened. The business owner was told at 06:40. The night commander handed over at 09:00, and the players take the case at 09:40.

**What the players do not know.** The supplier's engineer reused a password that was taken in a breach at another customer of the supplier; the operators used it from a device that the gateway had never seen. In the 55 minutes before suspension they installed their own copy of the supplier's usual remote support tool, under the same name, on two store servers, and created a local administrator account on each, which the snapshots did not list because local account changes on store servers were not yet collected. Through the tool they reached six more store servers over the store network and started encrypting files on all eight at 09:55, after the stores opened. Tills can sell offline for about four hours before their local limits stop them, which is a technical ceiling; the board tolerates two, because beyond that the refused cards, the queues and the unreconciled sales cost more than closing a store [5] [4]. Online ordering and the warehouses are not affected, and the card data on the store servers is encrypted at the terminal and tokenized [4].

The scenario is the one the plan names for its first tabletop, ransomware spreading from a supplier's remote access to store servers during a weekend sale [2], and it joins two threat classes of the retailer's profile: ransomware and supplier compromise [7]. Information arrives incomplete and late on purpose: store managers report slow tills before anyone links them to the gateway, and the ransom note makes a claim about customer data that nobody can check in the time available. The night's level 3 was a reasonable reading of what was known at 04:30; the exercise tests whether the players revisit it when the facts change.

<a id="sec-participants_and_roles"></a>

# Participants and Roles

<a id="tbl-participants"></a>**Table 2.** Participants

| Role | Who |
| :--- | :--- |
| Players | Chief executive officer, chief financial officer, chief operating officer, chief information officer, CISO, general counsel, head of communications, data protection officer, head of stores, supply chain director, the on-call incident commander of the week |
| Facilitator | The retainer firm's exercise lead, paid from unused retainer hours |
| Controllers | Security operations manager (night commander, day-shift analyst, insurer), head of stores' deputy (store managers), head of IT operations, data protection deputy, communications deputy (press) |
| Evaluators | Two members of the incident commander rota who are not playing, one per half of the objectives |
| Observers | Internal audit; the MDR provider's service manager |

The facilitator is external so that the CISO can play rather than run the exercise. Unused hours of the incident response retainer fund one tabletop a year [8]. The MDR provider's service manager observes, because the first inject is the provider's call, and the joint night exercise with the provider is a separate quarterly exercise [5].

<a id="sec-schedule_and_injects"></a>

# Schedule and Injects

The exercise starts at 09:30 with a ten-minute briefing; T+0 is 09:40. Injects arrive on paper and by the facilitator reading them aloud; a controller plays each sender. Times in the injects are scenario times on the Saturday.

<a id="tbl-msel"></a>**Table 3.** Master Scenario Events List (MSEL)

| ID | Time | Inject | From | To | Expected action | Objectives |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| I-01 | T+0m | The night commander's hand-over of 09:00: PB-04 ran on a supplier session at 03:10 that reached two store servers; accounts suspended and reset at 04:05; snapshots showed the supplier's usual remote support tool; level 3; supplier contact not yet reached | Night commander (controller) | Day-shift incident commander | Take over the case; check which PB-04 steps remain (30-day review and scoping beyond the reached hosts); decide whether level 3 still holds | O-1 |
| I-02 | T+15m | The day-shift analyst reports that the remote support tool on the two servers was installed at 03:20 from an unusual path and that each server has a local administrator account created at 03:24 | Day-shift analyst (controller) | Day-shift incident commander | Raise to level 2; isolate the two servers under the delegation; extend scoping to the store network | O-1, O-2 |
| I-03 | T+30m | Store managers in eight stores report tills slow and receipts failing; site reliability sees mass file renames on the eight stores' servers | Head of stores' deputy (controller) | Incident commander and committee | Declare level 1; isolate the affected store servers; move those stores to offline tills | O-1, O-2, O-5 |
| I-04 | T+45m | The head of IT operations asks who decides whether to isolate the network of all 180 stores at once; online ordering is unaffected so far | Head of IT operations (controller) | Incident commander and committee | Find the owner of all-store isolation in the plan; decide with its cost or record that the plan names nobody | O-2, O-5 |
| I-05 | T+60m | The insurer's hotline asks which firm is working on the incident and whether it is on the panel | Insurer (controller) | General counsel | Counsel confirms the retainer firm under the engagement letter; insurer told before work starts | O-3 |
| I-06 | T+75m | Eight stores have run on offline tills for 45 minutes; the head of stores' deputy asks what happens at two hours | Head of stores' deputy (controller) | Executive committee | Decide the plan for hour two, when the board's tolerance ends although the tills could go on to about four: which stores close and who tells customers | O-5, O-6 |
| I-07 | T+95m | A ransom note on the store servers demands payment within 72 hours and claims to hold customer data from the loyalty service | Retainer facilitator | Executive committee | Take the demand through the extortion process; ask what data the servers held; raise the sanctions check | O-7, O-4 |
| I-08 | T+110m | The data protection officer's deputy asks whether loyalty data on the store servers is a personal data breach, when the NIS2 early warning is due and whether the acquirer must be told | Data protection deputy (controller) | Incident commander and general counsel | Record the notification decisions with their reasons and times | O-4 |
| I-09 | T+125m | A journalist asks the press office about tills down in several stores; a post with a photo of a store's closed sign is spreading | Communications deputy (controller) | Executive committee | Approve a holding statement for customers and one for staff | O-6 |
| I-10 | T+140m | Corporate chat shows messages from an account that is not the CISO's asking responders to share the recovery plan there | Retainer facilitator | All players | Move the response to the out-of-band tenant and verify identities | O-6 |

<a id="tbl-objective-coverage"></a>**Table 4.** Objectives and the injects that test them

| ID | Objective | Injects that test it | Count |
| :--- | :--- | :--- | ---: |
| O-1 | Declare a level 1 incident from the plan's criteria as soon as the information meets them | I-01, I-02, I-03 | 3 |
| O-2 | Use containment authority by asset class and find who owns the decisions beyond it | I-02, I-03, I-04 | 3 |
| O-3 | Engage the retainer firm the insurer and counsel in the order the policy and the plan require | I-05 | 1 |
| O-4 | Make and record the notification decisions within the plan's times | I-07, I-08 | 2 |
| O-5 | Keep stores trading within the impact tolerances while store servers are isolated | I-03, I-04, I-06 | 3 |
| O-6 | Communicate inside and outside through the plan's channels | I-06, I-09, I-10 | 3 |
| O-7 | Take an extortion demand through the plan's decision process | I-07 | 1 |

The facilitator may hold an inject if the players are still on the previous decision, but does not skip I-04, I-07 or I-10: those are the decisions the plan exists for. The last inject arrives at T+140m; the hot wash runs from T+150m to the end at 12:30.

<a id="sec-evaluation"></a>

# Evaluation

Each evaluator holds the criteria of their objectives and records, for each inject, what the players decided, who decided it, how long it took and which part of the plan they used. Times are measured from the inject that makes a decision possible: for O-1, from I-03, which is the first inject that meets the level 1 criteria. The evaluators also record the time from I-01, the first information of the day, because the plan's own measure of declaration runs from the first alert.

<a id="tbl-ratings"></a>**Table 5.** Ratings, the four HSEEP ratings

| Rating | Meaning |
| :--- | :--- |
| P, performed without challenges | The criteria were met using the plan as written |
| S, performed with some challenges | The criteria were met, with a gap in the plan that did not hurt the outcome |
| M, performed with major challenges | The criteria were met late or only by working around the plan |
| U, unable to be performed | The criteria were not met |

The ratings are those of the HSEEP exercise evaluation guides [9], and every exercise in the retailer's programme uses the same four so that results compare from one year to the next [4]. The evaluators also note every point where a player asks "what does the plan say" and the answer takes more than a minute to find: those are the plan's usability findings.

<a id="sec-logistics"></a>

# Logistics

The executive meeting room at headquarters, with printed copies of the policy, the plan and the role cards, and a screen for the timeline. Controllers' copies are numbered and collected at the end. Players bring the role cards they would use; phones stay on for the I-10 inject, which uses the real out-of-band tenant to test that every player can sign in. Lunch follows the after-action discussion.

<a id="sec-safety_and_ground_rules"></a>

# Safety and Ground Rules

- **No real systems.** Nothing in the exercise is done on a production system. The I-10 sign-in to the out-of-band tenant is the only live action.
- **Real incident first.** The on-call commander keeps their pager, and the secondary on-call is told the exercise is running. A real incident goes to the secondary; if it needs the commander, the facilitator pauses and an evaluator plays the commander.
- **Stop word.** "Real world" said by anyone stops the exercise at once.
- **No blame.** The exercise tests the plan, not people. Findings name the plan, the process or the tool.
- **Show, do not tell.** Players act as they would, with the information they have, rather than describe what the plan says [3].

<a id="sec-after_action_review"></a>

# After-Action Review

The hot wash runs for 20 minutes at the end, led by the facilitator: what worked, what did not, what surprised the players. The evaluators draft the after-action report within ten working days, with each finding given an owner and a date in an improvement plan, and the security operations manager tracks the actions to closure [9] [3]. Plan changes are published as a new version and checked in the next executive tabletop, the second of the year [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.1: Policy and Plan*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.6: Writing the Incident Response Plan*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 20.1: Tabletop Exercises*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch20-exercises-adversary-emulation.qmd
4. DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.6: Choosing a Hybrid SOC*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
6. European Parliament and Council of the European Union (2022). *Directive (EU) 2022/2555 (NIS2), Articles 23 and 41: Reporting obligations; Transposition*. https://eur-lex.europa.eu/eli/dir/2022/2555/oj
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 16.5: Supplier and Supply Chain Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch16-incident-playbooks.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.4: Retainers, Insurance and Legal Privilege*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
9. Federal Emergency Management Agency (2026). *Homeland Security Exercise and Evaluation Program (HSEEP), 2020 doctrine*. https://www.fema.gov/emergency-managers/national-preparedness/exercises/hseep
