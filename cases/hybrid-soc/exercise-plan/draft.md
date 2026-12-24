---
title: "Exercise Plan: Ransomware Through a Supplier's Door"
subtitle: "The executive tabletop that tests the new incident response plan before peak trading"
doc_type: "exercise-plan"
exercise_type: "tabletop"
scenario: "Ransomware operators use a supplier's remote access to reach store servers on the Saturday of a weekend sale, then demand a ransom and claim to hold customer data"
exercise_date: "2024-09-19"
version: "1.0.0"
status: "Approved"
owner: "Security operations manager"
language: "en"
date: "2024-08-30"
data:
  objectives: "data/objectives.csv"
  injects: "data/injects.csv"
document_control:
  version: "1.0.0"
  status: "Approved; controllers' edition, not for players"
  owner: "Security operations manager"
  reviewers:
    - "Retainer firm's exercise lead"
    - "Head of IT operations"
    - "Head of stores' deputy"
    - "Data protection deputy"
  approvers:
    - "Head of internal audit"
  history:
    - version: "1.0.0"
      date: "2024-08-30"
      author: "Security operations manager"
      changes: "Plan of the first executive tabletop of the incident response plan published on 23 August 2024; controllers' edition with the scenario and the injects"
---

# Overview {#sec-overview}

The retailer's incident response plan of 2019 ran to 48 pages and had never been exercised [@soc-handbook-4-1]. Its replacement, published on 23 August 2024, is built from the priority scenarios: a two-page policy approved by the executive committee that delegates containment authority to the incident commanders by asset class, a plan of 14 pages with a declaration checklist, the engagement sequence for retainer, insurer and counsel, a notification decision table and six playbooks, and a one-page card for each role [@soc-handbook-4-6]. The CISO wants it exercised before peak trading [@soc-handbook-4-6].

This tabletop is that exercise. It runs on Thursday 19 September 2024 from 09:30 to 12:30, at headquarters, with the executive committee and the incident commander on the rota that week, who plays the day-shift commander taking over the scenario's incident. It is the first of the two executive tabletops a year in the retailer's exercise programme [@soc-handbook-20-1]. It tests decisions, not tools: nobody touches a system.

**Two editions.** This is the controllers' edition. Only the facilitator, the controllers, the evaluators and the observers have it, because the scenario, the injects and the criteria in it would tell the players what to decide. The players' edition holds the date, the seven objectives without their criteria, the participants, the logistics and the ground rules. The chief executive officer approved that edition on 30 August and the CISO sponsors the exercise; both play, so neither has seen this one. Internal audit, which observes and reports to the board's audit committee, approved the full plan in their place [@soc-assumptions].

The scenario joins three things the retailer has just changed. The supplier gateway is a must-call asset for the MDR provider, and its playbook was rewritten after an alert waited five hours in an old mailbox in August [@soc-handbook-2-6]. Store servers may be isolated by an incident commander but not by the provider. And the plan's severity criteria, retainer sequence and notification table have never been used.

<!-- standards -->

# Objectives and Capabilities {#sec-objectives_and_capabilities}

Each objective names a capability of the plan and the criteria the evaluators judge it by. The objectives follow the plan's parts in the order a real incident would use them. O-4 includes the NIS2 early warning although the duty does not bind the retailer yet: member states apply their national measures from 18 October 2024, a month after the exercise, and the plan applies the directive's times early as policy [@soc-nis2] [@soc-assumptions].

<!-- exercise-objectives -->

# Scenario {#sec-scenario}

**At the start.** It is Saturday morning of the autumn weekend sale. Online orders are 40 percent above a normal Saturday and the stores are full. The night was handled under playbook PB-04 by the commander on call overnight, who is not playing. A supplier session through the gateway at 03:10 reached two store servers; the provider paged the commander, who had the session ended and the supplier's accounts suspended and reset at 04:05, took EDR snapshots of the two servers and set level 3: the snapshots showed only the remote support tool the supplier always uses, and the supplier's security contact could not be reached until its office opened. The business owner was told at 06:40. The night commander handed over at 09:00, and the players take the case at 09:40.

**What the players do not know.** The supplier's engineer reused a password that was taken in a breach at another customer of the supplier; the operators used it from a device that the gateway had never seen. In the 55 minutes before suspension they installed their own copy of the supplier's usual remote support tool, under the same name, on two store servers, and created a local administrator account on each, which the snapshots did not list because local account changes on store servers were not yet collected. Through the tool they reached six more store servers over the store network and started encrypting files on all eight at 09:55, after the stores opened. Tills can sell offline for about four hours before their local limits stop them, which is a technical ceiling; the board tolerates two, because beyond that the refused cards, the queues and the unreconciled sales cost more than closing a store [@soc-handbook-2-6] [@soc-assumptions]. Online ordering and the warehouses are not affected, and the card data on the store servers is encrypted at the terminal and tokenized [@soc-assumptions].

