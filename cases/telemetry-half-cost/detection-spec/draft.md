---
title: "Detection Specification: Command-and-Control Beaconing Over DNS and Web Proxies"
subtitle: "A device that contacts one rare domain at regular intervals, rebuilt as a scheduled query against the security data lake"
doc_type: "detection-spec"
detection_id: "DET-0042"
status: "stable"
level: "high"
attack:
  - "T1071.004"
  - "T1071.001"
data_sources:
  - "Security data lake: DNS Activity (OCSF class 4003) from internal resolvers, store gateways and the cloud resolvers, every query"
  - "Security data lake: HTTP Activity (OCSF class 4002) from the web proxies, every request"
  - "Security data lake: 30 days of domain popularity, computed nightly from the same tables"
  - "Asset inventory: device, owner and site for each client address"
owner: "Detection engineering"
version: "3.0.0"
language: "en"
date: "2025-03-07"
data:
  cases: "data/cases.csv"
document_control:
  version: "3.0.0"
  status: "Stable"
  owner: "Detection engineering"
  reviewers:
    - "Telemetry platform team"
    - "Detection and response operations"
    - "MDR provider's detection lead"
  history:
    - version: "1.0.0"
      date: "2024-05-17"
      author: "Detection engineering"
      changes: "First version in the repository: regular HTTP requests through the proxy to rare domains, on the SIEM"
    - version: "2.0.0"
      date: "2024-08-30"
      author: "Detection engineering"
      changes: "DNS queries added as a second source for malware that resolves before each beacon; the description's data sources not updated"
    - version: "3.0.0"
      date: "2025-03-07"
      author: "Detection engineering"
      changes: "After the purple team exercise of 27 January 2025: rewritten as a scheduled query against the lake over every DNS query and proxy request; data sources declared in the metadata and checked by the pipeline; ten validation cases; status stable"
---

# Goal {#sec-goal}

Detect a device that contacts one rare domain at regular intervals, through DNS queries or web proxy requests: the pattern of malware checking in with its command-and-control server. Command-and-control is a stage almost every intrusion needs, and regular query intervals to a rarely seen domain are among the signals the handbook names for it [@tel-handbook-10-2].

In January 2025, three weeks after DNS query logs were routed to the security data lake, a purple team exercise found that this detection no longer fired [@tel-handbook-5-6]. Version 1.0.0 used the proxy logs. Version 2.0.0 added DNS as a second source, but the detection-to-data map built before the routing change still showed only the proxy, because it was taken from the detection's description. The DNS filter sent only threat intelligence matches and rare domains to the SIEM, not the regular query intervals the rule looked for [@tel-handbook-5-6]. Version 3.0.0 runs where every query is kept, and declares its sources so that the next routing change cannot remove them unnoticed.

<!-- standards -->

# Categorization {#sec-categorization}

Command-and-control over DNS is MITRE ATT&CK technique T1071.004, Application Layer Protocol: DNS, and over web traffic T1071.001, Application Layer Protocol: Web Protocols, both under Command and Control [@tel-attack]. The detection keys on the behaviour, regular contact with a rare domain, not on a list of known bad domains, because indicators change between campaigns while the need to check in does not [@tel-handbook-10-2]. Protective DNS and threat intelligence matching cover the known domains; this rule covers the unknown ones.

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

Rarity needs history, which the data lake provides [@tel-handbook-10-2]. The detection runs every hour over the last 24 hours of every DNS query and proxy request in the lake, in four steps:

1. **Group.** For each device and registered domain, collect the times of its queries and requests. The device comes from the client address through the asset inventory; the registered domain is the domain below its public suffix, so `a1.example.net` and `b2.example.net` count together.
2. **Regularity.** Keep pairs with at least 24 contacts in the window whose intervals have a spread, measured as the standard deviation, under 10 percent of their mean [@tel-assumptions].
3. **Rarity.** Keep domains contacted by fewer than five devices in the last 30 days, and not on the reviewed list of approved polling services [@tel-assumptions].
4. **Decision.** An alert for each device and domain that remains. A domain first seen in the organization in the last seven days raises the alert to critical.

# Technical Context {#sec-technical_context}

The rule is a scheduled query against the lake's OCSF tables, because a regularity measure over 24 hours of every query does not fit a streaming SIEM rule at this volume [@tel-handbook-5-3] [@tel-ocsf]. Detection as code applies to it as to every other detection: the query lives in the repository with its metadata, is peer reviewed, unit tested on sample events and deployed by the pipeline [@tel-handbook-6-2].

```yaml
id: DET-0042
title: Regular contact with a rare domain
version: 3.0.0
platform: lake-scheduled-query
schedule: hourly
window: 24h
data_sources:
  - table: ocsf.dns_activity          # class 4003
    fields: [time, src_endpoint.ip, query.hostname]
    routing: all-records
  - table: ocsf.http_activity         # class 4002
    fields: [time, src_endpoint.ip, http_request.url.hostname]
    routing: all-records
  - table: derived.domain_popularity_30d
  - lookup: asset_inventory
attack: [T1071.004, T1071.001]
owner: detection-engineering
```

