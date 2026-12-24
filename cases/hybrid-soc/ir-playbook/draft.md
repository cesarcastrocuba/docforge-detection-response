---
title: "Incident Response Playbook: Suspicious Access Through the Supplier Gateway"
subtitle: "From an alert at any hour to suspended access, a call to the supplier and a decision on restoring it"
doc_type: "ir-playbook"
playbook_id: "PB-04"
scenario: "A supplier's session through the supplier remote access gateway shows signs that the account, the device or the supplier itself may be compromised"
version: "1.1.0"
status: "Approved"
owner: "Security operations manager"
review_date: "2025-02-14"
language: "en"
date: "2024-08-16"
data:
  steps: "data/steps.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Security operations manager"
  reviewers:
    - "MDR provider's service manager"
    - "Head of IT operations"
    - "Supplier management lead"
    - "Data protection officer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2024-06-28"
      author: "Security operations manager"
      changes: "First version for the start of the MDR service: the gateway as a must-call asset class, suspension in one action, the supplier called through the contract register"
    - version: "1.1.0"
      date: "2024-08-16"
      author: "Security operations manager"
      changes: "After the 8 August escalation: phone call through the paging platform with acknowledgement in 15 minutes, a second escalation to the security operations manager, a monthly test page and a quarterly joint night exercise; the shared mailbox removed from every runbook"
---

# Scope and Trigger {#sec-scope_and_trigger}

Suppliers reach the retailer's store servers, warehouse systems and a few central applications through one supplier remote access gateway. A session through it is a trusted path into systems that keep stores and warehouses running, so an adversary who takes over a supplier's account or device gets the same path [@soc-handbook-16-5]. Supplier compromise is one of the six threat classes in the retailer's threat profile [@soc-handbook-16-5], and this playbook is one of the six written for the priority scenarios of the incident response plan [@soc-handbook-4-6].

The playbook starts when any of these arrives, at any hour:

- a gateway alert: a supplier sign-in from a new device or address, at an hour the supplier does not work, from two places at once, or reaching a system outside the supplier's agreed list;
- a supplier's own notice that its staff, devices or tools may be compromised;
- a finding on a reached host, such as a remote administration tool the supplier did not declare, that points back to a supplier session.

<!-- standards -->

The supplier incident playbook has a first page for each of the three kinds of supplier incident: compromised access, compromised software and updates, and breaches at providers that hold the retailer's data [@soc-handbook-16-5]. This document is the first of them, for access through the gateway; the other two start from an advisory or a provider's notice rather than from a session. When the evidence shows encryption precursors, such as backup deletion or mass account changes, the ransomware playbook takes over at step S-12.

**Why this playbook changed.** On 8 August 2024 at about 2 a.m., in the second month of the MDR service, the provider detected anomalous sign-ins to the gateway. Version 1.0.0 classed the gateway as an asset the provider must not act on without calling the on-call, which was right; but the escalation runbook the provider had been given still pointed to the shared mailbox of the old contract. The on-call incident commander was not paged until an analyst read the mailbox at 7 a.m., five hours later. The session turned out to be a supplier engineer using a new device, but the gap was real [@soc-handbook-2-6]. Version 1.1.0 closes it: escalation is a phone call through the paging platform, with a second escalation if nobody answers.

# Severity and Escalation {#sec-severity_and_escalation}

Severity uses the retailer's single four-level scale, shared with site reliability engineering, and the incident commander sets it at declaration [@soc-handbook-4-3].

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | The session threatens an important business service beyond its impact tolerance, or large-scale personal data exposure | CISO and executive crisis team at once; retainer engaged |
| 2 | The session reached a store server, a warehouse system or another crown jewel, and something on it is not explained by the supplier's work; or adversary activity is confirmed there | CISO within one hour; retainer engaged through counsel |
| 3 | A suspicious session contained at the gateway, with nothing unexplained on any reached system so far | Security operations manager in the morning |
| 4 | A session explained after review, such as an undeclared new device | Service review |

