# Risk Register: Distribution Centres and Carrier Exchange After INC-2025-018

*The cyber risks the data theft exposed, their owners and their treatments*

2025-07-25
<a id="sec-context_and_scope"></a>

# Context and Scope

Between 8 and 12 June 2025 an adversary entered a distribution centre through the carrier file transfer server, moved across nine hosts with a stolen service account and an administrator account, and sent 1.2 GB of shipping manifests with the names and delivery addresses of about 85,000 customers to a hosting provider before the first alert. Coordinated containment took 3 hours 30 minutes, and a hunt two days later found a tenth host at a second distribution centre [1]. The incident report, INC-2025-018 of 11 July, names the root cause, with five conditions, and nine corrective actions.

This register turns them into risks the logistics board owns. It covers the four distribution centres, the servers that exchange files with carriers and suppliers, the service accounts of warehouse systems, and the notification process for incidents that touch them. Its objective is that the conditions behind the incident are treated, not only its corrective actions closed. Warehouse automation and store systems are covered by their own registers.

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Risks and technical debt are scored from 1 to 5. **Likelihood** runs from 1, remote, to 5, expected within the year unless something changes. **Impact** runs from 1, absorbed without customers noticing, to 5, an important business service outside its impact tolerance or a personal data breach affecting more than 10,000 people. The score is the product; the bands are high from 15, medium from 6 to 14 and low up to 5. The warehouse systems are an important business service with a four-hour tolerance for disruption to outbound shipping [1], and a risk that can take shipping beyond it is reduced, not retained. Every score is the retailer's judgment after the incident [2].

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 1.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 4 | 4 | 0 | 8 |
| Assumption | 2 | 0 | 0 | 2 |
| Issue | 1 | 0 | 0 | 1 |
| Dependency | 0 | 2 | 0 | 2 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **8** | **6** | **0** | **14** |

<a id="tbl-risk-summary-band"></a>**Table 2.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 3 | 2 | 0 | 5 |
| Medium | 2 | 2 | 0 | 4 |
| Low | 0 | 0 | 0 | 0 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **5** | **4** | **0** | **9** |

<a id="tbl-raid-assumptions"></a>**Table 3.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | Carriers accept the backup route for a week | Supply chain director | 2025-10-31 | Open |
| A-02 | No payment data on warehouse servers | Data protection officer | 2026-06-30 | Open |

<a id="tbl-raid-issues"></a>**Table 4.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | Supervisory authority file open | Data protection officer | 2025-10-31 | Open |

<a id="tbl-raid-dependencies"></a>**Table 5.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Carrier exchange behind the supplier access gateway | Head of infrastructure | 2025-09-30 | In progress |
| D-02 | An owner for every service account | Identity team lead | 2025-09-30 | In progress |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-matrix"></a>**Table 6.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | — | R-02 | R-01, R-03 |
| 3 | — | — | R-06, T-01 | R-04, R-08 | R-05, R-07 |
| 2 | — | — | — | — | — |
| 1 | — | — | — | — | — |

<a id="tbl-risk-register"></a>**Table 7.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-01 | Exchange servers exploited before a fix | 20 | High |
| R-03 | Data leaves servers unseen | 20 | High |
| R-02 | Service accounts used to move between hosts | 16 | High |
| R-05 | Manifests stay on warehouse servers after delivery | 15 | High |
| R-07 | The carrier backup route does not hold at peak | 15 | High |
| R-04 | A foothold at another site is missed | 12 | Medium |
| R-08 | Linux warehouse servers lack the new detection | 12 | Medium |
| R-06 | Notifications give regulators inconsistent figures | 9 | Medium |
| T-01 | No retention job for manifest files | 9 | Medium |

<a id="tbl-risk-treatment"></a>**Table 8.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-01 | Reduce | Head of infrastructure | 2025-09-30 | In progress |
| R-03 | Reduce | Detection engineering lead | 2025-09-30 | Open |
| R-02 | Reduce | Identity team lead | 2025-10-31 | In progress |
| R-05 | Reduce | Head of logistics IT | 2025-12-19 | Open |
| R-07 | Reduce | Supply chain director | 2025-10-31 | Open |
| R-04 | Reduce | Security operations manager | 2025-08-29 | In progress |
| R-08 | Reduce | Detection engineering lead | 2025-11-28 | Open |
| R-06 | Reduce | Data protection officer | 2025-12-31 | In progress |
| T-01 | Reduce | Head of logistics IT | 2025-12-19 | Open |

Each risk is written as cause, event and consequence, so the treatment aims at the cause. The first four are the incident's own path: the entry (R-01), the movement (R-02), the theft (R-03) and the missed foothold (R-04). Five risks are high. R-01 and R-03 because both happened: exchange servers face the internet by design, the one in the incident was exploited three days before anyone saw it, and a theft of this size is a breach of more than 10,000 people [1]. R-02 because the movement it describes took minutes. R-05 because retention multiplies the size of any theft, and R-07 because a longer loss of the main exchange route would take shipping beyond its tolerance.

R-05 is the risk the incident made visible without anyone asking. The adversary staged 4 GB of manifests [1]; the retailer's own review found that manifests were never deleted from warehouse servers after delivery, so the files held customers whose parcels had arrived long before [2]. Every manifest that is not on the server is one that cannot be stolen.

R-06, inconsistent figures in notifications, has its treatment in place: the fact sheet of record is required for every level 1 and level 2 incident, and each notification cites the version it was drafted from [3]. It stays in progress until the next notifiable incident shows the treatment works, which is its measure.

<a id="tbl-categories"></a>**Table 9.** Items by category

