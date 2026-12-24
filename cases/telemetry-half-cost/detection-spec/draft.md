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
  - "Address lease history: which device held each address at the time of each event"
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
      date: "2024-11-15"
      author: "Detection engineering"
      changes: "DNS queries added as a second source for malware that resolves before each beacon"
    - version: "3.0.0"
      date: "2025-03-07"
      author: "Detection engineering"
      changes: "After the purple team exercise of 27 January 2025, which found the detection silent since 6 January because the detection-to-data map had not been updated for 2.0.0: rewritten as a scheduled query against the lake over every DNS query and proxy request; data sources declared in the metadata and checked by the pipeline; thirteen validation cases; seven days of monitoring mode; status stable"
---

# Goal {#sec-goal}

Detect a device that contacts one rare domain at regular intervals, through DNS queries or web proxy requests: the pattern of malware checking in with its command-and-control server. Command-and-control is a stage almost every intrusion needs, and regular query intervals to a rarely seen domain are among its best-known signals [@tel-handbook-10-2].

In January 2025, three weeks after DNS query logs were routed to the security data lake, a purple team exercise found that this detection no longer fired [@tel-handbook-5-6]. The detection had been mapped to the proxy logs it originally used; a later revision, 2.0.0 in November, added DNS as a second source, and the mapping was not updated [@tel-handbook-5-6] [@tel-assumptions]. The DNS filter sent only threat intelligence matches and the first daily query to each domain new to the organization to the SIEM, not the regular query intervals the rule looked for [@tel-handbook-5-6] [@tel-assumptions]. From 28 January until this version went live, a detection engineer ran the beaconing search by hand against the lake twice a day; nothing was found for the three weeks before [@tel-assumptions]. Version 3.0.0 runs where every query is kept, and declares its sources so that the next routing change cannot remove them unnoticed.

<!-- standards -->

# Categorization {#sec-categorization}

Command-and-control over DNS is MITRE ATT&CK technique T1071.004, Application Layer Protocol: DNS, and over web traffic T1071.001, Application Layer Protocol: Web Protocols, both under Command and Control in ATT&CK v16.1, the version in force in March 2025 [@tel-attack]. The detection keys on the behaviour, regular contact with a rare domain, not on a list of known bad domains, because indicators change between campaigns while the need to check in does not [@tel-handbook-10-2]. Protective DNS and threat intelligence matching cover the known domains; this rule covers the unknown ones.

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

Rarity needs history, which the data lake provides [@tel-handbook-10-2]. The detection runs every hour over the last 24 hours of every DNS query and proxy request in the lake, in four steps:

1. **Group.** For each device, registered domain and source, collect the times of its DNS queries or its proxy requests. The device comes from the client address through the address lease history at the time of the event, then the asset inventory [@tel-handbook-5-2]; the registered domain is the domain below its public suffix, so `a1.example.net` and `b2.example.net` count together.
2. **Regularity.** Count A and AAAA pairs and retries within five seconds as one contact, then keep series with at least 24 contacts in the window in which at least 80 percent of the gaps lie within 10 percent of the median gap [@tel-assumptions].
3. **Rarity.** Keep domains contacted by fewer than five devices in the last 30 days, and not on the reviewed list of approved polling services [@tel-assumptions].
4. **Decision.** An alert for each device and domain that remains. A domain first seen in the organization in the last seven days raises the alert to critical.

# Technical Context {#sec-technical_context}

The rule is a scheduled query against the lake's OCSF tables, because a regularity measure over 24 hours of every query does not fit a streaming SIEM rule at this volume [@tel-handbook-5-3] [@tel-ocsf]. The quick repair, routing every DNS query back to the SIEM, was rejected: it would add about 74 GB a day to a platform that uses about 290 of its 300 GB, and the 64 GB above the tier would cost about 115,000 euros a year at the renewal price for the sake of one rule [@tel-assumptions]. Detection as code applies to it as to every other detection: the query lives in the repository with its metadata, is peer reviewed, unit tested on sample events and deployed by the pipeline [@tel-handbook-6-2].

