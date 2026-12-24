---
title: "Security Incident Report: Data Theft Through the Carrier File Transfer Server"
subtitle: "Intrusion at a distribution centre and theft of shipping manifests, 8 to 14 June 2025"
doc_type: "incident-report"
incident_id: "INC-2025-018"
severity: "1 (critical)"
incident_status: "closed"
detected_at: "2025-06-11T21:40Z"
aware_at: "2025-06-12T01:10Z"
significant: true
personal_data: true
version: "1.0.0"
owner: "Security operations manager"
language: "en"
date: "2025-07-11"
data:
  timeline: "data/timeline.csv"
  notifications: "data/notifications.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Security operations manager"
  reviewers:
    - "Incident commander of INC-2025-018"
    - "Retainer firm's lead examiner"
    - "Data protection officer"
    - "Head of logistics IT"
  approvers:
    - "Chief information security officer"
    - "General counsel"
  history:
    - version: "1.0.0"
      date: "2025-07-11"
      author: "Security operations manager"
      changes: "Final report after the post-incident review of 3 July and the NIS2 final report of 10 July 2025"
---

# Summary {#sec-summary}

At 23:40 on Wednesday 11 June 2025 an alert fired for credential access from memory on a server at one of the retailer's four distribution centres. The MDR provider's triage found a remote service created minutes later on a second server by a service account that never logs on interactively, and the on-call incident commander declared a level 2 incident at 00:25 [@dc-handbook-12-6]. The commander chose silent partial containment and rapid scoping over isolating one host or the whole site. By 03:10 scoping had found adversary activity on nine hosts, two compromised accounts and the entry point, a vulnerability in the managed file transfer server used with carriers, exploited three days earlier; all nine hosts were isolated together, the accounts disabled, the server taken offline and carriers moved to the backup exchange route [@dc-handbook-12-6]. The adversary had sent 1.2 GB of shipping manifests to a hosting provider before the first alert. They held the names and delivery addresses of about 85,000 customers, so the incident was raised to level 1 [@dc-handbook-14-5]. Two days later a hunt found a tenth host at a second distribution centre. All notifications were made within their deadlines. The incident is closed; the supervisory authority's file is still open.

All times in the text are local (CEST, UTC+2); the tables show UTC.

<!-- standards -->

# Impact {#sec-impact}

| Area | Impact |
| :--- | :--- |
| Customers | Names and delivery addresses of about 85,000 unique customers, about 9,000 of them in a neighbouring member state; no payment data, which was not stored on the affected servers |
| Outbound shipping | Continued throughout; carriers on the backup exchange route from 03:10 |
| Replenishment and home delivery | Disrupted for several hours while shipping moved to the backup route |
| Systems | Nine hosts at the first distribution centre and one at a second; the file transfer server; a service account and a warehouse IT administrator account |
| Effort | About 70 person-days of response over three weeks, including the retainer firm's forensic support; about 25 person-days of notification work |
| Customer contact | About 6,000 calls in the week after notification, within planned capacity |

