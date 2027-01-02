# Technology Evaluation: Controlling Telemetry Cost

*Dropping sources, changing SIEM vendor, or routing by value through a pipeline into a SIEM and a security data lake*

2024-09-13
<a id="sec-context_and_question"></a>

# Context and Question

The retailer's SIEM is licensed by daily ingest. It takes about 600 GB a day from 31 source types, keeps 30 days and costs about 0.9 million euros a year; the renewal quote is 20 percent higher [1] [2] [3]. At the same time the telemetry requirements exercise, which started from the 42 priority techniques and the 19 crown jewels, found 54 required source types: 23 are not collected at all, including the customer platform's identity provider sign-ins, the order database's cloud data access logs and the checkout service's application events, and 9 of the 31 collected are not parsed correctly [1]. The 12-month plan has no budget for a larger licence [3].

The question is how to cut what the retailer pays for its SIEM while adding sources, before the renewal on 1 February 2025 [4]. The evaluation is written for the CISO, who decides, and for the telemetry platform team, who will build and run the result. It compares approaches, not products.

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

- **Drop sources.** Stop collecting firewall traffic, the largest volume, and proxy logs. The saving is immediate; the evidence for exfiltration and command-and-control is lost [3].
- **Change SIEM vendor.** Move to a product licensed by assets or compute rather than volume. The saving is possible, after about a year of migration and retraining [3]; volume growth then stops driving the price [5].
- **Pipeline and tiering.** A shared telemetry pipeline routes each data type by value: data used by real-time detections to the SIEM, investigation data to a security data lake with search, compliance data to archive storage; reduction removes what has no security value [5]. Detections must be mapped to the data they use first [3].

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

The weights reflect the plan's two targets on the board scorecard, parsed telemetry for crown jewels and validated coverage of priority techniques, and the fixed date of the renewal [6]. Weights and scores are the evaluation team's judgement [4].

- **Coverage of required sources (25%, functional suitability):** whether the 23 missing source types can be added and the 9 misparsed ones fixed.
- **Investigation evidence and history (20%, functional suitability):** whether investigations keep the data they need, for long enough. Investigations into the externally discovered incidents found the logs already deleted after 30 days [2].
- **Cost within the current budget (20%, cost):** whether the yearly cost stays at or below today's licence.
- **Delivery before the February renewal (15%, cost):** whether the saving lands in the renewal rather than a year later.
- **Risk to existing detections (10%, reliability):** how likely the change is to break a detection without anyone noticing.
- **Effort to build and operate (10%, maintainability):** the engineering work and the platforms to run afterwards.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Drop sources | Change SIEM vendor | Pipeline and tiering |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Coverage of required sources | Functional Suitability | 25% | 2 | 3 | 5 |
| Investigation evidence and history | Functional Suitability | 20% | 1 | 3 | 5 |
| Cost within the current budget | Cost | 20% | 4 | 3 | 4 |
| Delivery before the February renewal | Cost | 15% | 5 | 1 | 4 |
| Risk to existing detections | Reliability | 10% | 2 | 2 | 3 |
| Effort to build and operate | Maintainability | 10% | 5 | 2 | 3 |
| **Weighted Total** |  |  | 2.95 | 2.50 | **4.25** |
| **Rank** |  |  | 2 | 3 | **1** |

<a id="sec-score_rationale"></a>

## Why each option scored as it did