```yaml
id: DET-0042
title: Regular contact with a rare domain
version: 3.0.0
platform: lake-scheduled-query
schedule: hourly
window: 24h
suppression: {key: [device_id, domain], period: 24h}
data_sources:
  - table: ocsf.dns_activity          # class 4003, queries only (activity_id 1)
    fields: [time, activity_id, src_endpoint.ip, query.hostname, query.type]
    routing: all-records
  - table: ocsf.http_activity         # class 4002
    fields: [time, src_endpoint.ip, http_request.url.hostname]
    routing: all-records
  - table: derived.domain_popularity_30d
  - table: ipam.lease_history         # address to device at event time
  - lookup: asset_inventory
attack: [T1071.004, T1071.001]
owner: detection-engineering
```

```sql
WITH events AS (                         -- one series per device, domain and source
  SELECT l.device_id, registered_domain(d.query.hostname) AS domain, 'dns' AS src, d.time AS t
  FROM ocsf.dns_activity d
  JOIN ipam.lease_history l
    ON d.src_endpoint.ip = l.ip AND d.time >= l.lease_start AND d.time < l.lease_end
  WHERE d.activity_id = 1 AND d.time > now() - INTERVAL '24' HOUR
  UNION ALL
  SELECT l.device_id, registered_domain(h.http_request.url.hostname), 'proxy', h.time
  FROM ocsf.http_activity h
  JOIN ipam.lease_history l
    ON h.src_endpoint.ip = l.ip AND h.time >= l.lease_start AND h.time < l.lease_end
  WHERE h.time > now() - INTERVAL '24' HOUR
),
contacts AS (                            -- A and AAAA pairs and retries within 5 s count once
  SELECT device_id, domain, src, t FROM (
    SELECT *, t - LAG(t) OVER (PARTITION BY device_id, domain, src ORDER BY t) AS d
    FROM events) x
  WHERE d IS NULL OR d > INTERVAL '5' SECOND
),
gaps AS (
  SELECT device_id, domain, src,
         t - LAG(t) OVER (PARTITION BY device_id, domain, src ORDER BY t) AS gap
  FROM contacts
),
stats AS (
  SELECT device_id, domain, src, COUNT(*) + 1 AS n,
         APPROX_PERCENTILE(gap, 0.5) AS median_gap
  FROM gaps WHERE gap IS NOT NULL
  GROUP BY device_id, domain, src
),
regular AS (                             -- at least 80 % of gaps within 10 % of the median
  SELECT s.device_id, s.domain, s.src, s.n, s.median_gap
  FROM stats s JOIN gaps g USING (device_id, domain, src)
  WHERE s.n >= 24 AND g.gap IS NOT NULL  -- a series' first contact has no gap
  GROUP BY s.device_id, s.domain, s.src, s.n, s.median_gap
  HAVING AVG(CASE WHEN ABS(g.gap - s.median_gap) <= 0.10 * s.median_gap
                  THEN 1.0 ELSE 0.0 END) >= 0.80
)
SELECT r.*, COALESCE(p.devices_30d, 0) AS devices_30d,
       COALESCE(p.first_seen, now()) AS first_seen   -- not yet in the nightly table: new
FROM regular r
LEFT JOIN derived.domain_popularity_30d p USING (domain)
WHERE COALESCE(p.devices_30d, 0) < 5
  AND NOT EXISTS (SELECT 1 FROM approved_polling a
                  WHERE a.domain = r.domain AND a.expires > now())
```

The series are kept per source because a client and an explicit proxy see different cadences: the client resolves once per DNS time to live, while the proxy sees every request. The regularity test uses the median gap and the share of gaps close to it rather than a standard deviation, so a laptop that sleeps for the night or a missed beacon leaves one long gap without hiding the pattern [@tel-assumptions].

The `routing: all-records` line is the lesson of the incident. The pipeline's build compares every routing change with the declared sources of every detection; a change that would filter, summarise or move a declared table or field fails the build until detection engineering approves it [@tel-handbook-5-6]. The detection itself is part of the daily synthetic tests, and each source table has a silence alert [@tel-handbook-5-3] [@tel-handbook-6-3].

