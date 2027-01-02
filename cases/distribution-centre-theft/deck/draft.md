# The distribution centre theft: three and a half hours, five clocks

*What happened in one June night, what it cost, and the five conditions behind it*

Chief information security officer · 2025-07-18
# The distribution centre theft: three and a half hours, five clocks

<sub>EXECUTIVE COMMITTEE</sub>

What happened in one June night, what it cost, and the five conditions behind it

<details>
<summary>Speaker notes</summary>

This is the review of the incident for the executive committee, a week after the final report to the national CSIRT. The register of the risks it exposed goes to the logistics board next week.

</details>

## The night

From one alert to a scoped incident

<sub>11 AND 12 JUNE</sub>

## One alert at 23:40 became a scoped, contained intrusion by 03:10

<a id="fig-deck-night"></a>

![Timeline. At 23:40 an alert fires for credential access on a distribution centre server. Minutes later the MDR analyst finds a remote service created on a second server by a service account. At 00:25 the on-call incident commander declares level 2 and chooses silent partial containment: known adversary addresses blocked, accounts watched. Scoping finds nine hosts, two accounts, the file transfer server as entry point and 1.2 GB of manifests already sent. At 03:10 all nine hosts are isolated together, both accounts disabled, the file transfer server taken offline and carriers moved to the backup route; the incident becomes level 1.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: The first three and a half hours

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 12.6

<details>
<summary>Speaker notes</summary>

The analyst found the second step by asking what the account did next, one of the standard triage questions shared with the MDR provider. The commander chose not to isolate the first host at once: an adversary with administrative rights who sees one host cut off uses the others.

</details>

<sub>00:25</sub>

## Isolating one host would have warned the adversary; isolating the site would have stopped shipping

| Option | Approach | Main drawback |
|:--- |:--- |:--- |
| Isolate the alerting server | Contain the known host now | Adversary elsewhere changes tactics |
| Isolate the whole site | Cut it off until scoped | Stops shipping beyond tolerance |
| Silent scoping, then contain together | Block known infrastructure, watch accounts, contain at once | Hours of exposure; a disciplined night team |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 12.6

<details>
<summary>Speaker notes</summary>

The commander blocked the adversary's known addresses at once, so nothing more could go to them while the team scoped. Outbound shipping never stopped: carriers moved to the backup exchange route at 03:10.

</details>

<sub>IMPACT</sub>

## About 85,000 customers' names and addresses left; shipping continued with several hours of disruption

### Data

- 1.2 GB of manifests sent
- About 85,000 customers' names and delivery addresses

### Operations

- Outbound shipping never stopped
- Replenishment and home delivery disrupted for several hours

### Not affected

- No payment data
- Not stored on those servers

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 18.6

<details>
<summary>Speaker notes</summary>

The theft happened before the first alert; the response could limit the adversary's stay, not undo the transfer. Payment data was ruled out by the forensic examination of the servers, not assumed. Lorries kept leaving on the backup exchange route from 03:10, but shipment files had to be sent to the carriers again, so some store replenishment and home deliveries ran hours late.

</details>

## The clocks

Five notification deadlines from one moment of awareness

<sub>FROM 03:10 ON 12 JUNE</sub>

## Every deadline was met; one notice did not use the fact sheet

### Day one

- Insurer at 04:30
- NIS2 early warning, 14:00

### Day three

- Supervisory authority, 11:00
- NIS2 notification, 16:00

### Later

- Customers on day seven
- NIS2 final report, day 29

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 18.6

<details>
<summary>Speaker notes</summary>

Waiting for final forensic results would have missed the early warning; notifying everyone on day one would have sent customers notices with an uncertain scope. About 12,000 customers without an email address received a letter. Customer service took about 6,000 calls that week, within the capacity planned.

</details>

<sub>WHAT WENT WRONG</sub>

## We told two authorities two different numbers

- Supervisory authority: about 85,000 customers
- CSIRT, five hours later: about 92,000 "records"
- The second counted duplicate entries
- Both authorities asked which was right

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 18.6

<details>
<summary>Speaker notes</summary>

The compliance team drafted the NIS2 notification from the forensic interim report, not from the fact sheet the data protection officer used. Every level 1 and level 2 incident now has a fact sheet of record with each figure's derivation, and every notification cites the version it was drafted from.

</details>

<sub>WHAT WENT WRONG</sub>

## A second foothold stayed two days because we scoped one site

- Scoping searched the first site's tools and addresses
- The administrator account was traced at that site only
- A technique hunt found a tenth host at another site
- Now: accounts traced estate-wide, techniques searched

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 12.6

<details>
<summary>Speaker notes</summary>

The tenth host had a different remote access tool, installed with the same administrator account before it was disabled. A search for tools would never have found it; a search for what the account did, everywhere, did. Every compromised account is now traced across the estate, and both of the incident's movement steps, the service account's and the administrator's, become one detection that runs at every site from August.

</details>

## Why it was possible

Four conditions behind the theft, one behind the delay

<sub>ROOT CAUSE</sub>

## An exposed server, a roaming account, old files and an unseen upload; then a narrow scope

### Entry and movement

- File transfer server exploited
- Service account reused

### Theft

- No alert on 1.2 GB leaving
- Manifests kept after delivery

### Response

- Scope stopped at one site
- Two days for a tenth host

Source: DocForge detection and incident response examples (2026). *Distribution centre data theft case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/distribution-centre-theft/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The analysis of why each step was possible comes from the post-incident review. The logistics board receives the risk register with an owner and a measure for each condition.

</details>

<sub>WHAT WE ASK</sub>

## Fund the remaining treatments, and measure them, not their tickets

- Exchange servers only behind the supplier access gateway
- Service accounts lose rights they never use
- An alert on large uploads from servers
- Manifests deleted 30 days after delivery

Source: DocForge detection and incident response examples (2026). *Distribution centre data theft case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/distribution-centre-theft/assumptions.yaml

<details>
<summary>Speaker notes</summary>

A risk in the register closes only when its measure is met once: a replayed upload alerts, the daily test of the incident's two steps passes at every site, no manifest on a warehouse server is older than 30 days.

</details>

## Contained in hours; next time across every site

Next: the distribution centre risk register at the logistics board
