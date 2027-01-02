# Detection Specification: Command-and-Control Beaconing Over DNS and Web Proxies

*A device that contacts one rare domain at regular intervals, rebuilt as a scheduled query against the security data lake*

2025-03-07
<a id="sec-goal"></a>

# Goal

Detect a device that contacts one rare domain at regular intervals, through DNS queries or web proxy requests: the pattern of malware checking in with its command-and-control server. Command-and-control is a stage almost every intrusion needs, and regular query intervals to a rarely seen domain are among its best-known signals [1].

In January 2025, three weeks after DNS query logs were routed to the security data lake, a purple team exercise found that this detection no longer fired [2]. The detection had been mapped to the proxy logs it originally used; a later revision, 2.0.0 in November, added DNS as a second source, and the mapping was not updated [2] [3]. The DNS filter sent only threat intelligence matches and the first daily query to each domain new to the organization to the SIEM, not the regular query intervals the rule looked for [2] [3]. From 28 January until this version went live, a detection engineer ran the beaconing search by hand against the lake twice a day; nothing was found for the three weeks before [3]. Version 3.0.0 runs where every query is kept, and declares its sources so that the next routing change cannot remove them unnoticed.

This document follows [Alerting and Detection Strategy (ADS) framework](https://github.com/palantir/alerting-detection-strategy-framework), [MITRE ATT&CK](https://attack.mitre.org/) and [Sigma rule specification](https://github.com/SigmaHQ/sigma-specification). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-categorization"></a>

# Categorization

Command-and-control over DNS is MITRE ATT&CK technique T1071.004, Application Layer Protocol: DNS, and over web traffic T1071.001, Application Layer Protocol: Web Protocols, both under Command and Control in ATT&CK v16.1, the version in force in March 2025 [4]. The detection keys on the behaviour, regular contact with a rare domain, not on a list of known bad domains, because indicators change between campaigns while the need to check in does not [1]. Protective DNS and threat intelligence matching cover the known domains; this rule covers the unknown ones.

<a id="tbl-detection-summary"></a>**Table 1.** The detection

| Field | Value |
| :--- | :--- |
| Detection | DET-0042 |
| Status | stable |
| Level | high |
| MITRE ATT&CK | T1071.004, T1071.001 |
| Data sources | Security data lake: DNS Activity (OCSF class 4003) from internal resolvers, store gateways and the cloud resolvers, every query, Address lease history: which device held each address at the time of each event, Security data lake: HTTP Activity (OCSF class 4002) from the web proxies, every request, Security data lake: 30 days of domain popularity, computed nightly from the same tables, Asset inventory: device, owner and site for each client address |
| Owner | Detection engineering |

<a id="sec-strategy_abstract"></a>

# Strategy Abstract

Rarity needs history, which the data lake provides [1]. The detection runs every hour over the last 24 hours of every DNS query and proxy request in the lake, in four steps:

1. **Group.** For each device, registered domain and source, collect the times of its DNS queries or its proxy requests. The device comes from the client address through the address lease history at the time of the event, then the asset inventory [5]; the registered domain is the domain below its public suffix, so `a1.example.net` and `b2.example.net` count together.
2. **Regularity.** Count A and AAAA pairs and retries within five seconds as one contact, then keep series with at least 24 contacts in the window in which at least 80 percent of the gaps lie within 10 percent of the median gap [3].
3. **Rarity.** Keep domains contacted by fewer than five devices in the last 30 days, and not on the reviewed list of approved polling services [3].
4. **Decision.** An alert for each device and domain that remains. A domain first seen in the organization in the last seven days raises the alert to critical.

<a id="sec-technical_context"></a>

# Technical Context

The rule is a scheduled query against the lake's OCSF tables, because a regularity measure over 24 hours of every query does not fit a streaming SIEM rule at this volume [6] [7]. The quick repair, routing every DNS query back to the SIEM, was rejected: it would add about 74 GB a day to a platform that uses about 290 of its 300 GB, and the 64 GB above the tier would cost about 115,000 euros a year at the renewal price for the sake of one rule [3]. Detection as code applies to it as to every other detection: the query lives in the repository with its metadata, is peer reviewed, unit tested on sample events and deployed by the pipeline [8].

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

The series are kept per source because a client and an explicit proxy see different cadences: the client resolves once per DNS time to live, while the proxy sees every request. The regularity test uses the median gap and the share of gaps close to it rather than a standard deviation, so a laptop that sleeps for the night or a missed beacon leaves one long gap without hiding the pattern [3].

The `routing: all-records` line is the lesson of the incident. The pipeline's build compares every routing change with the declared sources of every detection; a change that would filter, summarise or move a declared table or field fails the build until detection engineering approves it [2]. The detection itself is part of the daily synthetic tests, and each source table has a silence alert [6] [9].

The alert carries the device, its owner and site from the inventory, the domain with its first-seen date and popularity, the number of contacts, the median interval and the first and last contact, once per device and domain a day, so the analyst sees the pattern without running a query.

<a id="sec-blind_spots_and_assumptions"></a>

# Blind Spots and Assumptions

- **Jitter.** Malware that varies most of its intervals by more than 10 percent escapes the regularity step (case C-04). The rarity signal alone would alert on too many benign domains; the threshold is reviewed against purple team tooling every quarter [3].
- **Latency.** The rule runs hourly over data that reaches the lake within about 15 minutes, so an alert can come up to 75 minutes after the 24th contact [3]. That is slower than the SIEM rule it replaces, the price of keeping every query out of the SIEM.
- **Caching.** Clients and their stub resolvers cache answers for the domain's time to live, so a beacon faster than the time to live shows in DNS at the time-to-live cadence, or not at all; the proxy series still sees it when the traffic is web.
- **Shared addresses.** Stores' queries are logged at the store gateways, before address translation, so they map to devices (case C-02) [1]; a cloud workload behind a shared egress address maps to the address, not the workload, until its resolver logs are joined to the workload inventory.
- **Encrypted DNS.** Devices that resolve through external encrypted DNS bypass the internal resolvers; managed devices are configured to use the organization's resolvers, unmanaged ones are not covered [1].
- **Tunnelling.** Long random subdomains at irregular intervals are tunnelling, not beaconing, and this rule stays silent (case C-07); the tunnelling detection is a separate backlog item.
- **Popular infrastructure.** A beacon to a domain many devices use, such as a shared cloud service, fails the rarity step.

<a id="sec-false_positives"></a>

# False Positives

In seven days of monitoring mode, from 28 February to 6 March, the query returned 23 device and domain pairs, of which 19 were software agents polling vendor services from a handful of devices, three were a store's music service and one was a test beacon left behind by the purple team [3]. The vendor services and the music service went onto the approved polling list, each with an owner and an expiry date, as the repository asks of every exclusion [8]. Monitoring mode before alerting is the rule for every new or rewritten detection [8].

<a id="sec-validation"></a>

# Validation

Each case was run in the detection lab, with the replica store, corporate endpoints and cloud test accounts used for the daily validation of detections [9]. Case C-01 replays the beacon the purple team used in January.

<a id="tbl-validation-cases"></a>**Table 2.** Validation cases

| ID | Case | Expected | Result | Date |
| :--- | :--- | :--- | :--- | :--- |
| C-01 | Replay of the purple team's DNS beacon: a corporate laptop queries a test domain every 60 seconds with 5 percent jitter | Alert | Pass | 2025-02-26 |
| C-02 | DNS beacon every 300 seconds from a store back-office server, logged at the store gateway with the server's own address | Alert | Pass | 2025-02-26 |
| C-03 | HTTP beacon through the proxy every 120 seconds to a newly registered test domain | Alert | Pass | 2025-02-26 |
| C-04 | DNS beacon every 60 seconds with 30 percent jitter | No alert | Pass | 2025-02-27 |
| C-05 | A software update agent on every laptop polling its vendor's domain every 15 minutes | No alert | Pass | 2025-02-27 |
| C-06 | A monitoring agent on one server polling an internal health endpoint every 30 seconds, with the endpoint on the approved polling list | No alert | Pass | 2025-02-27 |
| C-07 | DNS tunnelling: long random subdomains of one test domain at irregular intervals | No alert | Pass | 2025-02-28 |
| C-08 | DNS beacon from a cloud workload through the cloud provider's resolver | Alert | Pass | 2025-02-28 |
| C-09 | Routing change in the lab that filters DNS queries out of the lake: the pipeline check fails the change and the forced change trips the source silence alert | Alert | Pass | 2025-03-03 |
| C-10 | A beacon that starts two hours before the end of a 24-hour window and continues into the next run | Alert | Pass | 2025-03-03 |
| C-11 | DNS beacon every 120 seconds with A and AAAA queries for each contact and one retry in ten | Alert | Pass | 2025-03-04 |
| C-12 | DNS beacon every 60 seconds from a laptop that sleeps for eight hours in the window | Alert | Pass | 2025-03-04 |
| C-13 | DNS beacon at the threshold: 24 contacts, of whose 23 gaps 19 lie within 10 percent of the median | Alert | Pass | 2025-03-04 |

Cases C-04 and C-07 pass by staying silent: they document blind spots rather than capabilities. Case C-09 tests the control that would have prevented the January failure, not the query. Cases C-11 and C-12 test the regularity measure against the realities of DNS logs. Case C-13 sits just above both thresholds: 24 contacts have 23 gaps, and 19 regular ones are 82.6 percent. Counting the first contact as a 24th, irregular gap would give 79.2 percent and miss it. Before the change, DET-0042 was not among the detections tested end to end every day, because it was not mapped to a priority technique; after validation, C-01 and C-03 joined the daily synthetic tests, so a routing change or a schema change that breaks the rule shows as a failed test rather than a silent rule [9].

Access to the query's results follows the lake's role-based access, and the per-device history it reads is covered by the data protection impact assessment for security telemetry [10].

<a id="sec-priority"></a>

# Priority

High, and critical for a domain first seen in the last seven days. Command-and-control is a stage of nearly every intrusion in the threat profile's scenarios, and an early one, which is how the detection backlog ranks techniques [11]. The expected volume after the approved list is about one alert a week [3].

<a id="sec-response"></a>

# Response

The analyst, internal or MDR, checks the domain's registration, the device's process making the contacts through EDR, and whether other devices have started contacting the domain since. A process that is not a known agent, or a domain registered in the last month, makes the device a suspected compromise: the analyst isolates a laptop under the pre-authorized actions and pages the on-call incident commander for a server [3]. The domain goes to protective DNS as blocked once the investigation confirms it, and its first contact in the lake becomes the starting point of the scoping search, back as far as the lake's history allows: DNS since 6 January 2025, growing to 13 months [12] [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 10.2: DNS and Egress Analytics*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch10-network-email-application-detection.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.6: Worked Example — Halving Ingest Cost Without Losing Coverage*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
3. DocForge detection and incident response examples (2026). *Halving SIEM ingest without losing coverage case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/telemetry-half-cost/assumptions.yaml
4. The MITRE Corporation (2026). *MITRE ATT&CK Enterprise matrix*. https://attack.mitre.org/
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.2: Normalization and Schemas*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.3: Pipelines, Routing and Cost*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
7. OCSF project (2026). *Open Cybersecurity Schema Framework (OCSF) schema*. https://schema.ocsf.io/
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 6.2: Detection as Code*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch06-detection-engineering.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 6.3: Testing and Validating Detections*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch06-detection-engineering.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.5: Retention, Integrity, Audit Trails and Legal Hold*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 6.6: Worked Example — A Detection Backlog Driven by Threat Profile*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch06-detection-engineering.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 5.4: SIEM, Data Lake and Federated Search*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch05-security-telemetry-architecture.qmd
