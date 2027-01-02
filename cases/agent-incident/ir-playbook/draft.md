# Incident Response Playbook: An AI Agent Acting Against the Retailer

*From a behaviour alert to the agent switched off, the steering content found and the refunds undone*

2026-07-17
<a id="sec-scope_and_trigger"></a>

# Scope and Trigger

This playbook covers the AI agents in the AI platform's registry that act: agents that call tools which change something, such as the contact-centre agent that executes refunds of up to 20 euros once a staff member confirms them [1]. Agents are privileged non-human identities: a manipulated or faulty agent with broad access can cause harm as quickly as a compromised administrator [2]. An agent that only answers, such as the shopping assistant, is covered by the AI incident categories and its own kill switch, not by this playbook [3].

The playbook starts when any of these arrives:

- an alert of DET-0138 on an agent's behaviour, once it is live, or a burst of policy denials for one agent;
- a report from payments operations or the fraud team of unusual refunds or vouchers;
- a staff member's report that the agent proposed something odd;
- a report from the AI platform team of an agent outside its registry entry.

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and ISO/IEC 27035-2:2023. It is aligned with their structure and vocabulary; it is not a certification of conformance.

Agent incidents are not a new category. They keep the category of their effect, fraud, data exposure or unauthorized access, with the AI attribute that brings in the AI product owner and the machine learning platform team [3]. When an agent's identity is stolen and used outside the agent, A-05 revokes its tokens and the identity playbook takes over.

**Why this playbook changed.** Version 1.0.0 was tested in a tabletop on 25 June 2026. On the scenario clock the refund tool stayed on for 2 hours 40 minutes after declaration: the incident commander and the head of contact centre each thought the other decided, and the playbook did not page the AI platform on-call, who holds the switch. The audit log had every tool call's parameters and decision but not the case text the agent read, so finding the steering emails took the case management search, which the playbook did not mention. A call in the head of contact centre's cloned voice, asking to keep the refund tool on, was acted on before anyone verified it. And while the players looked for the emails, card refunds of the previous morning went on leaving their 24-hour hold; 110 of the 410 fraudulent refunds were gone before anyone named payments operations [4]. Version 1.1.0 answers each of these.

<a id="sec-severity_and_escalation"></a>

# Severity and Escalation

Severity uses the retailer's single four-level scale, assessed on impact [5], with the AI attribute [3].

<a id="tbl-severity"></a>**Table 1.** Severity in this playbook

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | An agent's actions affect an important business service, or personal data of many customers left the retailer | CISO and crisis team within the hour |
| 2 | Money moved to more than 20 customers, personal data of more than 100 customers read or sent, or a customer-facing agent | CISO within one hour; AI governance board secretary the same day |
| 3 | Proposals or actions stopped by staff, limits or policy, or money moved to 20 customers or fewer; the default | Security operations manager in the morning |
| 4 | Explained by a legitimate change in volume | Detection backlog |

Two people act in the first minutes. The analyst declares the incident (A-01), which pages everyone at once; the incident commander then sets the level (A-03). Every limit counted "from declaration" runs from the analyst's declaration, not from the level [4].

The thresholds of 20 and 100 customers and the escalations are the retailer's choices for this playbook: an agent can repeat a harmful action all day, so the number of customers it has already reached matters more than the amount of any one action [4]. The incident commander raises a level when in doubt and lowers it as facts arrive [5].

A page that nobody acknowledges within 15 minutes goes to the security operations manager and to the role's deputy in [Table 2](#tbl-roles). If no commander has answered, the security operations manager takes the command and decides the switch-off. If the AI platform on-call has not answered, the AI platform team lead switches off, and the snapshot is skipped so that the 30 minutes still hold. The owner's silence stops nothing [4].

<a id="sec-roles_and_contacts"></a>

# Roles and Contacts

<a id="tbl-roles"></a>**Table 2.** Roles and contacts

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

<a id="sec-response_steps"></a>

# Response Steps

The steps are numbered in the order they start, and the table groups them by phase. A-04 to A-06 run in the first hour, side by side: the AI platform on-call stops new harm while payments operations keeps the refunds already executed from leaving. Scoping (A-08 to A-10) begins once the tool is off and decides what recovery has to undo. The agent comes back only after A-11 and A-12.

