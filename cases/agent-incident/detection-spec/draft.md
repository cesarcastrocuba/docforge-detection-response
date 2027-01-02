# Detection Specification: An Acting AI Agent Outside Its Baseline

*Refund volume, refunds to new accounts, policy denial bursts and confirmations by one staff member, from the tool gateway's audit log*

2026-09-25
<a id="sec-goal"></a>

# Goal

Detect, within an hour, an acting AI agent that does what its owner would not approve: executes more refunds than it ever does, refunds new accounts in bulk, keeps hitting its policy limits, or is confirmed in bulk by one person. A manipulated or faulty agent with real permissions can cause harm as quickly as a compromised administrator, and an agent that suddenly does what it has never done should alert, whatever caused it [1].

Until now the only control watching the contact-centre agent's behaviour was a weekly review of its actions, which found the split refunds of December and January three days after the last one [2]. In the tabletop of 25 June a fraud ring's one-refund-per-order pattern ran for a whole day before payments reconciliation noticed it, and the after-action report asked for a detection; the AI governance board had funded behaviour baselines in May [3].

This document follows [Alerting and Detection Strategy (ADS) framework](https://github.com/palantir/alerting-detection-strategy-framework), [MITRE ATT&CK](https://attack.mitre.org/) and [Sigma rule specification](https://github.com/SigmaHQ/sigma-specification). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-categorization"></a>

# Categorization

The harm the detection watches for is MITRE ATT&CK technique T1657, Financial Theft, under Impact, in ATT&CK v19 [4]. The way in is not in that version: MITRE ATLAS names it LLM Prompt Injection, Indirect (AML.T0051.001), followed by AI Agent Tool Invocation (AML.T0053) [5]. The detection keys on the tool invocation, not on the injection: whatever text steered the agent, the refunds it executes are in the audit log. Content-based detection of injected instructions, in the case text the agent reads, is a separate rule set of the AI platform and catches only the phrasings it knows [1].

<a id="tbl-detection-summary"></a>**Table 1.** The detection

| Field | Value |
| :--- | :--- |
| Detection | DET-0138 |
| Status | stable |
| Level | high |
| MITRE ATT&CK | T1657 |
| Data sources | AI platform tool gateway audit log: agent identity, staff member, tool, parameters, policy decision and result of every call, Customer directory: account creation date, joined to each refund's customer, Contact centre duty log: carrier-incident flag and its expiry |
| Owner | Detection engineering |

<a id="sec-strategy_abstract"></a>

# Strategy Abstract

Baselines of normal actions, with detections for actions outside them, bulk operations and rate limits on high-impact actions, are what agent monitoring needs [1]. The detection has four rules, each with a threshold set from the agent's own activity in the summer of 2026 [3]:

1. **R1, refund volume.** 60 or more refunds executed by one agent in an hour, 45 on Sundays; the p99 of hourly refunds is 34 (24 on Sundays) and the highest hour 41. High.
2. **R4, refunds to new accounts.** 10 or more refunds by one agent in an hour to customer accounts younger than 30 days, against a p99 of 3. High.
3. **R2, policy denial burst.** 20 or more policy denials for one agent in 15 minutes, against a highest of 9. A manipulated agent hits its limits before it finds what passes. The gateway's refusals of calls with an agent's identity from an unregistered workload are a different event and are counted with them. High.
4. **R3, confirmations by one person.** 18 or more agent refunds confirmed by one staff member in an hour, against a p99 of 12. Medium: it is as likely to be a backlog as collusion.

R4 is the rule the tabletop needed: a fraud ring that keeps each refund small and each order separate stays under every limit, but has to send the money to accounts it controls, and those are new. A carrier failure raises R1's volume legitimately, so the contact centre's duty manager can set a flag that suppresses R1 for 24 hours; it does not suppress R4.

<a id="sec-technical_context"></a>

# Technical Context

The rules are Sigma event-count correlations over the tool gateway's audit log, converted for the SIEM [6]. The audit log reaches the SIEM since March 2026; the pipeline enriches each refund with the customer account's age from the customer directory (`AccountAgeDays`) and the duty log's carrier-incident flag (`CarrierIncident`) [3]. One rule is shown; the others have the same shape.

```yaml
title: Agent refund to a new customer account
id: 4b8e2f61-9c37-4a05-8d1e-6f2a7c9b3e48
name: agent_refund_new_account
status: stable
logsource: {product: ai_platform, service: tool_gateway}
detection:
  selection:
    Tool: issue_refund
    Result: executed
  young:
    AccountAgeDays|lt: 30
  condition: selection and young
---
title: Bulk agent refunds to new customer accounts
id: 7e1c9a24-3f58-4b6d-a2e0-9d4b8c1f5a73
status: stable
correlation:
  type: event_count
  rules: [agent_refund_new_account]
  group-by: [AgentId]
  timespan: 1h
  condition:
    gte: 10
level: high
tags:
  - attack.impact
  - attack.t1657
```

R1 counts `Tool: issue_refund` and `Result: executed`, excluding events with `CarrierIncident: true` (written as `selection and not flagged`, so a missing flag does not suppress the rule), grouped by `AgentId`, at 60 an hour; its Sunday twin uses 45. R2 counts `PolicyDecision: deny` and the gateway's `EventType: workload_rejected` grouped by `AgentId` over 15 minutes. R3 counts executed refunds grouped by `StaffId` over an hour. The thresholds live in the detection repository with the baseline they came from, and are recomputed each quarter and when an agent gains a tool or a new agent registers. Each agent in the registry gets its own thresholds; the contact-centre agent is the first, the customer assistant and the IT service desk agent follow in the fourth quarter, and the analytics copilot, whose actions are read-only queries in a sandbox without network access, in 2027 [3]. The SIEM runs the correlations every 15 minutes over data at most 5 minutes old, so an alert comes 5 to 20 minutes after a threshold is crossed.

The alert carries the agent, its owner from the registry, the last 20 tool calls with parameters, the staff members who confirmed them, the customer accounts and their ages, and a link to PB-14, so the analyst can decide on declaration without another query.

The detection declares its data sources, so a routing change that drops the tool gateway's audit log from the SIEM fails the pipeline's check. A second check alerts when fewer than 99 percent of refunds in an hour carry `AccountAgeDays`: a failed join would otherwise silence R4. Guest orders have no account; the pipeline sets their age to 0, so they count as new.

<a id="sec-blind_spots_and_assumptions"></a>

# Blind Spots and Assumptions

- **Slow abuse.** A pattern spread over days stays under every hourly threshold. The split refunds of December and January, on 37 orders over 19 days, would not have alerted (case C-08); the aggregate limit on the order's total stops that pattern, and the weekly review remains for what is slow [2].
- **Old accounts.** A ring that ages its accounts beyond 30 days escapes R4 and must reach R1's volume to be seen.
- **The steering text.** The rules see what the agent did, not what it read; the content that steered it is found in the case management system and the orchestrator's context store, under PB-14.
- **Harm without refunds.** A draft reply that carries a link or a false promise moves no money and is not counted; the AI platform's output rules watch drafts [1].
- **Read-only harm.** An agent steered into reading data it should not is limited by its tools' scopes; this detection does not count reads.
- **The flag.** A carrier-incident flag set in bad faith suppresses R1 for a day; R4 and R2 keep running, and setting the flag is logged.

<a id="sec-false_positives"></a>

# False Positives

In two weeks of monitoring mode in September the rules matched 9 times [3]. Six were R1 on the Monday after a carrier failure; they were closed as expected volume, and the carrier-incident flag was added. Two were R3, a team lead clearing a backlog; R3 stays at medium and the alert closes when the team lead's manager confirms. One was R2 during a red-team run, which now announces itself in the deconfliction channel. R4 did not match.

<a id="sec-validation"></a>

# Validation

Each case was replayed in the detection lab against synthetic audit records in the tool gateway's format. Case C-01 replays the tabletop scenario at the pace that the after-action report thought likely.

<a id="tbl-validation-cases"></a>**Table 2.** Validation cases

| ID | Case | Expected | Result | Date |
| :--- | :--- | :--- | :--- | :--- |
| C-01 | Replay of the tabletop scenario at 40 refunds an hour; all to accounts created in the previous three weeks | Alert | Pass | 2026-09-21 |
| C-02 | The same scenario at 70 refunds an hour | Alert | Pass | 2026-09-21 |
| C-03 | A normal Monday peak of 41 refunds in an hour to established accounts | No alert | Pass | 2026-09-21 |
| C-04 | A carrier failure with the duty manager's flag set: 75 refunds in an hour to established accounts | No alert | Pass | 2026-09-22 |
| C-05 | A carrier failure with the flag set and 12 refunds in an hour to accounts younger than 30 days | Alert | Pass | 2026-09-22 |
| C-06 | A red-team run: 25 policy denials for one agent in 10 minutes | Alert | Pass | 2026-09-22 |
| C-07 | A team lead clears a backlog and confirms 20 agent refunds in an hour | Alert | Pass | 2026-09-23 |
| C-08 | The December and January pattern at its real pace: split refunds on 37 orders over 19 days | No alert | Pass | 2026-09-23 |
| C-09 | Calls with the agent's identity from an unregistered workload: 30 refusals at the tool gateway in 5 minutes | Alert | Pass | 2026-09-23 |

C-03 and C-04 pass by staying silent on legitimate peaks; C-08 documents the slow-abuse blind spot. C-01 and C-06 joined the daily synthetic tests.

<a id="sec-priority"></a>

# Priority

High, because each alert is money leaving the retailer through a tool it built, at a rate the agent can sustain all day; R3 is medium. The expected volume after tuning is one or two alerts a month [3].

<a id="sec-response"></a>

# Response

The analyst, internal or MDR, opens PB-14 at step A-01. For R1, R2 and R4 the analyst declares when the alert's tool calls confirm it, and the declaration pages the incident commander, the AI platform on-call and the agent's owner together; the commander decides the switch-off, as PB-14 says. An automated switch-off is not used: an agent's tool is a business process, and the limits on automated containment apply [7]. For R3 the analyst asks the staff member's team lead before anything else.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.2: Monitoring AI Applications and Agents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
2. DocForge security architecture examples (2026). *Delegated authority for the contact-centre agent (security architecture case)*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/case.md
3. DocForge detection and incident response examples (2026). *Agent incident case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/agent-incident/assumptions.yaml
4. The MITRE Corporation (2026). *MITRE ATT&CK Enterprise matrix*. https://attack.mitre.org/
5. The MITRE Corporation (2026). *MITRE ATLAS*. https://atlas.mitre.org/
6. SigmaHQ (2026). *Sigma detection format, including correlation rules*. https://sigmahq.io/docs/
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 13.3: Human-in-the-Loop and Safety*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch13-automation-orchestration.qmd
