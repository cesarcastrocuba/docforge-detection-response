# When the agent is the incident

This is the brief the security operations manager gives the incident response lead and
detection engineering. Facts marked *(handbook 21.3)* or similar come from the section of the
*Detection and Incident Response Handbook* named in brackets; facts marked *(security
architecture case)* come from the contact-centre agent case of the security architecture
examples; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's contact centre has used an AI agent since September 2025. The agent
reads orders and case histories for the staff member who opens it, drafts replies and proposes
refunds; it executes refunds of up to 20 euros once the staff member confirms them, and since
January 2026 that limit counts the order's total. It acts with a token naming the staff member
and the agent, every tool call is in an append-only audit log, and the AI platform team can
switch it off in minutes *(security architecture case)*. It executes about 7,800 refunds a
month *(security architecture case)*.

In January 2026 emails asking for refunds "in two parts" made the agent propose split refunds
that staff confirmed; a weekly review of agent actions found them three days after the last
one. The security architecture team's control matrix of April 2026 left two gaps to security
operations: the agent incident playbook was a draft, and nothing watched the agent's behaviour
except that weekly review *(security architecture case)*.

## 2. Why it matters to security operations

- **Agents are privileged non-human identities.** A manipulated or faulty agent with broad
  access can cause harm as quickly as a compromised administrator *(handbook 21.2)*.
- **AI incidents fall between teams** unless categories and playbooks name them, and kill
  switches must be usable by the incident commander *(handbook 21.3)*.
- **Pressure invites impersonation.** Deepfakes exploit processes that trust a familiar voice
  or face; the service desk's face-swapped video check showed it *(handbook 21.1, 21.6)*.

## 3. The problem

*When the agent itself is acting for an attacker, who switches it off, what must be kept,
how is the harm undone, and how does security operations see it within hours rather than a
week?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Fast containment | Time from declaration to agent or tool switched off | Under 30 minutes *(assumed)* |
| Clear authority | Switch-off decided by the incident commander without a search for the owner | Always *(handbook 21.3)* |
| Evidence kept | Tool calls, case text and model configuration preserved before any change | Always, unless the snapshot would delay the switch-off by more than 10 minutes, with the reason recorded *(handbook 21.3)* |
| Harm undone | Fraudulent refunds identified and recovered or written off with a record | All |
| Seen in hours | Time from the first unusual agent action to an alert | Under one hour *(assumed)* |

## 5. Scope

In scope: the contact-centre agent and the other acting agents in the AI platform's registry,
their audit log and switch-off, the refund and payment teams' part in recovery, and the
detection on agent behaviour. Out of scope: the shopping assistant's incidents of 2026, handled
in the case on AI-enabled attacks, and the design of the agents.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Security operations manager | Owns the playbook and the detection |
| Incident response lead | Writes and exercises the playbook |
| Detection engineering | Builds the behaviour detection |
| Head of contact centre | Owns the agent and the refund process |
| AI platform team | Switch-off, registry, audit log |
| Payments operations | Refund reversals and fraud write-offs |
| MDR provider | Night and weekend triage |
| Data protection officer and legal | Notification assessment |

## 7. What is asked of the team

1. An **incident response playbook** for an acting agent that misbehaves.
2. An **exercise plan** that tests it with the contact centre before it is relied on.
3. A **detection specification** for agent behaviour outside its baseline.
4. A **presentation** to the AI governance board of what the exercise and the first weeks of
   detection showed.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Incident response playbook PB-14 | Request 1 |
| Exercise plan | Request 2 |
| Detection specification DET-0138 | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The team gave the incident commander the right to switch the agent off without the head of
contact centre, accepting longer handling times for staff while it is off, over waiting for the
business owner. Severity follows the shared scale, with an AI attribute, rather than a separate
AI incident process *(handbook 21.3)*.

## Epilogue: what happened

This section is written after the fact; the brief above is what the team started from.
In the tabletop of 25 June 2026 the refund tool was switched off 2 hours 40 minutes after
declaration on the scenario clock, because nobody was sure who could decide; a cloned-voice
call asking to keep the tool on was acted on before anyone verified it. The playbook was
rewritten in July. The behaviour detection went live in September. On 14 October 2026 it
alerted 52 minutes after the first injected email and 28 minutes after the first fraudulent
refund, one small refund per order; the refund tool was switched off 18 minutes later, after 64 refunds of about 960 euros,
against 37 orders from late December to mid-January *(assumed)*.

## Provenance

The facts come from Sections 4.3, 4.5, 13.3, 18.1, 18.2, 20.1, 21.1, 21.2, 21.3 and 21.6 of the
*Detection and Incident Response Handbook* v1.14.0 and from the contact-centre agent case of the
security architecture examples; the rest is listed in `assumptions.yaml`.

The detection specification uses ATT&CK v19, the version in force on 25 September 2026. Version 20,
of 13 October, added T1698, Indirect Prompt Injection; the next version of the detection will map
the way in to it.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Security of the customer service assistant](https://cesarcastrocuba.github.io/docforge-security-architecture/site/customer-assistant/index.html)
- *Security architecture cases*: [Delegated authority for the contact-centre agent](https://cesarcastrocuba.github.io/docforge-security-architecture/site/contact-centre-agent/index.html)
- *Enterprise AI governance cases*: [The first store agents](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/first-store-agents/index.html)
- *Security architecture cases*: [AI agents on employee laptops](https://cesarcastrocuba.github.io/docforge-security-architecture/site/agents-on-laptops/index.html)
- *Cloud and network architecture cases*: [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html)
- *Infrastructure engineering cases*: [A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html)

## Documents

- [In June's tabletop nobody knew who could switch the agent off; in October it took minutes](deck/draft.md)
- [Detection Specification: An Acting AI Agent Outside Its Baseline](detection-spec/draft.md)
- [Exercise Plan: The Contact-Centre Agent Turned Against Us](exercise-plan/draft.md)
- [Incident Response Playbook: An AI Agent Acting Against the Retailer](ir-playbook/draft.md)

Source: [Detection and Incident Response Handbook (release v1.14.0)](https://cesarcastrocuba.github.io/handbook-detection-response/manuscript/chapters/ch21-detection-response-ai.html), section 21.3.
