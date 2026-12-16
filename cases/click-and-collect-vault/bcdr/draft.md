# Cyber Recovery Plan: Click and Collect from the Recovery Vault

*Restoring click and collect in the vault's clean room when its production accounts cannot be trusted*

2026-11-26
<a id="sec-scope_and_context"></a>

# Scope and Context

This plan restores click and collect after its data or its production accounts are destroyed or cannot be trusted, using only what the cyber recovery vault holds. Click and collect lets customers order online and collect in a store; home delivery runs on a separate service, and stores can serve orders already placed by looking them up in the order service [1].

Click and collect is not part of the minimum viable company that the vault was built to restore within 24 hours [2]. In September 2026 the CISO, who owns the vault, approved click and collect as the first service outside it to join the vault's scope, because losing it on a weekend costs sales and store queues even while home delivery trades [3]. The exception adds to the vault: a daily pull of the click and collect database at 02:00, the service's images and infrastructure code in the rebuild material, its database key in escrow, and, from this version, an hourly pull of the storefront's order event stream [3]. The clean room template, the custodians and the vault's identity provider are those of the vault's own plan for the minimum viable company, in the security architecture cases [2]; that plan does not yet list the exception, which its next review will add.

The scenario is the one of Sunday 4 October 2026: an adversary deleted the service's database clusters, replicas and in-account snapshots in its three production accounts, the central backups survived but the accounts could not be verified for two to three days, and the clean room carried the service for nine days [1]. Version 1.1.0 rewrites the plan from what that day measured. The incident was a level 1 incident run by the crisis team, not the destructive attack on central systems that the vault's own plan declares through the crisis committee [4].

**Where this plan stops.** Its objectives hold only while production identity, PKI and the rest of the minimum viable company are trusted. In a destructive attack on central systems the vault restores the minimum viable company first, in about 22 hours, and click and collect follows; its 24-hour tolerance is then accepted as breached, a choice the chief digital officer signed [2] [3]. A clean room for click and collect is a separate instance of the template, in its own network segment with no route to the minimum viable company's copies or to the HSM partition beyond its own escrowed key, so it never takes the vault away from the minimum viable company [3].

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

The chief digital officer set a maximum tolerable period of 24 hours for click and collect in a destructive scenario; beyond it, customers with weekend orders move to competitors and store staff can no longer serve collections from lookups alone [3]. Recovery time objectives are cumulative from the declaration of the incident, because each row waits for the one before it. Recovery points differ by row: the database comes back at the 02:00 copy, and reconciliation brings the orders placed after it back from the order event stream and the payment provider's records, so the service's own recovery point for orders is the deletion [5] [1]. Click and collect is tier 2 in the vault's tiering, after the minimum viable company's tier 1 [3].

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Click and collect database | Tier 2 | 24h | 5h | 24h | Backup and restore |
| Click and collect service | Tier 2 | 24h | 6h | 24h | Backup and restore |
| Customer ordering (national) | Tier 2 | 24h | 12h | 0m | Backup and restore |
| Event stream export | Tier 2 | 24h | 3h | 1h | Backup and restore |
| Order reconciliation | Tier 2 | 24h | 9h | 0m | Backup and restore |
| Outbound integrations | Tier 2 | 24h | 11h | 0m | Backup and restore |
| Secrets and certificates | Tier 2 | 24h | 4h | 24h | Backup and restore |
| Vault access and clean room | Tier 2 | 24h | 3h | 24h | Backup and restore |

