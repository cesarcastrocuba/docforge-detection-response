# We pay less for our SIEM and see more than before

*Routing telemetry by value: what it saved, what it added and the detection it broke*

Chief information security officer · 2025-04-11
# We pay less for our SIEM and see more than before

<sub>RISK FORUM</sub>

Routing telemetry by value: what it saved, what it added and the detection it broke

<details>
<summary>Speaker notes</summary>

This is the report on the telemetry change the CISO approved in September, two months after the new licence started. The technology evaluation, the cost comparison and the rebuilt detection are in the papers.

</details>

## The problem

A dearer renewal, missing sources and history that ran out after a month

<sub>SEPTEMBER</sub>

## The renewal would have cost a fifth more while we still missed the sources that matter

- About 600 GB a day for about 0.9 million euros
- Renewal quote 20 percent higher
- 23 required source types not collected
- No budget for a larger licence

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 5.6

<details>
<summary>Speaker notes</summary>

The missing sources were identity sign-ins for the customer platform, data access logs for the order database and the checkout service's own events. They are small in volume and support a large share of what we need to detect.

</details>

<sub>THE CHOICE</sub>

## We routed data by value instead of dropping sources or changing vendor

| Option | Approach | Main drawback |
|:--- |:--- |:--- |
| Drop sources | Stop firewall and proxy logs | Evidence for exfiltration lost |
| Change SIEM vendor | Different licence model | A year of migration |
| Pipeline and tiering | Route by value; data lake | Effort; detections mapped to data |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 5.6

<details>
<summary>Speaker notes</summary>

The cost per source showed why routing was worth more than cutting: one bulky source type supported very few detections, while two small ones supported a large share. The technology evaluation in the papers gives the breakdown.

</details>

## The result

Half the volume, more of what matters, thirteen months of history

<sub>MEASURES</sub>

## Ingest halved, the licence down by 0.4 million euros and crown jewel coverage at 96 percent

### Volume

- About 600 GB a day before
- About 290 GB a day now

### Cost

- Licence about 0.5 million euros
- Lake about 0.1 million euros

### Coverage

- Crown jewels 54 to 96 percent
- History 30 days to 13 months

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 5.6

<details>
<summary>Speaker notes</summary>

Coverage counts a source only when it is parsed, searchable and validated by a daily test event. The work took about 70 person-days of the telemetry platform team over four months, and the observability team retired its own collection. Net of the lake, the pipeline and the retired collection, we spend about 0.3 million euros a year less than before, and about 0.6 million less than the renewal quote with the new sources would have cost.

</details>

<sub>COVERAGE</sub>

## The sources our detections depend on are now in; the bulky ones moved, not lost

<a id="fig-deck-coverage"></a>

![Coverage matrix with two columns. Before: identity and cloud audit logs partially collected, application events not collected, firewall history kept for 30 days only, DNS history kept for 30 days only. After: identity and cloud audit logs fully collected, application events mostly collected, firewall and DNS history kept in full for 13 months in the lake.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: What we collect, before and after

Source: DocForge detection and incident response examples (2026). *Halving SIEM ingest without losing coverage case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/telemetry-half-cost/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Application events are mostly in: the checkout service's events arrive, and a few smaller applications follow this quarter. Crown jewel sources stand at 96 percent, not 100.

</details>

## What went wrong

One detection lost its data on the way

<sub>JANUARY</sub>

## A beaconing detection went silent for three weeks and a purple team found it, not us

- DNS logs moved to the lake three weeks earlier
- A later revision had added DNS as a second source
- Our map still listed only the proxy
- The SIEM kept only known-bad and new domains

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 5.6

<details>
<summary>Speaker notes</summary>

The map of detections to data was built in September; the detection gained DNS in November and nobody updated the map. From the day after the exercise until the rebuilt rule went live in March, an engineer ran the search by hand twice a day.

</details>

<sub>FIXED</sub>

## Detections now declare their data, and the pipeline refuses changes that would starve them

### The detection

- Rewritten as a lake query
- Validated before it went live

### The control

- Sources declared in each detection
- Routing changes checked in the build

### The safety net

- Daily synthetic test events
- Silence alerts on every source

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 5.6

<details>
<summary>Speaker notes</summary>

The rebuilt detection runs every hour and alerts up to about 75 minutes later than the old SIEM rule could; it passed thirteen validation cases in the lab. Daily test events and silence alerts come from the telemetry requirements work. We accepted that delay to keep every DNS query out of the expensive tier.

</details>

<sub>WHAT WE ASK</sub>

## Keep the saving in security: fund the detection backlog's lab and emulation from it

- Net saving about 0.3 million euros a year
- Coverage is only claimed after emulation
- The lab caught what our review missed
- Next routing change: proxy summaries, in June

Source: DocForge detection and incident response examples (2026). *Halving SIEM ingest without losing coverage case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/telemetry-half-cost/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The purple team found the broken detection because it tested end to end. The detection backlog relies on the same lab for every new detection; the forum is asked to keep part of the licence saving for it rather than return all of it.

</details>

## Half the ingest, nearly all crown jewel sources, every detection tied to its data

Next: the proxy routing change in June, checked by the pipeline before it goes live
