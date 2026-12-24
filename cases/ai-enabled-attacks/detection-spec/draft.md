---
title: "Detection Specification: An Authenticator Reset Followed by a Sign-In From an Unmanaged Device"
subtitle: "Service desk resets correlated with tickets, device state and the account's role, raised to high severity after a face-swapped video check"
doc_type: "detection-spec"
detection_id: "DET-0085"
status: "stable"
level: "high"
attack:
  - "T1684.001"
  - "T1098.005"
  - "T1078.004"
data_sources:
  - "Identity provider audit log: authentication method reset, deletion and registration, with the actor (service desk agent, user or automation)"
  - "Identity provider sign-in log: device identifier, compliance and management state, conditional access result, location"
  - "Service desk tickets: ticket number, requester, target account, verification method, approver"
  - "Directory: role attributes for executives, finance and privileged accounts"
owner: "Detection engineering"
version: "2.0.0"
language: "en"
date: "2026-05-15"
data:
  cases: "data/cases.csv"
document_control:
  version: "2.0.0"
  status: "Stable"
  owner: "Detection engineering"
  reviewers:
    - "Identity team"
    - "IT service desk manager"
    - "Detection and response operations"
    - "MDR provider's detection lead"
  history:
    - version: "1.0.0"
      date: "2024-12-06"
      author: "Detection engineering"
      changes: "Service desk authenticator reset followed within 24 hours by a successful sign-in from an unmanaged device; medium severity"
    - version: "2.0.0"
      date: "2026-05-15"
      author: "Detection engineering"
      changes: "After the service desk reset of 30 April 2026: raised to high severity; blocked sign-in attempts and method registrations from unmanaged devices count; resets without a matching ticket; critical for executive, finance and privileged accounts; ten validation cases"
---

# Goal {#sec-goal}

Detect, within minutes, an authenticator reset performed by the IT service desk that is followed by a sign-in or a method registration from a device the retailer does not manage. Help desk social engineering goes around strong authentication rather than through it, and several intrusions against retailers began this way [@ai-handbook-8-1].

On 30 April 2026 a caller with a cloned voice of a regional operations director told the service desk that the director was travelling and had lost the phone holding their authenticator. The procedure required a video check; the caller joined with a real-time face swap and passed. The reset was performed, but conditional access required a compliant managed device, so the sign-in that followed was blocked and a risky sign-in alert fired; the analyst contained the account within 15 minutes and confirmed with the real director [@ai-handbook-21-6]. Version 1.0.0 of this detection counted only successful sign-ins and alerted at medium, so the blocked attempt of 30 April did not raise it; the risky sign-in alert did [@ai-assumptions]. The service desk now accepts no video check for authenticator resets, and this detection was raised to high severity [@ai-handbook-21-6].

<!-- standards -->

# Categorization {#sec-categorization}

The technique identifiers are those of ATT&CK v19, released on 28 April 2026. The call is T1684.001, Social Engineering: Impersonation, under the Stealth tactic [@ai-attack]. Version 1.0.0 of this specification listed it as T1656, which v19 revoked in favour of the new sub-technique when it split Defense Evasion into Stealth and Defense Impairment. What follows the reset is T1098.005, Account Manipulation: Device Registration, under Persistence and Privilege Escalation, when the adversary registers a new method, and T1078.004, Valid Accounts: Cloud Accounts, when they sign in to the identity provider with the reset account [@ai-attack]. The detection keys on what the adversary must do after any social engineering, whatever voice or face it used: use the reset from a device of their own [@ai-handbook-21-1].

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

A reset followed by a new device, an unusual location and privileged access within hours is a strong pattern, and service desk tickets should be correlated with identity events [@ai-handbook-8-1]. The detection has three rules:

1. **Reset then unmanaged device.** A reset of an authentication method by a service desk agent, followed within 24 hours by a sign-in attempt, successful or blocked, or a method registration for the same account from a device that is not managed. High.
2. **Reset without a ticket.** A reset by a service desk agent with no open ticket for the same account and agent within the previous two hours. High.
3. **Sensitive accounts.** Either rule on an account with an executive, finance or privileged role attribute. Critical.

Blocked sign-ins count. On 30 April conditional access stopped the attacker, and the attempt itself was the evidence that the reset had gone to the wrong person [@ai-handbook-21-6].

# Technical Context {#sec-technical_context}

The rules are written in Sigma, with temporal correlations for the first, and converted for the SIEM [@ai-sigma]. Service desk tickets are correlated with identity events [@ai-handbook-8-1]: the pipeline enriches them with the device's management state from the device inventory (`DeviceManaged`), the account's role group from the directory (`RoleGroup`), the application signed in to (`Application`) and, for resets, whether a matching ticket exists (`TicketMatched`) [@ai-assumptions]. Audit events name the account acted on in `TargetUserId` and sign-in events in `UserId`; the correlation's aliases join them.