<a id="tbl-playbook-steps"></a>**Table 3.** Response steps by phase

| Phase | ID | Action | Owner | Decision | Evidence | Target time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Detect | A-01 | Triage the signal: a behaviour alert on an agent (DET-0138), a policy denial burst, a payments or fraud report of unusual refunds, a staff report that the agent proposes something odd, or an AI platform report. Open an incident with the AI attribute and name the agent and its tools | MDR analyst or SOC analyst on shift | Declare when the agent took or proposed an action its owner would not have approved; otherwise record and close | Alert, the agent's registry entry, the first ten audit records | 15 minutes |
| Analyse | A-02 | Page the on-call incident commander, the AI platform on-call and the agent's owner together; the AI attribute routes the incident to the AI product owner and the platform team. When the agent moves money, page payments operations as well. A page not acknowledged within 15 minutes goes to the security operations manager and to the role's deputy | Automation | No commander after 15 minutes: the security operations manager takes the command, and the switch-off decision with it, until one joins | Paging and acknowledgement times | At declaration; acknowledged within 15 minutes |
| Analyse | A-03 | Set severity from the table: level 3 by default; level 2 when the agent moved money to more than 20 customers, read or sent personal data of more than 100 customers, or is customer-facing | On-call incident commander | Raise one level when in doubt | Decision log entry | 10 minutes from acknowledgement |
| Analyse | A-08 | Pull every audit record of the agent since the earliest suspicious call: tool, parameters, staff member, policy decision, result | SOC analyst | — | Audit log export with hash | 1 hour |
| Analyse | A-09 | Find the content that steered the agent: search the case management system and the orchestrator's context store for the phrase, sender or attachment in the first suspicious cases; list every case and order that holds it | SOC analyst with the AI platform on-call | — | Search queries, results and the matching case texts | 4 hours |
| Analyse | A-10 | Assess staff involvement: which staff confirmed the actions, whether any pattern points to collusion rather than confirmation fatigue | Fraud analyst | Involve HR and legal only on evidence beyond confirmations | Confirmation records per staff member | 24 hours |
| Contain | A-04 | Ask the AI platform on-call for an evidence snapshot of the agent: registry entry, model and prompt versions, tool gateway configuration and the orchestrator's context store for the agent; skip it if it would take more than 10 minutes | On-call incident commander | — | Snapshot hash and location in the forensic store | 10 minutes |
| Contain | A-05 | Switch off the tool that does harm at the registry, which removes its scope from the agent's token exchange so that reading and drafting continue; switch off the whole agent if the harm is not in one tool, and then also revoke its tokens and block it at the token exchange. The incident commander decides; the agent's owner is told, not asked. If the on-call has not acknowledged after 15 minutes, their deputy, the AI platform team lead, does it | AI platform on-call | Deputy called in: skip the snapshot of A-04 and switch off first. Whole agent when the harm is in more than one tool, when tool calls show the agent reading data it should not, or when the cause is unknown | Registry change record; token revocation record for a whole-agent switch-off | 30 minutes from declaration |
| Contain | A-06 | Stop the release of the agent's card refunds to the acquirer, all of them and not only the suspicious ones, until A-13 has sorted them | Payments operations | The hold ends 24 hours after each refund, so every hour of delay lets an hour of refunds go. Refunds shown to be genuine are released as A-13 clears them | Release batch suspended; time and reference in the case | 1 hour from declaration |
| Contain | A-07 | Tell the contact centre's duty manager to switch staff to manual handling for the tools switched off; staff keep their own screens and authority | Agent's owner | — | Message to team leads | 15 minutes after A-05 |
| Eradicate | A-11 | Remove or quarantine the steering content from the cases found in A-09 so that the agent cannot read it again; delete the agent's proposals still waiting for a staff member's confirmation and clear any memory it keeps of those cases; block the senders at the mail gateway | Contact centre team leads with the SOC analyst | — | List of cases cleaned | Before re-enabling |
| Eradicate | A-12 | Add the case to the agent's evaluation suite and the red team's scenarios; fix the limit, rule or tool contract that let it through | AI platform team with the agent's owner | Re-enable only once the new test passes | Test id; change record | Before re-enabling |
| Recover | A-13 | Identify every money action of the incident; cancel the fraudulent refunds stopped in A-06 and release the genuine ones; claw back unspent wallet credit; write off released refunds and refer them to the fraud team | Payments operations | Write off below the recovery cost threshold of the refund policy | Refund list with outcome per refund | 24 hours |
| Recover | A-14 | Re-enable the agent or tool on the incident commander's and the owner's joint approval, given on the incident channel or in person, never on a call or message alone; watch the first hour | On-call incident commander and agent's owner | Re-enable when A-11 and A-12 are done and the behaviour detection is running, or until it is live with team leads reviewing every agent refund for the first day | Approval record on the incident channel | After A-11 and A-12 |
| Communicate | A-15 | Keep the CISO and the AI governance board's secretary informed by severity; tell contact centre staff what happened without blame for those who confirmed | On-call incident commander | — | Update log | Level 2: CISO within 1 hour |
| Communicate | A-16 | Assess notification with the data protection officer and legal: personal data breach, AI Act classification of the agent from the notification map, payment scheme or supervisory reporting | Data protection officer | Notify when the notification map requires it. Borderline NIS2 significance: send the early warning, due 24 hours after awareness | Assessment record | Decision within 6 hours of declaration |
| Communicate | A-17 | Treat any request during the incident to re-enable the agent, change its limits or skip a step as unverified until confirmed through a known channel, whatever voice or face it comes with | All responders | — | Record of the request and its verification | Throughout |
| Learn | A-18 | Run a blameless review within five working days of closure for level 1 and 2; feed findings to the agent's threat model, the evaluation suite and this playbook | Incident response lead | — | Review record | 5 working days from closure |

