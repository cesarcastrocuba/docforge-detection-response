---
title: "Cyber Recovery Plan: Click and Collect from the Recovery Vault"
doc_type: bcdr
subtitle: "Restoring click and collect in the vault's clean room when its production accounts cannot be trusted"
organisation: "Quillmere Retail Group"
version: "1.1.0"
status: Approved
owner: "Head of infrastructure"
review_date: "2027-05-28"
language: en
date: "2026-11-26"
data:
  services: "data/services.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of infrastructure"
  reviewers:
    - "Incident response lead"
    - "Click and collect product owner"
    - "Business continuity manager"
  approvers:
    - "Chief digital officer"
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-09-11"
      author: "Head of infrastructure"
      changes: "Click and collect added to the vault's scope: daily copy, images and code in the vault; recovery sequence; 16-hour objective"
    - version: "1.1.0"
      date: "2026-11-26"
      author: "Head of infrastructure"
      changes: "After INC-2026-044: times measured on 4 October; 12-hour objective; clean room pre-approved; queues drained and counted before integrations; quarterly rehearsal with integrations; move-back procedure"
---

# Scope and Context {#sec-scope_and_context}

This plan restores click and collect after its data or its production accounts are destroyed or cannot be trusted, using only what the cyber recovery vault holds. Click and collect lets customers order online and collect in a store; home delivery runs on a separate service, and stores can serve orders already placed by looking them up in the order service [@cnc-handbook-15-6].

Click and collect is not part of the minimum viable company that the vault was built to restore within 24 hours [@cnc-sec-21-6]. In September 2026 the CISO, who owns the vault, approved click and collect as the first service outside it to join the vault's scope, because losing it on a weekend costs sales and store queues even while home delivery trades [@cnc-assumptions]. The exception adds to the vault: a daily pull of the click and collect database at 02:00, the service's images and infrastructure code in the rebuild material, its database key in escrow, and, from this version, a pull of the storefront's order event stream every five minutes, live by 15 January 2027 (AI-11) [@cnc-assumptions]. The clean room template, the custodians and the vault's identity provider are those of the vault's own plan for the minimum viable company, in the security architecture cases [@cnc-sec-21-6]; that plan does not yet list the exception, which its next review will add.

The scenario is the one of Sunday 4 October 2026: an adversary deleted the service's database clusters, replicas and in-account snapshots in its three production accounts, the central backups survived but the accounts could not be verified for two to three days, and the clean room carried the service for nine days [@cnc-handbook-15-6]. Version 1.1.0 rewrites the plan from what that day measured. The incident was a level 1 incident run by the crisis team, not the destructive attack on central systems that the vault's own plan declares through the crisis committee [@cnc-handbook-17-1]. Sixteen days earlier the ransomware incident INC-2026-039 had used the vault for the northern warehouse system and label printing; both had left the clean room on 27 September [@cnc-assumptions].

**Where this plan stops.** Its objectives hold only while production identity, PKI and the rest of the minimum viable company are trusted. In a destructive attack on central systems the vault restores the minimum viable company first, and click and collect follows. The vault's exercise of 7 November took about 22 hours for that first part, with outside parties simulated [@cnc-sec-21-6]; the first exercise, in August, did not prove the 24-hour objective, and in September's real incident the warehouse system alone took 31 hours [@cnc-assumptions]. With this plan's 12 hours after it, click and collect would return some 34 to 43 hours after the declaration. Its 24-hour maximum tolerable period is then accepted as breached, a choice the chief digital officer signed [@cnc-assumptions]. A clean room for click and collect is a separate instance of the template, in its own network segment with no route to the minimum viable company's copies or to the HSM partition beyond its own escrowed key, so it never takes the vault away from the minimum viable company [@cnc-assumptions].

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

