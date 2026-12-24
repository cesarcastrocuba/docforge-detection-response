---
title: "Detection Specification: An Acting AI Agent Outside Its Baseline"
subtitle: "Refund volume, refunds to new accounts, policy denial bursts and confirmations by one staff member, from the tool gateway's audit log"
doc_type: "detection-spec"
detection_id: "DET-0138"
status: "stable"
level: "high"
attack:
  - "T1657"
data_sources:
  - "AI platform tool gateway audit log: agent identity, staff member, tool, parameters, policy decision and result of every call"
  - "Customer directory: account creation date, joined to each refund's customer"
  - "Contact centre duty log: carrier-incident flag and its expiry"
owner: "Detection engineering"
version: "1.0.0"
language: "en"
date: "2026-09-25"
data:
  cases: "data/cases.csv"
document_control:
  version: "1.0.0"
  status: "Stable"
  owner: "Detection engineering"
  reviewers:
    - "AI platform team lead"
    - "Head of contact centre"
    - "Fraud analyst"
    - "MDR provider's detection lead"
  history:
    - version: "1.0.0"
      date: "2026-09-25"
      author: "Detection engineering"
      changes: "Four rules on the contact-centre agent after two weeks in monitoring mode; nine validation cases including the tabletop scenario of June"
---

# Goal {#sec-goal}

Detect, within an hour, an acting AI agent that does what its owner would not approve: executes more refunds than it ever does, refunds new accounts in bulk, keeps hitting its policy limits, or is confirmed in bulk by one person. A manipulated or faulty agent with real permissions can cause harm as quickly as a compromised administrator, and an agent that suddenly does what it has never done should alert, whatever caused it [@agt-handbook-21-2].

Until now the only control watching the contact-centre agent's behaviour was a weekly review of its actions, which found the split refunds of December and January three days after the last one [@agt-sec-case]. In the tabletop of 25 June a fraud ring's one-refund-per-order pattern ran for a whole day before payments reconciliation noticed it, and the after-action report asked for a detection; the AI governance board had funded behaviour baselines in May [@agt-assumptions].

<!-- standards -->

# Categorization {#sec-categorization}

The harm the detection watches for is MITRE ATT&CK technique T1657, Financial Theft, under Impact, in ATT&CK v19 [@agt-attack]. The way in is not in that version: MITRE ATLAS names it LLM Prompt Injection, Indirect (AML.T0051.001), followed by AI Agent Tool Invocation (AML.T0053) [@agt-atlas]. The detection keys on the tool invocation, not on the injection: whatever text steered the agent, the refunds it executes are in the audit log. Content-based detection of injected instructions, in the case text the agent reads, is a separate rule set of the AI platform and catches only the phrasings it knows [@agt-handbook-21-2].

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

Baselines of normal actions, with detections for actions outside them, bulk operations and rate limits on high-impact actions, are what agent monitoring needs [@agt-handbook-21-2]. The detection has four rules, each with a threshold set from the agent's own activity in the summer of 2026 [@agt-assumptions]:

1. **R1, refund volume.** 60 or more refunds executed by one agent in an hour, 45 on Sundays; the p99 of hourly refunds is 34 (24 on Sundays) and the highest hour 41. High.
2. **R4, refunds to new accounts.** 10 or more refunds by one agent in an hour to customer accounts younger than 30 days, against a p99 of 3. High.
3. **R2, policy denial burst.** 20 or more policy denials for one agent in 15 minutes, against a highest of 9. A manipulated agent hits its limits before it finds what passes. The gateway's refusals of calls with an agent's identity from an unregistered workload are a different event and are counted with them. High.
4. **R3, confirmations by one person.** 18 or more agent refunds confirmed by one staff member in an hour, against a p99 of 12. Medium: it is as likely to be a backlog as collusion.

R4 is the rule the tabletop needed: a fraud ring that keeps each refund small and each order separate stays under every limit, but has to send the money to accounts it controls, and those are new. A carrier failure raises R1's volume legitimately, so the contact centre's duty manager can set a flag that suppresses R1 for 24 hours; it does not suppress R4.

# Technical Context {#sec-technical_context}