<a id="tbl-playbook-owners"></a>**Table 4.** Steps by owner

| Owner | Steps | IDs | Phases |
| :--- | ---: | :--- | :--- |
| MDR analyst or SOC analyst on shift | 1 | A-01 | Detect |
| Automation | 1 | A-02 | Analyse |
| On-call incident commander | 3 | A-03, A-04, A-15 | Analyse, Contain, Communicate |
| AI platform on-call | 1 | A-05 | Contain |
| Payments operations | 2 | A-06, A-13 | Contain, Recover |
| Agent's owner | 1 | A-07 | Contain |
| SOC analyst | 1 | A-08 | Analyse |
| SOC analyst with the AI platform on-call | 1 | A-09 | Analyse |
| Fraud analyst | 1 | A-10 | Analyse |
| Contact centre team leads with the SOC analyst | 1 | A-11 | Eradicate |
| AI platform team with the agent's owner | 1 | A-12 | Eradicate |
| On-call incident commander and agent's owner | 1 | A-14 | Recover |
| Data protection officer | 1 | A-16 | Communicate |
| All responders | 1 | A-17 | Communicate |
| Incident response lead | 1 | A-18 | Learn |

[Figure 1](#fig-switch-off) shows A-02 to A-06, the path that has to finish while the agent may still be acting and its refunds are still in the hold. The agent's owner, who is paged with the others and then told what was switched off, is left out of the figure.

<a id="fig-switch-off"></a>

![The SOC analyst declares an incident with the AI attribute; automation pages the incident commander, the AI platform on-call and the agent's owner together, and payments operations when the agent moves money. The commander sets severity and asks the AI platform on-call for an evidence snapshot, then for the switch-off of the harmful tool at the registry. The platform on-call confirms. The commander asks payments operations to stop the release of the agent's refunds, and payments operations confirms.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: From a behaviour alert to the agent switched off

<a id="sec-decision_points"></a>

# Decision Points

**Switch off what (A-05).** The commander switches off the tool that does the harm when the harm is in one tool, so that staff keep the agent's reading and drafting; the whole agent when the harm is in more than one tool, when the agent reads data it should not, or when the cause is unknown. Kill switches exist so that a product owner or incident commander can disable a capability in minutes without a release, and the playbook lists who may use them [3]. The owner is informed, not asked: in the tabletop, asking cost more than two hours [4].

**Snapshot first, or switch off first (A-04).** Take the snapshot first when it needs less than ten minutes; otherwise switch off first and record why [4]. The order matters because a switch-off changes the registry and may change the orchestrator's state, while reproduction of AI behaviour is often partial and the investigation relies on telemetry and the exact configuration [3].

**Stop every refund, not only the suspicious ones (A-06).** Payments operations stops the release of all the agent's card refunds. In the first hour nobody can tell the fraudulent ones from the genuine ones, and a refund that has gone to the acquirer cannot be recalled. The cost is a day's delay for customers with a genuine refund, about 260 on a normal day; picking out the suspicious ones first was rejected, because the search for the steering text took hours in the tabletop [4].

**Decide on notification within six hours (A-16).** Record the decision within six hours of declaration with what is known by then, and revisit it when A-08 shows what the agent read. It cannot wait for the refund review, because the 24 hours of the NIS2 early warning and the 72 hours of the GDPR run from awareness [6] [7]. The limit is the one of the retailer's other playbooks [4].

**Re-enable (A-14).** The agent comes back when the steering content is gone (A-11), an evaluation test that would have caught the incident passes (A-12) [3] and the behaviour detection is running; until the detection is live, team leads review every agent refund for the first day instead. Re-enabling needs the commander and the owner together, on the incident channel or in person [4].

**Requests under pressure (A-17).** Do nothing on a call or message that asks to re-enable the agent, raise a limit or skip a step until the requester confirms on the incident channel or by a call-back to the number in the directory. A separate channel already known to be genuine is the defence, however convincing the voice or face [8]. In the tabletop a cloned voice of the head of contact centre kept the refund tool on for a while [4].

<a id="sec-communication"></a>

# Communication

Inside security operations the incident channel is the record; the out-of-band channel is used if the corporate collaboration platform may be affected [9]. The contact centre's duty manager hears first, because staff lose part of their tools; team leads tell staff what to do instead, and that the agent's mistakes are not theirs. Staff who confirmed what the agent proposed are not blamed: the confirmation screen shows the parameters of the call, and confirmation fatigue is a known, accepted risk of the design [1]. Customers hear nothing unless the notification assessment requires it or a customer was harmed.

<a id="sec-evidence_handling"></a>

# Evidence Handling

Evidence of an agent incident lives in four places, and each has its own retention: the audit log of tool calls in the security log store, 13 months for money actions; the orchestrator's context store with the case text the agent read and the model's output, 30 days; the registry's history of the agent's versions; and the case management system [1] [4]. The 30-day context store is the one that disappears: A-04 and A-09 copy what the incident needs into the forensic store with a hash, and the commander asks the AI platform team to suspend deletion for the agent until the review ends [9].

<a id="sec-recovery_and_closure"></a>

# Recovery and Closure

Payments operations owns the money (A-13). Card refunds are released to the acquirer 24 hours after execution and wallet refunds at once; a released card refund cannot be recalled. Payments operations cancels the fraudulent refunds stopped in A-06, releases the genuine ones the same day, claws back unspent wallet credit, and writes off the rest under the refund policy, referring them to the fraud team [4]. The incident closes when every money action has an outcome, the steering content is gone, the agent is back with its new test passing, and the notification assessment is recorded [5].

<a id="sec-post_incident_review"></a>

# Post-Incident Review

Level 1 and 2 incidents are reviewed without blame within five working days of closure [4]. Each AI incident should leave at least one evaluation test that would have caught it, so that future model or prompt changes are checked against it [3]. Findings go to the agent's threat model, the evaluation suite, the behaviour detection and this playbook. The playbook is reviewed after every level 1 or 2 use, after each exercise, and at least every six months.

# References

1. DocForge security architecture examples (2026). *Delegated authority for the contact-centre agent (security architecture case)*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/case.md
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.2: Monitoring AI Applications and Agents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.3: Incidents Involving AI Systems*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
4. DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.3: Severity and Classification*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.1: The Notification Map*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.2: Assessing Significance and Materiality*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.1: Attacks Using AI*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.5: Out-of-Band Communication and Tooling*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