Click and collect's impact tolerance, set by the board, is 8 hours (enterprise architecture cases) [@cnc-assumptions]. A clean-room restore cannot meet 8 hours. So the chief digital officer accepted a maximum tolerable period of 24 hours in a destructive scenario; beyond it, customers with weekend orders move to competitors and store staff can no longer serve collections from lookups alone [@cnc-assumptions]. Recovery time objectives are cumulative from the declaration of the incident, because each row waits for the one before it. Recovery points differ by row: the database comes back at the 02:00 copy, and reconciliation rebuilds the orders placed after it from the order events the vault has pulled, up to five minutes before the loss [@cnc-handbook-15-4] [@cnc-handbook-15-6]. Every click and collect order is paid online, so an order in those last five minutes still leaves a payment record. The record gives the amount and the customer's reference but not the items: customer service confirms those orders with the customer or refunds them, and the plan claims a recovery point of five minutes rather than zero [@cnc-assumptions]. An hourly pull was considered and rejected, because at the Sunday morning rate of 4 October it would leave about 300 orders to confirm by phone, against about 25 [@cnc-assumptions]. Click and collect is tier 2 in the vault's tiering, after the minimum viable company's tier 1 [@cnc-assumptions].

<!-- bcdr-bia -->

The last test of every row is the real incident, judged here against the objectives in the table, which are version 1.1.0's. "Partial" means that the step worked and took longer than the new objective allows; every one of them met version 1.0.0's, and @tbl-sequence shows both. The integrations failed on their side effects, not on time. The event stream row failed because the vault held no copy of the events and reconciliation read the production stream through a temporary route [@cnc-handbook-15-6] [@cnc-assumptions]. Until the pull goes live that route remains the fallback: read only, opened by the cloud platform lead for the reconciliation and closed after it, with the events checked against payment records because their source is not trusted [@cnc-assumptions]. If the production stream is lost as well before then, only payment records remain for the orders placed after the 02:00 copy, without their items, and the five-minute recovery point does not hold.

# Risk Assessment {#sec-risk_assessment}

| Risk to the plan | Effect | Treatment |
| :--- | :--- | :--- |
| Restored queues replay old messages | Customers told to collect orders they already have, as on 4 October | Queues drained and checked against order status before any integration; dry-run count signed by the service owner [@cnc-handbook-15-6] |
| The decision to use the clean room waits for a meeting | An hour lost before the build starts | Clean room pre-approved when the accounts cannot be verified within the objective |
| Reconciliation depends on production | The clean room reads an untrusted environment | Event stream pulled into the vault every five minutes and kept 35 days like the copies (AI-11); an alert when no events arrive for 15 minutes in trading hours [@cnc-assumptions] |
| The last clean copy is older than expected | A longer gap to rebuild | Daily check that the latest clean copy is at most 24 hours plus the two-hour collection window old; older restore points fall back on the 35-day export and payment records [@cnc-assumptions] |
| Secrets the adversary could read are reused | The restored service is reachable with stolen credentials | Secrets and certificates for the clean room issued from the vault's material and rotated before use [@cnc-handbook-15-4] [@cnc-assumptions] |
| Restoring the adversary's foothold | The service is compromised again | Data from the copy after a malware scan and record count; code and images only from the vault [@cnc-handbook-15-4] |
| The move back carries changes made in the clean room | Orders lost or duplicated at cutover | Move-back procedure with a write freeze and a reconciliation in both directions |

