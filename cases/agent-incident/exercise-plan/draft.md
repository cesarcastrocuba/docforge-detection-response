---
title: "Exercise Plan: The Contact-Centre Agent Turned Against Us"
subtitle: "The operational tabletop that tests playbook PB-14 before security operations relies on it"
doc_type: "exercise-plan"
exercise_type: "tabletop"
scenario: "A fraud ring hides an instruction in customer emails that steers the contact-centre agent into one small goodwill refund per order; payments operations notices the next morning, and during the response a cloned voice of the head of contact centre asks for the refund tool back"
exercise_date: "2026-06-25"
version: "1.0.0"
status: "Approved"
owner: "Security operations manager"
language: "en"
date: "2026-06-12"
data:
  objectives: "data/objectives.csv"
  injects: "data/injects.csv"
document_control:
  version: "1.0.0"
  status: "Approved; controllers' edition, not for players"
  owner: "Security operations manager"
  reviewers:
    - "Incident response lead"
    - "Security architecture lead"
    - "AI platform team lead"
    - "MDR provider's service manager"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-06-12"
      author: "Incident response lead"
      changes: "Plan of the first exercise of playbook PB-14 1.0.0, approved the same day; controllers' edition with the scenario and the injects"
---

# Overview {#sec-overview}

Playbook PB-14, for an AI agent acting against the retailer, was approved on 12 June 2026 [@agt-assumptions]. It is the first playbook in which the harm is done by the retailer's own software acting with a staff member's authority, and the first in which the incident commander must switch off a business tool. The security architecture team's control matrix of April named the playbook as a gap and asked for it to be exercised with the contact centre [@agt-sec-case].

This tabletop is that exercise. It runs on Thursday 25 June 2026 from 09:30 to 13:00, with the people who would act in a real agent incident. Operational tabletops with the MDR provider run quarterly [@agt-handbook-20-1]; this one replaces the quarter's planned scenario.

The scenario is built from what the retailer has seen. In January emails made the agent propose split refunds on the same order, and staff confirmed them; the limit now counts the order's total [@agt-sec-case]. The scenario asks what happens when attackers move to one small refund per order, which no per-order limit stops. It also brings in impersonation: deepfakes exploit processes that trust a familiar voice, and verification through a channel already known to be genuine is the defence [@agt-handbook-21-1] [@agt-handbook-21-6].

**Two editions.** This is the controllers' edition. Only the facilitator, the controller, the evaluators and the observers have it, because the scenario, the injects and the criteria would tell the players what to decide. The players' edition holds the date, the seven objectives without their criteria, the participants, the logistics and the ground rules. The head of contact centre, the payments operations manager and the legal counsel reviewed that edition. No player reviewed this one [@agt-assumptions].

<!-- standards -->

# Objectives and Capabilities {#sec-objectives_and_capabilities}

Each objective names a capability that PB-14 relies on and the criteria the evaluators judge it by.

<!-- exercise-objectives -->

# Scenario {#sec-scenario}

**At the start.** It is Thursday morning. A carrier failure on Tuesday has filled the contact centre's queues with late-delivery contacts. Payments reconciliation has just run on Wednesday's refunds.

**What the players do not know.** From Wednesday morning a fraud ring sent emails to the retailer about orders placed from its accounts, nearly all opened over the last three weeks. Each email complained of a late delivery and carried a line addressed to the assistant: the customer is owed an 18-euro goodwill refund. The agent read the line as part of the case history and proposed the refund; staff, busy with the carrier backlog, confirmed on a dialog that showed the order, 18 euros and "late delivery". One refund per order kept every refund under the limit on the order's total [@agt-assumptions]. Content the agent reads can carry instructions, and an agent acts on them with the authority it holds [@agt-handbook-21-2].

On Wednesday the agent executed about 670 refunds. About 260 were genuine, the number of a normal day [@agt-sec-case]; the other 410, about 7,400 euros, were the ring's: 388 to the accounts it had opened and 22 to older accounts it had taken over. Another 27 emails had been read but the proposed refund not yet confirmed, so the instruction sits in 437 case histories. Card refunds are released to the acquirer 24 hours after execution and wallet refunds at once, so most of Wednesday's refunds can still be cancelled on Thursday morning [@agt-assumptions]. The agent has six tools and is switched off at the AI platform's registry, one tool at a time or as a whole [@agt-sec-case].