The alert carries the device, its owner and site from the inventory, the domain with its first-seen date and popularity, the number of contacts, the median interval and the first and last contact, once per device and domain a day, so the analyst sees the pattern without running a query.

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- **Jitter.** Malware that varies most of its intervals by more than 10 percent escapes the regularity step (case C-04). The rarity signal alone would alert on too many benign domains; the threshold is reviewed against purple team tooling every quarter [@tel-assumptions].
- **Latency.** The rule runs hourly over data that reaches the lake within about 15 minutes, so an alert can come up to 75 minutes after the 24th contact [@tel-assumptions]. That is slower than the SIEM rule it replaces, the price of keeping every query out of the SIEM.
- **Caching.** Clients and their stub resolvers cache answers for the domain's time to live, so a beacon faster than the time to live shows in DNS at the time-to-live cadence, or not at all; the proxy series still sees it when the traffic is web.
- **Shared addresses.** Stores' queries are logged at the store gateways, before address translation, so they map to devices (case C-02) [@tel-handbook-10-2]; a cloud workload behind a shared egress address maps to the address, not the workload, until its resolver logs are joined to the workload inventory.
- **Encrypted DNS.** Devices that resolve through external encrypted DNS bypass the internal resolvers; managed devices are configured to use the organization's resolvers, unmanaged ones are not covered [@tel-handbook-10-2].
- **Tunnelling.** Long random subdomains at irregular intervals are tunnelling, not beaconing, and this rule stays silent (case C-07); the tunnelling detection is a separate backlog item.
- **Popular infrastructure.** A beacon to a domain many devices use, such as a shared cloud service, fails the rarity step.

# False Positives {#sec-false_positives}

In seven days of monitoring mode, from 28 February to 6 March, the query returned 23 device and domain pairs, of which 19 were software agents polling vendor services from a handful of devices, three were a store's music service and one was a test beacon left behind by the purple team [@tel-assumptions]. The vendor services and the music service went onto the approved polling list, each with an owner and an expiry date, as the repository asks of every exclusion [@tel-handbook-6-2]. Monitoring mode before alerting is the rule for every new or rewritten detection [@tel-handbook-6-2].

# Validation {#sec-validation}

Each case was run in the detection lab, with the replica store, corporate endpoints and cloud test accounts used for the daily validation of detections [@tel-handbook-6-3]. Case C-01 replays the beacon the purple team used in January.

<!-- validation-cases -->

Cases C-04 and C-07 pass by staying silent: they document blind spots rather than capabilities. Case C-09 tests the control that would have prevented the January failure, not the query. Cases C-11 and C-12 test the regularity measure against the realities of DNS logs. Case C-13 sits just above both thresholds: 24 contacts have 23 gaps, and 19 regular ones are 82.6 percent. Counting the first contact as a 24th, irregular gap would give 79.2 percent and miss it. Before the change, DET-0042 was not among the detections tested end to end every day, because it was not mapped to a priority technique; after validation, C-01 and C-03 joined the daily synthetic tests, so a routing change or a schema change that breaks the rule shows as a failed test rather than a silent rule [@tel-handbook-6-3].

Access to the query's results follows the lake's role-based access, and the per-device history it reads is covered by the data protection impact assessment for security telemetry [@tel-handbook-5-5].

# Priority {#sec-priority}

High, and critical for a domain first seen in the last seven days. Command-and-control is a stage of nearly every intrusion in the threat profile's scenarios, and an early one, which is how the detection backlog ranks techniques [@tel-handbook-6-6]. The expected volume after the approved list is about one alert a week [@tel-assumptions].

# Response {#sec-response}

The analyst, internal or MDR, checks the domain's registration, the device's process making the contacts through EDR, and whether other devices have started contacting the domain since. A process that is not a known agent, or a domain registered in the last month, makes the device a suspected compromise: the analyst isolates a laptop under the pre-authorized actions and pages the on-call incident commander for a server [@tel-assumptions]. The domain goes to protective DNS as blocked once the investigation confirms it, and its first contact in the lake becomes the starting point of the scoping search, back as far as the lake's history allows: DNS since 6 January 2025, growing to 13 months [@tel-handbook-5-4] [@tel-assumptions].