The rules are Sigma event-count correlations over the tool gateway's audit log, converted for the SIEM [@agt-sigma]. The audit log reaches the SIEM since March 2026; the pipeline enriches each refund with the customer account's age from the customer directory (`AccountAgeDays`) and the duty log's carrier-incident flag (`CarrierIncident`) [@agt-assumptions]. One rule is shown; the others have the same shape.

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

R1 counts `Tool: issue_refund` and `Result: executed`, excluding events with `CarrierIncident: true` (written as `selection and not flagged`, so a missing flag does not suppress the rule), grouped by `AgentId`, at 60 an hour; its Sunday twin uses 45. R2 counts `PolicyDecision: deny` and the gateway's `EventType: workload_rejected` grouped by `AgentId` over 15 minutes. R3 counts executed refunds grouped by `StaffId` over an hour. The thresholds live in the detection repository with the baseline they came from, and are recomputed each quarter and when an agent gains a tool or a new agent registers. Each agent in the registry gets its own thresholds; the contact-centre agent is the first, the customer assistant and the IT service desk agent follow in the fourth quarter, and the analytics copilot, whose actions are read-only queries in a sandbox without network access, in 2027 [@agt-assumptions]. The SIEM runs the correlations every 15 minutes over data at most 5 minutes old, so an alert comes 5 to 20 minutes after a threshold is crossed.

The alert carries the agent, its owner from the registry, the last 20 tool calls with parameters, the staff members who confirmed them, the customer accounts and their ages, and a link to PB-14, so the analyst can decide on declaration without another query.

The detection declares its data sources, so a routing change that drops the tool gateway's audit log from the SIEM fails the pipeline's check. A second check alerts when fewer than 99 percent of refunds in an hour carry `AccountAgeDays`: a failed join would otherwise silence R4. Guest orders have no account; the pipeline sets their age to 0, so they count as new.

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- **Slow abuse.** A pattern spread over days stays under every hourly threshold. The split refunds of December and January, on 37 orders over 19 days, would not have alerted (case C-08); the aggregate limit on the order's total stops that pattern, and the weekly review remains for what is slow [@agt-sec-case].
- **Old accounts.** A ring that ages its accounts beyond 30 days escapes R4 and must reach R1's volume to be seen.
- **The steering text.** The rules see what the agent did, not what it read; the content that steered it is found in the case management system and the orchestrator's context store, under PB-14.
- **Harm without refunds.** A draft reply that carries a link or a false promise moves no money and is not counted; the AI platform's output rules watch drafts [@agt-handbook-21-2].
- **Read-only harm.** An agent steered into reading data it should not is limited by its tools' scopes; this detection does not count reads.
- **The flag.** A carrier-incident flag set in bad faith suppresses R1 for a day; R4 and R2 keep running, and setting the flag is logged.

# False Positives {#sec-false_positives}

In two weeks of monitoring mode in September the rules matched 9 times [@agt-assumptions]. Six were R1 on the Monday after a carrier failure; they were closed as expected volume, and the carrier-incident flag was added. Two were R3, a team lead clearing a backlog; R3 stays at medium and the alert closes when the team lead's manager confirms. One was R2 during a red-team run, which now announces itself in the deconfliction channel. R4 did not match.

# Validation {#sec-validation}

Each case was replayed in the detection lab against synthetic audit records in the tool gateway's format. Case C-01 replays the tabletop scenario at the pace that the after-action report thought likely.

<!-- validation-cases -->

C-03 and C-04 pass by staying silent on legitimate peaks; C-08 documents the slow-abuse blind spot. C-01 and C-06 joined the daily synthetic tests.

# Priority {#sec-priority}

High, because each alert is money leaving the retailer through a tool it built, at a rate the agent can sustain all day; R3 is medium. The expected volume after tuning is one or two alerts a month [@agt-assumptions].

# Response {#sec-response}

The analyst, internal or MDR, opens PB-14 at step A-01. For R1, R2 and R4 the analyst declares when the alert's tool calls confirm it, and the declaration pages the incident commander, the AI platform on-call and the agent's owner together; the commander decides the switch-off, as PB-14 says. An automated switch-off is not used: an agent's tool is a business process, and the limits on automated containment apply [@agt-handbook-13-3]. For R3 the analyst asks the staff member's team lead before anything else.