```sql
WITH contacts AS (
  SELECT device_id, registered_domain(hostname) AS domain, event_time
  FROM lake.contacts_24h                -- DNS and proxy, joined to the asset inventory
),
intervals AS (
  SELECT device_id, domain,
         event_time - LAG(event_time) OVER (PARTITION BY device_id, domain ORDER BY event_time) AS gap
  FROM contacts
),
regular AS (
  SELECT device_id, domain, COUNT(*) + 1 AS contacts,
         AVG(gap) AS mean_gap, STDDEV(gap) AS spread
  FROM intervals WHERE gap IS NOT NULL
  GROUP BY device_id, domain
  HAVING COUNT(*) + 1 >= 24 AND STDDEV(gap) < 0.10 * AVG(gap)
)
SELECT r.*, p.devices_30d, p.first_seen
FROM regular r JOIN derived.domain_popularity_30d p USING (domain)
WHERE p.devices_30d < 5
  AND domain NOT IN (SELECT domain FROM approved_polling)
```

The `routing: all-records` line is the lesson of the incident. The pipeline's build compares every routing change with the declared sources of every detection; a change that would filter, summarise or move a declared table or field fails the build until detection engineering approves it [@tel-handbook-5-6]. The detection itself is part of the daily synthetic tests, and each source table has a silence alert [@tel-handbook-5-3] [@tel-handbook-6-3].

The alert carries the device, its owner and site from the inventory, the domain with its first-seen date and popularity, the number of contacts, the mean interval and the first and last contact, so the analyst sees the pattern without running a query.

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- **Jitter.** Malware that varies its interval by more than 10 percent escapes the regularity step (case C-04). The rarity signal alone would alert on too many benign domains; the threshold is reviewed against purple team tooling every quarter [@tel-assumptions].
- **Latency.** The rule runs hourly over data that reaches the lake within about 15 minutes, so an alert can come up to 75 minutes after the 24th contact [@tel-assumptions]. That is slower than the SIEM rule it replaces, the price of keeping every query out of the SIEM.
- **Shared addresses.** Where resolvers log after address translation, as at the stores, every query from a store appears to come from its gateway (case C-02 alerts on the store, not the device) until resolver logging moves to the store gateways [@tel-handbook-10-2].
- **Encrypted DNS.** Devices that resolve through external encrypted DNS bypass the internal resolvers; managed devices are configured to use the organization's resolvers, unmanaged ones are not covered [@tel-handbook-10-2].
- **Tunnelling.** Long random subdomains at irregular intervals are tunnelling, not beaconing, and this rule stays silent (case C-07); the tunnelling detection is a separate backlog item.
- **Popular infrastructure.** A beacon to a domain many devices use, such as a shared cloud service, fails the rarity step.

# False Positives {#sec-false_positives}

In seven days of monitoring mode the query returned 23 device and domain pairs, of which 19 were software agents polling vendor services from a handful of devices, three were a store's music service and one was a test beacon left behind by the purple team [@tel-assumptions]. The vendor services and the music service went onto the approved polling list, each with an owner and an expiry date, as the repository asks of every exclusion [@tel-handbook-6-2]. Monitoring mode before alerting is the rule for every new or rewritten detection [@tel-handbook-6-2].

# Validation {#sec-validation}

Each case was run in the detection lab, with the replica store, corporate endpoints and cloud test accounts used for the daily validation of detections [@tel-handbook-6-3]. Case C-01 replays the beacon the purple team used in January.

<!-- validation-cases -->

Cases C-04 and C-07 pass by staying silent: they document blind spots rather than capabilities. Case C-09 tests the control that would have prevented the January failure, not the query. After validation, C-01 and C-03 joined the daily synthetic tests, so a routing change or a schema change that breaks the rule shows as a failed test rather than a silent rule [@tel-handbook-6-3].

# Priority {#sec-priority}

High, and critical for a domain first seen in the last seven days. Command-and-control is a stage of nearly every intrusion in the threat profile's scenarios, and an early one, which is how the detection backlog ranks techniques [@tel-handbook-6-6]. The expected volume after the approved list is about one alert a week [@tel-assumptions].

# Response {#sec-response}

The analyst, internal or MDR, checks the domain's registration, the device's process making the contacts through EDR, and whether other devices have started contacting the domain since. A process that is not a known agent, or a domain registered in the last month, makes the device a suspected compromise: the analyst isolates a laptop under the pre-authorized actions and pages the on-call incident commander for a server [@tel-assumptions]. The domain goes to protective DNS as blocked once the investigation confirms it, and its first contact in the lake becomes the starting point of the scoping search, back as far as the lake's 13 months allow [@tel-handbook-5-4].