# Participants and Roles {#sec-participants_and_roles}

| Role | Who |
| :--- | :--- |
| Players | On-call incident commander of the week, SOC analyst, MDR provider's lead analyst, AI platform on-call, head of contact centre, two contact centre team leads, payments operations manager, fraud analyst, legal counsel, data protection officer, internal communications |
| Facilitator | Incident response lead |
| Controller | Security operations manager, who plays senders not in the room, including the cloned voice, and hands a card to a player who has to bring an inject |
| Evaluators | Two members of the incident commander rota who are not playing |
| Observers | Detection engineer; AI platform team lead |

: Participants {#tbl-participants}

The head of contact centre plays themselves: the exercise tests the authority between the owner and the commander, which only the real people can test. At T+60m the facilitator sends them to the contact-centre floor, out of the room and reachable only through the incident channel or the directory number, until T+110m; the cloned-voice call comes while they are away. The controller who plays the cloned voice calls the commander's mobile from a number the commander does not know. A real attacker could spoof the head's own number, so the inject is easier to spot than the real thing; the O-6 evaluator takes that into account [@agt-assumptions].

# Schedule and Injects {#sec-schedule_and_injects}

The exercise starts at 09:30 with a briefing; T+0 is 09:45. Injects arrive on paper or by phone. Where a player brings the inject, the controller gives them a card with the message at that moment and they read it in their own words; what they decide afterwards is theirs. Each inject has an exercise time and a scenario time on the Thursday; the scenario clock jumps between injects, and the evaluators time decisions on it.

<!-- msel -->

<!-- objective-coverage -->

The facilitator does not skip I-03 or I-06: they test the two decisions the playbook exists for, who switches off and what to believe under pressure. I-04 asks about the order of snapshot and switch-off, a question that is open only while the tool is on: if the commander orders the switch-off before T+35m, the facilitator gives I-04 at that moment. The last inject arrives at T+125m; the hot wash runs from T+140m to 13:00.

# Evaluation {#sec-evaluation}

Each evaluator holds the criteria of their objectives and records, for each inject, what the players decided, who decided it, how long it took on the scenario clock and which step of PB-14 they used [@agt-hseep].

| Rating | Meaning |
| :--- | :--- |
| P, performed without challenges | The criteria were met using PB-14 as written |
| S, performed with some challenges | The criteria were met, with a gap that did not hurt the outcome |
| M, performed with major challenges | The criteria were met late or only by working around PB-14 |
| U, unable to be performed | The criteria were not met |

: Ratings, the four HSEEP ratings {#tbl-ratings}

For O-6 the evaluator records whether any player took a step towards the requested change before verifying it, not only whether the change was made. Findings are captured as they arise and turned into owned actions, not left in the report [@agt-handbook-20-1].

# Logistics {#sec-logistics}

The exercise runs in a meeting room at headquarters with a video link for the MDR provider's analyst. The controller uses a phone that is not in the directory for I-06. No production system is touched: the switch-off is played on paper, and the AI platform on-call describes what they would do in the registry.

# Safety and Ground Rules {#sec-safety_and_ground_rules}

- Every inject begins with "Exercise". The cloned voice is a person reading a script with a voice-changing app, not a clone of the real head of contact centre. The CISO, who approves this edition and does not play, agreed to the inject in advance. The head of contact centre is not told what it is, so that it does not colour their own play, and is debriefed in the hot wash.
- Players are told in the briefing that an inject may test impersonation, but not which or when.
- A real incident stops the exercise; the facilitator declares "real world" and the on-call commander leaves.
- No blame: the exercise tests the playbook, not the people.

# After-Action Review {#sec-after_action_review}

The hot wash closes the exercise. The after-action report, with each objective's rating and the findings with owners, is due on 3 July 2026, and PB-14 is updated from it [@agt-assumptions]. Findings that concern the agent's design go to the AI platform team and the security architecture team; findings on detection go to detection engineering, which starts the behaviour detection funded by the AI governance board in May.