| Criterion | Drop sources | Change SIEM vendor | Pipeline and tiering |
| :--- | :--- | :--- | :--- |
| Coverage of required sources | 2: frees volume for the 23 missing types but removes two the exfiltration and command-and-control scenarios need | 3: the missing types can be added once the new platform runs, a year from now | 5: the missing types are mostly low-volume identity, cloud and application events and fit the SIEM once volume is routed away |
| Investigation evidence and history | 1: firewall and proxy history is gone for good; retention stays at 30 days | 3: depends on the new product's retention price | 5: full records of every source go to the lake with 13 months of retention |
| Cost within the current budget | 4: under budget, at the cost of evidence | 3: under budget from year 2; year 1 pays both platforms | 4: licence and lake together under today's licence, if the vendor prices the lower tier as quoted |
| Delivery before the February renewal | 5: a configuration change | 1: a year of migration and retraining | 4: four months of work, tight but feasible |
| Risk to existing detections | 2: the three firewall detections and every proxy detection stop | 2: every detection is rewritten for the new query language | 3: some detections must move to the lake; the mapping makes them visible |
| Effort to build and operate | 5: none | 2: migration, retraining and a second platform during the move | 3: a pipeline and a lake to run; the observability team's separate collection retires |

<a id="sec-evidence"></a>

## Evidence

**Cost per source.** Allocating ingest to source types showed a common imbalance: firewall traffic logs are about 210 GB of the 600 GB a day and support three detections, while identity provider and cloud audit logs together are under 20 GB and support over a third of all detections [5]. The full breakdown, with the reduction each class allows, is the basis of the pipeline option's volume target [4]:

<a id="tbl-volumes"></a>**Table 3.** Ingest by source class, today and after routing

| Source class | Today (GB a day) | After routing (GB a day) | Treatment |
| :--- | ---: | ---: | :--- |
| Firewall allowed connections | 210 | 12 | Hourly summaries to the SIEM; full records to the lake |
| Endpoint telemetry | 150 | 95 | Event types used by detections; full telemetry 30 days on the endpoint platform |
| DNS queries | 80 | 6 | Threat intelligence matches and the first query of each day to a domain new to the organization to the SIEM; all queries to the lake |
| Proxy | 60 | 60 | Unchanged in the SIEM; full records also to the lake |
| Debug and health checks | 35 | 0 | Dropped |
| Identity provider and cloud audit | 18 | 18 | Unchanged in the SIEM; full records also to the lake |
| Other servers, applications and email | 47 | 47 | Unchanged |
| The 23 missing source types | 0 | 52 | Added to the SIEM |
| Total | 600 | 290 | |

The treatments use three rules of reduction: summaries for repetitive high-volume events, filtering of events with no security value, and no sampling, because the rare event is often the one that matters [5].

**Routing review.** The detection engineers mapped each of the 212 active detections to the fields and sources it uses [3] [4]. Under the first routing draft, seven lost a data source. The three firewall detections were moved to the summarised fields, two that match answers against known-bad domains read the filtered DNS events instead, and two that need every DNS query are planned as scheduled queries against the lake [4]. The map is only as good as the detections' own documentation: a detection whose source list is out of date will pass this review and still break.

**Vendor change.** The two vendors approached informally estimated a migration of about 12 months for a rule set of this size, consistent with the year of migration assumed for this option [4] [3].

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

The pipeline leads because it is the only option that raises coverage and history at once. Dropping sources is its nearest rival, and only on delivery and effort.

<a id="tbl-sensitivity"></a>**Table 4.** Scores under other weightings

| Weighting | Drop sources | Change vendor | Pipeline |
| :--- | ---: | ---: | ---: |
| Base weights | 2.95 | 2.50 | 4.25 |
| Equal weights | 3.17 | 2.33 | 4.00 |
| Both cost criteria doubled | 3.33 | 2.41 | 4.19 |
| History given no weight | 3.44 | 2.38 | 4.06 |
| Effort weight 10 to 40, others unchanged | 3.42 | 2.38 | 3.96 |
| Delivery weight 15 to 45, others unchanged | 3.42 | 2.15 | 4.19 |

Dropping sources wins under none of the tested weightings. It would lead if coverage and history both counted for nothing, or if effort weighed more than about 75 against today's 10; either would mean choosing a cheaper SIEM over the investigations it exists for. Changing vendor never leads under any tested weighting, because it is slowest to deliver and riskiest for existing detections; it stays the fallback if volume growth outruns the pipeline's savings, because its price does not follow volume [5].

<a id="sec-recommendation"></a>

# Recommendation