The scenario is the one the plan names for its first tabletop, ransomware spreading from a supplier's remote access to store servers during a weekend sale [@soc-handbook-4-6], and it joins two threat classes of the retailer's profile: ransomware and supplier compromise [@soc-handbook-16-5]. Information arrives incomplete and late on purpose: store managers report slow tills before anyone links them to the gateway, and the ransom note makes a claim about customer data that nobody can check in the time available. The night's level 3 was a reasonable reading of what was known at 04:30; the exercise tests whether the players revisit it when the facts change.

# Participants and Roles {#sec-participants_and_roles}

| Role | Who |
| :--- | :--- |
| Players | Chief executive officer, chief financial officer, chief operating officer, chief information officer, CISO, general counsel, head of communications, data protection officer, head of stores, supply chain director, the on-call incident commander of the week |
| Facilitator | The retainer firm's exercise lead, paid from unused retainer hours |
| Controllers | Security operations manager (night commander, day-shift analyst, insurer), head of stores' deputy (store managers), head of IT operations, data protection deputy, communications deputy (press) |
| Evaluators | Two members of the incident commander rota who are not playing, one per half of the objectives |
| Observers | Internal audit; the MDR provider's service manager |

: Participants {#tbl-participants}

The facilitator is external so that the CISO can play rather than run the exercise. Unused hours of the incident response retainer fund one tabletop a year [@soc-handbook-4-4]. The MDR provider's service manager observes, because the first inject is the provider's call, and the joint night exercise with the provider is a separate quarterly exercise [@soc-handbook-2-6].

# Schedule and Injects {#sec-schedule_and_injects}

The exercise starts at 09:30 with a ten-minute briefing; T+0 is 09:40. Injects arrive on paper and by the facilitator reading them aloud; a controller plays each sender. Times in the injects are scenario times on the Saturday.

<!-- msel -->

<!-- objective-coverage -->

The facilitator may hold an inject if the players are still on the previous decision, but does not skip I-04, I-07 or I-10: those are the decisions the plan exists for. The last inject arrives at T+140m; the hot wash runs from T+150m to the end at 12:30.

# Evaluation {#sec-evaluation}

Each evaluator holds the criteria of their objectives and records, for each inject, what the players decided, who decided it, how long it took and which part of the plan they used. Times are measured from the inject that makes a decision possible: for O-1, from I-03, which is the first inject that meets the level 1 criteria. The evaluators also record the time from I-01, the first information of the day, because the plan's own measure of declaration runs from the first alert.

| Rating | Meaning |
| :--- | :--- |
| P, performed without challenges | The criteria were met using the plan as written |
| S, performed with some challenges | The criteria were met, with a gap in the plan that did not hurt the outcome |
| M, performed with major challenges | The criteria were met late or only by working around the plan |
| U, unable to be performed | The criteria were not met |

: Ratings, the four HSEEP ratings {#tbl-ratings}

The ratings are those of the HSEEP exercise evaluation guides [@soc-hseep], and every exercise in the retailer's programme uses the same four so that results compare from one year to the next [@soc-assumptions]. The evaluators also note every point where a player asks "what does the plan say" and the answer takes more than a minute to find: those are the plan's usability findings.

# Logistics {#sec-logistics}

The executive meeting room at headquarters, with printed copies of the policy, the plan and the role cards, and a screen for the timeline. Controllers' copies are numbered and collected at the end. Players bring the role cards they would use; phones stay on for the I-10 inject, which uses the real out-of-band tenant to test that every player can sign in. Lunch follows the after-action discussion.

# Safety and Ground Rules {#sec-safety_and_ground_rules}

- **No real systems.** Nothing in the exercise is done on a production system. The I-10 sign-in to the out-of-band tenant is the only live action.
- **Real incident first.** The on-call commander keeps their pager, and the secondary on-call is told the exercise is running. A real incident goes to the secondary; if it needs the commander, the facilitator pauses and an evaluator plays the commander.
- **Stop word.** "Real world" said by anyone stops the exercise at once.
- **No blame.** The exercise tests the plan, not people. Findings name the plan, the process or the tool.
- **Show, do not tell.** Players act as they would, with the information they have, rather than describe what the plan says [@soc-handbook-20-1].

# After-Action Review {#sec-after_action_review}

The hot wash runs for 20 minutes at the end, led by the facilitator: what worked, what did not, what surprised the players. The evaluators draft the after-action report within ten working days, with each finding given an owner and a date in an improvement plan, and the security operations manager tracks the actions to closure [@soc-hseep] [@soc-handbook-20-1]. Plan changes are published as a new version and checked in the next executive tabletop, the second of the year [@soc-handbook-20-1].
