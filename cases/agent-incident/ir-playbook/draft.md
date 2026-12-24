---
title: "Incident Response Playbook: An AI Agent Acting Against the Retailer"
subtitle: "From a behaviour alert to the agent switched off, the steering content found and the refunds undone"
doc_type: "ir-playbook"
playbook_id: "PB-14"
scenario: "An AI agent registered on the AI platform takes or proposes actions its owner would not approve, through injected content, a faulty model or prompt change, misuse by staff, or compromise of its identity"
version: "1.1.0"
status: "Approved"
owner: "Incident response lead"
review_date: "2027-01-15"
language: "en"
date: "2026-07-17"
data:
  steps: "data/steps.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Incident response lead"
  reviewers:
    - "AI platform team lead"
    - "Head of contact centre"
    - "Payments operations manager"
    - "MDR provider's service manager"
    - "Data protection officer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-06-12"
      author: "Incident response lead"
      changes: "First version from the security architecture team's draft runbook for the contact-centre agent, generalized to every acting agent in the registry"
    - version: "1.1.0"
      date: "2026-07-17"
      author: "Incident response lead"
      changes: "After the tabletop of 25 June: the incident commander switches off without the owner's consent; the AI platform on-call paged at declaration, with deputies and a second escalation after 15 minutes; evidence snapshot before switch-off; release of the agent's refunds stopped within an hour; notification decided within six hours; case text searched in the case management system; payments operations owns refund recovery; re-enabling only on an authenticated channel; verification of pressure requests"
---

# Scope and Trigger {#sec-scope_and_trigger}

This playbook covers the AI agents in the AI platform's registry that act: agents that call tools which change something, such as the contact-centre agent that executes refunds of up to 20 euros once a staff member confirms them [@agt-sec-case]. Agents are privileged non-human identities: a manipulated or faulty agent with broad access can cause harm as quickly as a compromised administrator [@agt-handbook-21-2]. An agent that only answers, such as the shopping assistant, is covered by the AI incident categories and its own kill switch, not by this playbook [@agt-handbook-21-3].

The playbook starts when any of these arrives:

- an alert of DET-0138 on an agent's behaviour, once it is live, or a burst of policy denials for one agent;
- a report from payments operations or the fraud team of unusual refunds or vouchers;
- a staff member's report that the agent proposed something odd;
- a report from the AI platform team of an agent outside its registry entry.

<!-- standards -->

Agent incidents are not a new category. They keep the category of their effect, fraud, data exposure or unauthorized access, with the AI attribute that brings in the AI product owner and the machine learning platform team [@agt-handbook-21-3]. When an agent's identity is stolen and used outside the agent, A-05 revokes its tokens and the identity playbook takes over.

**Why this playbook changed.** Version 1.0.0 was tested in a tabletop on 25 June 2026. On the scenario clock the refund tool stayed on for 2 hours 40 minutes after declaration: the incident commander and the head of contact centre each thought the other decided, and the playbook did not page the AI platform on-call, who holds the switch. The audit log had every tool call's parameters and decision but not the case text the agent read, so finding the steering emails took the case management search, which the playbook did not mention. A call in the head of contact centre's cloned voice, asking to keep the refund tool on, was acted on before anyone verified it. And while the players looked for the emails, card refunds of the previous morning went on leaving their 24-hour hold; 110 of the 410 fraudulent refunds were gone before anyone named payments operations [@agt-assumptions]. Version 1.1.0 answers each of these.

# Severity and Escalation {#sec-severity_and_escalation}

Severity uses the retailer's single four-level scale, assessed on impact [@agt-handbook-4-3], with the AI attribute [@agt-handbook-21-3].

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | An agent's actions affect an important business service, or personal data of many customers left the retailer | CISO and crisis team within the hour |
| 2 | Money moved to more than 20 customers, personal data of more than 100 customers read or sent, or a customer-facing agent | CISO within one hour; AI governance board secretary the same day |
| 3 | Proposals or actions stopped by staff, limits or policy, or money moved to 20 customers or fewer; the default | Security operations manager in the morning |
| 4 | Explained by a legitimate change in volume | Detection backlog |