Adopt **pipeline and tiering**: a shared pipeline run by the telemetry platform team, a SIEM with 90 days of hot retention for detection-relevant data, a security data lake in the primary cloud with 13 months of retention using OCSF and open formats, and archive storage for audit logs with longer legal requirements [2] [7]. The 23 missing source types go to the SIEM. The pipeline also feeds the observability platform, so the observability team can retire its separate collection [5].

[Figure 1](#fig-routing) shows the target: one pipeline, three tiers, and the observability platform fed from the same collection.

<a id="fig-routing"></a>

![Data flow. Network sources (firewalls, DNS resolvers and proxies) and endpoint, identity, cloud and application sources send their logs to the shared pipeline run by the telemetry platform team. The pipeline sends detection-relevant data and hourly firewall summaries to the SIEM, which keeps 90 days; full records in OCSF to the security data lake, which keeps 13 months; audit logs with longer legal requirements to archive storage; and application and cloud logs to the observability platform. Real-time detections read the SIEM and scheduled queries and hunts read the lake; both send alerts and results to the analysts.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Telemetry routed by value

Three conditions come with the recommendation:

1. No routing change goes live before every affected detection is mapped to its new data, and the routing draft is reviewed with detection engineering.
2. Every source type gets a daily synthetic event, and a source that falls silent raises an alert [1] [5].
3. The vendor confirms the price of the lower tier before the renewal; the TCO tests the case if it does not.

<a id="sec-risks"></a>

# Risks and Mitigations

| Risk | Mitigation |
| :--- | :--- |
| A detection loses its data without anyone noticing | Detection-to-data map before each routing change; end-to-end validation of priority detections [8] |
| A detection's documented sources are out of date | Sources taken from the queries, not from the descriptions; purple team exercise after the move |
| Summaries lose evidence an investigation needs | Full records in the lake for 13 months; summaries per source and destination each hour [5] |
| Parsers drift after vendor updates | Parsers in version control with sample events and tests in the pipeline's build [9] |
| Lake costs grow with queries | Query cost reported per team; retention and partitioning reviewed quarterly |
| The pipeline drops data during sales peaks | Persistent queues, load tests at several times normal volume, silence alerts [5] |
| Employee monitoring data kept longer | Data protection impact assessment agreed with the data protection officer and discussed with employee representatives before 13-month retention; access to the lake logged and limited by role [10] [2] |
| The SIEM tier is nearly full from the start | The tier is measured on the 30-day average, so sales peaks are absorbed; new sources are routed by value before they are added; growth is tested in the TCO [4] |

<a id="sec-decision"></a>

# Decision and Next Steps

The CISO is asked to approve pipeline and tiering. Next: the TCO prices the pipeline and the vendor change over three years from the renewal, against renewing as is, and says what dropping sources would have cost; the telemetry platform team builds the pipeline and the lake from October and moves sources in order of volume, firewall first; detection engineering keeps the detection-to-data map current and reviews each routing change. The evaluation is reopened if the vendor will not price the lower tier, or if the lake's query costs make the investigation tier dearer than the SIEM.

<a id="sec-references"></a>

# References

The sources cited above, and the total cost of ownership of 27 September 2024, which compares the pipeline and the vendor change with renewing as is.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.1: Log Sources and Coverage*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.4: SIEM, Data Lake and Federated Search*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.6: Worked Example — Halving Ingest Cost Without Losing Coverage*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
4. DocForge detection and incident response examples (2026). *Halving SIEM ingest without losing coverage case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/telemetry-half-cost/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.3: Pipelines, Routing and Cost*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 1.6: Worked Example — The Retailer's Detection and Response Baseline*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch01-detection-and-response-foundations.qmd
7. OCSF project (2026). *Open Cybersecurity Schema Framework (OCSF) schema*. https://schema.ocsf.io/
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 6.3: Testing and Validating Detections*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch06-detection-engineering.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.2: Normalization and Schemas*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.5: Retention, Integrity, Audit Trails and Legal Hold*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
