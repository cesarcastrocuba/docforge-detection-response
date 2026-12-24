---
title: "Total Cost of Ownership: Security Telemetry"
subtitle: "Renewing as is, changing SIEM vendor, or routing by value into a SIEM and a security data lake, over three years from the February 2025 renewal"
doc_type: tco
currency: EUR
horizon_years: 3
scenarios:
  - "Renew and add sources"
  - "Change SIEM vendor"
  - "Pipeline and tiering"
language: en
date: "2024-09-27"
data:
  costs: "data/costs.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Telemetry platform lead"
  reviewers:
    - "Finance business partner, IT"
    - "Detection engineering lead"
    - "Head of observability"
  approvers:
    - "Chief information security officer"
    - "Chief financial officer"
  history:
    - version: "1.0.0"
      date: "2024-09-27"
      author: "Telemetry platform lead"
      changes: "Three scenarios over three years after the technology evaluation of 13 September 2024; sensitivity to the vendor's tier price, lake costs, build effort and volume growth"
---

# Executive Summary {#sec-executive_summary}

Over the three years from the renewal on 1 February 2025, routing telemetry by value through a pipeline into a SIEM and a security data lake costs about 2.05 million euros, against about 3.78 million for renewing as is with the 23 missing source types added, and about 3.59 million for changing SIEM vendor. The pipeline saves about 1.73 million euros over three years against the renewal, close to half, while it adds the missing sources and keeps 13 months of history instead of 30 days [@tel-handbook-5-4] [@tel-assumptions]. It is also the only one of the three that stays below today's licence of about 0.9 million euros in every year [@tel-handbook-5-6].

The result depends above all on one number the retailer does not control: the price of the SIEM's lower tier. At the quoted 0.5 million euros the pipeline saves about 1.73 million; at 0.65 million it still saves about 1.28 million. The unit prices and the costs of the other two scenarios are the team's estimates of September 2024 [@tel-assumptions].

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The comparison covers the security telemetry platforms and their collection: the SIEM licence, the data lake, the pipeline, the migration or build work, and the observability team's separate collection, which only the pipeline lets the retailer retire [@tel-handbook-5-3]. Three years matches the renewal term the vendor offers, and the year runs from February to January [@tel-assumptions]; an architecture is chosen on its cost over several years, not on the first year's [@tel-handbook-5-4].

Two of the three scenarios are options of the technology evaluation; the third is renewing as is, the baseline finance compares them with. The evaluation's other option, dropping sources, is not a scenario, because the evaluation ruled it out on investigation evidence and not on cost. For the record, without firewall and proxy logs and with the missing sources added, the SIEM would take about 382 GB a day and cost about 0.69 million euros a year at the renewal price. With the separate observability collection and the onboarding work that is about 2.32 million euros over three years, 0.27 million more than the pipeline at the quoted tier price; above a tier price of about 0.59 million euros a year it would be the cheaper of the two, and would still lose the evidence [@tel-assumptions].

- Today the SIEM takes about 600 GB a day for about 0.9 million euros a year, about 1,500 euros per GB of daily ingest; the renewal quote is 20 percent higher, about 1,800 euros per GB [@tel-handbook-5-6] [@tel-assumptions].
- The 23 missing source types add about 52 GB a day, and onboarding them takes about 30 person-days in every scenario; the routing in the technology evaluation targets about 290 GB [@tel-assumptions].
- The vendor has quoted about 0.5 million euros a year for a tier of up to 300 GB a day, measured as the 30-day average, with 90 days of hot retention; ingest above the tier is charged at the renewal price of about 1,800 euros per GB a year [@tel-assumptions].
- The lake's storage and query costs are estimated at about 0.1 million euros a year at 13 months of retention, and the build at about 70 person-days of the telemetry platform team over four months; an internal day is valued at 650 euros [@tel-assumptions].
- A vendor change takes about a year, during which the current SIEM must be renewed for one year [@tel-handbook-5-6] [@tel-assumptions].
- Prices are held flat and undiscounted. Volume growth is tested in the sensitivity.

Out of scope: the detection engineering backlog, which runs whatever the choice [@tel-handbook-6-6], and archive storage for audit logs, which the retailer already pays for.

# Cost Model {#sec-cost_model}

Costs are in euros. One-off engineering work is capital expenditure; licences, infrastructure and operation are operating expenditure.