: Severity in this playbook {#tbl-severity}

Two people act in the first minutes. The analyst declares the incident (A-01), which pages everyone at once; the incident commander then sets the level (A-03). Every limit counted "from declaration" runs from the analyst's declaration, not from the level [@agt-assumptions].

The thresholds of 20 and 100 customers and the escalations are the retailer's choices for this playbook: an agent can repeat a harmful action all day, so the number of customers it has already reached matters more than the amount of any one action [@agt-assumptions]. The incident commander raises a level when in doubt and lowers it as facts arrive [@agt-handbook-4-3].

A page that nobody acknowledges within 15 minutes goes to the security operations manager and to the role's deputy in @tbl-roles. If no commander has answered, the security operations manager takes the command and decides the switch-off. If the AI platform on-call has not answered, the AI platform team lead switches off, and the snapshot is skipped so that the 30 minutes still hold. The owner's silence stops nothing [@agt-assumptions].

# Roles and Contacts {#sec-roles_and_contacts}

| Role | Who | Deputy | How to reach |
| :--- | :--- | :--- | :--- |
| Analyst | SOC analyst on shift or the MDR provider's analyst | The other of the two | Case system; provider's phone line |
| On-call incident commander | From the rota | Secondary on the rota, then the security operations manager | Paging platform |
| AI platform on-call | Holds the registry switch, the tool scopes and token revocation | AI platform team lead, with the same rights at the registry | Paging platform |
| Agent's owner | Head of contact centre for the contact-centre agent; others in the registry | Contact centre duty manager | Paging platform; mobile from the directory |
| Contact centre duty manager | Moves staff to manual handling | A team lead on the floor | Phone from the rota |
| Payments operations | On-call; stops, cancels and recovers refunds | Payments operations manager | Paging platform; manager by phone |
| Fraud analyst | Staff involvement, customer accounts | Payments operations manager | Case system |
| Data protection officer and legal | Notification assessment | Named on the rota | Phone from the rota |

: Roles and contacts {#tbl-roles}

# Response Steps {#sec-response_steps}

The steps are numbered in the order they start, and the table groups them by phase. A-04 to A-06 run in the first hour, side by side: the AI platform on-call stops new harm while payments operations keeps the refunds already executed from leaving. Scoping (A-08 to A-10) begins once the tool is off and decides what recovery has to undo. The agent comes back only after A-11 and A-12.

<!-- playbook-steps -->

<!-- playbook-owners -->

@fig-switch-off shows A-02 to A-06, the path that has to finish while the agent may still be acting and its refunds are still in the hold. The agent's owner, who is paged with the others and then told what was switched off, is left out of the figure.

```diagram
type: sequence
id: fig-switch-off
title: "From a behaviour alert to the agent switched off"
alt: "The SOC analyst declares an incident with the AI attribute; automation pages the incident commander, the AI platform on-call and the agent's owner together, and payments operations when the agent moves money. The commander sets severity and asks the AI platform on-call for an evidence snapshot, then for the switch-off of the harmful tool at the registry. The platform on-call confirms. The commander asks payments operations to stop the release of the agent's refunds, and payments operations confirms."
participants:
  - {id: soc, kind: person, label: SOC analyst}
  - {id: ic, kind: person, label: Incident commander}
  - {id: plat, kind: person, label: AI platform on-call}
  - {id: pay, kind: person, label: "Payments operations"}
messages:
  - {from: soc, to: ic, label: "Declared; all paged"}
  - {from: ic, to: plat, label: "Snapshot, then tool off"}
  - {from: plat, to: ic, label: "Done; hash kept", kind: reply}
  - {from: ic, to: pay, label: "Stop the refund release"}
  - {from: pay, to: ic, label: "Release stopped", kind: reply}
```

# Decision Points {#sec-decision_points}

**Switch off what (A-05).** The commander switches off the tool that does the harm when the harm is in one tool, so that staff keep the agent's reading and drafting; the whole agent when the harm is in more than one tool, when the agent reads data it should not, or when the cause is unknown. Kill switches exist so that a product owner or incident commander can disable a capability in minutes without a release, and the playbook lists who may use them [@agt-handbook-21-3]. The owner is informed, not asked: in the tabletop, asking cost more than two hours [@agt-assumptions].

**Snapshot first, or switch off first (A-04).** Take the snapshot first when it needs less than ten minutes; otherwise switch off first and record why [@agt-assumptions]. The order matters because a switch-off changes the registry and may change the orchestrator's state, while reproduction of AI behaviour is often partial and the investigation relies on telemetry and the exact configuration [@agt-handbook-21-3].

**Stop every refund, not only the suspicious ones (A-06).** Payments operations stops the release of all the agent's card refunds. In the first hour nobody can tell the fraudulent ones from the genuine ones, and a refund that has gone to the acquirer cannot be recalled. The cost is a day's delay for customers with a genuine refund, about 260 on a normal day; picking out the suspicious ones first was rejected, because the search for the steering text took hours in the tabletop [@agt-assumptions].

**Decide on notification within six hours (A-16).** Record the decision within six hours of declaration with what is known by then, and revisit it when A-08 shows what the agent read. It cannot wait for the refund review, because the 24 hours of the NIS2 early warning and the 72 hours of the GDPR run from awareness [@agt-handbook-18-1] [@agt-handbook-18-2]. The limit is the one of the retailer's other playbooks [@agt-assumptions].

**Re-enable (A-14).** The agent comes back when the steering content is gone (A-11), an evaluation test that would have caught the incident passes (A-12) [@agt-handbook-21-3] and the behaviour detection is running; until the detection is live, team leads review every agent refund for the first day instead. Re-enabling needs the commander and the owner together, on the incident channel or in person [@agt-assumptions].

**Requests under pressure (A-17).** Do nothing on a call or message that asks to re-enable the agent, raise a limit or skip a step until the requester confirms on the incident channel or by a call-back to the number in the directory. A separate channel already known to be genuine is the defence, however convincing the voice or face [@agt-handbook-21-1]. In the tabletop a cloned voice of the head of contact centre kept the refund tool on for a while [@agt-assumptions].

# Communication {#sec-communication}

Inside security operations the incident channel is the record; the out-of-band channel is used if the corporate collaboration platform may be affected [@agt-handbook-4-5]. The contact centre's duty manager hears first, because staff lose part of their tools; team leads tell staff what to do instead, and that the agent's mistakes are not theirs. Staff who confirmed what the agent proposed are not blamed: the confirmation screen shows the parameters of the call, and confirmation fatigue is a known, accepted risk of the design [@agt-sec-case]. Customers hear nothing unless the notification assessment requires it or a customer was harmed.

# Evidence Handling {#sec-evidence_handling}

Evidence of an agent incident lives in four places, and each has its own retention: the audit log of tool calls in the security log store, 13 months for money actions; the orchestrator's context store with the case text the agent read and the model's output, 30 days; the registry's history of the agent's versions; and the case management system [@agt-sec-case] [@agt-assumptions]. The 30-day context store is the one that disappears: A-04 and A-09 copy what the incident needs into the forensic store with a hash, and the commander asks the AI platform team to suspend deletion for the agent until the review ends [@agt-handbook-4-5].

# Recovery and Closure {#sec-recovery_and_closure}

Payments operations owns the money (A-13). Card refunds are released to the acquirer 24 hours after execution and wallet refunds at once; a released card refund cannot be recalled. Payments operations cancels the fraudulent refunds stopped in A-06, releases the genuine ones the same day, claws back unspent wallet credit, and writes off the rest under the refund policy, referring them to the fraud team [@agt-assumptions]. The incident closes when every money action has an outcome, the steering content is gone, the agent is back with its new test passing, and the notification assessment is recorded [@agt-handbook-4-3].

# Post-Incident Review {#sec-post_incident_review}

Level 1 and 2 incidents are reviewed without blame within five working days of closure [@agt-assumptions]. Each AI incident should leave at least one evaluation test that would have caught it, so that future model or prompt changes are checked against it [@agt-handbook-21-3]. Findings go to the agent's threat model, the evaluation suite, the behaviour detection and this playbook. The playbook is reviewed after every level 1 or 2 use, after each exercise, and at least every six months.