```yaml
title: Authenticator reset by the service desk
id: 6f2a1c8e-0b47-4d1e-9a6c-3e5f7d2b9c10
name: desk_reset
status: stable
logsource: {product: identity_provider, service: audit}
detection:
  selection:
    Operation: authentication_method_reset
    ActorRole: service_desk
  condition: selection
---
title: Sign-in attempt from an unmanaged device
id: 0d9e4b73-5a21-4f6c-8e1b-7c2a9f4d6e35
name: unmanaged_signin
status: stable
logsource: {product: identity_provider, service: signin}
detection:
  selection:
    DeviceManaged: false
  portal_staff:
    Application: scheduling_portal
    RoleGroup: store_staff
  condition: selection and not portal_staff
---
title: Authenticator reset followed by an unmanaged sign-in attempt
id: 91c7e2d4-3b58-4a0f-b6d2-5e8f1a7c4b93
status: stable
correlation:
  type: temporal_ordered
  rules: [desk_reset, unmanaged_signin]
  group-by: [account]
  aliases:
    account:
      desk_reset: TargetUserId
      unmanaged_signin: UserId
  timespan: 24h
level: high
tags:
  - attack.t1684.001
  - attack.initial-access
  - attack.persistence
  - attack.privilege-escalation
  - attack.t1078.004
```

Sign-in events carry both successful and blocked attempts, so the conditional access result does not filter them. A second correlation of the same shape pairs `desk_reset` with `unmanaged_registration`, an audit rule on `Operation: authentication_method_registered` and `DeviceManaged: false`, grouped on `TargetUserId` in both and tagged T1098.005. Store staff signing in to the scheduling portal from a personal phone are left out of the high rule; a twin at level medium keeps them visible. The second rule is a plain selection on `Operation: authentication_method_reset`, `ActorRole: service_desk` and `TicketMatched: false`. The Sigma tags carry the sub-technique without its tactic, because the Sigma tag list has no entry for Stealth yet. A twin of each rule with `RoleGroup: [executive, finance, privileged]` runs at level critical. The alert carries the account, its manager, the ticket with the verification method the agent recorded, the agent, the device and location of the later attempt and the conditional access result, so the analyst can call the real person on a known number at once [@ai-handbook-21-6].

The detection declares its data sources, so a routing change that would drop identity audit or sign-in events from the SIEM fails the pipeline's check [@ai-handbook-5-6]. That check runs only when a route changes, so a companion rule watches the running feed: it alerts when the identity provider's audit events stop for two hours in working hours (case C-09). At night too few audit events arrive to tell a stopped feed from a quiet one, and the rule waits for the morning [@ai-assumptions].

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- **A managed device in the attacker's hands.** An adversary already in control of the victim's managed laptop, or of a shared store device, passes the device test; the lab cannot tell such a sign-in from the legitimate one of case C-06. Conditional access and EDR on the device are the controls there.
- **After 24 hours.** An adversary who waits more than a day before using the reset escapes the correlation (case C-07). The rule on new method registration within 24 hours of a risky sign-in still applies [@ai-handbook-8-3].
- **Self-service recovery.** Resets that users perform themselves are out of scope (case C-04); self-service requires an existing method on a managed device [@ai-assumptions].
- **Approved resets used by the attacker.** The new procedure accepts a line manager's approval through the portal or an in-person check [@ai-handbook-21-6]. A manager deceived in turn still produces an approved reset; the device rule catches its use (case C-10).
- **Store staff on shared devices.** Store staff sign in with badge and PIN on enrolled shared devices, which are managed; their resets alert only on an unmanaged device [@ai-handbook-8-1].

# False Positives {#sec-false_positives}

In seven days of monitoring mode in May the rules matched 19 times. Fourteen first-rule matches were employees who, after a reset, first signed in from a personal phone to the scheduling portal, which store managers and shift leaders are allowed to reach from personal phones until they receive managed ones [@ai-handbook-8-1] [@ai-assumptions]. Those accounts now alert at medium through the twin unless they hold a sensitive role, and the alert closes when the user confirms through the service desk's call-back to the number in the directory. One more first-rule match was a contractor on an unmanaged laptop the sponsor had not registered. The four second-rule matches were agents who reset first and raised the ticket after the call; tickets are now raised before the reset, as the rule expects.

# Validation {#sec-validation}

Each case was run in the detection lab with test accounts in the identity provider's test tenant and the service desk's training queue [@ai-handbook-6-3]. Case C-01 replays the events of 30 April.

<!-- validation-cases -->

Cases C-02, C-04 and C-06 pass by staying silent on legitimate work; C-07 documents a blind spot. After validation, C-01 and C-03 joined the daily synthetic tests [@ai-handbook-6-3].

# Priority {#sec-priority}

High, and critical for executive, finance and privileged accounts. A reset that goes to the wrong person hands over an account with every control the retailer has placed around it, and in April a fake executive call aimed at treasury staff and an executive assistant, and a cloned voice at a regional director's account [@ai-handbook-21-6]. The expected volume after tuning is a few alerts a week, most closed by a call-back [@ai-assumptions].

# Response {#sec-response}

The analyst, internal or MDR, calls the account holder on the number in the company directory, never on a number given in the ticket or the call [@ai-handbook-21-6]. If the person did not ask for the reset, or cannot be reached within 15 minutes, the analyst revokes the account's sessions and removes the new method; for privileged and executive accounts automation pages the on-call for approval first [@ai-handbook-8-4]. The service desk ticket and the agent's notes are kept as evidence, and the service desk manager is told the same day, without blame for the agent who was deceived: the procedure, not the person, let the video check through [@ai-handbook-19-1].