: Severity in this playbook {#tbl-severity}

The escalation to a person is the part that failed in August, so it has its own rules. The MDR analyst phones the on-call incident commander through the paging platform within 30 minutes of confirming the alert, the service level every party works to [@soc-handbook-2-5]. If the page is not acknowledged within 15 minutes, the platform pages the security operations manager, and keeps paging the on-call. Nothing in the escalation path is a mailbox [@soc-handbook-2-6].

# Roles and Contacts {#sec-roles_and_contacts}

| Role | Who | How to reach |
| :--- | :--- | :--- |
| MDR analyst | The provider's analyst on shift | Retailer's case system; provider's phone line |
| On-call incident commander | One of the six commanders on the rota, one week in six | Paging platform |
| Secondary on-call | From the same pool; keeps the decision log and takes over if the primary is busy | Paging platform |
| Security operations manager | Second escalation; owns supplier access restoration | Paging platform |
| Business owner of the supplier | Named per critical supplier in the contract register | Phone, from the register |
| Supplier security contact | Named in the contract | Phone, from the register |
| Data protection officer, legal | Named deputies | Out-of-band channel |
| Retainer firm | On the insurer's panel; four hours remote, 24 hours on site | Through counsel's engagement letter |

: Roles and contacts {#tbl-roles}

The rota of incident commanders draws on security operations, site reliability engineering and IT operations [@soc-handbook-4-2]. The retainer and counsel arrangements are those of the incident response plan [@soc-handbook-4-4]. During an incident that may involve the identity provider, responders work in the out-of-band collaboration tenant [@soc-handbook-4-5].

# Response Steps {#sec-response_steps}

The steps are numbered in the order they start, and the table groups them by phase. Until S-04 the provider works alone and may only look, because the supplier gateway is a call-first asset; from S-04 the on-call commander owns the decisions and the provider's analyst carries out what the commander approves. On a night without adversary activity, the commander's work ends with S-08 and the message to the business owner (S-11). S-09 and S-10 wait for the day shift, which knows the supplier's normal work better than the provider does.

<!-- playbook-steps -->

<!-- playbook-owners -->

@fig-night-call shows the night path of steps S-01 to S-08, the part that has to work when nobody from the retailer is awake. The second escalation to the security operations manager, the snapshots of reached hosts (S-06) and the message to the business owner (S-11) are left out of the figure.

```diagram
type: sequence
id: fig-night-call
title: "A suspicious gateway session at night"
alt: "The gateway alert reaches the MDR analyst, who scopes the session and phones the on-call incident commander through the paging platform. The commander acknowledges within 15 minutes, or the platform pages the security operations manager. The commander sets the severity and instructs the analyst to terminate the session and suspend the supplier's gateway accounts, which the analyst does at the gateway. The commander then calls the supplier's security contact on a number from the contract register and gets the answer from a known contact."
participants:
  - {id: gw, kind: container, label: Supplier gateway}
  - {id: mdr, kind: person, label: MDR analyst}
  - {id: ic, kind: person, label: On-call commander}
  - {id: sup, kind: person, label: Supplier contact}
messages:
  - {from: gw, to: mdr, label: Anomalous sign-in alert}
  - {from: mdr, to: ic, label: "Paged call; acknowledge in 15 min"}
  - {from: ic, to: mdr, label: "Level set; suspend the accounts", kind: reply}
  - {from: mdr, to: gw, label: Terminate session; suspend accounts}
  - {from: ic, to: sup, label: "Your engineer and device?"}
  - {from: sup, to: ic, label: Answer from a known contact, kind: reply}
```

# Decision Points {#sec-decision_points}

**Suspend or watch (S-05).** The default is to suspend all of the supplier's gateway accounts in one action and reset their credentials, with any credential the supplier shares with the retailer [@soc-handbook-16-5]. Revocation that requires finding accounts across many systems is too slow, which is why supplier access is concentrated in the gateway [@soc-handbook-16-5]. The one exception is a live outage that the supplier is fixing under a ticket and that the business owner confirms by phone: stopping the fix may cost more than the risk, so the session continues under watch and is suspended at its first action outside the ticket. The commander records the call either way.

**Isolate a reached host (S-06).** Store servers and warehouse systems are must-call assets for the provider [@soc-handbook-2-6], because isolating one stops a store's receipts or a warehouse's picking. The commander isolates one only on evidence of tools, new accounts or persistence that the supplier's work does not explain. Payment systems are never touched by the retailer's responders; the payment provider's procedures apply.

**Believe the supplier (S-08).** The answer counts only from the security contact in the contract register, reached on a number from the register, and only when it names the engineer, the time and the device. A phone number or address given in the session, in an email or by the person at the keyboard is not used, because an adversary holding the supplier's account may also hold its mailbox [@soc-handbook-16-5]. Even a confirmed engineer on a new device does not end the playbook: a password reused from a breach elsewhere looks exactly like that, so the 30-day review (S-09) and the scoping beyond the reached hosts (S-10) still run, and the engineer re-enrols the second factor before access returns.

**Hand over (S-12).** The playbook is written for containment at the gateway. Once the adversary is shown to be active on a crown jewel, or encryption precursors appear, the incident is larger than the supplier path: the retainer is engaged through counsel and the ransomware playbook takes over [@soc-handbook-4-4].

# Communication {#sec-communication}

Inside the retailer, the business owner of the supplier hears before operations start what is suspended and what it affects; a warehouse that cannot reach its automation vendor at 6 a.m. should learn it from the incident commander, not from a failed support call. The CISO hears within an hour at level 2 and at once at level 1. Staff outside the response are told only what they need to work around the suspension.

Outside, the supplier is called through the register and asked to confirm or investigate. For levels 1 and 2 the incident commander records the notification decision with the data protection officer and legal within six hours of declaration, whatever the decision: a personal data breach under GDPR within 72 hours, a significant incident under NIS2 with its early warning within 24 hours, the acquirer's notice if card data may be involved, and the notices the supplier's contract requires [@soc-handbook-4-2] [@soc-assumptions]. Six hours leaves time to prepare a 24-hour early warning on the facts known by then. The NIS2 times are the retailer's policy for now: member states apply their national measures from 18 October 2024, and the duty binds the retailer once the national law is in force [@soc-nis2] [@soc-assumptions]. Insurers are told as the policy requires, before the retainer starts work [@soc-handbook-4-4].

# Evidence Handling {#sec-evidence_handling}

Containment changes evidence: suspending an account ends its sessions, and isolating a host stops its processes. The volatile part is therefore captured first: the live session record in S-02, before suspension, and an EDR snapshot of each reached host in S-06, before any isolation. Once containment holds, S-07 exports the gateway's logs and recordings, the EDR telemetry of every reached host and the authentication logs of every system the supplier's accounts can reach, with hashes, into the case. The chain of custody starts with the MDR analyst and passes to the day shift at hand-over. The thirty-day review in S-09 runs on the retailer's own copies of the gateway logs, not on the supplier's.

# Recovery and Closure {#sec-recovery_and_closure}

Access is restored only by the security operations manager. The supplier confirms in writing that its side is contained and, for suppliers rated high-risk, sends a summary of its investigation [@soc-handbook-16-5]; the retailer adds its own condition, the review of thirty days of the accounts' activity [@soc-assumptions]. The new device is registered at the gateway and the restored access is time-limited until the next supplier access review. Until then the business owner is told the workaround, such as on-site support or a supervised session.

The incident commander closes the incident when the access decision is made, eradication is recorded, the decision log is complete and the notification decision is filed. A level 3 case closed as a supplier engineer on a new device still goes to the monthly service review, where it counts in the share of justified escalations [@soc-handbook-2-5].

# Post-Incident Review {#sec-post_incident_review}

Level 1 and 2 incidents are reviewed within five working days of closure; level 3 cases at the monthly service review, where ten escalations and ten closed alerts are sampled jointly with the provider [@soc-handbook-2-5]. Findings become actions in the detection backlog or changes to this playbook.

Two routines keep the night path working, both added after August [@soc-handbook-2-6]:

- **A monthly test page.** On the first Tuesday of each month the MDR provider sends a test page at an unannounced hour; the acknowledgement time is reported at the service review.
- **A quarterly joint night exercise.** Once a quarter the provider and the on-call run a short scenario at night through the real paging platform and the real runbook, ending at the first containment decision.

The playbook is reviewed after every level 1 or 2 use, after each joint exercise, and at least every six months.