: Impact {#tbl-impact}

The figures come from the forensic report and the notification work [@dc-handbook-14-5] [@dc-handbook-18-6]. Payment data was ruled out by the forensic examination, not assumed: the affected servers do not store or process it. The warehouse systems are an important business service with a four-hour tolerance for disruption to outbound shipping, and outbound shipping was never stopped [@dc-handbook-12-6]. Replenishment and home delivery were disrupted all the same: lorries kept leaving, but the shipment files had to be sent to the carriers again over the backup route, so some store and home deliveries left hours after their slot [@dc-assumptions].

# Timeline {#sec-timeline}

The time of exploitation on 8 June comes from the file transfer server's logs examined by the retainer firm; the hour is approximate [@dc-assumptions].

<!-- incident-timeline -->

# Detection and Response {#sec-detection_and_response}

**Detection.** The first signal was the endpoint alert for credential access from memory at 23:40, in an intrusion that had begun three days earlier. The MDR analyst worked through the six standard triage questions and the subsequent activity of the entity, and found the remote service creation on a second server within minutes of the first alert [@dc-handbook-12-1]. Creating services remotely is something that service account never does. The provider phoned the on-call, as the service account sits in a must-call asset class [@dc-handbook-12-6].

**The containment decision.** At the declaration, after the first hour of investigation, the incident commander had three options [@dc-handbook-12-6]:

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Isolate the alerting server now | Contain the one known host immediately | Fast; the adversary might be elsewhere and change tactics |
| Isolate the whole distribution centre network | Cut the site off until scoped | Stops shipping, breaking the impact tolerance |
| Silent partial containment, rapid scoping, coordinated containment | Block known adversary infrastructure and watch compromised accounts while scoping for up to three hours, then contain everything together | Brief continued exposure; needs a disciplined team at night |

: Containment options at 00:25 {#tbl-options}

The commander chose the third and recorded the reasoning in the case at 00:25 [@dc-handbook-15-1]. Isolating one host would have told an adversary with administrative rights that they had been seen while leaving them on the other hosts; isolating the site would have stopped shipping. Coordinated containment at a planned time works better when harm is not ongoing and the adversary is still being mapped [@dc-handbook-15-1]. The known addresses of the adversary's infrastructure were blocked at once, so that nothing more could be sent to them, and the two accounts were watched rather than disabled [@dc-handbook-15-1].

**Scoping.** The technical lead pivoted from the service account and the technique, reporting on each dimension of the scoping checklist with a confidence level [@dc-handbook-12-4]:

| Dimension | Finding at 03:00 | Confidence |
| :--- | :--- | :--- |
| Entry point | Vulnerability in the carrier file transfer server, exploited on 8 June | High |
| Systems | Nine hosts at the first distribution centre | Medium |
| Identities | The service account and a warehouse IT administrator account | High |
| Data | 4 GB of manifests staged in an archive; 1.2 GB sent to a hosting provider before the alert | High |
| Time | From 8 June to the alert | Medium |
| Persistence and tools | A remote access tool and a scheduled task on the first site's hosts | Medium |

: Scope at coordinated containment {#tbl-scope}

**Coordinated containment.** At 03:10 all nine hosts were isolated, both accounts disabled, the file transfer server taken offline and carriers switched to the backup exchange route; time from first alert to coordinated containment was 3 hours 30 minutes [@dc-handbook-12-6]. The commander recorded 03:10 as the moment of awareness for NIS2 and GDPR and raised the incident to level 1 [@dc-handbook-18-6].

**The tenth host.** Scoping had searched for the tools and addresses seen at the first site and traced the administrator account only within that site's network. Two days later a hunt for the adversary's techniques across all four distribution centres found one more host at a second site, with a different remote access tool, installed over the network as a Windows service with the same administrator account before it was disabled [@dc-handbook-12-6] [@dc-assumptions]. It was contained the same day.

**Eradication and recovery.** All ten affected hosts were rebuilt from golden images rather than cleaned, because the adversary had held administrative rights. The file transfer server was rebuilt on a patched version behind the supplier access gateway, both compromised accounts were replaced with new ones, and a sweep of directory and cloud configuration against snapshots from before the intrusion found and removed a scheduled task and a second remote access tool installation [@dc-handbook-15-2].

# Root Cause {#sec-root_cause}

The adversary entered through a vulnerability in the managed file transfer server that carriers use to exchange shipment files [@dc-handbook-12-6]. Three conditions turned that entry into a data theft, a fourth made it larger and a fifth kept the adversary's last foothold open:

1. **An internet-facing exchange server inside the warehouse network.** The server faced carriers on the internet and sat in the same network as the warehouse servers it exchanged files with, without the supplier access gateway in front of it. The supplier's fix had been published twelve days before the exploitation and was scheduled for the next monthly maintenance window [@dc-assumptions].
2. **A service account with rights it never used.** The account that runs the file exchange could log on to other servers and create services there. Nothing alerted when it did something it had never done [@dc-assumptions].
3. **No alert on the transfer.** 1.2 GB left a warehouse server for a hosting provider before any alert fired [@dc-handbook-12-6]. Uploads to file transfer and hosting services are one of the destinations network detections should watch, and none watched this server [@dc-handbook-10-2].
4. **Manifests kept after delivery.** The 4 GB the adversary staged included manifests of parcels delivered long before: nothing deleted manifest files from warehouse servers after delivery, so the theft reached more customers than the shipments in flight [@dc-assumptions]. Keeping personal data no longer than its purpose needs is a GDPR principle, and the supervisory authority may ask about it.
5. **Scoping that stopped at one site.** The checklist did not say how far to trace a compromised account, so the team traced both within the first site and the tenth host stayed reachable for two days [@dc-handbook-12-6].

# Notifications {#sec-notifications}

Five clocks ran from 03:10: four statutory, under NIS2 and GDPR, and the insurer's policy clock of 48 hours [@dc-handbook-18-6]. At the first crisis meeting at 05:00 the team chose to notify each regime as its clock required, from a single fact sheet, rather than wait for final forensic results, which would have missed the early warning, or notify everyone on day one with uncertain scope [@dc-handbook-18-6].

<!-- notification-deadlines -->

The incident was significant under the retailer's agreed reading of NIS2, which counts any exposure of the personal data of more than 10,000 people. The early warning stated a suspected malicious cause and no known cross-border impact. By day three the count showed about 9,000 customers in a neighbouring member state, and both day-three notifications said so. The GDPR notification went to the lead supervisory authority under the one-stop-shop at 11:00 [@dc-handbook-18-4]; the NIS2 incident notification went at 16:00 and included the tenth host, found at 12:30 that day [@dc-assumptions]. Customers were notified on day seven by email and, for about 12,000 without an email address, by letter [@dc-handbook-18-6].

The figures did not stay consistent. The GDPR notification stated about 85,000 customers, a count of unique customers after removing duplicates across manifests. The NIS2 incident notification, drafted five hours later by the compliance team from the forensic interim report, stated about 92,000 "records affected" without saying that this counted duplicates. The CSIRT and the supervisory authority noticed the difference, and the retailer sent a clarification to both [@dc-handbook-18-6]. The supervisory authority asked two follow-up questions; its file is open at the date of this report.

# Corrective Actions {#sec-corrective_actions}

| ID | Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| CA-01 | Trace every compromised account's activity across the whole estate, and search for techniques as well as indicators, in the scoping checklist | Security operations manager | 2025-06-30 | Done |
| CA-02 | Fact sheet of record for every level 1 and 2 incident, each figure with its derivation; every notification cites the fact sheet version it was drafted from | Data protection officer | 2025-07-31 | Done |
| CA-03 | File transfer server rebuilt on a patched version behind the supplier access gateway | Head of logistics IT | 2025-06-20 | Done |
| CA-04 | Detection for a service installed remotely by a service account outside its baseline or by an administrator outside a change, across all sites (DET-0112) | Detection engineering lead | 2025-08-29 | In progress |
| CA-05 | Detection for large uploads from servers to hosting and file transfer services | Detection engineering lead | 2025-09-30 | Planned |
| CA-06 | Remove interactive and remote logon rights from service accounts that do not need them, starting with logistics | Identity team lead | 2025-10-31 | In progress |
| CA-07 | Internet-facing exchange servers in the vulnerability management tier with the shortest fix target | Head of infrastructure | 2025-08-29 | In progress |
| CA-08 | Risk register for the distribution centres' exposure, reviewed by the logistics board | CISO | 2025-07-25 | Planned |
| CA-09 | Delete manifest files from warehouse servers 30 days after delivery confirmation, and remove the backlog | Head of logistics IT | 2025-12-19 | Planned |

: Corrective actions {#tbl-actions}

CA-01 and CA-02 come from the incident's two failure points [@dc-handbook-12-6] [@dc-handbook-18-6]; CA-03 from the rebuild [@dc-handbook-15-2]. The others, their owners and dates are the retailer's own [@dc-assumptions].

# Lessons Learned {#sec-lessons_learned}

**What went well.** Triage that looked at what the entity did next turned a single endpoint alert into a scoped intrusion within the hour. Silent scoping, with blocks on known infrastructure, let the team contain nine hosts in one coordinated action without stopping shipping. The decision to notify each regime as its clock required met every deadline with time to spare [@dc-handbook-18-6]; the single fact sheet behind it held for every notice but the NIS2 notification.

**What did not.** The scope stopped at the first site's network, and the adversary's second foothold stayed for two days. Two teams drafted figures from two documents and reported two different numbers to two authorities. And the theft itself was invisible: 1.2 GB left a warehouse server with no alert.

**What the team keeps.** Scope by identity and technique, across the estate, before declaring containment complete. One fact sheet of record, versioned, behind every notification. A time to contain measured from the first alert, 3 hours 30 minutes here against a four-day median at the baseline, reported to the board as a case of what faster containment is worth [@dc-handbook-22-4].