The last test of every row is the real incident. Its results are judged against version 1.0.0's objectives, which ended at 16 hours for the national reopening; the service reopened 13 hours 10 minutes after declaration. The integrations failed on their side effects, not on time, and the event stream row failed because reconciliation had to read the production stream through a temporary route; version 1.1.0 replaces it with the hourly export. The measured times against version 1.1.0's targets are in [Table 3](#tbl-sequence) [1] [3].

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-plan-risks"></a>**Table 2.** Risks to the plan

| Risk to the plan | Effect | Treatment |
| :--- | :--- | :--- |
| Restored queues replay old messages | Customers told to collect orders they already have, as on 4 October | Queues drained and checked against order status before any integration; dry-run count signed by the service owner [1] |
| The decision to use the clean room waits for a meeting | An hour lost before the build starts | Clean room pre-approved when the accounts cannot be verified within the objective |
| Reconciliation depends on production | The clean room reads an untrusted environment | Hourly pull of the event stream into the vault, kept 35 days like the copies (AI-11) [3] |
| The last clean copy is older than expected | A longer gap to rebuild | Daily check that the latest clean copy is at most 24 hours plus the two-hour collection window old; older restore points fall back on the 35-day export and payment records [3] |
| Secrets the adversary could read are reused | The restored service is reachable with stolen credentials | Secrets and certificates for the clean room issued from the vault's material and rotated before use [5] [3] |
| Restoring the adversary's foothold | The service is compromised again | Data from the copy after a malware scan and record count; code and images only from the vault [5] |
| The move back carries changes made in the clean room | Orders lost or duplicated at cutover | Move-back procedure with a write freeze and a reconciliation in both directions |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

Click and collect uses one strategy, backup and restore into an isolated recovery environment, because the scenario assumes the production accounts and their warm replicas are the adversary's [5]. Restoring in the primary cloud from the central backups stays the choice when the accounts can be verified within the objective; manual operation in stores covers only orders already placed [1].

[Figure 1](#fig-cnc-clean-room) shows click and collect running from the clean room as version 1.1.0 designs it: the storefront edge is re-pointed to the service in the vault organization, reconciliation reads only what the vault pulled, the database copy daily and the storefront's order events hourly, and the outbound dispatcher sends through the outbound queues only after they are drained and counted. The dispatcher also carries payment capture and the store picking feed, and the service runs with secrets and certificates issued in the clean room; the figure leaves these out.

<a id="fig-cnc-clean-room"></a>

![Data flow. Customers place orders through the storefront edge. The edge is re-pointed to the click and collect service in the vault's clean room, which writes orders to the restored order database. A restore and reconciliation process loads the database from the vault's copies: the 02:00 database copy and the order events the vault pulls hourly from the storefront. It rebuilds the orders placed after the copy and checks them against the payment provider's records. The service writes outbound messages to the outbound queues; the dispatcher sends them only after the queues are drained and checked against order status.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Click and collect running from the clean room

The storefront was re-pointed through the edge configuration on 4 October [1]. The edge stays outside the vault because it is the edge provider's configuration, not the retailer's accounts; re-pointing it needs the cloud platform lead's approval [3].

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Declaration and decision.** The incident commander declares under playbook PB-11. When the cloud platform lead cannot commit to verifying the affected accounts within six hours, the head of infrastructure starts this plan without waiting for the crisis team, which confirms it at its first meeting. On 4 October the 90 minutes between declaration and the custodians' approval went on the comparison of options [1] [3].

**Sequence.** The times measured on 4 October and the targets of this version, cumulative from the declaration at 06:20:

<a id="tbl-sequence"></a>**Table 3.** Recovery sequence

| Step | Restores | Measured on 4 October | Target |
| :--- | :--- | :--- | :--- |
| 1 | Two of four custodians approve; clean room built from the template | 3 h 35 min | 3 h |
| 2 | Database from the last clean copy after malware scan and record-count check | 6 h 15 min | 5 h |
| 3 | Service from vault images and infrastructure code, with secrets issued in the clean room | 7 h 10 min | 6 h |
| 4 | Orders after the copy rebuilt from the order events and checked against payment records | 10 h | 9 h |
| 5 | Internal users test | 10 h 40 min | 9 h 30 min |
| 6 | Queues drained and counted; picking feed, payment capture, then notifications | 11 h 55 min, with the failure | 11 h |
| 7 | One store region, then national | 13 h 10 min | 12 h |

The custodians approved at 07:50, the clean room was ready at 09:55, internal users tested at 17:00, one region opened at 18:30 and the country at 19:30 [1]; the other times are the runbook record's [3]. Click and collect copies are scanned at ingest like the others [2]; on 4 October the 02:00 copy was scanned again because it was taken inside the compromise window, and the step 2 target keeps that second scan.

**Staged reconnection.** [Figure 2](#fig-cnc-reconnect) shows step 6, the part that failed. The service owner signs the dry-run count, and the incident commander and the service owner agree each stage [5].

<a id="fig-cnc-reconnect"></a>

![Swimlane with three lanes. The head of infrastructure restores data and service in the clean room. The service owner reconciles the orders in the gap. The head of infrastructure then drains every restored queue and runs the dry-run count of the messages each integration would send. The service owner signs the count and the incident commander checks it against order status. If they match, the head of infrastructure enables one integration at a time; if not, the service owner fixes the queue and the count runs again.](draft_files/diagram-2.svg)

Figure 2. Swimlane diagram: Before any integration is enabled

Integrations are enabled in this order: the store picking feed, which reaches only stores; payment capture, which customers need before they order; then customer notifications, because a fault there reaches every customer. On 4 October a dry run would have counted about 4,000 "ready" messages for orders whose status already said collected [1]. The order is the plan's [3].

**Move back.** The service returns to the primary cloud only after the retainer's compromise assessment finds no further persistence [1]. The database is restored into the verified accounts from the clean room's own copy, writes are frozen for the cutover in a low-traffic window, the edge is re-pointed, and orders are reconciled in both directions before the clean room is torn down. The clean room's audit logs go to the forensic account first [6].

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 4.** Roles

| Role | Who | Decides or does |
| :--- | :--- | :--- |
| Incident commander | On-call, under PB-11 | Declaration; approves each opening to customers |
| Recovery lead | Head of infrastructure | Starts this plan; runs steps 1 to 5; the move back |
| Vault custodians | Four named engineers, two needed | Approve vault access and clean room deployment |
| Service owner | Click and collect product owner | Reconciliation; dry-run sign-off; business validation |
| Crisis team | Chief operating officer leads | Confirms the clean room; customer messages |
| Store operations | Regional managers | Serve existing collections from order lookups |
| Customer service | Head of customer service | Scripts for customers during the outage |

Customers see a message on the storefront that click and collect is paused and that existing collections can still be picked up. Store staff serve existing collections by looking orders up in the order service [1], with the procedure sent through store operations within the first hour [3]. Business validation by the service owner, with named validators and test scripts, comes before each opening; sign-off is recorded in the case [7].

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

<a id="tbl-bcdr-tests"></a>**Table 5.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Click and collect database | 2026-10-04 | Pass |
| Click and collect service | 2026-10-04 | Pass |
| Customer ordering (national) | 2026-10-04 | Pass |
| Event stream export | 2026-10-04 | Fail |
| Order reconciliation | 2026-10-04 | Pass |
| Outbound integrations | 2026-10-04 | Fail |
| Secrets and certificates | 2026-10-04 | Pass |
| Vault access and clean room | 2026-10-04 | Pass |

Version 1.0.0 was tested once before the incident: on 24 September 2026 the database and the service were restored in the clean room in about four hours, without integrations [3]. That test could not have found the queue failure, which needs an integration to show. From this version the restore is rehearsed every quarter with all three integrations pointed at the providers' test endpoints, and the dry-run count is part of the pass criterion. The first rehearsal is due by 29 January 2027 [3]. The vault runs two full exercises a year for the minimum viable company [2]; they do not include click and collect, which this rehearsal covers [3].

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every use or rehearsal, when click and collect gains a dependency or an outbound integration, and at least every six months. A new integration cannot go live until it has a drain step and a count in this plan. The incident commander's closure criteria of the playbook, including 30 days of heightened monitoring and hunts after one week and one month, apply to every use of the plan [7].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.6: Worked Example — Restoring Click and Collect from the Recovery Vault*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: Worked Example — A Cyber Recovery Vault for Important Business Services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
3. DocForge detection and incident response examples (2026). *Click and collect recovery case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/click-and-collect-vault/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 17.1: Crisis Structures*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch17-crisis-management-communication.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.4: Restoring Services Safely*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 14.3: Endpoint, Memory and Cloud Forensics*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch14-digital-forensics.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.5: Verifying Recovery*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