| Category | Renew and add sources | Change SIEM vendor | Pipeline and tiering |
| :--- | :--- | :--- | :--- |
| SIEM licence | About 652 GB a day at the renewal price | Current SIEM for the migration year, then the new platform | The 300 GB tier |
| Data lake | None; 30 days in the SIEM | Depends on the new product; retention beyond its standard not priced | Storage and queries, 13 months; 90 days hot in the SIEM tier |
| Pipeline | None | None | Infrastructure and 0.3 of an engineer |
| Build or migration | None | 260 person-days and retraining | 70 person-days |
| Onboarding the missing sources | 30 person-days | 30 person-days | 30 person-days |
| Observability collection | Kept | Kept | Retired; the pipeline feeds the observability platform |
| Risk | Licence grows with every new source | A year of two platforms; every rule rewritten | Detections that lose their data; the tier price |

: What each scenario includes {#tbl-cost-model}

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

| Year | Renew and add sources | Change SIEM vendor | Pipeline and tiering |
| :--- | ---: | ---: | ---: |
| 1, February 2025 to January 2026 | 1,273,100 | 2,132,100 | 728,000 |
| 2 | 1,253,600 | 730,000 | 663,000 |
| 3 | 1,253,600 | 730,000 | 663,000 |
| Total | 3,780,300 | 3,592,100 | 2,054,000 |

: Yearly cost by scenario in euros {#tbl-yearly}

Changing vendor costs the most in year 1, because both platforms run and the migration is paid. From year 2 it is close to the pipeline but still about 67,000 euros a year dearer, so on cost alone it never recovers its first year against the pipeline. Its case rests on predictability under growth, which the sensitivity tests.

# Benefits and ROI {#sec-benefits_and_roi}

| Measure | Value |
| :--- | :--- |
| Three-year saving against renewing as is | About 1.73 million euros |
| Three-year saving against changing vendor | About 1.54 million euros |
| One-off build cost | About 45,500 euros, recovered in the first month of the renewal |
| Yearly cost against today's licence | About 0.66 to 0.73 million euros against 0.9 million |

The benefits that matter most to security are not priced. Investigation history grows from 30 days to 13 months, so the next externally discovered incident does not find its logs deleted [@tel-handbook-5-4]. The 23 missing source types reach the SIEM, which the coverage target needs [@tel-handbook-5-1]. One pipeline replaces two collections, with parsers in version control and a common schema for the lake [@tel-handbook-5-2].

# Sensitivity and Risks {#sec-sensitivity_and_risks}

| Change | Pipeline total | Saving against renewing as is | Ranking |
| :--- | ---: | ---: | :--- |
| Base case | 2,054,000 | 1,726,300 | Pipeline cheapest |
| The 300 GB tier priced at 0.65 million euros | 2,504,000 | 1,276,300 | Pipeline cheapest |
| Lake storage and query costs double | 2,354,000 | 1,426,300 | Pipeline cheapest |
| Build effort doubles to 140 person-days | 2,099,500 | 1,680,800 | Pipeline cheapest |
| SIEM and lake volume grow 10 percent a year from year 2 | 2,210,820 | 1,933,296 | Pipeline cheapest; the tier is exceeded from year 2 |

: Sensitivity of the pipeline's cost {#tbl-sensitivity}

- **The tier price.** The vendor's quote is informal until the renewal is signed. Each 50,000 euros a year on the tier adds 150,000 euros over three years; the pipeline remains the cheapest of the three unless the tier costs more than about 1.01 million euros a year, above which the vendor change becomes cheaper; that is more than today's full licence.
- **Volume growth and headroom.** At about 290 GB the pipeline uses 97 percent of the 300 GB tier from the start. At 10 percent growth a year (an assumption for the test [@tel-assumptions]), SIEM ingest reaches about 319 GB in year 2 and 351 GB in year 3, charged above the tier at the renewal price: about 126,000 euros over three years, plus about 31,000 for the lake. The renewal scenario pays about 364,000 for the same growth. Because new sources are routed by value before they reach the SIEM, growth in the SIEM should be slower than in total volume [@tel-handbook-5-3]; the next routing change, proxy summaries, is the main lever if the average nears the tier.
- **Lake costs.** Query costs depend on how investigators use the lake. Costs are reported per team and reviewed quarterly.
- **Broken detections.** The largest risk is not priced: a detection that silently loses its data. The detection-to-data map and the reviews in the technology evaluation are the mitigation; a purple team exercise after the move checks them.

# Recommendation {#sec-recommendation}

Fund pipeline and tiering for the renewal of 1 February 2025: sign the SIEM at the 300 GB tier, build the pipeline and the lake from October 2024, and retire the observability team's separate collection once the pipeline feeds its platform. Finance re-runs this TCO with the signed tier price; if the tier is above 0.65 million euros a year, the CISO reviews the vendor change as an option for the following renewal, not this one.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv`. Unit prices, volumes and the costs of the other two scenarios are listed with their status in `assumptions.yaml`.
