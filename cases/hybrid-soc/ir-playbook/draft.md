# Incident Response Playbook: Suspicious Access Through the Supplier Gateway

*From an alert at any hour to suspended access, a call to the supplier and a decision on restoring it*

2024-08-16
<a id="sec-scope_and_trigger"></a>

# Scope and Trigger

Suppliers reach the retailer's store servers, warehouse systems and a few central applications through one supplier remote access gateway. A session through it is a trusted path into systems that keep stores and warehouses running, so an adversary who takes over a supplier's account or device gets the same path [1]. Supplier compromise is one of the six threat classes in the retailer's threat profile [1], and this playbook is one of the six written for the priority scenarios of the incident response plan [2].

The playbook starts when any of these arrives, at any hour:

- a gateway alert: a supplier sign-in from a new device or address, at an hour the supplier does not work, from two places at once, or reaching a system outside the supplier's agreed list;
- a supplier's own notice that its staff, devices or tools may be compromised;
- a finding on a reached host, such as a remote administration tool the supplier did not declare, that points back to a supplier session.

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and ISO/IEC 27035-2:2023. It is aligned with their structure and vocabulary; it is not a certification of conformance.

The supplier incident playbook has a first page for each of the three kinds of supplier incident: compromised access, compromised software and updates, and breaches at providers that hold the retailer's data [1]. This document is the first of them, for access through the gateway; the other two start from an advisory or a provider's notice rather than from a session. When the evidence shows encryption precursors, such as backup deletion or mass account changes, the ransomware playbook takes over at step S-12.

**Why this playbook changed.** On 8 August 2024 at about 2 a.m., in the second month of the MDR service, the provider detected anomalous sign-ins to the gateway. Version 1.0.0 classed the gateway as an asset the provider must not act on without calling the on-call, which was right; but the escalation runbook the provider had been given still pointed to the shared mailbox of the old contract. The on-call incident commander was not paged until an analyst read the mailbox at 7 a.m., five hours later. The session turned out to be a supplier engineer using a new device, but the gap was real [3]. Version 1.1.0 closes it: escalation is a phone call through the paging platform, with a second escalation if nobody answers.

<a id="sec-severity_and_escalation"></a>

# Severity and Escalation

Severity uses the retailer's single four-level scale, shared with site reliability engineering, and the incident commander sets it at declaration [4].

<a id="tbl-severity"></a>**Table 1.** Severity in this playbook

| Level | In this playbook | Escalation |
| :--- | :--- | :--- |
| 1 | The session threatens an important business service beyond its impact tolerance, or large-scale personal data exposure | CISO and executive crisis team at once; retainer engaged |
| 2 | The session reached a store server, a warehouse system or another crown jewel, and something on it is not explained by the supplier's work; or adversary activity is confirmed there | CISO within one hour; retainer engaged through counsel |
| 3 | A suspicious session contained at the gateway, with nothing unexplained on any reached system so far | Security operations manager in the morning |
| 4 | A session explained after review, such as an undeclared new device | Service review |

The escalation to a person is the part that failed in August, so it has its own rules. The MDR analyst phones the on-call incident commander through the paging platform within 30 minutes of confirming the alert, the service level every party works to [5]. If the page is not acknowledged within 15 minutes, the platform pages the security operations manager, and keeps paging the on-call. Nothing in the escalation path is a mailbox [3].

<a id="sec-roles_and_contacts"></a>

# Roles and Contacts

<a id="tbl-roles"></a>**Table 2.** Roles and contacts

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

The rota of incident commanders draws on security operations, site reliability engineering and IT operations [6]. The retainer and counsel arrangements are those of the incident response plan [7]. During an incident that may involve the identity provider, responders work in the out-of-band collaboration tenant [8].

<a id="sec-response_steps"></a>

# Response Steps

The steps are numbered in the order they start, and the table groups them by phase. Until S-04 the provider works alone and may only look, because the supplier gateway is a call-first asset; from S-04 the on-call commander owns the decisions and the provider's analyst carries out what the commander approves. On a night without adversary activity, the commander's work ends with S-08 and the message to the business owner (S-11). S-09 and S-10 wait for the day shift, which knows the supplier's normal work better than the provider does.

