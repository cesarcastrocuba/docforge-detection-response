---
title: "We pay less for our SIEM and see more than before"
subtitle: "Routing telemetry by value: what it saved, what it added and the detection it broke"
author: "Chief information security officer"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-04-11"
topic: "The move to a shared telemetry pipeline, a smaller SIEM licence and a security data lake"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Risk forum
# We pay less for our SIEM and see more than before
Routing telemetry by value: what it saved, what it added and the detection it broke

Note:
This is the report on the telemetry change the CISO approved in September, two months after the new licence started. The technology evaluation, the cost comparison and the rebuilt detection are in the papers.

---

<!-- layout: section -->
# The problem
A dearer renewal, missing sources and history that ran out after a month

---

<!-- layout: content -->
Kicker: September
# The renewal would have cost a fifth more while we still missed the sources that matter

- About 600 GB a day for about 0.9 million euros
- Renewal quote 20 percent higher
- 23 required source types not collected
- No budget for a larger licence

Source: [@tel-handbook, Section 5.6]

Note:
The missing sources were identity sign-ins for the customer platform, data access logs for the order database and the checkout service's own events. They are small in volume and support a large share of what we need to detect.

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: The choice
# We routed data by value instead of dropping sources or changing vendor

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Drop sources | Stop firewall and proxy logs | Evidence for exfiltration lost |
| Change SIEM vendor | Different licence model | A year of migration |
| Pipeline and tiering {.highlight} | Route by value; data lake | Effort; detections mapped to data |

Source: [@tel-handbook, Section 5.6]

Note:
The cost per source showed why routing was worth more than cutting: one bulky source type supported very few detections, while two small ones supported a large share. The technology evaluation in the papers gives the breakdown.

---

<!-- layout: section -->
# The result
Half the volume, more of what matters, thirteen months of history

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: Measures
# Ingest halved, the licence down by 0.4 million euros and crown jewel coverage at 96 percent

## Volume
- About 600 GB a day before
- About 290 GB a day now

## Cost
- Licence about 0.5 million euros
- Lake about 0.1 million euros

## Coverage
- Crown jewels 54 to 96 percent
- History 30 days to 13 months

Source: [@tel-handbook, Section 5.6]

Note:
Coverage counts a source only when it is parsed, searchable and validated by a daily test event. The work took about 70 person-days of the telemetry platform team over four months, and the observability team retired its own collection. Net of the lake, the pipeline and the retired collection, we spend about 0.3 million euros a year less than before, and about 0.6 million less than the renewal quote with the new sources would have cost.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Coverage
# The sources our detections depend on are now in; the bulky ones moved, not lost

```diagram
type: coverage-matrix
id: fig-deck-coverage
title: "What we collect, before and after"
legend: none
alt: "Coverage matrix with two columns. Before: identity and cloud audit logs partially collected, application events not collected, firewall history kept for 30 days only, DNS history kept for 30 days only. After: identity and cloud audit logs fully collected, application events mostly collected, firewall and DNS history kept in full for 13 months in the lake."
columns: [{id: before, label: "Before, September 2024", items: [{label: Identity and cloud, coverage: partial}, {label: Application events, coverage: none}, {label: Firewall history, coverage: partial}, {label: DNS history, coverage: partial}]}, {id: after, label: "After, March 2025", items: [{label: Identity and cloud, coverage: full}, {label: Application events, coverage: partial}, {label: Firewall history, coverage: full}, {label: DNS history, coverage: full}]}]
```

Source: [@tel-assumptions]

Note:
Application events are mostly in: the checkout service's events arrive, and a few smaller applications follow this quarter. Crown jewel sources stand at 96 percent, not 100.

---

<!-- layout: section -->
# What went wrong
One detection lost its data on the way

---

<!-- layout: content -->
Kicker: January
# A beaconing detection went silent for three weeks and a purple team found it, not us

- DNS logs moved to the lake three weeks earlier
- A later revision had added DNS as a second source
- Our map still listed only the proxy
- The SIEM kept only known-bad and new domains

Source: [@tel-handbook, Section 5.6]

Note:
The map of detections to data was built in September; the detection gained DNS in November and nobody updated the map. From the day after the exercise until the rebuilt rule went live in March, an engineer ran the search by hand twice a day.

---

<!-- layout: cards -->
Kicker: Fixed
# Detections now declare their data, and the pipeline refuses changes that would starve them

## The detection
- Rewritten as a lake query
- Validated before it went live

## The control
- Sources declared in each detection
- Routing changes checked in the build

## The safety net
- Daily synthetic test events
- Silence alerts on every source

Source: [@tel-handbook, Section 5.6]

Note:
The rebuilt detection runs every hour and alerts up to about 75 minutes later than the old SIEM rule could; it passed twelve validation cases in the lab. Daily test events and silence alerts come from the telemetry requirements work. We accepted that delay to keep every DNS query out of the expensive tier.

---

<!-- layout: content -->
Kicker: What we ask
# Keep the saving in security: fund the detection backlog's lab and emulation from it

- Net saving about 0.3 million euros a year
- Coverage is only claimed after emulation
- The lab caught what our review missed
- Next routing change: proxy summaries, in June

Source: [@tel-assumptions]

Note:
The purple team found the broken detection because it tested end to end. The detection backlog relies on the same lab for every new detection; the forum is asked to keep part of the licence saving for it rather than return all of it.

---

<!-- layout: closing -->
# Half the ingest, 96 percent of crown jewel sources, every detection tied to its data
Next: the proxy routing change in June, checked by the pipeline before it goes live