: Risks to the plan {#tbl-plan-risks}

# Continuity Strategies {#sec-continuity_strategies}

Click and collect uses one strategy, backup and restore into an isolated recovery environment, because the scenario assumes the production accounts and their warm replicas are the adversary's [@cnc-handbook-15-4]. Restoring in the primary cloud from the central backups stays the choice when the accounts can be verified within the objective; manual operation in stores covers only orders already placed [@cnc-handbook-15-6].

@fig-cnc-clean-room shows click and collect running from the clean room as version 1.1.0 designs it: the storefront edge is re-pointed to the service in the vault organization, reconciliation reads only what the vault pulled, the database copy daily and the storefront's order events every five minutes, and the outbound dispatcher sends through the outbound queues only after they are drained and counted. The dispatcher also carries payment capture and the store picking feed, and the service runs with secrets and certificates issued in the clean room; the figure leaves these out.

```diagram
type: dataflow
id: fig-cnc-clean-room
orientation: landscape
title: Click and collect running from the clean room
alt: "Data flow. Customers place orders through the storefront edge. The edge is re-pointed to the click and collect service in the vault's clean room, which writes orders to the restored order database. A restore and reconciliation process loads the database from the vault's copies: the 02:00 database copy and the order events the vault pulls from the storefront every five minutes. It rebuilds the orders placed after the copy and checks them against the payment provider's records. The service writes outbound messages to the outbound queues; the dispatcher sends them only after the queues are drained and checked against order status."
elements:
  - {id: sms, kind: external, label: Messaging provider, at: [0, 0]}
  - {id: dispatch, kind: process, label: 3. Outbound dispatcher, at: [0, 1]}
  - {id: outbox, kind: store, label: D2 Outbound queues, at: [0, 2]}
  - {id: copy, kind: store, label: D3 Vault copies, at: [0, 3]}
  - {id: edge, kind: process, label: 1. Storefront edge, at: [1, 0]}
  - {id: svc, kind: process, label: 2. Click and collect, at: [1, 1]}
  - {id: db, kind: store, label: D1 Order database, at: [1, 2]}
  - {id: recon, kind: process, label: 4. Restore and reconcile, at: [1, 3]}
  - {id: customer, kind: external, label: Customer, at: [2, 0]}
  - {id: payments, kind: external, label: Payment provider, at: [2, 3]}
boundaries:
  - {id: vault, label: Vault clean room, contains: [dispatch, outbox, copy, svc, db, recon]}
relations:
  - {from: customer, to: edge, label: orders}
  - {from: edge, to: svc, label: orders}
  - {from: svc, to: db, label: orders}
  - {from: copy, to: recon, label: "02:00 copy, order events"}
  - {from: payments, to: recon, label: payment records}
  - {from: recon, to: db, label: restored and rebuilt orders}
  - {from: svc, to: outbox, label: outbound messages}
  - {from: outbox, to: dispatch, label: checked messages}
  - {from: dispatch, to: sms, label: texts}
```

The storefront was re-pointed through the edge configuration on 4 October [@cnc-handbook-15-6]. The edge stays outside the vault because it is the edge provider's configuration, not the retailer's accounts; re-pointing it needs the cloud platform lead's approval [@cnc-assumptions].

# Recovery Procedures {#sec-recovery_procedures}

**Declaration and decision.** The incident commander declares under playbook PB-11. When the cloud platform lead cannot commit to verifying the affected accounts within six hours, the head of infrastructure starts this plan without waiting for the crisis team, which confirms it at its first meeting. On 4 October the 90 minutes between declaration and the custodians' approval went on the comparison of options [@cnc-handbook-15-6] [@cnc-assumptions].

**Sequence.** The objective of version 1.0.0, the time measured on 4 October and the objective of this version, all cumulative from the declaration at 06:20:

| Step | Restores | 1.0.0 | Measured | 1.1.0 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Two of four custodians approve; clean room built from the template | 4 h | 3 h 35 min | 3 h |
| 2 | Database from the last clean copy after malware scan and record-count check | 8 h | 6 h 15 min | 5 h |
| 3 | Service from vault images and infrastructure code, with secrets issued in the clean room | 9 h | 7 h 10 min | 6 h |
| 4 | Orders after the copy rebuilt from the order events and checked against payment records | 12 h | 10 h | 9 h |
| 5 | Internal users test | 13 h | 10 h 40 min | 9 h 30 min |
| 6 | Queues drained and counted; picking feed, payment capture, then notifications | 14 h | 11 h 55 min, with the failure | 11 h |
| 7 | One store region, then national | 16 h | 13 h 10 min | 12 h |

: Recovery sequence {#tbl-sequence}

The 70 minutes saved come from the first two steps. With the clean room pre-approved, the custodians are asked as soon as the accounts cannot be verified, not after a comparison of options, and the malware scan of the database copy starts while the rest of the clean room is still being built. Reconciliation stays at about three hours, which makes it one of the two longest steps with step 1, because every rebuilt order is checked against its payment [@cnc-assumptions].

The custodians approved at 07:50, the clean room was ready at 09:55, internal users tested at 17:00, one region opened at 18:30 and the country at 19:30 [@cnc-handbook-15-6]; the other times are the runbook record's [@cnc-assumptions]. Click and collect copies are scanned at ingest like the others [@cnc-sec-21-6]; on 4 October the 02:00 copy was scanned again because it was taken inside the compromise window, and the step 2 target keeps that second scan.

**Staged reconnection.** @fig-cnc-reconnect shows step 6, the part that failed. The service owner signs the dry-run count, and the incident commander and the service owner agree each stage [@cnc-handbook-15-4].

```diagram
type: swimlane
orientation: landscape
id: fig-cnc-reconnect
title: "Before any integration is enabled"
alt: "Swimlane with three lanes. The head of infrastructure restores data and service in the clean room. The service owner reconciles the orders in the gap. The head of infrastructure then drains every restored queue and runs the dry-run count of the messages each integration would send. The service owner signs the count and the incident commander checks it against order status. If they match, the head of infrastructure enables one integration at a time; if not, the service owner fixes the queue and the count runs again."
lanes:
  - {id: infra, label: Head of infrastructure}
  - {id: ic, label: Incident commander}
  - {id: owner, label: Service owner}
steps:
  - {id: restore, lane: infra, kind: task, label: "Restore data and service", at: 0}
  - {id: recon, lane: owner, kind: task, label: "Reconcile gap orders", at: 0}
  - {id: drain, lane: infra, kind: task, label: "Drain queues; dry-run count", at: 1}
  - {id: check, lane: ic, kind: decision, label: "Count signed?", at: 2}
  - {id: enable, lane: infra, kind: task, label: "Enable one integration", at: 3}
  - {id: fix, lane: owner, kind: task, label: "Fix the queue; recount", at: 2}
flows:
  - {from: restore, to: recon}
  - {from: recon, to: drain}
  - {from: drain, to: check}
  - {from: check, to: enable, label: "yes"}
  - {from: check, to: fix, label: "no"}
```

Integrations are enabled in this order: the store picking feed, which reaches only stores; payment capture, which customers need before they order; then customer notifications, because a fault there reaches every customer. On 4 October a dry run would have counted about 4,000 "ready" messages for orders whose status already said collected [@cnc-handbook-15-6]. The order is the plan's [@cnc-assumptions].

**Move back.** The service returns to the primary cloud only after the retainer's compromise assessment finds no further persistence [@cnc-handbook-15-6]. The database is restored into the verified accounts from the clean room's own copy, writes are frozen for the cutover in a low-traffic window, the edge is re-pointed, and orders are reconciled in both directions before the clean room is torn down. The clean room's audit logs go to the forensic account first [@cnc-handbook-14-3].

# Roles and Communication {#sec-roles_and_communication}

| Role | Who | Decides or does |
| :--- | :--- | :--- |
| Incident commander | On-call, under PB-11 | Declaration; approves each opening to customers |
| Recovery lead | Head of infrastructure | Starts this plan; runs steps 1 to 5; the move back |
| Vault custodians | Four named engineers, two needed | Approve vault access and clean room deployment |
| Service owner | Click and collect product owner | Reconciliation; dry-run sign-off; business validation |
| Crisis team | Chief operating officer leads | Confirms the clean room; customer messages |
| Store operations | Regional managers | Serve existing collections from order lookups |
| Customer service | Head of customer service | Scripts for customers during the outage |

: Roles {#tbl-roles}

Customers see a message on the storefront that click and collect is paused and that existing collections can still be picked up. Store staff serve existing collections by looking orders up in the order service [@cnc-handbook-15-6], with the procedure sent through store operations within the first hour [@cnc-assumptions]. Business validation by the service owner, with named validators and test scripts, comes before each opening; sign-off is recorded in the case [@cnc-handbook-15-5].

# Exercising and Testing {#sec-exercising_and_testing}

<!-- bcdr-tests -->

Version 1.0.0 was tested once before the incident: on Thursday 17 September 2026 the database and the service were restored in the clean room in about four hours, without integrations [@cnc-assumptions]. That test could not have found the queue failure, which needs an integration to show. From this version the restore is rehearsed every quarter with all three integrations pointed at the providers' test endpoints, and the dry-run count is part of the pass criterion. The first rehearsal is due by 29 January 2027 [@cnc-assumptions]. The vault runs two full exercises a year for the minimum viable company [@cnc-sec-21-6]; they do not include click and collect, which this rehearsal covers [@cnc-assumptions].

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every use or rehearsal, when click and collect gains a dependency or an outbound integration, and at least every six months. A new integration cannot go live until it has a drain step and a count in this plan. The incident commander's closure criteria of the playbook, including 30 days of heightened monitoring and hunts after one week and one month, apply to every use of the plan [@cnc-handbook-15-5].
