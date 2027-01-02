# Total Cost of Ownership: Security Telemetry

*Renewing as is, changing SIEM vendor, or routing by value into a SIEM and a security data lake, over three years from the February 2025 renewal*

2024-09-27
<a id="sec-executive_summary"></a>

# Executive Summary

Over the three years from the renewal on 1 February 2025, routing telemetry by value through a pipeline into a SIEM and a security data lake costs about 2.05 million euros, against about 3.78 million for renewing as is with the 23 missing source types added, and about 3.59 million for changing SIEM vendor. The pipeline saves about 1.73 million euros over three years against the renewal, close to half, while it adds the missing sources and keeps 13 months of history instead of 30 days [1] [2]. It is also the only one of the three that stays below today's licence of about 0.9 million euros in every year [3].

The result depends above all on one number the retailer does not control: the price of the SIEM's lower tier. At the quoted 0.5 million euros the pipeline saves about 1.73 million; at 0.65 million it still saves about 1.28 million. The unit prices and the costs of the other two scenarios are the team's estimates of September 2024 [2].

This document follows [FinOps Framework cost categories](https://www.finops.org/framework/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_assumptions"></a>

# Scope and Assumptions

The comparison covers the security telemetry platforms and their collection: the SIEM licence, the data lake, the pipeline, the migration or build work, and the observability team's separate collection, which only the pipeline lets the retailer retire [4]. Three years matches the renewal term the vendor offers, and the year runs from February to January [2]; an architecture is chosen on its cost over several years, not on the first year's [1].

Two of the three scenarios are options of the technology evaluation; the third is renewing as is, the baseline finance compares them with. The evaluation's other option, dropping sources, is not a scenario, because the evaluation ruled it out on investigation evidence and not on cost. For the record, without firewall and proxy logs and with the missing sources added, the SIEM would take about 382 GB a day and cost about 0.69 million euros a year at the renewal price. With the separate observability collection and the onboarding work that is about 2.32 million euros over three years, 0.27 million more than the pipeline at the quoted tier price; above a tier price of about 0.59 million euros a year it would be the cheaper of the two, and would still lose the evidence [2].

- Today the SIEM takes about 600 GB a day for about 0.9 million euros a year, about 1,500 euros per GB of daily ingest; the renewal quote is 20 percent higher, about 1,800 euros per GB [3] [2].
- The 23 missing source types add about 52 GB a day, and onboarding them takes about 30 person-days in every scenario; the routing in the technology evaluation targets about 290 GB [2].
- The vendor has quoted about 0.5 million euros a year for a tier of up to 300 GB a day, measured as the 30-day average, with 90 days of hot retention; ingest above the tier is charged at the renewal price of about 1,800 euros per GB a year [2].
- The lake's storage and query costs are estimated at about 0.1 million euros a year at 13 months of retention, and the build at about 70 person-days of the telemetry platform team over four months; an internal day is valued at 650 euros [2].
- A vendor change takes about a year, during which the current SIEM must be renewed for one year [3] [2].
- Prices are held flat and undiscounted. Volume growth is tested in the sensitivity.

Out of scope: the detection engineering backlog, which runs whatever the choice [5], and archive storage for audit logs, which the retailer already pays for.

<a id="sec-cost_model"></a>

# Cost Model

Costs are in euros. One-off engineering work is capital expenditure; licences, infrastructure and operation are operating expenditure.

<a id="tbl-cost-model"></a>**Table 1.** What each scenario includes

| Category | Renew and add sources | Change SIEM vendor | Pipeline and tiering |
| :--- | :--- | :--- | :--- |
| SIEM licence | About 652 GB a day at the renewal price | Current SIEM for the migration year, then the new platform | The 300 GB tier |
| Data lake | None; 30 days in the SIEM | Depends on the new product; retention beyond its standard not priced | Storage and queries, 13 months; 90 days hot in the SIEM tier |
| Pipeline | None | None | Infrastructure and 0.3 of an engineer |
| Build or migration | None | 260 person-days and retraining | 70 person-days |
| Onboarding the missing sources | 30 person-days | 30 person-days | 30 person-days |
| Observability collection | Kept | Kept | Retired; the pipeline feeds the observability platform |
| Risk | Licence grows with every new source | A year of two platforms; every rule rewritten | Detections that lose their data; the tier price |

<a id="sec-scenarios_compared"></a>

# Scenarios Compared

<a id="tbl-tco-comparison"></a>**Table 2.** Scenario comparison

| Scenario | Total cost |
| :--- | ---: |
| Renew and add sources | €3,780,300.00 |
| Change SIEM vendor | €3,592,100.00 |
| Pipeline and tiering | €2,054,000.00 |

<a id="tbl-tco-1"></a>**Table 3.** Renew and add sources — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €19,500.00 | €1,253,600.00 | €1,273,100.00 | €1,273,100.00 |
| 2 | €0.00 | €1,253,600.00 | €1,253,600.00 | €2,526,700.00 |
| 3 | €0.00 | €1,253,600.00 | €1,253,600.00 | €3,780,300.00 |
| **Total** | **€19,500.00** | **€3,760,800.00** | **€3,780,300.00** | **€3,780,300.00** |

<a id="tbl-tco-2"></a>**Table 4.** Change SIEM vendor — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €188,500.00 | €1,943,600.00 | €2,132,100.00 | €2,132,100.00 |
| 2 | €0.00 | €730,000.00 | €730,000.00 | €2,862,100.00 |
| 3 | €0.00 | €730,000.00 | €730,000.00 | €3,592,100.00 |
| **Total** | **€188,500.00** | **€3,403,600.00** | **€3,592,100.00** | **€3,592,100.00** |

<a id="tbl-tco-3"></a>**Table 5.** Pipeline and tiering — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €65,000.00 | €663,000.00 | €728,000.00 | €728,000.00 |
| 2 | €0.00 | €663,000.00 | €663,000.00 | €1,391,000.00 |
| 3 | €0.00 | €663,000.00 | €663,000.00 | €2,054,000.00 |
| **Total** | **€65,000.00** | **€1,989,000.00** | **€2,054,000.00** | **€2,054,000.00** |

<a id="tbl-yearly"></a>**Table 6.** Yearly cost by scenario in euros

| Year | Renew and add sources | Change SIEM vendor | Pipeline and tiering |
| :--- | ---: | ---: | ---: |
| 1, February 2025 to January 2026 | 1,273,100 | 2,132,100 | 728,000 |
| 2 | 1,253,600 | 730,000 | 663,000 |
| 3 | 1,253,600 | 730,000 | 663,000 |
| Total | 3,780,300 | 3,592,100 | 2,054,000 |

Changing vendor costs the most in year 1, because both platforms run and the migration is paid. From year 2 it is close to the pipeline but still about 67,000 euros a year dearer, so on cost alone it never recovers its first year against the pipeline. Its case rests on predictability under growth, which the sensitivity tests.

<a id="sec-benefits_and_roi"></a>

# Benefits and ROI

| Measure | Value |
| :--- | :--- |
| Three-year saving against renewing as is | About 1.73 million euros |
| Three-year saving against changing vendor | About 1.54 million euros |
| One-off build cost | About 45,500 euros, recovered in the first month of the renewal |
| Yearly cost against today's licence | About 0.66 to 0.73 million euros against 0.9 million |

The benefits that matter most to security are not priced. Investigation history grows from 30 days to 13 months, so the next externally discovered incident does not find its logs deleted [1]. The 23 missing source types reach the SIEM, which the coverage target needs [6]. One pipeline replaces two collections, with parsers in version control and a common schema for the lake [7].

<a id="sec-sensitivity_and_risks"></a>

# Sensitivity and Risks

<a id="tbl-sensitivity"></a>**Table 8.** Sensitivity of the pipeline's cost

| Change | Pipeline total | Saving against renewing as is | Ranking |
| :--- | ---: | ---: | :--- |
| Base case | 2,054,000 | 1,726,300 | Pipeline cheapest |
| The 300 GB tier priced at 0.65 million euros | 2,504,000 | 1,276,300 | Pipeline cheapest |
| Lake storage and query costs double | 2,354,000 | 1,426,300 | Pipeline cheapest |
| Build effort doubles to 140 person-days | 2,099,500 | 1,680,800 | Pipeline cheapest |
| SIEM and lake volume grow 10 percent a year from year 2 | 2,210,820 | 1,933,296 | Pipeline cheapest; the tier is exceeded from year 2 |

- **The tier price.** The vendor's quote is informal until the renewal is signed. Each 50,000 euros a year on the tier adds 150,000 euros over three years; the pipeline remains the cheapest of the three unless the tier costs more than about 1.01 million euros a year, above which the vendor change becomes cheaper; that is more than today's full licence.
- **Volume growth and headroom.** At about 290 GB the pipeline uses 97 percent of the 300 GB tier from the start. At 10 percent growth a year (an assumption for the test [2]), SIEM ingest reaches about 319 GB in year 2 and 351 GB in year 3, charged above the tier at the renewal price: about 126,000 euros over three years, plus about 31,000 for the lake. The renewal scenario pays about 364,000 for the same growth. Because new sources are routed by value before they reach the SIEM, growth in the SIEM should be slower than in total volume [4]; the next routing change, proxy summaries, is the main lever if the average nears the tier.
- **Lake costs.** Query costs depend on how investigators use the lake. Costs are reported per team and reviewed quarterly.
- **Broken detections.** The largest risk is not priced: a detection that silently loses its data. The detection-to-data map and the reviews in the technology evaluation are the mitigation; a purple team exercise after the move checks them.

<a id="sec-recommendation"></a>

# Recommendation

Fund pipeline and tiering for the renewal of 1 February 2025: sign the SIEM at the 300 GB tier, build the pipeline and the lake from October 2024, and retire the observability team's separate collection once the pipeline feeds its platform. Finance re-runs this TCO with the signed tier price; if the tier is above 0.65 million euros a year, the CISO reviews the vendor change as an option for the following renewal, not this one.

<a id="sec-annexes"></a>

# Annexes

The line items are in `data/costs.csv`. Unit prices, volumes and the costs of the other two scenarios are listed with their status in `assumptions.yaml`.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.4: SIEM, Data Lake and Federated Search*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
2. DocForge detection and incident response examples (2026). *Halving SIEM ingest without losing coverage case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/telemetry-half-cost/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.6: Worked Example — Halving Ingest Cost Without Losing Coverage*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.3: Pipelines, Routing and Cost*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 6.6: Worked Example — A Detection Backlog Driven by Threat Profile*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch06-detection-engineering.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.1: Log Sources and Coverage*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.2: Normalization and Schemas*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