<a id="tbl-playbook-steps"></a>**Table 3.** Response steps by phase

| Phase | ID | Action | Owner | Decision | Evidence | Target time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Detect | S-01 | Triage the gateway alert in the retailer's case system: sign-in from a new device or address, at an unusual hour, from two places at once, or reaching systems outside the supplier's agreed list | MDR analyst | Suspicious and not explained by an open change or support ticket: go on. Explained: close with the reason; closed alerts are sampled at the monthly service review | Alert and gateway session record in the case | 15 min |
| Analyse | S-02 | Scope the session and capture its live state before anything ends it: supplier, account, device, source address, start time, systems reached, commands and transfers logged by the gateway | MDR analyst | — | Export of the live session record and the gateway's recent log | 30 min |
| Analyse | S-04 | Set the severity on the shared four-level scale, declare the incident and start the decision log | On-call incident commander | Session reached store servers or warehouse systems and anything on them is not explained by the supplier's work: level 2. Reached them but nothing unexplained so far: level 3, reviewed again when the supplier answers. Nothing reached: level 3 | Declaration, its reason and the decision log | 15 min from the call |
| Analyse | S-07 | Export the evidence in full once containment holds: gateway logs and recordings, EDR telemetry and authentication logs of every system the supplier's accounts can reach | MDR analyst | — | Exports with hashes in the case; chain of custody started | 2 hours |
| Analyse | S-09 | Review everything the supplier's accounts did through the gateway in the last 30 days, not only this session | Day shift analyst | — | Query and results in the case | First day shift |
| Analyse | S-10 | Scope beyond the reached hosts: look for lateral movement from them over the store or warehouse network, and hunt across the estate for the tools or accounts found | Day shift analyst | Anything found beyond the reached hosts: raise the severity and extend containment | Hunt queries and results | First day shift |
| Analyse | S-12 | Engage the retainer firm through counsel when the adversary reached a crown jewel; hand over to the ransomware first page at the first precursor such as backup deletion or mass account changes | On-call incident commander | Adversary activity on a crown jewel: level 2 or 1 and the retainer engaged. Encryption precursors: the ransomware playbook takes over | Engagement letter and retainer case number | 4 hours |
| Contain | S-05 | Terminate the session; suspend all of the supplier's gateway accounts in one action; reset their credentials and second factors and any credential the supplier shares with the retailer. The MDR analyst carries it out on the commander's instruction | On-call incident commander | Suspend unless the session matches a live outage fix that the business owner confirms by phone; then keep it under watch and suspend at the first action outside the ticket | Gateway configuration before and after; list of reset credentials | 30 min from the call |
| Contain | S-06 | Take an EDR snapshot of each reached store server or warehouse system; isolate one only on the commander's decision; never act on payment systems, call the payment provider instead | On-call incident commander | Tools, accounts or persistence not explained by the supplier's work: isolate. Otherwise watch it and keep it working | EDR snapshot of each reached host before any isolation | 1 hour |
| Eradicate | S-13 | Rebuild compromised hosts from known-good images rather than cleaning them; remove the accounts and tools found by S-10; revoke the device's enrolment at the gateway | Day shift analyst | — | Rebuild and removal records | Per the incident's recovery plan |
| Recover | S-15 | Restore the supplier's access only with the supplier's confirmation of containment, an investigation summary for high-risk suppliers and the review of S-09; register the new device; time-limit the restored access | Security operations manager | Conditions met: restore. Otherwise access stays suspended and the business owner is told the workaround | Confirmation, approval and restore date | After S-09 |
| Recover | S-16 | Hand the case to the day shift at the start of the next shift, with the decision log, open actions and owners | On-call incident commander | — | Hand-over note in the case | 07:00 weekdays, 09:00 weekends |
| Communicate | S-03 | Phone the on-call incident commander through the paging platform; never email; state the supplier, the systems reached and whether the session is still live | MDR analyst | No acknowledgement within 15 minutes: the platform pages the security operations manager and keeps paging the on-call | Page and acknowledgement times in the case | 30 min from confirmation |
| Communicate | S-08 | Call the supplier's security contact on a number from the contract register, never one given in the session or an email: name the engineer, the time and the device, and ask whether the supplier has an incident | On-call incident commander | Engineer, time and device all confirmed by the security contact: the session is explained, but S-09 and S-10 still run. Anything unconfirmed or a supplier incident: treat as compromise | Call notes with names and times | 2 hours or at the supplier's first opening hour |
| Communicate | S-11 | Tell the business owner of the supplier before operations start, with what is suspended and what it affects | On-call incident commander | — | Message and time in the case | Before stores and warehouses open |
| Communicate | S-14 | Record the notification decision with the data protection officer and legal: personal data, NIS2 significant incident, payment card and contractual notices | On-call incident commander | Level 1 or 2: the decision is recorded within 6 hours of declaration, whatever it is | Notification decision record | 6 hours |
| Learn | S-17 | Review the incident and the night's escalation path; turn findings into actions in the detection backlog and this playbook | Security operations manager | Level 1 and 2: review within five working days of closure. Level 3: at the monthly service review | Review record and actions | 5 working days from closure |

