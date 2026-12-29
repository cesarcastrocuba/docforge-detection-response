---
title: Halving SIEM ingest without losing coverage
summary: Facing a SIEM renewal 20 percent dearer and 23 required log sources still missing, the retailer routes telemetry by value through a shared pipeline into the SIEM and a security data lake, halves ingest, raises crown jewel coverage from 54 to 96 percent, and rebuilds the one detection that went silent on the way.
source:
  title: Detection and Incident Response Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
  section: "5.6"
---
# Halving SIEM ingest without losing coverage

This is the brief the CISO gives the telemetry platform team and the detection engineering lead.
Facts marked *(handbook 5.6)* or similar come from the section of the *Detection and Incident
Response Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's SIEM is licensed by daily ingest: about 600 GB a day from 31 source types
for about 0.9 million euros a year, with 30 days of retention *(handbook 5.1, 5.4)*. The baseline
led to a 12-month plan of about 1.3 million euros, with no budget for a larger licence *(handbook
1.6, 5.6)*. A telemetry requirements exercise found 54 required source types, of which 23 were not
collected and 9 of the collected were not parsed correctly *(handbook 5.1)*. The renewal is due on
1 February 2025 *(assumed)*.

## 2. The problem

*How can the retailer cut what it pays for its SIEM while collecting more of the sources its
detections and investigations need, and without silently breaking a detection on the way?*

## 3. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Stay inside the budget | Yearly SIEM licence | At or below today's 0.9 million euros *(handbook 5.6)* |
| Collect what is required | Crown jewel sources parsed, searchable and validated | Above 90 percent *(assumed)* |
| Keep the history | Investigation history | 13 months *(handbook 5.5)* |
| Break nothing | Detections that lose their data in a routing change | None *(handbook 5.3)* |

## 4. Scope

In scope: the choice of approach, its cost over three years, the detection that the move broke
and its rebuild, and the presentation to the risk forum. Out of scope: the detection backlog
itself, which runs in parallel *(handbook 6.6)*, and the choice of products.

## 5. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| CISO | Budget and the board scorecard's telemetry measure |
| Telemetry platform team | Builds and runs the pipeline, the lake and the routing |
| Detection engineering lead | Every detection keeps its data |
| Head of observability | Retires the team's separate collection |
| Data protection officer | Retention and proportionality |
| Finance business partner | The renewal and the three-year cost |

## 6. What is asked of the team

1. A **technology evaluation** of the three ways to control cost.
2. A **total cost of ownership** over three years of the options that pass the evaluation, against
   renewing as is.
3. A **detection specification** for the beaconing detection rebuilt after the routing change.
4. A **presentation** to the risk forum.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology evaluation | Request 1 |
| Total cost of ownership | Request 2 |
| Detection specification DET-0042 | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The retailer chose to build and run a pipeline and a second platform rather than drop sources or
change vendor, accepting about 70 person-days of engineering and the discipline of mapping every
detection to its data *(handbook 5.6)*.

## Epilogue: what happened

This section is written after the fact. Ingest fell to about 290 GB a day, the renegotiated
licence cost about 0.5 million euros a year, crown jewel coverage rose from 54 to 96 percent and
investigation history grew from 30 days to 13 months. Three weeks after DNS logs moved to the lake,
a purple team exercise found a DNS beaconing detection silent *(handbook 5.6)*. The next routing change
tested the lesson. In June 2025 the pipeline's check refused the first draft of the proxy change,
because three web detections still read the SIEM's proxy table. DET-0042 was not among them: it has read
the lake since March. Detection engineering moved the three to the lake first, and the change went live on 30 June with about 50 GB a day less in the SIEM, which gave
the 300 GB tier the headroom it had lacked since the renewal *(assumed)*.

## Provenance

The figures come from Sections 1.6, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 6.2, 6.3, 6.6 and 10.2 of the *Detection and Incident Response Handbook* v1.14.0; the rest is listed in
`assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Solutions architecture cases*: [Streaming telemetry platform](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/telemetry/index.html)
- *Cloud and network architecture cases*: [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html)