| Category | Items |
| :--- | :--- |
| Exposure | R-01, D-01 |
| Identity | R-02, D-02 |
| Detection and response | R-03, R-04, R-08 |
| Data | R-05, T-01, A-02 |
| Continuity | R-07, A-01 |
| Regulatory | R-05, R-06, I-01 |

<a id="sec-assumptions"></a>

# Assumptions

- **A-01** The three carriers with the largest volumes can work through the backup exchange route for up to a week. If they cannot, R-07's impact stands and the backup route needs a contract change, not only a test.
- **A-02** No payment data is stored on warehouse servers. The forensic examination found none on the affected servers [4]; a yearly check of the warehouse servers' data inventory keeps the assumption true.

<a id="sec-issues"></a>

# Issues

- **I-01** The lead supervisory authority asked two follow-up questions about INC-2025-018 and has not closed its file. The data protection officer answers within the authority's deadlines and reports the file's status at each review.

<a id="sec-dependencies"></a>

# Dependencies

- **D-01** Moving every carrier and supplier exchange server behind the supplier access gateway depends on the gateway's capacity for file transfer, which the infrastructure team owns. The rebuilt carrier server is already behind it [5].
- **D-02** Removing unneeded rights from service accounts, and declaring the baselines of DET-0112, need an owner for each account. About a third of the directory's 640 service accounts had no recorded owner when the identity team's campaign started [6].

<a id="sec-technical_debt"></a>

# Technical Debt

- **T-01** No retention job removes manifest files from warehouse servers once carriers confirm delivery. It is scored like a risk because it raises R-05's impact every day it stays.

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 10.** Treatment plan

| Item | Treatment | Effectiveness measure |
| :--- | :--- | :--- |
| R-01, D-01 | Every carrier and supplier exchange server behind the supplier access gateway; internet-facing exchange servers in the shortest fix tier of vulnerability management | No exchange server reachable from the internet except through the gateway; every critical fix on them within the tier's target |
| R-02, D-02 | Remove interactive and remote logon rights from service accounts that do not need them, starting with logistics | Every logistics service account holds only the rights its owner declared |
| R-02, R-04 | DET-0112 in production at every site: service accounts against baselines their owners declare, administrators against open changes | Daily replay of both of the incident's movement steps alerts at every site |
| R-03 | A detection for large uploads from servers to hosting and file transfer services | A replayed 1 GB upload from a warehouse server alerts within 15 minutes |
| R-04 | Scoping checklist: every compromised account traced across the whole estate; techniques searched as well as indicators | No host found after containment that the checklist would have named, checked in each level 1 and 2 review |
| R-05, T-01 | Retention job deleting manifests 30 days after delivery confirmation; the backlog on all four distribution centres removed | No manifest on a warehouse server more than 30 days after its delivery |
| R-06 | Fact sheet of record, versioned, cited by every notification | No figure corrected after submission in the next notifiable incident |
| R-07, A-01 | Backup exchange route tested at peak volume for a full day, and carriers' acceptance of a week confirmed in writing | Peak-day test passed; written confirmation from the three largest carriers |
| R-08 | Equivalent rule for systemd units on Linux warehouse servers | Lab replay alerts |

[Table 11](#tbl-target) gives the score each risk should reach once its measure is met.

<a id="tbl-target"></a>**Table 11.** Scores now and after treatment

| Risk | Score now | Target | What moves |
| :--- | ---: | ---: | :--- |
| R-01 Exchange servers | 4 × 5 = 20 | 2 × 5 = 10 | Likelihood |
| R-02 Service accounts | 4 × 4 = 16 | 2 × 4 = 8 | Likelihood |
| R-03 Unseen uploads | 4 × 5 = 20 | 2 × 5 = 10 | Likelihood |
| R-04 Missed foothold | 3 × 4 = 12 | 2 × 4 = 8 | Likelihood |
| R-05 Manifests kept | 3 × 5 = 15 | 3 × 3 = 9 | Impact: fewer people in any one theft |
| R-06 Inconsistent figures | 3 × 3 = 9 | 1 × 3 = 3 | Likelihood |
| R-07 Backup route at peak | 3 × 5 = 15 | 2 × 5 = 10 | Likelihood |
| R-08 Linux servers | 3 × 4 = 12 | 2 × 4 = 8 | Likelihood |

Seven of the eight risks stay medium after treatment, at scores of 8 to 10; only R-06 becomes low. For six of the seven the treatments lower the likelihood and not what a successful attack or a day without shipping would cost. For R-05 they lower the impact and not the likelihood. The logistics board accepts all seven when it approves the plan. Taking the exchange servers off the internet altogether was considered and rejected: carriers would need the retailer's client software on their side, which the smaller ones cannot run [2].

The scoping and fact sheet treatments for R-04 and R-06 come from the incident [1] [7] and the gateway for R-01 from the rebuild [5]; the other treatments, the retention period and the measures are the retailer's own [2].

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The security operations manager updates the register monthly, next on 29 August 2025, and the CISO presents it to the logistics board each quarter, starting on 31 October 2025, with the scores, the treatments' measures and any new incident in the distribution centres. A risk closes only when its effectiveness measure has been met once, not when its action is done. The register is reviewed again after any level 1 or 2 incident at a distribution centre, and its high risks appear in the security risk report to the executive committee.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 12.6: From One Alert to a Scoped Incident*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch12-triage-investigation-case-management.qmd
2. DocForge detection and incident response examples (2026). *Distribution centre data theft case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/distribution-centre-theft/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.3: Evidence and Records*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 14.5: Reporting for Legal and Regulatory Use*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch14-digital-forensics.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.2: Eradication and Rebuild*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 8.5: Abuse of Non-Human Identities*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch08-identity-threat-detection.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.6: One Incident, Five Notification Clocks*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