<a id="tbl-playbook-owners"></a>**Table 4.** Steps by owner

| Owner | Steps | IDs | Phases |
| :--- | ---: | :--- | :--- |
| MDR analyst | 4 | S-01, S-02, S-03, S-07 | Detect, Analyse, Communicate |
| On-call incident commander | 8 | S-04, S-05, S-06, S-08, S-11, S-12, S-14, S-16 | Analyse, Contain, Communicate, Recover |
| Day shift analyst | 3 | S-09, S-10, S-13 | Analyse, Eradicate |
| Security operations manager | 2 | S-15, S-17 | Recover, Learn |

[Figure 1](#fig-night-call) shows the night path of steps S-01 to S-08, the part that has to work when nobody from the retailer is awake. The second escalation to the security operations manager, the snapshots of reached hosts (S-06) and the message to the business owner (S-11) are left out of the figure.

<a id="fig-night-call"></a>

![The gateway alert reaches the MDR analyst, who scopes the session and phones the on-call incident commander through the paging platform. The commander acknowledges within 15 minutes, or the platform pages the security operations manager. The commander sets the severity and instructs the analyst to terminate the session and suspend the supplier's gateway accounts, which the analyst does at the gateway. The commander then calls the supplier's security contact on a number from the contract register and gets the answer from a known contact.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: A suspicious gateway session at night

<a id="sec-decision_points"></a>

# Decision Points

**Suspend or watch (S-05).** The default is to suspend all of the supplier's gateway accounts in one action and reset their credentials, with any credential the supplier shares with the retailer [1]. Revocation that requires finding accounts across many systems is too slow, which is why supplier access is concentrated in the gateway [1]. The one exception is a live outage that the supplier is fixing under a ticket and that the business owner confirms by phone: stopping the fix may cost more than the risk, so the session continues under watch and is suspended at its first action outside the ticket. The commander records the call either way.

**Isolate a reached host (S-06).** Store servers and warehouse systems are must-call assets for the provider [3], because isolating one stops a store's receipts or a warehouse's picking. The commander isolates one only on evidence of tools, new accounts or persistence that the supplier's work does not explain. Payment systems are never touched by the retailer's responders; the payment provider's procedures apply.

**Believe the supplier (S-08).** The answer counts only from the security contact in the contract register, reached on a number from the register, and only when it names the engineer, the time and the device. A phone number or address given in the session, in an email or by the person at the keyboard is not used, because an adversary holding the supplier's account may also hold its mailbox [1]. Even a confirmed engineer on a new device does not end the playbook: a password reused from a breach elsewhere looks exactly like that, so the 30-day review (S-09) and the scoping beyond the reached hosts (S-10) still run, and the engineer re-enrols the second factor before access returns.

**Hand over (S-12).** The playbook is written for containment at the gateway. Once the adversary is shown to be active on a crown jewel, or encryption precursors appear, the incident is larger than the supplier path: the retainer is engaged through counsel and the ransomware playbook takes over [7].

<a id="sec-communication"></a>

# Communication

Inside the retailer, the business owner of the supplier hears before operations start what is suspended and what it affects; a warehouse that cannot reach its automation vendor at 6 a.m. should learn it from the incident commander, not from a failed support call. The CISO hears within an hour at level 2 and at once at level 1. Staff outside the response are told only what they need to work around the suspension.

Outside, the supplier is called through the register and asked to confirm or investigate. For levels 1 and 2 the incident commander records the notification decision with the data protection officer and legal within six hours of declaration, whatever the decision: a personal data breach under GDPR within 72 hours, a significant incident under NIS2 with its early warning within 24 hours, the acquirer's notice if card data may be involved, and the notices the supplier's contract requires [6] [9]. Six hours leaves time to prepare a 24-hour early warning on the facts known by then. The NIS2 times are the retailer's policy for now: member states apply their national measures from 18 October 2024, and the duty binds the retailer once the national law is in force [10] [9]. Insurers are told as the policy requires, before the retainer starts work [7].

<a id="sec-evidence_handling"></a>

# Evidence Handling

Containment changes evidence: suspending an account ends its sessions, and isolating a host stops its processes. The volatile part is therefore captured first: the live session record in S-02, before suspension, and an EDR snapshot of each reached host in S-06, before any isolation. Once containment holds, S-07 exports the gateway's logs and recordings, the EDR telemetry of every reached host and the authentication logs of every system the supplier's accounts can reach, with hashes, into the case. The chain of custody starts with the MDR analyst and passes to the day shift at hand-over. The thirty-day review in S-09 runs on the retailer's own copies of the gateway logs, not on the supplier's.

<a id="sec-recovery_and_closure"></a>

# Recovery and Closure

Access is restored only by the security operations manager. The supplier confirms in writing that its side is contained and, for suppliers rated high-risk, sends a summary of its investigation [1]; the retailer adds its own condition, the review of thirty days of the accounts' activity [9]. The new device is registered at the gateway and the restored access is time-limited until the next supplier access review. Until then the business owner is told the workaround, such as on-site support or a supervised session.

The incident commander closes the incident when the access decision is made, eradication is recorded, the decision log is complete and the notification decision is filed. A level 3 case closed as a supplier engineer on a new device still goes to the monthly service review, where it counts in the share of justified escalations [5].

<a id="sec-post_incident_review"></a>

# Post-Incident Review

Level 1 and 2 incidents are reviewed within five working days of closure; level 3 cases at the monthly service review, where ten escalations and ten closed alerts are sampled jointly with the provider [5]. Findings become actions in the detection backlog or changes to this playbook.

Two routines keep the night path working, both added after August [3]:

- **A monthly test page.** On the first Tuesday of each month the MDR provider sends a test page at an unannounced hour; the acknowledgement time is reported at the service review.
- **A quarterly joint night exercise.** Once a quarter the provider and the on-call run a short scenario at night through the real paging platform and the real runbook, ending at the first containment decision.

The playbook is reviewed after every level 1 or 2 use, after each joint exercise, and at least every six months.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 16.5: Supplier and Supply Chain Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch16-incident-playbooks.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.6: Writing the Incident Response Plan*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.6: Choosing a Hybrid SOC*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.3: Severity and Classification*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 2.5: Governance and Service Levels*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch02-security-operations-operating-model.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.2: Roles and On-Call*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.4: Retainers, Insurance and Legal Privilege*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.5: Out-of-Band Communication and Tooling*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
9. DocForge detection and incident response examples (2026). *Hybrid security operations case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/hybrid-soc/assumptions.yaml
10. European Parliament and Council of the European Union (2022). *Directive (EU) 2022/2555 (NIS2), Articles 23 and 41: Reporting obligations; Transposition*. https://eur-lex.europa.eu/eli/dir/2022/2555/oj
