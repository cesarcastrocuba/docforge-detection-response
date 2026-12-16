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
Firewall traffic was about a third of our volume and supported three detections; identity and cloud audit logs were a thirtieth of it and supported over a third. That imbalance is what made routing worth more than cutting.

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
Coverage counts a source only when it is parsed, searchable and validated by a daily test event. The work took about 70 person-days of the telemetry platform team over four months, and the observability team retired its own collection.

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
alt: "Coverage matrix with two columns. Before: identity and cloud audit logs partially collected, application events not collected, firewall history kept for 30 days only, and DNS beaconing detected. After: identity and cloud audit logs and application events fully collected, firewall history kept in full for 13 months in the lake, and DNS beaconing detection rebuilt and validated."
columns: [{id: before, label: "Before, September 2024", items: [{label: Identity and cloud, coverage: partial}, {label: Application events, coverage: none}, {label: Firewall history, coverage: partial}, {label: DNS beaconing, coverage: full}]}, {id: after, label: "After, March 2025", items: [{label: Identity and cloud, coverage: full}, {label: Application events, coverage: full}, {label: Firewall history, coverage: full}, {label: DNS beaconing, coverage: full}]}]
```

Source: [@tel-assumptions]

Note:
The DNS beaconing row looks the same before and after. It was not: for three weeks in January it was silent, which the next slide explains.

---

<!-- layout: section -->
# What went wrong
One detection lost its data on the way

---

<!-- layout: content -->
Kicker: January
# A beaconing detection went silent for three weeks and a purple team found it, not us

- DNS logs moved to the lake on 6 January
- The detection had gained DNS as a second source
- Our map still listed only the proxy
- The SIEM kept only rare and known-bad domains

Source: [@tel-handbook, Section 5.6]

Note:
The map of detections to data was built from each detection's description. This one's description had not been updated when DNS was added, so the review that was meant to prevent exactly this passed it.

---

<!-- layout: cards -->
Kicker: Fixed
# Detections now declare their data, and the pipeline refuses changes that would starve them

## The detection
- Rewritten as an hourly lake query
- Ten validation cases passed

## The control
- Sources declared in each detection
- Routing changes checked in the build

## The safety net
- Daily synthetic test events
- Silence alerts on every source

Source: [@tel-handbook, Section 5.6]

Note:
The rebuilt detection alerts up to about an hour later than the old SIEM rule could, because it runs on a schedule. We accepted that delay to keep every DNS query out of the expensive tier.

---

<!-- layout: content -->
Kicker: What we ask
# Keep the saving in security: fund the detection backlog's lab and emulation from it

- The saving is about 0.4 million euros a year
- Coverage is only claimed after emulation
- The lab caught what our review missed
- Next routing change: proxy summaries, in June

Source: [@tel-assumptions]

Note:
The purple team found the broken detection because it tested end to end. The detection backlog relies on the same lab for every new detection; the forum is asked to keep part of the licence saving for it rather than return all of it.

---

<!-- layout: closing -->
# Half the cost, more of what matters, and every detection tied to its data
Next: the proxy routing change in June, checked by the pipeline before it goes live
