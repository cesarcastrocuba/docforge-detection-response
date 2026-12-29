---
title: Data theft at a distribution centre
summary: An adversary enters a distribution centre through the carrier file transfer server and steals the names and addresses of about 85,000 customers; the retailer scopes silently and contains nine hosts together in three and a half hours without stopping shipping, and a tenth two days later, meets five notification clocks, and learns from a second foothold and two different numbers sent to two authorities.
source:
  title: Detection and Incident Response Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch12-triage-investigation-case-management.qmd
  section: "12.6"
---
# Data theft at a distribution centre

This is the brief the security operations manager and the CISO work from after the incident.
Facts marked *(handbook 12.6)* or similar come from the section of the *Detection and Incident
Response Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs four distribution centres *(assumed)*. Their warehouse systems are
an important business service with a four-hour tolerance for disruption to outbound shipping,
and some of their servers exchange shipment files with carriers *(handbook 12.6)*. Security
operations works in the hybrid model: an internal team by day and an MDR provider at night,
with an on-call incident commander *(handbook 2.6)*.

## 2. The incident

At 23:40 on Wednesday 11 June 2025 *(assumed)* an alert fired for credential access on a
distribution centre server. By 03:10 the retailer had found nine compromised hosts, two
accounts and the entry point, a managed file transfer server exploited three days earlier, and
contained them together; 1.2 GB of shipping manifests had already gone to a hosting provider
*(handbook 12.6)*. The manifests held the names and delivery addresses of about 85,000
customers *(handbook 14.5)*. Five notification clocks started at 03:10 *(handbook 18.6)*.

## 3. The problem

*How should the retailer account for the incident to regulators, customers and its own
executives, make sure the same path cannot be used again unseen, and give the business the
risks it now owns?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Meet every clock | Statutory notifications sent within their deadlines | All *(handbook 18.6)* |
| One set of facts | Figures corrected after submission | None in the next incident *(assumed)* |
| See the path next time | The incident's two movement steps replayed at every site | Alert within minutes *(assumed)* |
| Treat the causes | Risks closed on their effectiveness measure | Each high and medium risk by its date *(assumed)* |

## 5. Scope

In scope: the incident report, a detection for the movement the first scoping missed, the
risk register of the distribution centres and the presentation to the executive committee.
Out of scope: the forensic report, which the retainer firm wrote, and the notifications
themselves.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| CISO | Owns the report and the register |
| Security operations manager | Ran the response; writes the report |
| Detection engineering | Builds the detection |
| Supply chain director, head of logistics IT | Own the distribution centres and their systems |
| Data protection officer, general counsel | Notifications and the supervisory authority's questions |
| Logistics board | Approves the risk register |

## 7. What is asked of the team

1. An **incident report** for the executive committee and the record.
2. A **detection specification** that turns the estate-wide hunt into a daily rule.
3. A **risk register** of the conditions behind the incident.
4. A **presentation** to the executive committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Incident report INC-2025-018 | Request 1 |
| Detection specification DET-0112 | Request 2 |
| Risk register, distribution centres | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The incident commander chose three hours of silent scoping over isolating the first host,
which would have warned an adversary with administrative rights, and over isolating the site,
which would have stopped shipping. The cost was continued exposure while scoping, limited by
blocking the adversary's known infrastructure *(handbook 12.6)*.

## Epilogue: what happened

This section is written after the fact. DET-0112 went live on 22 August 2025 with one rule for each of
the incident's two movement steps *(assumed)*. All statutory deadlines were met; the supervisory
authority asked two follow-up questions and closed its file after four months without further
action *(handbook 18.6)*. The ten affected hosts were rebuilt from golden images, and the file
transfer server was rebuilt behind the supplier access gateway *(handbook 15.2)*.

## Provenance

The figures come from Sections 2.6, 5.6, 6.3, 8.5, 10.2, 12.1, 12.4, 12.6, 14.5, 15.1, 15.2,
18.3, 18.4, 18.6 and 22.4 of the *Detection and Incident Response Handbook* v1.14.0; the rest is
listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Zero trust access for store and warehouse staff](https://cesarcastrocuba.github.io/docforge-security-architecture/site/store-zero-trust/index.html)
- *Data governance cases*: [Twelve million files and one retention schedule](https://cesarcastrocuba.github.io/docforge-data-governance/site/files-and-retention/index.html)
